# SureSlot REST API Reference

Base URL (local development): `http://localhost:3000`

---

## Health

| Method & Path | Auth | Description |
| :--- | :--- | :--- |
| `GET /health` | Public | Verifies process liveness and PostgreSQL connectivity (`SELECT 1`). Returns `200` (`status: "ok"`) or `503` (`status: "degraded"`). |

---

## Authentication (`/auth`)

| Method & Path | Auth | Description |
| :--- | :--- | :--- |
| `POST /auth/register` | Public | Registers a `CUSTOMER` or `ORGANIZER` account (Zod-validated) and returns a JWT. |
| `POST /auth/login` | Public | Authenticates email/password credentials and returns a JWT. |

---

## Events (`/events`)

| Method & Path | Auth | Description |
| :--- | :--- | :--- |
| `GET /events` | Public | Lists events with optional `venue`, `fromDate`, `toDate`, `page`, and `limit` query filters. |
| `GET /events/:id` | Public | Retrieves details and current `availableSeats` for a single event. |
| `POST /events` | `ORGANIZER` | Creates a new event owned by the authenticated organizer. |
| `PUT /events/:id` | `ORGANIZER` + Owner | Updates an event after verifying ownership (`requireEventOwner`). |
| `DELETE /events/:id` | `ORGANIZER` + Owner | Deletes an event after verifying ownership (`requireEventOwner`). |

---

## Bookings (`/events/:eventId/bookings`, `/bookings`)

| Method & Path | Auth | Description |
| :--- | :--- | :--- |
| `POST /events/:eventId/bookings` | `CUSTOMER` | Atomically reserves `seats` using the `Idempotency-Key` header and records an outbox notification event. |
| `GET /bookings/me` | Authenticated | Lists all bookings belonging to the authenticated user. |
| `PATCH /bookings/:id/cancel` | Authenticated | Partially cancels seats on a booking owned by the caller and restores event inventory. |
| `DELETE /bookings/:id` | Authenticated | Cancels a booking owned by the caller, restores seats, and queues cancellation notification. |

---

## Checkout (`/payments`)

| Method & Path | Auth | Description |
| :--- | :--- | :--- |
| `POST /payments/create-checkout-session` | `CUSTOMER` | Validates event capacity and `idempotencyKey` before initiating checkout. |
