# AGENTS.md — homelab (Docker Compose Infrastructure)

<!-- Example. Multi-service Docker Compose on a single VPS. Tier 3 (personal/internal infrastructure). -->

## Project

- **Name:** homelab
- **Purpose:** Self-hosted infrastructure on panomete.com. API gateway, auth, databases, monitoring.
- **Host:** Hetzner VPS (4 vCPU, 8 GB RAM, 80 GB SSD)
- **OS:** Ubuntu 24.04 LTS
- **Config Location:** `/opt/homelab/` (a private Git repo: everything except secrets and data)
- **Tier:** 3

## Stack

- **Orchestration:** Docker Compose v2
- **Reverse Proxy:** nginx (custom image, Let's Encrypt via certbot)
- **Services:** Spring Boot 4 (Java 25), FastAPI (Python 3.14)
- **Databases:** PostgreSQL 18, Valkey 9 (Redis-compatible), MinIO (S3-compatible)
- **Monitoring:** Prometheus + Grafana + Loki + cAdvisor, Uptime Kuma for alerts
- **Admin access:** Tailscale (SSH, Grafana, Uptime Kuma are tailnet-only)
- **Backups:** restic → local disk + offsite (Backblaze B2)
- **CI/CD:** GitHub Actions → self-hosted runner

## Service Map

```
panomete.com
├── nginx                         — Reverse proxy, SSL termination (:80, :443)
├── auth-service       (:8081)    — JWT auth, user management
├── short-link         (:8000)    — URL shortener (FastAPI)
├── snippets           (:8082)    — Code snippet sharing
├── postgres           (:5432)    — Primary database
├── valkey             (:6379)    — Cache + rate limiting
├── minio              (:9000)    — Object storage (S3)
├── prometheus         (:9090)    — Metrics collection
├── grafana            (:3000)    — Dashboards
├── loki               (:3100)    — Log aggregation
├── cadvisor           (:8088)    — Container metrics
├── uptime-kuma        (:3001)    — Uptime checks + alerts (Telegram)
└── diun                           — Notifies when a pinned image has a new version
```

## Commands

```bash
# All commands run from /opt/homelab/

# Start everything
docker compose up -d

# Start specific service
docker compose up -d auth-service

# Restart after config change
docker compose restart nginx

# View logs
docker compose logs -f --tail=100 auth-service
docker compose logs -f --tail=100 nginx | grep ERROR

# Check status
docker compose ps

# Update a service (after bumping its pinned tag in .env)
docker compose pull auth-service && docker compose up -d auth-service

# Full rebuild (after code change)
docker compose build auth-service && docker compose up -d auth-service

# Database backup (dump first, then restic ships dumps + volumes + configs)
./scripts/backup.sh

# Restore (rehearse quarterly on a scratch VM)
restic restore latest --target /tmp/restore
docker exec -i postgres psql -U postgres < /tmp/restore/backups/latest.sql
```

## File Map

```
/opt/homelab/
├── docker-compose.yml            — Main compose file (all services)
├── .env                          — Secrets + config (NEVER commit)
├── .env.example                  — Template (safe to commit)
├── nginx/
│   ├── nginx.conf                — Main nginx config
│   ├── conf.d/                   — Per-service proxy configs
│   └── ssl/                      — Certbot certificates
├── prometheus/
│   └── prometheus.yml            — Scrape config
├── grafana/
│   └── dashboards/               — Exported dashboard JSON
├── backups/                      — DB dumps (gitignored)
└── scripts/
    └── backup.sh                 — pg_dumpall + restic backup (local + B2)
```

## Conventions

- One service per directory. Config + Dockerfile + README in each.
- Environment variables: never hardcode in `docker-compose.yml`. Use `.env`.
- Container names: kebab-case, match directory (`auth-service`, `short-link`).
- Networks: `homelab_net` (internal), `homelab_public` (nginx-facing only).
- Volumes: named volumes for persistent data. Bind mounts only for config files.
- Health checks: every service has `healthcheck` in compose.
- Logging: JSON to stdout → Loki picks up. No log files inside containers.
- Restart policy: `unless-stopped` for all services.

## Security Rules

- nginx: ONLY ports 80 and 443 exposed. Everything else on internal network.
- All HTTP → HTTPS redirect. HSTS enabled.
- PostgreSQL: no port exposed to host. Access via internal network only.
- Valkey: password-protected (`requirepass`), internal network only.
- `.env` contains secrets. Never committed. `.env.example` is the template.
- SSH: key-only auth, no root login, reachable only over Tailscale. `fail2ban` on SSH and nginx.
- UFW firewall: only 80 and 443 open to the internet.
- Admin UIs (Grafana, Uptime Kuma, MinIO console) are never routed through public nginx.
- Automatic security updates: `unattended-upgrades` enabled.

## Constraints

- Do NOT expose database ports to host unless debugging (and close immediately after).
- Do NOT modify `nginx.conf` without testing `nginx -t` first.
- Do NOT delete named volumes without confirmed backup.
- Docker images: use specific tags (`auth-service:v2.4.0`), never `:latest`. No auto-updaters (Watchtower is archived); diun notifies, a human updates.
- A backup counts only after a restore test has passed.

## Cron Jobs (on host)

```bash
# Nightly backup (3:00 AM): dumps + restic to local disk and B2
0 3 * * * /opt/homelab/scripts/backup.sh

# Renew SSL certs (weekly)
0 0 * * 0 certbot renew --quiet && docker compose restart nginx

# Prune old snapshots (weekly): 7 daily, 4 weekly, 6 monthly
0 5 * * 0 restic forget --prune --keep-daily 7 --keep-weekly 4 --keep-monthly 6
```

## Troubleshooting

| Symptom | Check |
|---------|-------|
| 502 Bad Gateway | `docker compose ps` — is backend running? Check ports. |
| SSL expired | `certbot renew --dry-run` |
| DB connection refused | `docker compose logs postgres` — is it still starting? |
| Disk full | `df -h` — check Docker volumes: `docker system df` |
| High memory | `docker stats` — which container? Check Grafana (over Tailscale) |
| Alert from Uptime Kuma | Follow `docs/ops/O2-Runbook.md` for that service |

## Checklists

Where a checklist has a tier matrix, work to the **🏠 Internal** column. Launch checklists are ticked in full.

- While building: [Homelab Infra](https://github.com/oat431/swe-knowledge/blob/main/checklist/infra-checklist/homelab-infra.md) · [Infra](https://github.com/oat431/swe-knowledge/blob/main/checklist/infra-checklist/infra.md) · [Container & Cloud Security](https://github.com/oat431/swe-knowledge/blob/main/checklist/security-checklist/container-cloud-security.md)
- Before calling it "production": the *Quick Sanity Check* at the end of [Homelab Infra](https://github.com/oat431/swe-knowledge/blob/main/checklist/infra-checklist/homelab-infra.md), and the backup/restore items of [Ops](https://github.com/oat431/swe-knowledge/blob/main/checklist/ops-checklist/ops.md). Record the result in `docs/ops/O2-Runbook.md`.

## Docs (v2 kit)

- Start at `docs/software/SRS/SRS-00-Overview.md`: the feature list.
- Feature **F-NN** uses the same NN everywhere: `SRS-NN`, `SDD-NN`, `UX-NN`, `TP-NN` (+ `SEC-NN` if sensitive).
- Project-wide rules: `docs/software/construction/` · Ops: `docs/ops/`.
- Raise questions in the feature's `SRS-NN` §6. Never edit a file your persona does not own.
