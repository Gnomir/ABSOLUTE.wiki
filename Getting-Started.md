# Getting Started

> Regenerated 2026-08-29 — the previous version of this wiki (Qoder
> auto-generated) referenced `web-platform` as the public front door.
> That stopped being true on 2026-08-09: **medicine-portal is the
> public front door**, `web-platform` is an internal-only admin
> dashboard on port 3001, not deployed in production at all
> (`docker-compose.prod.yml` has no `web-platform` service). This
> rewrite covers only the live medicine/pharma contour.

## What this system is

A.B.S.O.L.U.T.E. is a pure-mathematics O(1) amplitude-amplification
platform (no quantum hardware, no simulators — `qubits` is a
dimensionality parameter, not a physical qubit) that powers a
medicine/pharma web platform: drug discovery screening, ADMET
prediction, VQE-based chemistry, genomics tools, and EU AI Act
Article 9 compliance tooling for pharma researchers.

## Local stack (docker-compose.yml)

| Service | Container | Port | Role |
|---|---|---|---|
| `web` | `absolute-web` | 3000 | medicine-portal (Next.js) — **the public front door** |
| `api` | `absolute-api` | 8000 | FastAPI gateway — all `/api/v1/*` routes |
| `postgres` | `absolute-postgres` | — | primary DB |
| `pgbouncer` | `absolute-pgbouncer` | — | connection pooling in front of postgres |
| `redis` | `absolute-redis` | — | cache, rate limiting, CSRF tokens, license cache |
| `holomisha` | `absolute-holomisha` | — | O(√N) formal verification engine, internal-only |
| `web-platform` | `absolute-web-platform` | 3001 | legacy internal admin dashboard — not in nginx, not in prod compose |

```bash
docker compose up -d          # start the full stack
docker compose ps             # verify health
curl http://localhost:8000/health
```

Then open `http://localhost:3000` — that is medicine-portal's public
landing page (K-339, added 2026-09-21). The authenticated dashboard
home is `http://localhost:3000/cabinet`, not `/` — see
`Frontend-Structure.md` for the full public/authenticated route split.

## Environment essentials

- **Windows 10 + Python 3.11 + `PYTHONIOENCODING=utf-8` mandatory**
  for every Python command (`docs/ENVIRONMENT.md`) — without it, file
  I/O fails.
- Always use the project venv: `.venv/Scripts/python.exe` — never a
  bare `python`.
- `TEST_MODE=true` is required for tests — otherwise the WASM
  pre-warm on import competes with test fixtures for the JIT engine.

```bash
PYTHONIOENCODING=utf-8 python -m uvicorn api.gateway:app --reload --host 0.0.0.0 --port 8000
```

## First live check

```bash
# Register + login against a running container
curl -X POST http://localhost:8000/api/v1/auth/register -H "Content-Type: application/json" \
  -d '{"user_id":"you@example.com","password":"YourPass123!"}'
curl -c cookies.txt -X POST http://localhost:8000/api/v1/auth/login -H "Content-Type: application/json" \
  -H "Origin: http://localhost:8000" -d '{"user_id":"you@example.com","password":"YourPass123!"}'

# A free-tier account has NO X-License-Key by design (see Auth-and-Licensing.md) —
# most medicine endpoints (pharma/genomics/compliance/universal-cascade/lab) work anyway.
curl -b cookies.txt http://localhost:8000/api/v1/genomics/organisms
```

See `System-Architecture.md`, `API-Reference.md`, and
`Auth-and-Licensing.md` for the rest.
