# AGENTS.md — short-link (FastAPI + PostgreSQL)

<!-- Example. Python 3.14 + FastAPI + SQLAlchemy 2.1 + Valkey, managed with uv. Tier 4 (small production). -->

## Project

- **Name:** short-link
- **Purpose:** URL shortener with click analytics. REST API only — no frontend.
- **Repo:** github.com/panomete/short-link
- **URL:** <https://s.panomete.com>
- **Tier:** 4 (small production)

## Stack

- **Language:** Python 3.14 (pinned in `.python-version`)
- **Package manager:** uv (`pyproject.toml` + `uv.lock`)
- **Framework:** FastAPI (`fastapi[standard]`) + Pydantic v2 + pydantic-settings
- **Database:** PostgreSQL 18 (db_short_link) via SQLAlchemy 2.1 async + asyncpg, Alembic migrations
- **Cache:** Valkey 9 (Redis-compatible): redirect cache, rate limiting
- **Auth:** PyJWT + pwdlib (bcrypt)
- **Testing:** pytest + pytest-asyncio + httpx + Testcontainers
- **Lint / types:** Ruff (lint + format), mypy
- **Container:** Docker Compose

## Project Map

Feature-based layout:

```
app/
├── main.py                       — App factory, lifespan, middleware
├── core/
│   ├── config.py                 — Settings (pydantic-settings, from .env)
│   ├── database.py               — Engine, async session factory
│   ├── cache.py                  — Valkey client, cache helpers
│   ├── errors.py                 — RFC 9457 problem+json handlers
│   └── security.py               — API key validation, hashing
├── api/
│   ├── dependencies.py           — Shared Depends (get_db, get_api_key)
│   └── v1/router.py              — Aggregates feature routers under /api/v1
└── features/
    ├── links/                    — router, models, schemas, service (shorten, redirect, deactivate)
    └── analytics/                — router, models, schemas, service (click aggregation)

migrations/                        — Alembic
tests/
├── conftest.py                   — Testcontainers PostgreSQL, async client, dependency overrides
├── links/
└── analytics/
```

## Commands

```bash
# Setup
uv sync

# Run (needs PostgreSQL + Valkey)
docker compose up -d
uv run fastapi dev app/main.py --port 8000
# → http://localhost:8000  ·  Swagger: /docs

# Migrations
uv run alembic upgrade head
uv run alembic revision --autogenerate -m "add clicks table"
uv run alembic downgrade -1        # dev only

# Test (Docker must be running for Testcontainers)
uv run pytest
uv run pytest tests/links -v
uv run pytest --cov=app --cov-report=html

# Lint, format, types
uv run ruff check .
uv run ruff format .
uv run mypy app/
```

## Conventions

- Type hints on every function signature (mypy strict).
- Async everywhere: `async def` + `AsyncSession` + `httpx.AsyncClient`.
- Pydantic v2 for every request/response schema: `model_validate()`, never `parse_obj()`. Response models are separate from ORM models.
- Services never import FastAPI. They receive plain values and raise domain exceptions.
- SQLAlchemy 2.x style: `select(Link).where(Link.slug == slug)`, no legacy `Query`.
- Errors: RFC 9457 `application/problem+json` (`type`, `title`, `status`, `detail`, `instance`) from the handlers in `core/errors.py`. A fallback handler logs the full error and returns a sanitized 500.
- Every request carries `X-Request-ID` (generated if missing) and it appears in every log line.
- Tests use `app.dependency_overrides` for auth and external calls, and a real PostgreSQL through Testcontainers, never SQLite.
- Slug generation: `secrets.token_urlsafe(6)` — 6 chars, retry on collision.
- Valkey keys: `redirect:{slug}` (URL cache), `rate:{ip}` (rate limit).
- Dependencies are added with `uv add`, never `pip install`. Commit `uv.lock`.

## Security Rules

- API key in `Authorization: Bearer <key>`, validated by a dependency. Keys are stored hashed.
- Rate limit: 30 POST /shorten per minute per IP (Valkey). Return `RateLimit-*` headers, and 429 when over.
- No open redirects: validate the target URL scheme (http/https only) and that it doesn't point back to this service.
- No raw SQL with string formatting. Parameterized queries only.
- CORS lists exact origins, never `*`.
- `.env` is gitignored. Secrets come from pydantic-settings, never hard-coded.
- Click records store a truncated IP (privacy). Never log full IPs or API keys.

## Constraints

- Do NOT change the slug generation algorithm (affects existing links).
- Shortened URLs: never delete — soft-deactivate only (`is_active = false`).
- Click tracking is fire-and-forget (background task) so redirects stay fast.
- API versioned at `/api/v1/`. Breaking changes → `/api/v2/`.

## Key Files

- `app/core/config.py` — All settings. Read first.
- `app/core/database.py` — DB session setup.
- `app/features/links/models.py` — Central data model.
- `tests/conftest.py` — Test fixtures and helpers.

## Checklists

Where a checklist has a tier matrix, work to the **🟢 Small Prod** column. Launch checklists are ticked in full.

- While building: [FastAPI](https://github.com/oat431/swe-knowledge/blob/main/checklist/api-checklist/fastapi.md) · [PostgreSQL](https://github.com/oat431/swe-knowledge/blob/main/checklist/database-checklist/postgresql.md) · [Valkey / Redis](https://github.com/oat431/swe-knowledge/blob/main/checklist/database-checklist/valkey-redis.md)
- Before first production release: [API Launch](https://github.com/oat431/swe-knowledge/blob/main/checklist/release-checklist/API%20Launch.md). Record the result in `docs/ops/O1-Release-and-Deployment.md` §5.
- Every release: [Release](https://github.com/oat431/swe-knowledge/blob/main/checklist/release-checklist/release.md)

## Docs (v2 kit)

- Start at `docs/software/SRS/SRS-00-Overview.md`: the feature list.
- Feature **F-NN** uses the same NN everywhere: `SRS-NN`, `SDD-NN`, `UX-NN`, `TP-NN` (+ `SEC-NN` if sensitive).
- Project-wide rules: `docs/software/construction/` · Ops: `docs/ops/`.
- Raise questions in the feature's `SRS-NN` §6. Never edit a file your persona does not own.
