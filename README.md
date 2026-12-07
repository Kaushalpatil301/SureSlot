# SureSlot

Concurrency-safe event booking backend and React web app that prevents double-booking under parallel load using one atomic conditional SQL `UPDATE` and a transactional outbox relayed to BullMQ.

**Stack:** TypeScript · Node.js · Express · PostgreSQL · Prisma · Redis · BullMQ · Docker · React 19 · Jest · Supertest  
**Docs:** [Architecture](docs/architecture.md) · [REST API Reference](docs/api.md) · [GitHub About Metadata](.github/ABOUT.md)

---

## Architecture & Flow

```text
React Client (JWT + Idempotency-Key)
  └──▶ Express API (Helmet -> CORS -> Zod Validate -> JWT Auth -> RBAC / Owner Guard)
         ├──▶ PostgreSQL ($transaction):
         │      1. UPDATE events SET "availableSeats" = "availableSeats" - $seats
         │         WHERE id = $eventId AND "availableSeats" >= $seats
         │      2. INSERT bookings (UNIQUE customerId + idempotencyKey)
         │      3. INSERT outbox_events (processedAt = NULL)
         └──▶ Outbox Poller (1s interval, batch 50)
                └──▶ Redis / BullMQ (jobId = outbox.id)
                       └──▶ Email Workers (Resend / Nodemailer)
```

- **Booking Write Path:** All three database operations (`UPDATE` seats, `INSERT` booking, `INSERT` outbox row) commit inside one `prisma.$transaction`. Zero rows affected on the conditional `UPDATE` aborts immediately with `409 INSUFFICIENT_SEATS`.
- **Async Notification Relay:** `backend/src/queue/outboxPoller.ts` polls `OutboxEvent` rows every `1000ms` and calls `notificationsQueue.addBulk()` with `jobId: evt.id`, then stamps `processedAt`.
- **Role & Ownership Guards:** `authenticate` verifies JWTs; `authorize('ORGANIZER' | 'CUSTOMER')` blocks organizers from booking; `requireEventOwner` checks `event.organizerId === req.user.id` on event mutations.

---

## Key Engineering Decisions & Trade-offs

- **Atomic Conditional `UPDATE` vs. Read-Then-Write or Advisory Locks:** Checking capacity inside the `WHERE` predicate of a single SQL `UPDATE` delegates serialization to PostgreSQL row locks without extra round-trips or lock-timeout boilerplate.
- **Transactional Outbox vs. Direct `queue.add()`:** Enqueuing directly inside an HTTP handler risks losing confirmation emails if Redis is down or if the process crashes after committing the DB write. Storing `OutboxEvent` in the same transaction guarantees at-least-once delivery; the trade-off is ~1s polling delay plus worker idempotency requirements.
- **Database-Enforced Idempotency (`UNIQUE(customerId, idempotencyKey)`):** Prevents duplicate bookings when clients retry timed-out requests, safely returning the original `200` booking record.
- **Remaining Limitations:** Notification workers assume at-least-once delivery semantics, and the `outboxPoller` runs in-process on a single timer rather than using distributed leader election across multiple API replicas.

---

## Quick Start (Local Setup)

### 1. Clone and Configure Environment
```bash
git clone https://github.com/Kaushalpatil301/SureSlot.git
cd SureSlot/backend
cp .env.example .env
```
Update `backend/.env` with your `DATABASE_URL` (PostgreSQL), `REDIS_URL` (Redis), and `JWT_SECRET`.

### 2. Start Infrastructure & Backend
```bash
# Option A: Start Postgres/Redis or full backend via Docker
docker compose up -d

# Option B: Run backend locally with Node 20+
npm install
npm run generate
npm run migrate:dev
npm run dev              # API runs on http://localhost:3000
```

### 3. Start Frontend (New Terminal)
```bash
cd ../frontend
npm install
npm run dev              # App runs on http://localhost:5173
```

---

## Benchmarks / Verification

The test suite in `backend/tests/` contains **58 Jest + Supertest tests** across **8 files** (4 unit suites totaling 21 tests and 4 integration suites totaling 37 tests against PostgreSQL):

- **Parallel Concurrency Test (`backend/tests/integration/bookings.test.ts`):** Fires `3` simultaneous `POST /events/:eventId/bookings` requests (`5` seats each = `15` requested) against an event with `10` seats via `Promise.all`; verifies exactly `2` succeed (`201`), `1` fails (`409 INSUFFICIENT_SEATS`), and `availableSeats === 0`.
- **Outbox & Idempotency Tests:** Verifies `outbox_events` rows commit atomically alongside bookings, repeated `Idempotency-Key` requests return the original booking without double-decrementing seats, and duplicate cancellations keep seat counts exact.

```bash
cd backend
npm test                 # Runs full unit + integration suite (jest --runInBand --forceExit)
npm run test:e2e         # Runs end-to-end simulation script (scripts/e2e-simulation.ts)
```

---

**Author:** Kaushal Patil · [GitHub](https://github.com/Kaushalpatil301) · [kaushalpatil301@gmail.com](mailto:kaushalpatil301@gmail.com) · [MIT License](LICENSE)
