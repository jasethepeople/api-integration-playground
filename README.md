# api-integration-playground

Interactive single-page simulator for exploring SaaS API endpoints, mock webhooks, payload visualization, and request logs through an Express backend proxy.

## What it is

A full-stack TypeScript app:

- `client/` — React 19 frontend (Vite, Tailwind, tRPC client)
- `server/` — Express + tRPC backend that proxies requests
- `shared/` — shared types
- `drizzle/` — Drizzle ORM models, backed by MySQL

Use it to try out API integrations against mock endpoints and webhooks without touching a live service.

## Run it

```sh
pnpm install
pnpm dev
```

Production build and start:

```sh
pnpm build
pnpm start
```

## Scripts

- `pnpm dev` — development server (tsx watch)
- `pnpm build` — Vite client build + esbuild server bundle
- `pnpm start` — run the production build
- `pnpm check` — TypeScript typecheck
- `pnpm test` — Vitest test suite
- `pnpm db:push` — generate and apply Drizzle migrations

## License

MIT
