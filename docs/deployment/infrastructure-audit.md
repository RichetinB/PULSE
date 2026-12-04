# Infrastructure Audit

## Scope and baseline

- Issue: INFRA-01 (#11)
- Audit date: 2026-12-03
- Branch: `develop`
- Reported HEAD: `476a1819b2fd4f2997d43cbcdb78ffe4f9442d67`
- Method: static review of repository listings, supplied source files and local CLI output. No independent checkout or runtime validation was performed.

This audit identifies reusable components and deployment gaps. It does not certify production readiness. No application changes, migrations, destructive operations or deployments were performed as part of this review. The only reported untracked directory was `docs/deployment/`.

## Repository and application inventory

| Path | Responsibility |
| --- | --- |
| `apps/api/` | NestJS HTTP API, authentication, Prisma and local Docker configuration |
| `apps/desktop/` | React/TypeScript frontend and Tauri desktop shell |
| `crates/pulse-replay/` | Rust replay parser and fixture tests |
| `.github/workflows/ci.yml` | Application checks and Windows release workflow |
| `docs/` | Architecture, development and product documentation |

PULSE is local-first. Replay import and analysis must remain independent of backend availability. No repository restructuring is required by the findings of this audit.

## API and configuration

`apps/api/package.json` declares Node.js >=22, pnpm 9.15.5, NestJS ^11.0.1, Prisma and Prisma PG adapter 7.10.1, pg ^8.13.1, TypeScript ^5.7.3, Joi ^17.13.3 and Jest ^29.7.0. Ranges are declared versions, not verified installed versions.

`src/main.ts` listens on `0.0.0.0`, defaults to port 3000, sets the `/api` prefix, enables shutdown hooks and credentialed CORS. `AppModule` imports configuration, database, authentication and health modules. `PrismaService` uses PrismaPg and connects/disconnects through NestJS lifecycle hooks.

| Variable | Required | Default | Secret |
| --- | --- | --- | --- |
| DATABASE_URL | Yes | None | Yes |
| PORT | No | 3000 | No |
| CORS_ORIGINS | Yes | None | No |
| OSU_CLIENT_ID | Yes | None | No |
| OSU_CLIENT_SECRET | Yes | None | Yes |
| OSU_REDIRECT_URI | Yes | None | No |
| FRONTEND_URL | Yes | None | No |
| NODE_ENV | No | development | No |

Joi validates configuration at startup. The CORS parser accepts exact HTTP(S) origins, trims and deduplicates entries and rejects wildcards. URI validation alone does not enforce production HTTPS.

## Containers

The API Dockerfile uses two `node:22-alpine` stages, pinned pnpm 9.15.5 and frozen lockfile installs. The build stage generates Prisma Client using a dummy database URL and compiles NestJS. The runtime stage installs production dependencies, copies `dist` and starts `node dist/main.js`. No `USER` instruction is present. The Prisma CLI, dotenv, schema and migration files are not included in the final stage.

`apps/api/compose.yaml` defines PostgreSQL 17 Alpine and a locally built API on the default Compose network. PostgreSQL uses a named volume (`pulse_api_postgres_data`). Host bindings are loopback-only, defaulting to ports 54329 and 3000. PostgreSQL uses `pg_isready`; the API waits for database health and probes `/api/health` using Node fetch. Compose does not pass the four required OAuth/frontend variables to the API. A startup configuration failure is therefore expected with the supplied Compose file. No migration service is defined. The health query does not prove that the application schema exists.

The Compose file has no explicit restart policy, resource limits or log rotation. It does not define Traefik, GHCR images or separate remote environments. These are deployment gaps rather than necessarily local development defects.

## Database and migrations

`prisma.config.ts` reads DATABASE_URL and points to the checked-in schema and migrations. Prisma Client is generated under `src/generated/prisma` and ignored by Git.

The schema defines `users`, `oauth_accounts` and `sessions`, with UUID primary keys, timestamp-with-time-zone fields, cascading foreign keys, unique provider/account pairs, unique session hashes and indexes on user references and session expiry. The initial migration `20261113165655_initial_user_identity` creates the three tables, one enum, five explicit indexes and two foreign keys. It appears consistent with the schema on static review; database execution and drift were not checked.

Development uses `pnpm prisma:migrate:dev`; deployment uses `pnpm prisma:migrate:deploy`. Production migrations need a dedicated execution mechanism containing the CLI and versioned files. Rolling back an API image does not roll back a database migration.

## Health and tests

`GET /api/health` executes `SELECT 1`, returns HTTP 200 with `status: ok` and `database: connected` on success, and HTTP 503 with `status: error` and `database: unavailable` on failure. Unit and HTTP tests cover both outcomes using a mocked Prisma service. The endpoint is reusable for readiness checks, but does not validate schema compatibility or external OAuth availability. A separate process-only liveness endpoint may be useful later.

## CI and release inventory

The current workflow has frontend typecheck/lint/test/build, API typecheck/lint/unit/HTTP test/build, Rust formatting and locked parser tests, Windows Tauri NSIS build and a tag-triggered GitHub release. Default permissions are contents read; the release job receives contents write. Windows artifacts are retained for 14 days.

Push triggers cover `main`, `feat/**`, `fix/**` and `v*` tags. Pull requests target only `main`. Neither pushes to `develop` nor PRs targeting `develop` are covered. The documented `feature/*` naming also differs from `feat/**`. The API job uses a dummy database URL and mocked database access. There is no Docker build or real PostgreSQL integration job. The release job depends only on `windows-tauri`, not the other checks. Action references are tags or branches, not full commit SHAs. No backend publishing or deployment workflow was identified in the tracked inventory.

## Authentication and desktop integration

The API implements `/api/auth/osu`, `/api/auth/osu/callback`, `/api/auth/me` and `/api/auth/logout`. OAuth uses a random 32-byte state, a ten-minute state cookie, authorization-code exchange and the osu! identify scope. Sessions use random 32-byte tokens, SHA-256 hashes in PostgreSQL, 30-day expiration and revocation. Cookies are HttpOnly, SameSite=Lax and Secure when NODE_ENV is production. No persistent osu! access/refresh token storage was identified in the reviewed implementation.

The desktop uses `VITE_API_URL` with a localhost fallback and credentialed fetch requests. Login navigates the current window to the API; the backend redirects to FRONTEND_URL. The Tauri CSP connect-src does not explicitly permit localhost:3000 or remote API origins. When enforced, it can block API requests. Cross-site cookie behavior and the return to a packaged desktop application are unverified. CORS alone cannot resolve these issues. Tauri capabilities are limited to core and dialog defaults. Native OAuth design requires separate review; do not disable CSP or broadly grant remote pages native privileges.

## Local verification

| Check | Observed result |
| --- | --- |
| Node.js | 22.16.0 |
| pnpm | 10.28.2 (differs from API declaration) |
| Docker CLI | 28.5.2 |
| Docker Compose | 2.40.3-desktop.1 |
| Docker engine | Linux named pipe unavailable; compose ls failed |
| Git ignore | `.env`, `.env.production`, `.env.development` under apps/api matched ignore rules |
| Tracked `*env*` files | Only `apps/api/.env.example` |

The example contains placeholders. Docker ignore excludes `.env` and `.env.*` except `.env.example`. These checks do not establish that no secrets exist elsewhere or in Git history. The cause of the unavailable Docker engine was not established.

## Findings register

Severity is proposed: Blocker prevents the intended deployment workflow; High requires resolution before the affected production capability; Medium is a reliability/security/configuration improvement; Low is lower urgency. Findings include missing future infrastructure, not just defects. Owners below are proposed roadmap references.

| ID | Severity | Finding and evidence | Follow-up |
| --- | --- | --- | --- |
| AUD-001 | Blocker | Compose omits required OSU_CLIENT_ID, OSU_CLIENT_SECRET, OSU_REDIRECT_URI and FRONTEND_URL | #16 |
| AUD-002 | Blocker | No containerized migration mechanism; runtime excludes CLI and migration files | #16, #21, #24 |
| AUD-003 | High | API Dockerfile has no non-root USER | #16 |
| AUD-004 | High | No separate remote DEV/PROD configuration identified | #13, #20, #23 |
| AUD-005 | High | Backup and tested restore not established | #22 |
| AUD-006 | High | Reverse proxy and HTTPS not defined in existing Compose | #17 |
| AUD-007 | Medium | No explicit restart policy | #16 |
| AUD-008 | Medium | No explicit resource limits | #13, #16 |
| AUD-009 | Medium | No Compose log rotation configuration | #16, #25 |
| AUD-010 | Medium | Base images use mutable tags rather than digests | #16, #18 |
| AUD-011 | Medium | Compose DATABASE_URL interpolation requires URL-safe or encoded credentials | #16 |
| AUD-012 | Medium | Separate application and migration database privileges not established | #13, #16 |
| AUD-013 | High | CI triggers omit develop and PRs to develop | #19 |
| AUD-014 | Medium | API CI uses mocks, not real PostgreSQL or migration tests | #19 |
| AUD-015 | Medium | CI does not build or smoke-test the API image | #19 |
| AUD-016 | High | Windows release depends only on Tauri build; tag ancestry not checked | #19 |
| AUD-017 | Medium | CI actions not pinned to full commit SHAs | #19 |
| AUD-018 | Medium | Rate limiting not identified in reviewed API | Application security follow-up |
| AUD-019 | Medium | Security headers not configured in API bootstrap | #17 / application security |
| AUD-020 | Medium | No explicit application timeout for osu! fetch calls | Application follow-up |
| AUD-021 | Medium | OAuth response JSON is cast, not structurally validated | Application follow-up |
| AUD-022 | Low | Expired session cleanup not identified | Application follow-up |
| AUD-023 | Medium | No authentication tests identified in tracked inventory | Application follow-up / #19 |
| AUD-024 | Low | Cookie decoding can throw on malformed percent encoding | Application follow-up |
| AUD-025 | High | Cross-site cookie compatibility with packaged Tauri unverified | Desktop authentication follow-up |
| AUD-026 | Low | API README and architecture docs describe pre-OAuth state; some remain French | Documentation follow-up / #26 |
| AUD-027 | High | Tauri connect-src lacks explicit API origins | Desktop follow-up |
| AUD-028 | High | Packaged desktop OAuth callback/session handoff not established | Desktop authentication follow-up |
| AUD-029 | Medium | Environment-specific VITE_API_URL build configuration not established | #20, #23 / Desktop |
| AUD-030 | Medium | No explicit timeout in desktop auth fetch calls | Desktop follow-up |
| AUD-031 | Medium | Local pnpm 10.28.2 differs from declared 9.15.5 | #19 / developer tooling |
| AUD-032 | Medium | Docker engine inaccessible; runtime checks not performed | #16 |

## Conclusion and limitations

Reuse the existing API modules, schema, migrations, multi-stage build, health endpoint and CI checks. Resolve the Compose startup configuration and migration orchestration before remote deployment. Preserve local-first behavior and validate packaged desktop authentication separately before offering online account features in production.

No Docker build, real database integration test, OAuth runtime test, vulnerability scan, backup/restore test or live server assessment was performed. Server sizing, domains, credentials, actual ruleset enforcement and deployment permissions are not certified by this audit. See [Infrastructure Requirements](infrastructure-requirements.md) for proposed implementation gates.
