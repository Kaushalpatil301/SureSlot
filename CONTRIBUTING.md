# Contributing to SureSlot

## Guidelines
1. Keep all booking mutations inside `backend/src/services/bookings.service.ts` and preserve the atomic conditional `UPDATE` + transactional outbox pattern.
2. Never call BullMQ queue producers directly inside HTTP controllers or service transactions; relay asynchronous jobs through `outbox_events`.
3. Validate all new endpoints with Zod schemas in `backend/src/schemas/`.
4. Run the full unit and integration suite before submitting changes:
   ```bash
   cd backend
   npm test
   ```
5. Verify the frontend builds cleanly:
   ```bash
   cd frontend
   npm run lint
   npm run build
   ```
