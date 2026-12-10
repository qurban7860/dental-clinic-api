# Engineering Roadmap

## Project goal

Build a dependable appointment-management API that demonstrates backend correctness, database integrity, API contract design, and automated verification. Prioritise correctness and safe operation over adding more CRUD endpoints.

## Current baseline

- Express 5 API with Prisma and PostgreSQL.
- Appointment creation and updates perform an application-level overlap query inside a Prisma transaction.
- Cancelled appointments are excluded from the overlap check.
- Appointment intervals are represented by `startTime` and `endTime`.
- CI installs dependencies, validates the Prisma schema, generates Prisma Client, and runs the existing Vitest suite.
- The current test suite is not yet demonstrated to exercise real PostgreSQL concurrency.

## Roadmap

### 1. Establish database-backed appointment integrity

- [ ] Inspect the complete Prisma migration history and the actual deployed database schema before designing a migration.
- [ ] Define interval semantics explicitly: use half-open intervals `[start, end)`, so one appointment may begin exactly when another ends.
- [ ] Confirm whether appointments in `PENDING`, `SCHEDULED`, `CONFIRMED`, and `COMPLETED` block a doctor's calendar; cancelled appointments must not.
- [ ] Check existing data for overlapping active appointments and define a remediation/reporting plan before enforcing a constraint.
- [ ] Evaluate a PostgreSQL GiST exclusion constraint over doctor identity and a timestamp range, with a partial predicate that excludes `CANCELLED` rows. Confirm required extensions and Prisma migration compatibility.
- [ ] If a database exclusion constraint is unsuitable for the supported deployment, document and test an alternative serialisation strategy; do not rely on an unprotected read-then-insert check.
- [ ] Add real-PostgreSQL integration tests for overlapping inserts, simultaneous requests, adjacent intervals, cancelled appointments, and updates.
- [ ] Translate the specific database conflict into the API's stable `409 Conflict` response without leaking database internals.

### 2. Harden appointment input and time semantics

- [ ] Validate calendar dates and clock times, not only their string shapes.
- [ ] Document the API's timezone contract. The current service constructs UTC timestamps from date/time strings; confirm whether UTC is intended or a clinic-local timezone must be configured.
- [ ] Test invalid dates, daylight-saving boundaries where relevant, past appointments, duration limits, and interval boundaries.
- [ ] Ensure update operations preserve the same scheduling invariants as creation.

### 3. Improve API security and operational quality

- [ ] Review authentication and authorization requirements for patient and clinic data before exposing deployment publicly.
- [ ] Add object-level access-control tests where identities and ownership are introduced.
- [ ] Review request-size limits, rate limiting, CORS configuration, and sensitive-data handling.
- [ ] Add structured logs and request correlation while ensuring patient contact details and appointment reasons are not logged.
- [ ] Add dependency/security scanning and document the checks actually enforced in CI.

### 4. Recruiter-ready project documentation

- [ ] Document the appointment lifecycle and conflict policy.
- [ ] Add an architecture diagram and an ADR for the selected concurrency strategy.
- [ ] Document local setup, environment variable names, migrations, test database setup, API examples, limitations, and verified CI status.
- [ ] Add screenshots or a live demo only when they are real and safe to publish.

## Engineering guardrails

- Do not run migrations against production as part of portfolio automation.
- Do not add a database constraint until migration history, deployed schema, and existing records have been inspected.
- Do not claim concurrency safety based only on mocked unit tests.
- Keep patient information fictional in fixtures and examples.
- Preserve existing API behaviour unless a documented contract change is necessary.
- Make one cohesive, reviewable change per implementation run; no change is preferable to an unsafe migration.

## Current next step

Inspect the repository's full migration history and deployment database assumptions. The GitHub file inspection currently did not locate `prisma/migrations/migration_lock.toml`; establish whether migrations are absent, stored elsewhere, or managed outside this repository before implementing database-level enforcement.
