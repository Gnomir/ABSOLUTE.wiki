# A.B.S.O.L.U.T.E. — Repo Wiki (medicine/pharma contour)

Regenerated 2026-08-29, directly by Claude Code reading the live
codebase (no external tool — see `audit/findings/K.md` around
2026-08-29 for why: the previous Qoder-generated version had gone
stale, e.g. citing `web-platform` as the public front door, which
stopped being true 2026-08-09). Scope: `api/`, `medicine-portal/`,
`core/` — the contour that is actually live and served today. It
deliberately excludes `web-platform`'s non-medicine industry
dashboards and the military-split content (`docs/ROADMAP_PHASES.md`
Фаза 4 note) — those are out of the current project scope.

**Updated 2026-09-21** (same discipline — live code, not carried
forward blindly) after three weeks of real medicine/pharma work
(`audit/findings/K.md` K-294 through K-370): a real public landing
page now lives at `/` (dashboard home moved to `/cabinet`), a public
`/help` catalog documents all 44 developer integrations, the 9-stage
unified Discovery+Pre-Filter pipeline shipped, real ab-initio quantum
chemistry (PySCF/OpenFermion) replaced two heuristics in the blind-
validation path, a full server deployment manual now exists
(`docs/DEPLOYMENT_GUIDE.md`), and a production-deploy-blocking
Postgres init bug was found and fixed. See each page below for
specifics — this Home page is deliberately a pointer, not a
duplicate summary.

**2026-09-21:** this wiki now lives as a real GitHub Wiki
(`github.com/Gnomir/ABSOLUTE.wiki.git`) — previously it was a plain
folder (`wiki/`) inside the main repo, sharing its git history, not
the actual GitHub Wiki feature. That folder has been removed from the
main repo; this page set replaces it.

## Pages

1. [Getting Started](Getting-Started.md) — local stack, env, first
   live check.
2. [System Architecture](System-Architecture.md) — three-engine
   model, `core/` contract, request flow, module pattern.
3. [API Reference](API-Reference.md) — medicine route groups +
   the license-gating map (read this before debugging a 401).
4. [Frontend Structure](Frontend-Structure.md) — medicine-portal's
   public landing + dashboard pages, reusable UI patterns.
5. [Auth & Licensing](Auth-and-Licensing.md) — JWT shape, the
   3x-repeated license-gating bug class, admin-config precedent.
6. [Testing Strategy](Testing-Strategy.md) — how to run tests, what
   a green suite does *not* prove.
7. [Deployment & Operations](Deployment-and-Operations.md) — dev vs.
   prod compose shape, env vars, hot-patch verification loop, full
   server deploy manual pointer.

## Source of truth hierarchy

This wiki is a *navigation aid*, not the source of truth. When it
conflicts with the live code or with the project's own maintained
docs, the live code wins, in this order:

1. Direct code (`api/`, `core/`, `medicine-portal/`).
2. `CLAUDE.md` + its `@docs/*.md` imports (`ARCHITECTURE.md`,
   `ENVIRONMENT.md`, `AUTH_LIMITATIONS.md`, `TESTING.md`,
   `ROADMAP_PHASES.md`, `WORK_DISCIPLINE.md`,
   `AGENT_ONBOARDING_PIPELINE.md`) — updated every session.
3. `audit/findings/K.md` — the raw, dated finding-by-finding log.
4. This wiki — a snapshot, will go stale again; regenerate rather
   than trust it blindly once enough sessions have passed.

`docs/repowiki/` and `.qoder/repowiki/` are a separate, older
Qoder-generated copy — not this wiki, flagged as duplicate/stale.
