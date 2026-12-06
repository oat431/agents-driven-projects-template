# AGENTS.md — project-fullstack (Monorepo: API + Web)

<!-- Example. Spring Boot 4 API + Next.js 16 dashboard + shared types. Tier 5 (medium production: several services). -->

## Project

- **Name:** fullstack-app
- **Purpose:** E-commerce platform. Monorepo with shared types, API server, and admin dashboard.
- **Repo:** github.com/panomete/fullstack-app
- **Tier:** 5 (medium production)

## Repo Structure

```
fullstack-app/
├── packages/
│   ├── shared/                   ← Shared types, Zod schemas, constants
│   ├── api/                      ← Spring Boot REST API (project-api)
│   └── web/                      ← Next.js admin dashboard (project-web)
├── docker-compose.yml            ← Local dev: PostgreSQL, Valkey, API, Web
├── docs/                         ← kit docs (business/ software/ ops/)
└── README.md
```

## When Working in This Repo

**API changes:** Read `packages/api/AGENTS.md` + `docs/software/construction/CON-01-Conventions.md`.  
**Web changes:** Read `packages/web/AGENTS.md` + `docs/software/UX/UX-00-Overview.md` §4.  
**Shared types:** Read `packages/shared/README.md`. Both sides consume from here.  
**Contract changes:** Read API conventions in `docs/software/SDD/SDD-00-Overview.md` §5 and the feature's `SDD-NN` §3. Update BOTH sides.

## Stack

| Package | Stack |
|---------|-------|
| `packages/shared` | TypeScript 5.x, Zod (schemas generated from the API's OpenAPI 3.1 spec) |
| `packages/api` | Java 25, Spring Boot 4, PostgreSQL 18, Valkey 9 |
| `packages/web` | Next.js 16, React 19, TypeScript, Tailwind, shadcn/ui |

## Commands

```bash
# Everything (Docker Compose)
docker compose up -d

# API only
cd packages/api && ./mvnw spring-boot:run

# Web only
cd packages/web && pnpm dev

# Test all
cd packages/api && ./mvnw verify
cd packages/web && pnpm test

# Regenerate shared types from the API's OpenAPI spec
cd packages/shared && pnpm generate && pnpm build
```

## Key Rule: Shared Types

The API's OpenAPI 3.1 spec is the contract. `packages/shared/` is generated from it, so Web never hand-writes API types. When changing a data shape:

1. Change the API DTO (Java record) and its validation
2. Run the API build; CI fails on breaking spec changes (`oasdiff`) unless the version is bumped
3. `pnpm generate && pnpm build` in shared, then fix Web until `pnpm typecheck` passes
4. Update the feature's `SDD-NN` §3 if the contract changed

Errors are RFC 9457 `problem+json` on both sides; Web shows `title`/`detail`, never raw messages.

## Checklists

Where a checklist has a tier matrix, work to the **🔵 Medium Prod** column. Launch checklists are ticked in full.

- API: see `packages/api/AGENTS.md` ([Spring Boot API](https://github.com/oat431/swe-knowledge/blob/main/checklist/api-checklist/spring-boot-api.md)). Web: see `packages/web/AGENTS.md` ([React](https://github.com/oat431/swe-knowledge/blob/main/checklist/web-checklist/react.md) → [Next.js](https://github.com/oat431/swe-knowledge/blob/main/checklist/web-checklist/next.md)).
- Before first production release: [API Launch](https://github.com/oat431/swe-knowledge/blob/main/checklist/release-checklist/API%20Launch.md) + [Frontend Launch](https://github.com/oat431/swe-knowledge/blob/main/checklist/release-checklist/Frontend%20Launch.md) (+ [Microservice Launch](https://github.com/oat431/swe-knowledge/blob/main/checklist/release-checklist/Microservice%20Launch.md) once there is more than one backend service). Record the result in `docs/ops/O1-Release-and-Deployment.md` §5.
- Every release: [Release](https://github.com/oat431/swe-knowledge/blob/main/checklist/release-checklist/release.md)

## Docs (v2 kit)

- Start at `docs/software/SRS/SRS-00-Overview.md`: the feature list.
- Feature **F-NN** uses the same NN everywhere: `SRS-NN`, `SDD-NN`, `UX-NN`, `TP-NN` (+ `SEC-NN` if sensitive).
- Project-wide rules: `docs/software/construction/` · Ops: `docs/ops/`.
- Raise questions in the feature's `SRS-NN` §6. Never edit a file your persona does not own.
