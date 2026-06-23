# Architecture

This document describes the architecture of **Node Conf Starter** — a full-stack Node.js + React starter delivered as an npm-workspaces monorepo. It captures the system topology, the runtime components, the request/data flow, and the supported execution environments.

## Related documentation

Read these alongside this document:

- [`README.md`](../README.md) — setup, scripts, prerequisites, and the public API surface.
- [`docs/ui-ux-design-guidelines.md`](./ui-ux-design-guidelines.md) — the full brand, typography, and component reference for the frontend.
- `.kiro/steering/Coding Standards.md` — the mandatory tech-stack baseline (TypeScript strict, React + Vite, Express, SQLite via Prisma, Tailwind, Vitest + Playwright, npm workspaces).
- `.kiro/steering/UI-UX-Design-Guidelines.md` — the always-on UI/UX rules (design tokens, layout, accessibility) for any client work.

## 1. System overview

The repository is a single monorepo managed with **npm workspaces**. One `npm install` at the root provisions both apps. There are two deployable units plus an optional data layer:

- **`client/`** — a React 18 + Vite single-page application (TypeScript, Tailwind CSS).
- **`server/`** — an Express API (TypeScript, ES modules) running on Node.js.
- **SQLite + Prisma** — an optional persistence layer. The app runs without it; it is wired up but not required to start.

In development the Vite dev server proxies `/api/*` calls to the Express server, so the two apps behave as one origin. In production the frontend builds to static assets and the backend compiles to plain JavaScript that runs under Node.

```
node-conf-starter/            # npm workspaces root (engines: node >= 20)
├── client/                   # React + Vite SPA (workspace)
├── server/                   # Express API (workspace)
│   └── prisma/               # Optional SQLite schema
├── docs/                     # This document + UI/UX reference
├── tsconfig.json             # Shared strict compiler base
├── .nvmrc                    # Pinned Node 22 LTS
└── package.json              # Workspaces + root orchestration scripts
```

## 2. Component architecture

### 2.1 Frontend (`client/`)

- **Stack:** React 18 (`react`, `react-dom`), Vite 5, TypeScript, Tailwind CSS 3.4 (PostCSS + Autoprefixer).
- **Entry:** `src/main.tsx` mounts `<App />` into `#root` under `React.StrictMode`. `src/App.tsx` holds the sample UI and calls `GET /api/health` on mount to display backend status.
- **TypeScript config:** `client/tsconfig.json` extends the shared base; `module: ESNext`, `moduleResolution: bundler`, `jsx: react-jsx`, and `noEmit: true` — Vite handles bundling, `tsc` is used only for type-checking.
- **Dev server:** Vite on port **5173** with a proxy that forwards `/api` to `http://localhost:3001` (overridable via `VITE_API_URL`). See `client/vite.config.ts`.
- **Build output:** static assets to `client/dist/` (no sourcemaps), servable by any static host.
- **UI conventions:** the production UI must follow the design tokens and accessibility rules in the UI/UX guidelines. The current `App.tsx` is sample scaffolding and uses raw Tailwind defaults; real screens must use brand tokens instead.

### 2.2 Backend (`server/`)

- **Stack:** Express 4.21, `cors`, `dotenv`, TypeScript with native ES modules (`"type": "module"`).
- **Entry:** `src/index.ts` loads env via `dotenv/config`, enables `cors()` and `express.json()`, mounts the API router at `/api`, exposes a root `/health` liveness route, and registers the error handler last. It listens on `PORT` (default **3001**).
- **Routing:** `src/routes/api.ts` defines the `/api` endpoints. Routes are thin handlers returning JSON.
- **Error handling:** `src/middleware/errorHandler.ts` is a centralized Express error handler. It normalizes `status`, `message`, and `code`, logs the error, and returns a structured JSON envelope: `{ error: { code, message, status, timestamp } }`.
- **TypeScript config:** `server/tsconfig.json` extends the shared base with `module: NodeNext`, `target: ES2022`, `rootDir: src`, `outDir: dist`, and sourcemaps. Note the runtime imports use `.js` extensions (e.g. `./routes/api.js`) as required by NodeNext ESM resolution.
- **Dev runtime:** `node --import tsx src/index.ts` runs TypeScript directly with hot behavior; production runs the compiled `dist/index.js`.

> **Security note:** `cors()` is currently enabled with permissive defaults (all origins) and there is no authentication on the API. Before any non-local deployment, restrict CORS to known origins and add authn/authz appropriate to an internal banking context.

### 2.3 Data layer (optional — SQLite + Prisma)

