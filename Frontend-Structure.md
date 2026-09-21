# Frontend Structure — medicine-portal

`medicine-portal/` (Next.js 16, React 19) is the public front door
(`http://localhost:3000` dev, port 3000 in `docker-compose.yml`'s
`web` service).

## `/` is now a real public landing page (changed 2026-09-21, K-339+)

**Corrected 2026-09-21** — this page previously described `page.tsx`
(root) as the authenticated dashboard home. That stopped being true:
`app/` gained a real root `page.tsx` (K-339) — `/` used to have no
page at all and was silently occupied by `(dashboard)/page.tsx`,
redirecting every unauthenticated visitor straight to `/login` with
nothing to see. The authenticated dashboard home moved to
**`/cabinet`** (`app/(dashboard)/cabinet/page.tsx`); `Sidebar.tsx`'s
КАБІНЕТ link and every post-login/post-2FA redirect now target
`/cabinet`, not `/`.

**Public pages (no login required):**

| Route | Purpose |
|---|---|
| `/` | Landing page — auth-aware header/CTAs (`components/landing/*`: `LandingNav`, `Hero`, `CapabilitiesGrid`, `BenchmarkSection`, `IntegrationsBlock`, `ComparisonTable`, `TrustSection`, `CTASection`, `LandingFooter`); login/register open in `<AuthModal>` (modal), not a page navigation |
| `/help` | Public documentation — full per-item descriptions for all 44 SDK/lab-integration/tool packages (`components/help/HelpContent.tsx`'s `INTEGRATIONS_CATALOG`), reachable without an account |
| `/login`, `/register` | Still reachable directly for deep links/bookmarks — `AuthModal` on `/` is the faster path, not a replacement |

`GET /api/v1/pharma-chem/validate/badge` (public, no-auth, live blind
accuracy validation) also renders on the public side — see
`API-Reference.md`.

## Design system — repurposed from `web-platform`, not shared with it

**Corrected 2026-08-29** — an earlier version of this page (and the
now-deleted `.qoder/repowiki/knowledge/.../Matrix Terminal Design
System.md`, recovered from `D:\backup\21.07_A.B.S.O.L.U.T.E\` and
checked against live code before writing this) described `web-
platform`'s theme and assumed medicine-portal shared it verbatim. It
doesn't — confirmed by diffing `app/globals.css` in both apps:

- **Same architecture, different theme.** Both apps use Tailwind v4
  (no `tailwind.config.*`, `@tailwindcss/postcss` only) with design
  tokens as CSS custom properties on `:root`, and the *same token/
  class naming convention* — `--bg-void`, `--bg-panel`, `--cyan`,
  `--mint`, `--amber`, `--red`, `--text-primary`…`--text-ghost`,
  `.panel`, `.btn-execute`, `.btn-ghost`, `.input-matrix` (21 shared
  primitive classes, verified by grep). This is a genuine, reusable
  pattern — token-driven, no hard-coded colors in components.
- **medicine-portal is light, not dark.** `color-scheme: light`,
  `--bg-void: #F1F4F7` (light gray page), `--bg-panel: #FFFFFF`
  (white cards) — the opposite of web-platform's `#070A13` dark-navy
  "hacker terminal" look. All glow effects are explicitly disabled
  (`--cyan-glow: none`, `--mint-glow: none`) — a deliberate,
  professional/clinical restyle for pharma researchers, not a port.
- **`--font-mono` is not actually monospace.** It resolves to
  `var(--font-geist-sans)` (sans-serif), even though `Geist_Mono` and
  `JetBrains_Mono` are both loaded in `app/layout.tsx` and available
  as `--font-geist-mono`. Likely an unintentional wiring gap, not
  investigated further here (outside this pass's scope) — worth a
  real look if monospace/tabular-nums rendering ever looks off.
- **No Radix UI, no `tailwind-merge`** in medicine-portal's
  `package.json` (`@hookform/resolvers`/`zod`/`sonner`/`clsx`/
  `lucide-react` all carried over; `@radix-ui/*` did not). `recharts`
  was added 2026-09-21 (K-357) for the cabinet's activity trend chart
  — the first real charting library dependency in the app.
- `components/Sidebar.tsx` exists in both apps with the same role;
  web-platform's `components/module/PipelineProgress.tsx`/
  `VerificationBadge.tsx` have no direct medicine-portal equivalent.

## Dashboard pages (`app/(dashboard)/*/page.tsx`)

| Page | Purpose |
|---|---|
| `cabinet/` (was root `page.tsx` before K-339) | Home — StatCard-style account stats (license/sessions/operations/balance, redesigned K-358 to match `/admin/monitoring`'s card pattern), 14-day activity trend chart (`recharts`, K-357) |
| `ask/` | Compound/protein lookup, compare (`pharma-chem/*`) |
| `assistant/` | AI Lab Assistant — chat sessions, manual/semi_auto modes |
| `billing/` | Stripe subscribe/upgrade/cancel, plans, invoices |
| `chem/` | Protein folding, VQE (incl. Universal VQE ab-initio pipeline), chemistry operations |
| `compliance/` | 11 EU AI Act Article 9/10/14/15 dry-run tools |
| `developer/` | API keys, tiers, usage, partner program |
| `discover/` | Drug discovery screening + plate layout + reproducibility receipts (blockchain anchoring UI, K-355-era finding) |
| `genomics/` | Codon optimization, RNA fold, CRISPR screen, sequence analysis |
| `history/` | Compute job history |
| `integrations/` | Lab equipment/marketplace integrations |
| `library/` | Compound library upload/screen/ADMET/similarity |
| `license/` | License info (requires a real key — by design) |
| `reports/` | Article 9 assessment/certify, Annex IV gap analysis, HF-energy dataset validation |
| `screen/` | 8 tabs: screening, selectivity, physicochemistry, SDF upload, cascade, **Universal Cascade**, benchmark, synthesis worklist |
| `settings/` | 5 tabs: Profile, Preferences, API & Keys, Security, **Compute Engine** (fixed K-171) |

## Reusable patterns worth knowing before adding a new tool panel

- `extractApiError(err, fallback)` (`lib/api-client.ts`) — surfaces
  `err.response.data.detail` (string, array of Pydantic errors, or
  object) before falling back to a generic message. Backend error
  detail strings are user-facing by design (see Compliance/Lab
  Assistant tier-gate messages) — write them for the reader, not just
  for logs.
- Each compliance-style tool panel follows the same shape:
  `useState` inputs → `panelStyle` container → `RunButton` → `ErrBox`
  on failure → `ResultShell` with `Disclaimer` (legal/methodology
  note) always rendered inline with the result, never doc-only.
- `role` is available on the JWT payload from login
  (`api/routes/auth.py` — `claims = {..., "role": role}`), so a
  future admin-only inline control can gate on it client-side without
  an extra round-trip.
- The `/admin/monitoring` engine-status card pattern (`background:
  var(--bg-panel)`, `border` + `borderLeft: 3px solid <accent>`,
  header row with status badge, primary-metric row, small stat lines
  below) is now the established convention for compact stat cards
  site-wide (K-358) — reuse it rather than inventing a new card shape.

## `web-platform/` — not the frontend to extend

`web-platform/app/(dashboard)/` has ~30 pages (11 under `admin/`:
licenses, users, revenue, charity, jobs, ai-training stats,
monitoring, settings/feature-flags, ecosystem, docs, assistant; plus
~20 non-medicine industry dashboards — logistics/finance/defense/
government/military/climate/energy/sovereign/...). It is legacy,
internal-only (port 3001), not in production compose. Do not add new
medicine-facing UI there — it belongs in `medicine-portal/`.
