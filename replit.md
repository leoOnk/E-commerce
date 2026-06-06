# ShopBR

Brazilian e-commerce SaaS platform with full storefront, admin dashboard, product/order/customer/coupon management, cart, checkout, and JWT authentication.

## Run & Operate

- `pnpm --filter @workspace/api-server run dev` — run the API server (port 8080)
- `pnpm --filter @workspace/ecommerce run dev` — run the storefront (Vite, port set via PORT env)
- `pnpm --filter @workspace/db run seed` — seed demo data (admin + customer users, 12 products, categories, brands, coupons)
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- `pnpm run typecheck` — full typecheck across all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from OpenAPI spec

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- Frontend: React + Vite + Wouter routing + TanStack Query + shadcn/ui
- API: Express 5 + JWT auth (jsonwebtoken + bcryptjs)
- DB: PostgreSQL + Drizzle ORM
- Validation: Zod (`zod/v4`), `drizzle-zod`
- API codegen: Orval (from OpenAPI spec → React Query hooks)
- Build: esbuild (CJS bundle for API), Vite (frontend)

## Where things live

- `lib/db/src/schema/index.ts` — Drizzle schema (source of truth for DB)
- `lib/api-spec/openapi.yaml` — OpenAPI spec (source of truth for API contract)
- `lib/api-client-react/src/generated/api.ts` — generated React Query hooks (do not edit)
- `artifacts/api-server/src/routes/` — all Express route handlers
- `artifacts/ecommerce/src/pages/` — all storefront + admin pages
- `artifacts/ecommerce/src/contexts/` — AuthContext (JWT) + CartContext (in-memory/API)
- `lib/db/src/seed.ts` — demo data seed script

## Architecture decisions

- Contract-first API: OpenAPI spec → Orval codegen → typed React Query hooks. Server validates with Zod schemas derived from same spec.
- JWT stored in localStorage; `setAuthTokenGetter()` wires token to all API client requests.
- Cart backed by API (in-memory keyed by `x-session-id` or `user-{userId}`); merges on login.
- Admin routes protected client-side by checking `user.role === "admin"` in AuthContext.
- All API routes prefixed `/api` and served through the shared reverse proxy.

## Product

- **Storefront**: Home with featured products + categories, full catalog with search/filter/sort, product detail with reviews, cart, checkout with coupon support.
- **Auth**: Register, login, account page with order history. JWT-based, persisted in localStorage.
- **Admin dashboard**: KPI cards, recent orders/products, charts. Sub-pages for Products, Orders, Customers, Coupons, Inventory.
- **Demo accounts**: `admin@shopbr.com / admin123` and `cliente@shopbr.com / cliente123`.

## Demo data (seeded)

- 2 users (admin + customer)
- 6 categories: Eletronicos, Moda, Casa e Cozinha, Esportes, Beleza, Livros
- 5 brands: Samsung, Apple, Nike, Adidas, Philips
- 12 products with real Unsplash images and Brazilian Real prices
- 5 reviews
- 4 coupons: SHOPBR10 (10%), PROMO20 (20%), FRETEGRATIS (free shipping), DESCONTO50 (R$50 off)

## User preferences

_Populate as you build — explicit user instructions worth remembering across sessions._

## Gotchas

- Do NOT use `infer` keyword in function parameter type annotations in TSX files — Babel/Vite can't parse it. Use explicit interface types instead.
- Workspace packages can't be added as regular pnpm deps to sibling packages via `pnpm add`; instead run scripts in the owning package or add tsx/bcryptjs directly there.
- Routes in App.tsx use English paths (`/products`, `/cart`) even though UI text is Portuguese.
- The seed script is idempotent: uses `onConflictDoNothing()` for users/categories/brands/coupons, skips products entirely if any exist.

## Pointers

- See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details
