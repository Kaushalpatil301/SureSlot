# SureSlot Architecture

## 1. Concurrency-Safe Seat Reservation

Seat decrements are never performed using a read-then-write sequence. Instead, `backend/src/services/bookings.service.ts` executes a single atomic conditional update inside `prisma.$transaction`:

```sql
UPDATE events
SET "availableSeats" = "availableSeats" - $seats
WHERE id = $eventId
  AND "availableSeats" >= $seats
```

- If `rowsAffected === 0`, the transaction aborts with `InsufficientSeatsError` (`409 Conflict`).
- Because row-level locking occurs directly on the conditional `UPDATE`, concurrent booking bursts cannot oversell capacity.

---

## 2. Transactional Outbox & BullMQ Relay

Notification delivery is decoupled from HTTP request latency while preserving durability:

1. **Atomic Write:** Inside the same `prisma.$transaction` as the booking insert and seat decrement, a row is inserted into `outbox_events` with `processedAt = null`.
2. **Polling Relay (`src/queue/outboxPoller.ts`):** Every `1000ms`, the poller reads up to `50` unprocessed rows ordered by `createdAt ASC`, pushes them to the BullMQ `notifications` queue via `addBulk`, and stamps `processedAt`.
3. **Deduplicated Enqueue:** Each BullMQ job uses `jobId: evt.id` (the PostgreSQL outbox UUID). If the process crashes after Redis enqueue but before the PostgreSQL `processedAt` update, subsequent poller cycles will not duplicate queued jobs.
4. **Dedicated Workers (`src/queue/workers/`):**
   - `bookingConfirmation.worker.ts`
   - `bookingCancellation.worker.ts`
   - `eventUpdateNotification.worker.ts`

---

## 3. Idempotency & Ownership RBAC

- **Idempotency:** Every booking request carries an `Idempotency-Key` header enforced by `@@unique([customerId, idempotencyKey])` in PostgreSQL (`backend/prisma/schema.prisma`). Duplicate submissions return the existing booking cleanly.
- **Role & Resource Guards:**
  - `authenticate` verifies the signed JWT and attaches `req.user`.
  - `authorize('ORGANIZER' | 'CUSTOMER')` enforces role boundaries (`ORGANIZER` accounts cannot book tickets; `CUSTOMER` accounts cannot mutate events).
  - `requireEventOwner` confirms `event.organizerId === req.user.id` before allowing updates or deletions.
