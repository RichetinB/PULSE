# Infrastructure Architecture

## 1. Purpose and status

This document records the accepted target architecture for PULSE under INFRA-02 (#13). It complements the infrastructure audit and requirements. The design is approved; implementation and operational validation remain pending. No server changes are part of this issue.

## 2. Hosting baseline

PULSE will reuse an existing Hostinger VPS alongside two existing Minecraft services. Replay parsing and analysis remain on the desktop client.

| Resource | Observed or declared baseline |
| --- | --- |
| OS | Ubuntu 24.04.5 LTS (observed) |
| CPU | 2 vCPU (observed) |
| Memory | 8 GB plan; 7.8 GiB reported by Linux |
| Available memory | 2.8 GiB at the time of inspection |
| Storage | 100 GB plan; 86 GiB available on root filesystem at inspection |
| Bandwidth | 8 TB plan allowance (declared) |
| Swap | None at inspection |
| Docker | 29.10.0 |
| Docker Compose | 5.8.0 |
| Administration | SSH public-key authentication and non-root sudo access |
| Security services | UFW, Fail2ban SSH jail, unattended-upgrades service active |

SSH root login, password authentication and keyboard-interactive authentication were disabled in the inspected effective configuration. HTTP and HTTPS had no listening services and were not allowed by the displayed UFW rules. Provider firewall and DNS control still require verification. These observations are snapshots, not a complete security audit.

Existing Minecraft containers consumed approximately 4.40 GiB combined at inspection, with configured memory limits totaling 8 GiB. Limits are ceilings, not preallocated memory. Both services must be preserved; no changes to them are authorized by this design.

## 3. Target topology

```mermaid
flowchart TD
    GH[GitHub Actions] --> REG[GHCR]
    REG --> DEV[DEV API]
    REG --> PROD[PROD API]
    CLIENT[Desktop client] -->|HTTPS| PROXY[Traefik]
    subgraph VPS[Shared VPS]
        PROXY -->|DEV edge| DEV
        PROXY -->|PROD edge| PROD
        DEV -->|DEV backend| DDB[(DEV PostgreSQL)]
        PROD -->|PROD backend| PDB[(PROD PostgreSQL)]
        DDB --> DV[DEV persistent volume]
        PDB --> PV[PROD persistent volume]
        MC[Existing Minecraft services]
    end
    DDB -.-> BACKUP[Off-host backups]
    PDB -.-> BACKUP
```

Traefik terminates TLS using Let's Encrypt. Only the proxy publishes PULSE HTTP/HTTPS ports. API and database ports are not published to the host. Existing Minecraft ports remain unchanged. The shared host, Docker daemon and reverse proxy remain common failure and trust domains; network separation is not physical or administrative isolation.

## 4. Environment contract

| Resource | DEV | PROD |
| --- | --- | --- |
| Branch | `develop` | `main` |
| GitHub Environment | `Development` | `Production` |
| Compose project | `pulse-dev` | `pulse-prod` |
| Edge network | `pulse-dev-edge` | `pulse-prod-edge` |
| Backend network | `pulse-dev-backend` | `pulse-prod-backend` |
| Database instance | PostgreSQL 17 dedicated | PostgreSQL 17 dedicated |
| Database name | `pulse_dev` | `pulse_prod` |
| Application DB role | `pulse_dev` | `pulse_prod` |
| Database volume | `pulse-dev-db-data` | `pulse-prod-db-data` |
| API hostname | `api.dev.pulse.baptisterichetin.fr` | `api.pulse.baptisterichetin.fr` |
| Deployment | Automatic after checks | Approved after checks |

The proxy joins both edge networks. Each API joins only its own edge and backend networks; each database joins only its own backend network. Backend networks should be internal. APIs require outbound HTTPS for osu! OAuth. Migration jobs join the appropriate backend network and use separate migration credentials. No PULSE service joins existing Minecraft networks. Verify actual network membership, connectivity and absence of published database ports during implementation.

Each environment uses independent database passwords, OAuth credentials, session data and deployment configuration. Separate osu! OAuth applications are the target; registration and callback compatibility must be verified. Keep secrets outside Git and images, restrict access to server-side configuration, and scope deployment credentials by environment. GitHub Environment protection does not by itself isolate host privileges. Never expose the Docker socket to untrusted workloads.

## 5. DNS and ingress

| Hostname | Purpose |
| --- | --- |
| `api.pulse.baptisterichetin.fr` | Production API |
| `api.dev.pulse.baptisterichetin.fr` | Development API |
| `pulse.baptisterichetin.fr` | Reserved for future website |
| `dev.pulse.baptisterichetin.fr` | Reserved for future development website |
| `status.pulse.baptisterichetin.fr` | Reserved for future status page |

Only API records are initially required. Verify DNS ownership, public address records, provider firewall, TLS issuance and renewal. Preserve existing DNS records. Configure explicit CORS origins and environment-specific OAuth callback URLs using `/api/auth/osu/callback`. Packaged desktop OAuth and session handoff remain separate integration work; HTTPS alone does not resolve them.

## 6. Capacity and rollout

| Component | Preliminary memory envelope (MiB) |
| --- | ---: |
| Traefik | 128 |
| DEV API | 256 |
| DEV PostgreSQL | 384 |
| PROD API | 384 |
| PROD PostgreSQL | 512 |
| Lightweight monitoring | 128 |
| Total | 1792 |

These are planning envelopes, not validated container limits or guaranteed consumption. Migration jobs, backup operations, OS overhead and workload peaks require additional headroom. The existing Minecraft limits already exceed physical memory in aggregate. The observed idle CPU and available memory do not establish peak capacity.

Deploy DEV first. Measure host and container memory, CPU, disk, OOM events and application health during representative Minecraft activity, API requests, migrations and backups. Set measured CPU and memory limits and database connection budgets. Consider 2 GiB of swap during server preparation, subject to review; swap is not a substitute for RAM. Avoid building images on the VPS. Do not enable PROD until concurrent workload capacity and recovery checks are satisfactory. If capacity is inadequate, defer PROD or revisit hosting resources with maintainer approval. Do not alter Minecraft configuration without approval.

## 7. Deployment and security

GitHub Actions runs CI and builds images off-host. Publish to GHCR and deploy immutable image digests associated with tested commits. DEV deploys automatically from develop after required checks; PROD deploys from main after required checks and environment approval. Serialize deployments per environment and coordinate host-wide resource-intensive operations. Use a controlled migration job, health checks and a documented recovery procedure. Image rollback does not automatically reverse database migrations.

Reuse existing SSH hardening where verified. Establish scoped deployment access, avoiding unrestricted Docker or sudo privileges where possible. Review Docker-published port filtering independently of UFW and verify provider firewall rules. Preserve existing Minecraft connectivity. Use non-root API containers and restrict database access. Do not expose administrative dashboards publicly.

A proposed server layout is `/opt/pulse/` with `proxy/`, `dev/`, `prod/`, `monitoring/`, `scripts/` and `backups/` subdirectories. Keep real environment files outside version control with restrictive permissions. Persist Traefik certificate state separately. The exact layout and access model are implementation details to validate during server preparation.

## 8. Backup and monitoring

| Policy | DEV | PROD |
| --- | --- | --- |
| Backup frequency | Daily | Daily |
| Initial retention | 7 days | 30 days |
| Off-host copy | Required | Required |
| Restore test | Required | Required |
| Backup before sensitive migration | Required | Required |

Select the remote backup destination, encryption, access controls and recovery objectives before INFRA-11. Verify backup integrity and restore into an isolated environment. Local staging copies alone are not sufficient for disaster recovery.

Start with HTTPS availability, API health, host and container CPU/memory, disk usage, log rotation and alerts. Defer a full Prometheus/Grafana/Loki stack. Monitoring thresholds and alert delivery will be defined during implementation.

## 9. Decision register

| ID | Accepted decision |
| --- | --- |
| ADR-001 | Reuse the current VPS. |
| ADR-002 | Preserve both existing Minecraft services. |
| ADR-003 | Use a shared DEV/PROD host, conditional on capacity validation. |
| ADR-004 | Separate environment edge and backend networks. |
| ADR-005 | Use independent PostgreSQL instances. |
| ADR-006 | Separate persistent database volumes. |
| ADR-007 | Separate environment secrets and credentials. |
| ADR-008 | Use the agreed PULSE subdomain namespace. |
| ADR-009 | Build off-host, deploy DEV automatically and require PROD approval. |
| ADR-010 | Roll out progressively with resource safeguards. |
| ADR-011 | Use daily off-host backups and distinct retention policies. |
| ADR-012 | Start with lightweight monitoring. |

## 10. Validation and implementation gates

| INFRA-02 criterion | Design evidence | Remaining operational verification |
| --- | --- | --- |
| OS, domain, resources and access identified | Hosting inventory and SSH inspection | DNS administration, provider firewall and deployment access |
| Networks, volumes and secrets separated | Environment contract and accepted topology | Actual isolation, credentials and persistent storage |
| Architecture validated | Maintainer-approved decisions and documented constraints | Capacity, TLS, migrations, deployment and recovery tests |

Implementation follows INFRA-04 (#15) for server preparation, INFRA-05 (#16) for Compose, INFRA-06 (#17) for ingress, INFRA-07 through INFRA-10 (#18–21) for registry, CI and DEV, INFRA-11 (#22) for backups, INFRA-12 and INFRA-13 (#23–24) for PROD and rollback, and INFRA-14 (#25) for monitoring. INFRA-15 (#26) consolidates final documentation and validation.

The architecture decision is accepted, but production readiness is not established. Review and merge this document into develop before closing INFRA-02.
