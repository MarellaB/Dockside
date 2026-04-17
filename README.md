# Tech Stack — Driver Communications & Ship Advisor App

**Status:** Decided  
**Purpose:** Source of truth for tooling and infrastructure decisions.

---

## Stack Summary

| Layer | Tool | Notes |
|---|---|---|
| Frontend framework | SvelteKit | Includes dev server and build tooling |
| Package manager | pnpm | Faster installs, stricter dependency resolution |
| Styling | Tailwind CSS | Utility-first, mobile-first |
| Backend / API / Auth / DB | PocketBase | Single binary, SQLite, REST API, built-in auth |
| Containerization | Docker + Docker Compose | PocketBase runs in Docker from day one |
| Reverse proxy | Nginx | Added at deployment, not during development |
| Deployment | Railway | Docker-based deploy, ephemeral storage acceptable for demo |

---

## Development Environment

### What runs natively

- **SvelteKit dev server** — run with `pnpm dev`. Hot reload (HMR) works best
native; no value in containerizing it during development.

### What runs in Docker

- **PocketBase** — runs in a Docker container from day one for consistency
between dev and prod. Exposed on `localhost:8090` during development.

A simple `docker-compose.yml` at the project root manages the PocketBase
container. During development, SvelteKit talks directly to PocketBase at `localhost:8090`.

### Day-to-day dev workflow

1. `docker compose up -d` — starts PocketBase in the background
2. `pnpm dev` — starts the SvelteKit dev server
3. Build features. SvelteKit talks to PocketBase via the PocketBase JS SDK.
4. `docker compose down` — stop PocketBase when done

---

## Architecture

```
[ Browser ]
     │
     ▼
[ Nginx :80 ]  ← production only
     │
     ├── /          →  SvelteKit (static build or Node adapter)
     └── /api/*     →  PocketBase :8090
                              │
                              ▼
                        [ SQLite (pb_data) ]
```

During development, the browser talks directly to the SvelteKit dev server (`:5173`) and PocketBase (`:8090`) — no Nginx involved.

### SvelteKit adapter note
SvelteKit requires an adapter to define how it builds and runs. For this project, use **`@sveltejs/adapter-node`** — it produces a standalone Node server that runs cleanly in a Docker container for deployment. If purely static output becomes preferable, `adapter-static` is the alternative, but adapter-node is the safer default given PocketBase's API needs.

---

## Deployment (Railway)

- The repo includes a `docker-compose.yml` that defines the PocketBase and SvelteKit/Nginx containers.
- Railway builds and runs the containers directly from the repo.
- **Storage is ephemeral for the demo.** No Railway Volume is attached. A banner in the app informs users: *"Nothing you do here will be saved."* This is acceptable for a pitch demo and avoids volume configuration overhead.
- Nginx handles routing in production: SvelteKit for `/`, reverse proxy to PocketBase for `/api/*`.

### Post-demo, if this goes to production

- Attach a persistent volume at `pb_data` in Railway (or migrate to Fly.io which has stronger SQLite persistence support).
- Add SSL via Nginx or Railway's built-in TLS.
- Consider swapping SQLite for Postgres if scale demands it (PocketBase supports this).

---

## Key Decisions & Rationale

1. **SvelteKit.** Chosen for its integrated dev server and build pipeline, file-based routing, and anticipated use at the builder's employer. No separate build tool configuration needed.

2. **pnpm.** Faster installs, more efficient disk usage via its content-addressable store, and stricter resolution that catches phantom dependency issues early.

3. **No Node.js backend.** PocketBase is the entire backend — auth, database, REST API, file storage. SvelteKit talks to it directly via the PocketBase JS SDK. A separate Node layer would add complexity with no benefit for this scope.

4. **SvelteKit dev server runs native, PocketBase runs in Docker.** HMR is significantly better outside a container. PocketBase in Docker from day one ensures the dev environment matches prod.

5. **Nginx added at deployment only.** During development, two ports (SvelteKit + PocketBase) is fine. Nginx consolidates them to one in production and enables SSL later.

6. **Ephemeral storage for the demo.** Simplifies Railway deployment. A visible disclaimer in the app sets expectations. Persistent storage is a one-step addition post-demo.

7. **Tailwind CSS for styling.** Utility-first approach suits the mobile-first, high-contrast, large-tap-target design requirements in the PDD. Tailwind's SvelteKit integration is first-class.

8. **Railway for hosting.** Docker-native deploys, simple UI, low cost (~$5–15/month for this workload). Sufficient for a pitch demo.

---

*Anything not listed here is not a decided part of the stack. New tooling requires a decision log entry before being added to the project.*
