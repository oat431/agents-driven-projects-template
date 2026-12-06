# AGENTS.md — web-dashboard (Next.js 16 Frontend)

<!-- Example. Next.js 16 App Router + React 19 + TypeScript + TanStack Query. Tier 3 (internal tool). -->

## Project

- **Name:** web-dashboard
- **Purpose:** Admin dashboard for managing users, orders, and analytics. Internal tool — auth required for all routes.
- **Repo:** github.com/panomete/web-dashboard
- **URL:** <https://admin.panomete.com>
- **Tier:** 3 (internal tool: employees only, no public pages)

## Stack

- **Language:** TypeScript 5.x (strict + `noUncheckedIndexedAccess`)
- **Framework:** Next.js 16 (App Router, Turbopack) + React 19
- **UI:** Tailwind CSS + shadcn/ui (Radix primitives)
- **State:** TanStack Query v5 (server state), Zustand (client state)
- **Forms:** React Hook Form + Zod validation
- **Table:** TanStack Table v8
- **Auth:** next-auth v5 (Auth.js) + JWT
- **Testing:** Vitest + Testing Library + Playwright (E2E)
- **Package Manager:** pnpm

## Project Map

```
src/
├── app/                           — App Router pages
│   ├── layout.tsx                 — Root layout, providers
│   ├── page.tsx                   — Dashboard home
│   ├── (auth)/                    — Auth group (login, reset-password)
│   └── (dashboard)/               — Protected routes group (layout re-checks session)
│       ├── users/                 — /users, /users/[id]
│       ├── orders/                — /orders, /orders/[id]
│       └── analytics/             — /analytics
├── components/                    — Shared components
│   ├── ui/                        — shadcn/ui primitives (Button, Table, Dialog...)
│   ├── data-table/                — Reusable TanStack Table wrapper
│   └── charts/                    — Recharts wrappers
├── lib/                           — Utilities
│   ├── api.ts                     — Typed API client (base URL, auth header, problem+json errors)
│   ├── auth.ts                    — Auth.js config
│   └── utils.ts                   — cn(), formatCurrency(), etc.
├── hooks/                         — Custom hooks (useUsers, useOrders...)
├── types/                         — TypeScript types + Zod schemas
├── server/                        — Server Actions + data access (imports `server-only`)
└── proxy.ts                       — Route guard (formerly middleware.ts)

tests/
├── unit/                          — Vitest
└── e2e/                           — Playwright
```

## Commands

```bash
# Install
pnpm install

# Dev server
pnpm dev                     # → http://localhost:3000

# Build
pnpm build

# Lint + format
pnpm lint                    # ESLint
pnpm format                  # Prettier
pnpm typecheck               # tsc --noEmit

# Production build check (catches server/client boundary errors)
pnpm build && pnpm start

# Test
pnpm test                    # Vitest (unit)
pnpm test:e2e                # Playwright (needs dev server running)

# Storybook
pnpm storybook               # → http://localhost:6006
```

## Conventions

### TypeScript

- Strict mode. No `any` — use `unknown` and narrow.
- Prefer `type` over `interface` for data shapes.
- Zod schema → inferred type (single source of truth):

  ```ts
  const UserSchema = z.object({ id: z.string().uuid(), email: z.string().email() });
  type User = z.infer<typeof UserSchema>;
  ```

### Components

- One component per file. Named export (no default exports).
- Server Components by default. `"use client"` only when needed (state, effects, browser APIs), and as low in the tree as possible.
- Every route has `loading.tsx` and `error.tsx`. Every async view renders loading, empty, error and loaded states.
- Props type: `type UserCardProps = { user: User; onDelete: (id: string) => void; }`.
- Use `cn()` from `@/lib/utils` for conditional classes.

### Data Fetching

- Initial page data: fetch in Server Components and pass only the fields the client needs as props.
- Client-side reads and writes: TanStack Query. Query keys: `["users", userId]`, `["orders", { status, page }]`. Tune `staleTime` per query.
- Independent fetches run in parallel (`Promise.all`), never as sequential awaits.
- Mutations through Server Actions. Each action re-checks auth, validates input with the same Zod schema as the form, then calls `revalidatePath` / `revalidateTag`.
- Filters and pagination live in the URL (`useSearchParams`), not in Zustand.
- Never fetch in `useEffect`.

### Naming

- Files: kebab-case (`user-card.tsx`, `use-orders.ts`).
- Components: PascalCase (`UserCard`, `OrderTable`).
- Hooks: `use` prefix (`useUsers`, `useDebounce`).
- API routes: RESTful under `src/app/api/`.

### Git

- Branch: `feature/JIRA-XXX-description`
- Commit: `feat(users): add bulk delete` (conventional commits)
- PR: Under 400 lines. Screenshot for UI changes.

## Constraints

- NO `any` types. Ever.
- NO direct `fetch()` in client components — use TanStack Query hooks.
- NO secrets behind `NEXT_PUBLIC_*`. Server-only modules import `server-only`.
- `proxy.ts` is not the only auth gate: layouts and Server Actions check the session too.
- Auth tokens live in HTTP-only, Secure, SameSite cookies, never in localStorage or client state.
- NO `dangerouslySetInnerHTML` without DOMPurify.
- NO inline styles — use Tailwind classes.
- DO NOT modify `tailwind.config.ts` without discussing.
- shadcn/ui components: use `pnpm dlx shadcn@latest add <component>` — never hand-copy.

## External Dependencies

- **auth-service** — `https://api.panomete.com/auth` (login, token refresh)
- **user-service** — `https://api.panomete.com/users` (CRUD)
- **order-service** — `https://api.panomete.com/orders` (list, details)
- **analytics-service** — `https://api.panomete.com/analytics` (dashboards)

## Key Files to Read First

- `src/lib/api.ts` — API client, base URL, error handling
- `src/lib/auth.ts` — Auth.js config, callbacks, session
- `src/types/index.ts` — Shared types
- `src/app/layout.tsx` — Root layout, providers, auth check

## Checklists

Where a checklist has a tier matrix, work to the **🏠 Internal** column. Launch checklists are ticked in full.

- While building: [React](https://github.com/oat431/swe-knowledge/blob/main/checklist/web-checklist/react.md) first, then [Next.js](https://github.com/oat431/swe-knowledge/blob/main/checklist/web-checklist/next.md)
- Before first production release: [Frontend Launch](https://github.com/oat431/swe-knowledge/blob/main/checklist/release-checklist/Frontend%20Launch.md). Record the result in `docs/ops/O1-Release-and-Deployment.md` §5.
- Every release: [Release](https://github.com/oat431/swe-knowledge/blob/main/checklist/release-checklist/release.md)

## Docs (v2 kit)

- Start at `docs/software/SRS/SRS-00-Overview.md`: the feature list.
- Feature **F-NN** uses the same NN everywhere: `SRS-NN`, `SDD-NN`, `UX-NN`, `TP-NN` (+ `SEC-NN` if sensitive).
- Project-wide rules: `docs/software/construction/` · Ops: `docs/ops/`.
- Raise questions in the feature's `SRS-NN` §6. Never edit a file your persona does not own.
