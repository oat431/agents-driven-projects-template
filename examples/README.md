# Examples

Filled-in examples, kept from v1 (see tag `v1.0`). They show what *finished* project files look like. The templates in `docs/` show the empty shape.

## AGENTS.md by stack

| Example | Stack |
|---|---|
| `project-api/AGENTS.md` | Spring Boot 3 + PostgreSQL + Redis |
| `project-api/AGENTS.fastapi.md` | FastAPI |
| `project-web/AGENTS.md` | Next.js 14 |
| `project-web/AGENTS.nuxt3.md` | Nuxt 3 |
| `project-fullstack/AGENTS.md` | Monorepo: API + web + shared types |
| `project-batch/AGENTS.md` | Batch / scheduled jobs |
| `project-infra/AGENTS.md` | Home-lab / infrastructure |

Copy the closest one to your repo root as `AGENTS.md`, then cut it down. Keep it short, because agents load it into every context window. Each example ends with a **Docs (v2 kit)** section that points into `docs/`.

## Companion files (v1 format)

These are filled examples of content that now lives inside the kit chapters:

| v1 example | Where that content goes in v2 |
|---|---|
| `project-api/API_PATTERNS.md` | `software/construction/CON-01-Conventions.md` + `SDD-00-Overview.md` §5 |
| `project-fullstack/API_CONTRACT.md` | each feature's `SDD-NN` §3 (+ the OpenAPI file) |
| `project-web/UI_SPEC.md` | `UX-00-Overview.md` §4 (style and components) |
| `project-web/COMPONENT_TREE.md` | `SDD-NN` §5 / `UX-00-Overview.md` §4 |
| `project-infra/DEPLOYMENT_WORKFLOW.md` | `ops/O1-Release-and-Deployment.md` |

## Diagrams

`diagrams/*.mmd`: Mermaid examples (component, deployment, ERD, sequence). Obsidian and GitHub both render Mermaid inside ```` ```mermaid ```` blocks.
