# Infrastructure Requirements

## Purpose and status

This document translates the [Infrastructure Audit](infrastructure-audit.md) for INFRA-01 (#11) into proposed implementation requirements. It is not a deployment runbook or a claim that the infrastructure exists. INFRA-02 (#13) must validate the target architecture and unresolved decisions before implementation.

## Architectural principles

- Preserve local-first replay import and analysis; backend failure must not disable offline features.
- Reuse NestJS, Prisma, PostgreSQL and the existing Rust/Tauri boundaries.
- Use Docker Compose for the server workloads, GHCR for versioned API images and Traefik for HTTPS routing, subject to architecture validation.
- Separate development and production data, credentials, networks, volumes and deployment permissions.
- Build once per release revision and deploy identifiable immutable image digests. Build migration artifacts from the same revision.
- Keep secrets out of Git, image layers, frontend bundles and logs.

## Proposed environment model

| Property | LOCAL | DEV | PROD |
| --- | --- | --- | --- |
| Purpose | Developer workstation | Remote integration | Real users |
| Git source | Working branch | develop | main |
| API transport | HTTP loopback | HTTPS | HTTPS |
| NODE_ENV | development | production | production |
| Database | Local | Dedicated DEV | Dedicated PROD |
| Deployment | Manual | Automated after checks | Approved release after checks |
| OAuth | Local configuration | DEV configuration | PROD configuration |

Use separate OAuth registrations where supported. Actual hostnames, server topology and provider constraints remain undecided. Environment names are distinct from NODE_ENV. Remote DEV should reproduce production runtime behavior without sharing production data.

## Requirements and acceptance gates

| ID | Requirement | Acceptance evidence | Roadmap |
| --- | --- | --- | --- |
| REQ-01 | Validate server OS, capacity, architecture, DNS, access and network topology | Reviewed architecture and sizing decision | #13 |
| REQ-02 | Harden server access with least privilege, SSH keys, firewall and patching | Access and firewall checks; documented recovery access | #15 |
| REQ-03 | Build reproducible non-root API image using frozen dependencies | Successful clean build; runtime user and health verified | #16 |
| REQ-04 | Pass all required API variables securely and validate configuration | Compose startup succeeds with environment-specific values; missing values fail safely | #16 |
| REQ-05 | Isolate database networks, credentials and persistent volumes; do not publish remote database ports | Network inspection and isolation tests | #16, #20, #23 |
| REQ-06 | Provide dedicated migration execution with matching schema and CLI | Fresh database and upgrade tests; deployment stops on migration failure | #16, #21, #24 |
| REQ-07 | Configure restart behavior, resource budgets and bounded logging | Restart and resource checks; log retention verified | #16, #25 |
| REQ-08 | Route API traffic through Traefik with valid TLS and renewal | HTTPS, routing, certificate and renewal checks | #17 |
| REQ-09 | Publish immutable API and migration artifacts to GHCR | Digest and source revision traceability; least-privilege registry access | #18 |
| REQ-10 | Run CI for PRs to develop/main and protected branch updates | Successful test PRs; required checks enforced | #19 |
| REQ-11 | Validate real PostgreSQL, migrations, API image and health | CI integration and container smoke tests | #19 |
| REQ-12 | Gate Windows releases on relevant checks and approved main ancestry | Failed checks prevent publication; tag policy verified | #19 |
| REQ-13 | Harden CI dependencies and permissions | Full-SHA action references, dependency updates and vulnerability review | #19 |
| REQ-14 | Deploy isolated DEV automatically from validated develop revisions | Successful deployment and recorded digest; failure handling tested | #20, #21 |
| REQ-15 | Establish encrypted, access-controlled backups with off-host retention | Restore test and measured recovery time; retention and recovery objectives agreed | #22 |
| REQ-16 | Deploy isolated PROD only after checks and approval | Verified environment protection, approval and deployment evidence | #23, #24 |
| REQ-17 | Define application rollback and database recovery strategy | Tested previous-image rollback with compatible schema; restore procedure | #24 |
| REQ-18 | Monitor API readiness, host resources, database, certificates and backup outcomes | Alert delivery and failure simulations | #25 |
| REQ-19 | Maintain English technical documentation and operational runbooks | Reviewed current documentation and recovery procedures | #26 |
| REQ-20 | Validate desktop API configuration, CSP, OAuth handoff and session behavior | Packaged Windows login, logout, expiry and offline tests | Dedicated application follow-up; #20, #23 |
| REQ-21 | Review application security and resilience gaps | Auth tests, bounded upstream requests, response validation, cookie handling and rate-limit review | Dedicated application follow-up |
| REQ-22 | Align developer and CI package manager versions | Documented pnpm version and reproducible frozen install | #19 |

## Configuration contract

API runtime must receive DATABASE_URL, CORS_ORIGINS, OSU_CLIENT_ID, OSU_CLIENT_SECRET, OSU_REDIRECT_URI and FRONTEND_URL. PORT defaults to 3000; remote environments explicitly set NODE_ENV=production. Database credentials must be URL-safe or correctly encoded. Use separate database migration privileges where practical and validate the chosen grant model. Keep actual secret values in approved environment-specific secret storage.

Desktop builds use a public VITE_API_URL containing the `/api` prefix. VITE variables are not secret storage. CSP and CORS must use explicit required origins. HTTPS redirect URLs must match OAuth registration. Do not assume SameSite=Lax cookies work across desktop and API sites. Evaluate native OAuth using a system browser and secure callback, including PKCE or equivalent binding where supported; select a design only after provider and Tauri compatibility review. Do not expose native permissions to untrusted remote pages.

## Proposed deployment sequence

1. Run required checks and identify the approved source revision.
2. Build and publish API and migration artifacts; record immutable digests.
3. Acquire an environment-specific deployment lock and verify database availability.
4. Confirm backup/recovery prerequisites and schema compatibility.
5. Apply checked-in migrations using `prisma migrate deploy` in a dedicated execution context.
6. Stop the rollout on migration failure; investigate before retrying or recovering.
7. Start or update the API using the approved digest.
8. Verify `/api/health` and relevant functional smoke tests through HTTPS.
9. Record deployment outcome and release metadata; alert on failure.

Do not use `prisma migrate dev` or `migrate reset` on production. Prefer backward-compatible schema changes when old and new application versions may overlap. An image rollback does not undo schema changes; database recovery must be planned separately. Healthchecks do not automatically restart unhealthy containers. Define supervision and restart behavior explicitly.

## Decisions required in INFRA-02

- Server provider, OS, CPU architecture, capacity and whether DEV and PROD share a host.
- Domain names, DNS ownership, certificate challenge method and ingress exposure.
- Database isolation and role/grant model, storage budgets and growth assumptions.
- Secret storage, deployment identity, GHCR access and production approval mechanism.
- Image/migration packaging, deployment locking and release promotion strategy.
- Backup retention, off-host storage, recovery point and recovery time objectives.
- Monitoring scope, alert destinations and operational ownership.
- Desktop authentication design and OAuth registrations; whether account features are gated until native integration is validated.

No specific server, domain, resource quota, retention period or recovery objective is assumed here.

## Implementation order

| Milestone | Issues | Expected outcome |
| --- | --- | --- |
| M0 | #11, #13, #14 | Audit, architecture decisions and Git governance |
| M1 | #15, #16, #17 | Hardened server, container foundation and HTTPS |
| M2 | #18, #19, #20, #21 | Registry, CI and automated DEV deployment |
| M3 | #22, #25 | Tested recovery and monitoring |
| M4 | #23, #24, #26 | Controlled PROD deployment, rollback and final documentation |

Application-specific follow-ups should be tracked separately rather than silently expanding infrastructure issues. Production account features must not be declared ready until their integration gates pass.

## Audit closure versus production readiness

INFRA-01 is complete when its inventory, findings, requirements and limitations have been reviewed and committed through the normal Git workflow. The implementation and acceptance gates above belong to subsequent issues. Static audit completion does not imply successful container execution, database migration, secure deployment or operational readiness.
