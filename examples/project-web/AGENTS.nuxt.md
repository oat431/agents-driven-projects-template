# AGENTS.md — nuxt-storefront (Nuxt 4 Frontend)

<!-- Example. Nuxt 4 + Vue 3.5 + Pinia + Nuxt UI. Tier 4 (small production). -->

## Project

- **Name:** nuxt-storefront
- **Purpose:** E-commerce storefront. Product browsing, cart, checkout. Public-facing.
- **Repo:** github.com/panomete/nuxt-storefront
- **URL:** <https://shop.panomete.com>
- **Tier:** 4 (small production: public, real customers)

## Stack

- **Language:** TypeScript 5.x (strict mode)
- **Framework:** Nuxt 4 (Vue 3.5, Composition API, Nitro server)
- **UI:** Nuxt UI + Tailwind CSS
- **State:** Pinia (client state) · `useFetch` / `useAsyncData` (server state)
- **Auth:** nuxt-auth-utils (sealed HTTP-only session cookie)
- **Forms:** vee-validate + Zod
- **Modules:** `@nuxt/image`, `@nuxt/fonts`, `nuxt-security`, `@nuxtjs/sitemap`
- **Testing:** Vitest + @vue/test-utils + Playwright (E2E)
- **Package Manager:** pnpm

## Project Map

Nuxt 4 layout: app code lives in `app/`, server code in `server/`, code used by both in `shared/`.

```
├── nuxt.config.ts                — Modules, routeRules, runtimeConfig
├── app/
│   ├── app.vue                   — <NuxtLayout> + <NuxtPage>
│   ├── error.vue                 — Custom error page
│   ├── assets/css/main.css       — Tailwind theme (design tokens)
│   ├── layouts/                  — default.vue, account.vue
│   ├── pages/                    — File-based routing (thin: compose feature components)
│   │   ├── index.vue             — Homepage
│   │   ├── products/
│   │   │   ├── index.vue         — Product listing (+ search/filter in the URL)
│   │   │   └── [slug].vue        — Product detail
│   │   ├── cart.vue
│   │   ├── checkout.vue
│   │   └── account/
│   │       ├── index.vue
│   │       └── orders/[id].vue
│   ├── components/
│   │   ├── product/              — ProductCard.vue, ProductGrid.vue
│   │   ├── cart/                 — CartItem.vue, CartSummary.vue
│   │   └── ui/                   — Generic primitives on top of Nuxt UI
│   ├── composables/              — useCart.ts, useProducts.ts
│   ├── middleware/               — auth.ts (route guard)
│   └── stores/                   — Pinia: cart.ts (persisted to localStorage)
├── server/                       — Nitro (BFF)
│   ├── api/
│   │   ├── products.get.ts       — Proxy to product-service
│   │   └── cart.post.ts          — Proxy to cart-service
│   ├── middleware/               — Session, request ID
│   └── utils/                    — Backend clients, auth helpers, rate limiter
├── shared/                       — Types + Zod schemas used by app and server (explicit imports)
└── public/                       — Static assets
```

## Commands

```bash
pnpm install
pnpm dev                    # → http://localhost:3000
pnpm build                  # nuxt build → .output/
node .output/server/index.mjs   # Run the production build locally before shipping
pnpm lint                   # ESLint
pnpm typecheck              # nuxt typecheck
pnpm test                   # Vitest
pnpm test:e2e               # Playwright against the built output
pnpm analyze                # nuxt analyze (bundle size per route)
```

## Conventions

### Vue

- `<script setup lang="ts">` always. Composition API only — no Options API.
- `defineProps<T>()` and `defineEmits<...>()` with TypeScript types.
- Composables for reusable logic. Naming: `useXxx.ts`.
- PascalCase component files. Template → Script → Style.

### Rendering

- SSR by default. Per-route strategy in `routeRules`: product listing and detail `swr`, homepage prerendered, `/account/**` client-rendered.
- No `Date.now()` or random values in SSR templates. Client-only widgets go in `<ClientOnly>`.
- Per-page meta with `useSeoMeta` (title, description, canonical, Open Graph). Product pages add `Product` JSON-LD.

### Data

- Server data through `useFetch` / `useAsyncData` with explicit, stable keys. Never plain `$fetch` in setup.
- Render all four states: loading, empty, error, loaded.
- Independent fetches run in parallel. Don't `await` them one after another.
- After a mutation, call `refresh()` instead of keeping a second copy of the data.
- Pinia setup stores for client state only (cart, UI). Never cache server data in Pinia. Mutate state only in store actions.
- Filters, sorting and pagination live in the URL query.

### Styling

- Tailwind classes only. Use Nuxt UI components where available.
- Colors and spacing come from the theme in `app/assets/css/main.css` — don't hardcode them.
- `<NuxtImg>` with `sizes` for every product image; `preload` on the LCP image.

## Constraints

- NO Options API.
- NO direct browser calls to backend services — go through `server/api/` (BFF).
- Every `server/api/` handler re-checks the session and validates body/query with Zod. Route middleware is not the only gate.
- NO tokens in localStorage. The session lives in an HTTP-only cookie (nuxt-auth-utils).
- NO secrets in `runtimeConfig.public` / `NUXT_PUBLIC_*`.
- NO `v-html` without DOMPurify.
- Cart must survive page refresh (localStorage, cart contents only — no personal data).
- Responsive: mobile-first. Test at 375px and 1280px.

## External APIs (BFF Pattern)

```
Browser → Nuxt server/api/ → Backend services
         (BFF)              (internal network)
```

- Product data: `http://product-service:8083/api/v1/products`
- Cart: `http://cart-service:8084/api/v1/cart`
- Auth: `http://auth-service:8081/api/v1/auth`
- Orders: `http://order-service:8085/api/v1/orders`

## Key Files

- `nuxt.config.ts` — Modules, routeRules, runtime config
- `server/api/` — BFF routes (understand the data flow)
- `server/utils/` — Backend clients and auth helpers
- `app/stores/cart.ts` — Cart logic (most complex store)

## Checklists

Where a checklist has a tier matrix, work to the **🟢 Small Prod** column. Launch checklists are ticked in full.

- While building: [Vue](https://github.com/oat431/swe-knowledge/blob/main/checklist/web-checklist/vue.md) first, then [Nuxt](https://github.com/oat431/swe-knowledge/blob/main/checklist/web-checklist/nuxt.md) · [Privacy](https://github.com/oat431/swe-knowledge/blob/main/checklist/privacy-checklist/privacy.md) (customer accounts and orders)
- Before first production release: [Frontend Launch](https://github.com/oat431/swe-knowledge/blob/main/checklist/release-checklist/Frontend%20Launch.md). Record the result in `docs/ops/O1-Release-and-Deployment.md` §5.
- Every release: [Release](https://github.com/oat431/swe-knowledge/blob/main/checklist/release-checklist/release.md)

## Docs (v2 kit)

- Start at `docs/software/SRS/SRS-00-Overview.md`: the feature list.
- Feature **F-NN** uses the same NN everywhere: `SRS-NN`, `SDD-NN`, `UX-NN`, `TP-NN` (+ `SEC-NN` if sensitive).
- Project-wide rules: `docs/software/construction/` · Ops: `docs/ops/`.
- Raise questions in the feature's `SRS-NN` §6. Never edit a file your persona does not own.