- **Schema:** `server/prisma/schema.prisma` uses the `sqlite` provider with `url = env("DATABASE_URL")` and a sample `User` model (`id`, `email`, `name`, `createdAt`, `updatedAt`).
- **Client:** `@prisma/client` is generated via `npm run db:generate --workspace=server`; migrations via `db:migrate` (dev) and `db:migrate:deploy` (production).
- **State:** the SQLite file (`file:./dev.db`) and the generated client are git-ignored. The app starts and serves requests without the database being initialized.

## 3. Request & data flow

```
Browser (SPA, :5173 dev)
   │  fetch('/api/health')
   ▼
Vite dev proxy  ──/api/*──►  Express (:3001)
                               │
                               ├─ cors() + express.json()
                               ├─ /api router  (api.ts)
                               │     ├─ GET  /api/health
                               │     ├─ GET  /api/info
                               │     └─ POST /api/echo
                               ├─ GET /health (liveness)
                               └─ errorHandler (structured JSON errors)
                                      │
                                      ▼ (optional)
                               Prisma Client ──► SQLite (dev.db)
```

In production there is no Vite proxy: the static frontend is served by a static host/CDN, and `/api` requests reach the Node server directly (configure the frontend's API base and the server's CORS allow-list accordingly).

### API surface

| Method | Path | Description |
| --- | --- | --- |
| GET | `/health` | Server liveness check |
| GET | `/api/health` | API health + process uptime |
| GET | `/api/info` | API name, version, environment |
| POST | `/api/echo` | Echoes the posted JSON body |

## 4. Build & runtime topology

| Concern | Development | Production |
| --- | --- | --- |
| Frontend | Vite dev server on `:5173`, HMR, `/api` proxy | Static assets in `client/dist/` served by any static host |
| Backend | `tsx` runs `src/index.ts` on `:3001` | `tsc` → `server/dist/`, run with `node dist/index.js` (`npm start`) |
| Build | n/a | `npm run build` (server `tsc`, then client `tsc && vite build`) |
| Config | `server/.env` (`PORT`, `NODE_ENV`, `DATABASE_URL`), `VITE_API_URL` | Environment variables on the host; restricted CORS |
| Database | Optional local SQLite file | SQLite file or a managed DB (swap the Prisma datasource provider) |

## 5. Execution environments

The starter is designed to run across environments with different levels of tooling access. Choose the path that matches what the host machine permits.

| Path | When to Use | Requirements |
| --- | --- | --- |
| Local development | Machine allows Node.js + npm + local servers | Node.js 20+, npm, unrestricted localhost |

> **Baseline:** the repo pins **Node 22 LTS** via `.nvmrc` and declares `engines.node >= 20` in the root `package.json`. npm 10+ ships with Node 20/22. For the local development path, run `npm install` (or `npm ci`) at the root, then `npm run dev` to start both apps; localhost ports **5173** (client) and **3001** (server) must be reachable, and the Vite proxy requires the client to reach the server on localhost.

## 6. Tooling & quality

- **Language:** TypeScript in strict mode everywhere. The shared `tsconfig.json` enables `strict`, `noUnusedLocals`, `noUnusedParameters`, `noImplicitReturns`, and `noFallthroughCasesInSwitch`; each workspace extends it with target/module/emit settings.
- **Linting:** ESLint 9 flat config (`eslint.config.mjs`) with `typescript-eslint`, React hooks/refresh plugins, and `eslint-config-prettier`. Run via `npm run lint`.
- **Formatting:** Prettier (`npm run format` / `format:check`).
- **Unit/component tests:** Vitest in both workspaces; the client adds Testing Library + jsdom. `npm test` runs both once (CI-friendly).
- **End-to-end tests:** Playwright in `client/e2e/`. Playwright starts the client dev server automatically; browsers must be installed once with `npx playwright install`.

## 7. Key design decisions

- **Monorepo via npm workspaces** — a single install and a single set of root scripts orchestrate both apps, keeping client and server versions in lockstep.
- **Vite dev proxy** — lets the SPA call `/api` as a same-origin path in development, avoiding CORS friction and mirroring a single-origin production layout.
- **Port 3001 for the backend** — port 5000 is intentionally avoided because macOS uses it for AirPlay Receiver. Override with `PORT` in `server/.env`.
- **Optional database** — Prisma + SQLite is preconfigured but decoupled from startup, so the template runs immediately and teams adopt persistence when needed. The provider can be swapped for a managed database in production.
- **NodeNext ESM on the server** — aligns the backend with modern Node module resolution; remember the `.js` import specifiers in TypeScript source.
- **Strict, shared TypeScript base** — one source of truth for compiler strictness across both workspaces.
