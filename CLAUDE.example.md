# HR Leave

Leave request and approval system for employees, managers, and HR. A Spring Boot REST API in `backend/` and a React single-page app in `frontend/`, sharing one PostgreSQL database.

This repo uses the dev team workflow. Team rules load automatically from `.claude/rules/dev-team.md`. Project facts, path map, and decisions: `.claude/dev-team/PROJECT.md`. Every change starts from a ticket ID.

## Commands

Run from the repo root. Verified by running on 2026-12-02.

| Task | Command |
|---|---|
| Install dependencies | `./backend/mvnw -f backend/pom.xml -q dependency:go-offline` and `npm --prefix frontend ci` |
| Build | `./backend/mvnw -f backend/pom.xml -q package -DskipTests` and `npm --prefix frontend run build` |
| All tests | `./backend/mvnw -f backend/pom.xml verify` and `npm --prefix frontend test -- --run` |
| One backend test | `./backend/mvnw -f backend/pom.xml test -Dtest=LeaveRequestServiceTest#rejectsOverlap` |
| One frontend test | `npm --prefix frontend test -- --run src/leave/LeaveForm.test.tsx` |
| Lint and format check | `./backend/mvnw -f backend/pom.xml spotless:check` and `npm --prefix frontend run lint` |
| Format (auto-fix) | `./backend/mvnw -f backend/pom.xml spotless:apply` and `npm --prefix frontend run lint -- --fix` |
| Run locally | `docker compose -f deploy/docker-compose.dev.yml up -d db`, then `./backend/mvnw -f backend/pom.xml spring-boot:run` and `npm --prefix frontend run dev` |
| SIT deploy | `./deploy/deploy.sh sit <version>` |

Done means `./backend/mvnw -f backend/pom.xml verify` and `npm --prefix frontend test -- --run` both pass. Show their real output.

Backend integration tests use Testcontainers, so Docker must be running. If Docker is down, say so; do not skip the tests.

## Layout

- `backend/src/main/java/com/example/hrleave/<feature>/`: one package per feature (`leave`, `approval`, `employee`), each with `*Controller`, `*Service`, `*Repository`, and DTOs
- `backend/src/main/resources/db/migration/`: Flyway migrations `V<n>__<snake_case>.sql`
- `backend/src/test/java/`: unit tests `*Test`, integration tests `*IT`
- `frontend/src/<feature>/`: page, components, and `api.ts` per feature
- `frontend/src/api/generated/`: generated from the OpenAPI spec by `npm --prefix frontend run gen:api`, never edit by hand
- `deploy/`: owned by `devops`

## Conventions

- Controllers only map HTTP to service calls. Business rules and permission checks live in the service.
- Errors are thrown as `BusinessException(ErrorCode.X)` and turned into RFC 9457 problem responses by `GlobalExceptionHandler`. Add new codes to `ErrorCode`.
- Dates are `LocalDate` in the `Asia/Bangkok` business calendar. Never use `new Date()` or the server time zone for leave dates.
- Leave amounts are `BigDecimal` with scale 1 (half days). Never `double`.
- Frontend calls the API only through the generated client, wrapped in TanStack Query hooks in `<feature>/api.ts`.
- UI text comes from `frontend/src/i18n/th.json`. No hard-coded Thai strings in components.

## Gotchas

- Never edit a Flyway migration that has been merged. Add a new `V<n>` file.
- `LeaveBalance` is updated only through `LeaveBalanceService.apply()`, which locks the row. Direct repository saves have caused double deductions.
- Public holidays come from the `holiday` table, not from a library. Leave length must exclude them.
- After changing a controller, run `npm --prefix frontend run gen:api` or the frontend build breaks.

## Local environment

- Services needed: PostgreSQL from `deploy/docker-compose.dev.yml` (service `db`).
- Environment variable names (values are never in this file): `DB_URL`, `DB_USER`, `DB_PASSWORD`, `JWT_PUBLIC_KEY_PATH`. Copy `.env.example` to `.env`; `.env` is gitignored.
- Test data: `./backend/mvnw -f backend/pom.xml flyway:clean flyway:migrate -Dflyway.locations=classpath:db/migration,classpath:db/seed` (local database only).
