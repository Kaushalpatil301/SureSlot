# SureSlot

**SureSlot** is a full-stack event ticketing and booking platform engineered for strict concurrency safety, crash-safe asynchronous email notifications, and ownership-based role access control.

---

## Key Engineering Highlights

- **Zero Double-Booking Under Concurrent Load:** Seat reservations execute a single atomic conditional `UPDATE` inside a PostgreSQL transaction (`WHERE id = $eventId AND "availableSeats" >= $seats`), verified by parallel-request integration tests.
- **Crash-Safe Transactional Outbox:** Booking writes and `OutboxEvent` records commit in the same `prisma.$transaction`. An outbox poller relays pending rows to BullMQ using the database row ID as `jobId` for deduplication.
- **Idempotent Booking API:** Enforces `UNIQUE(customerId, idempotencyKey)` at the database level so client retries safely return the original confirmed booking instead of creating duplicates.
- **JWT Authentication & Ownership-Based RBAC:** Separates `ORGANIZER` and `CUSTOMER` capabilities (`authenticate`, `authorize`, `requireEventOwner`) and validates all inputs with Zod schemas.
- **Containerized Local Stack:** Includes `Dockerfile` and `docker-compose.yml` definitions for reproducible local execution alongside Jest + Supertest unit and integration test suites.

---

## Architecture Overview

```mermaid
flowchart LR
    UI["Frontend (React + TypeScript + Vite)"] -->|REST + JWT + Idempotency-Key| API["Express API (TypeScript)"]
    API -->|Atomic Conditional UPDATE + Outbox INSERT| PG[("PostgreSQL (Prisma ORM)")]
    POLLER["Outbox Poller (1s batch relay)"] -->|Polls unprocessed rows| PG
    POLLER -->|addBulk with jobId = outbox.id| REDIS[("Redis + BullMQ")]
    REDIS --> W1["Booking Confirmation Worker"]
    REDIS --> W2["Booking Cancellation Worker"]
    REDIS --> W3["Event Update Worker"]
    W1 & W2 & W3 --> EMAIL["Email Delivery (Resend / Nodemailer)"]
```

---

## Repository Structure

```text
CracktoBack/
├── backend/
│   ├── prisma/             # PostgreSQL schema, migrations, and seed script
│   ├── scripts/            # Database health, queue, poller, and E2E simulation scripts
│   ├── src/
│   │   ├── config/         # Environment validation and Prisma client setup
│   │   ├── controllers/    # HTTP request handlers (auth, events, bookings)
│   │   ├── middleware/     # JWT auth, role authorization, owner guard, Zod validation
│   │   ├── queue/          # BullMQ connection, queues, outboxPoller, and workers
│   │   ├── routes/         # Express route definitions
│   │   ├── schemas/        # Zod request/query validation schemas
│   │   ├── services/       # Core transactional booking, event, and auth logic
│   │   └── types/          # Typed error hierarchy and Express extensions
│   ├── tests/
│   │   ├── unit/           # Middleware and error-handler unit tests
│   │   └── integration/    # Supertest + PostgreSQL concurrency & outbox tests
│   ├── Dockerfile
│   └── docker-compose.yml
├── frontend/               # React 19 + TypeScript + Vite organizer & customer UI
├── docs/                   # Architecture deep dive and REST API reference
├── render.yaml             # Render deployment blueprint
├── CONTRIBUTING.md
└── LICENSE
```

---

## Tech Stack

- **Backend:** TypeScript, Node.js, Express, PostgreSQL, Prisma ORM, Redis (`ioredis`), BullMQ, Zod, JWT, bcrypt, Helmet, Resend, Nodemailer, Stripe
- **Frontend:** React 19, TypeScript, Vite, React Router, Lucide React
- **Testing & DevOps:** Jest, Supertest, Docker, Docker Compose, Render

---

## Getting Started

### Prerequisites
- Node.js 20+
- PostgreSQL
- Redis

### 1. Clone the Repository
```bash
git clone https://github.com/Kaushalpatil301/CracktoBack.git
cd CracktoBack
```

### 2. Backend Setup
```bash
cd backend
npm install
npm run generate
npm run migrate:dev
npm run dev
```
The API server starts on `http://localhost:3000`.

### 3. Frontend Setup
```bash
cd frontend
npm install
npm run dev
```
The web application starts on `http://localhost:5173`.

### 4. Docker Setup
```bash
cd backend
docker compose up --build
```

---

## Running Tests

```bash
cd backend
npm test
```

Additional technical details are documented in [docs/architecture.md](docs/architecture.md) and [docs/api.md](docs/api.md).

---

## Author

**Kaushal Patil** · [GitHub](https://github.com/Kaushalpatil301) · [kaushalpatil301@gmail.com](mailto:kaushalpatil301@gmail.com)

## License

Distributed under the [MIT License](LICENSE).
