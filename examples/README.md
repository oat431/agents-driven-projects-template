# Examples

Filled-in `AGENTS.md` files, one per stack. They show what a *finished* root `AGENTS.md` looks like; the templates in `docs/` show the empty shape of everything else.

Each example is kept in line with the stack checklists in [swe-knowledge/checklist](https://github.com/oat431/swe-knowledge/tree/main/checklist) (versions, conventions, security rules), and ends with two sections:

- **Checklists:** which checklists to tick while building, before the first production release, and on every release.
- **Docs (v2 kit):** where the project's docs live in `docs/`.

## By stack

| Example | Stack | Tier | Checklists |
|---|---|---|---|
| `project-api/AGENTS.md` | Spring Boot 4 + PostgreSQL + Valkey | 4 | Spring Boot API · PostgreSQL · Security · API Launch |
| `project-api/AGENTS.fastapi.md` | FastAPI + SQLAlchemy 2.1 + uv | 4 | FastAPI · PostgreSQL · Valkey · API Launch |
| `project-web/AGENTS.md` | Next.js 16 + React 19 | 3 | React → Next.js · Frontend Launch |
| `project-web/AGENTS.nuxt.md` | Nuxt 4 + Vue 3.5 | 4 | Vue → Nuxt · Privacy · Frontend Launch |
| `project-fullstack/AGENTS.md` | Monorepo: Spring Boot API + Next.js web + generated types | 5 | API Launch · Frontend Launch · Microservice Launch |
| `project-batch/AGENTS.md` | Spring Batch 6 + RabbitMQ | 4 | Batch · Spring Batch · PostgreSQL · Ops |
| `project-infra/AGENTS.md` | Docker Compose on a VPS | 3 | Homelab Infra · Infra · Container & Cloud Security · Ops |

The tiers differ on purpose, to show how the tier changes the rules. Many checklists have a tier matrix with the same 7 tiers as the kit; work to your tier's column. Launch checklists are ticked in full.

## Using one

1. Copy the closest example to your repo root as `AGENTS.md`.
2. Replace the project facts (name, map, commands, dependencies) and delete rules that don't apply.
3. Cut it down. The examples are deliberately complete (4–8 KB); yours should be shorter, because agents load it in every session. Detail belongs in `docs/`.
4. Record launch-checklist results in `docs/ops/O1-Release-and-Deployment.md` §5.

## Where the v1 companion files went

v1 shipped filled companion files next to each example. Their content now lives in the kit chapters, and the old files are kept in tag `v1.0`:

| v1 file | v2 location |
|---|---|
| `API_PATTERNS.md` | `software/construction/CON-01-Conventions.md` + `SDD-00-Overview.md` §5 |
| `API_CONTRACT.md` | each feature's `SDD-NN` §3 (+ the OpenAPI spec) |
| `UI_SPEC.md` | `UX-00-Overview.md` §4 (style and components) |
| `COMPONENT_TREE.md` | `SDD-NN` §5 / `UX-00-Overview.md` §4 |
| `DEPLOYMENT_WORKFLOW.md` | `ops/O1-Release-and-Deployment.md` |
| `diagrams/*.mmd` | Mermaid blocks in `SDD-00` §2, §3, §6 and `SDD-NN` §4 |
