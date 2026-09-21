# API Reference — Medicine/Pharma Contour

All routes are mounted under `/api/v1` on the `api` service (:8000).
`api/routes/` has 71 route modules total; this page covers the ones
medicine-portal actually calls (verified live, 2026-08-29 audit,
`audit/findings/K.md` K-170..173).

## License gating — read this before debugging a mystery 401

`api/middleware/license_checker.py` decides, per path prefix, whether
`X-License-Key` is mandatory. Real registered accounts get **no**
license key (only 2 seed test keys exist in the whole `licenses`
table) — so a prefix missing from `_OPTIONAL_LICENSE_PATHS` while
present in `quantum_paths` silently 401s every free-tier user. This
exact bug hit `/genomics` and `/universal-cascade` (K-172, K-173,
fixed 2026-08-29) after already hitting `/reproducibility`
(2026-08-13). **Optional-license prefixes (JWT alone is enough):**
`/lab`, `/pharma-chem`, `/pharma`, `/chemistry`, `/compliance`,
`/reproducibility`, `/genomics`, `/universal-cascade`.
`/license`, `/synergy`, `/coalition` etc. still require a real key by
design. `/engine-settings`, `/developer`, `/preferences`,
`/billing/credits/*` are exempted from the quantum-endpoint check
entirely (handler decides, not middleware) — see
`Auth-and-Licensing.md`.

## Route groups

### Pharma / drug discovery (`pharma*.py`)
- `pharma.py` — protein folding (`/pharma/fold`), VQE (`/pharma/vqe`,
  `/pharma/vqe/universal/jobs`), ADMET, toxicity, screening
  (`/pharma/screen-smiles`), library (`/pharma/library/*`), export.
- `pharma_discovery.py` — `/pharma/discovery/screen`,
  `/pharma/discovery/targets`, `/pharma/discovery/plate-layout`,
  `/pharma/discovery/benchmark`. See `docs/reports/
  AUDIT_PHARMA_DISCOVERY_2026-08-01.md` and K-169 for the Stage 2/3
  Precognition→scoring pipeline and its recall-validation history
  (`docs/papers/PAPER_TARGET_TRIAGE_DOSSIER_2026.md`). Default
  `sample_multiplier=32.0` gives 87.5% combined recall on the
  111-target validation set (up from the historical 52.1% at the old
  1.0x default) — see K-178..K-182, K-363.
- `pharma_unified_pipeline.py` (added 2026-09-15, K-294) —
  `POST /pharma/discovery/unified/upload` — one 9-stage job (Zero-IO →
  Hilbert-Tree → Entropic Tensor → O(1)-oracle → target-aware Tanimoto
  → composite scoring → holomisha Ψ proof → ADMET → EU AI Act
  certificate), reusing the pre-filter cascade and Discovery scoring
  as shared functions rather than two separate tools. UI/SDK
  deliberately out of scope for this endpoint as of 2026-09-21.
- `pharma_cascade.py` — `/pharma/cascade-screen` (+ `/benchmark`).
- `pharma_chem.py` / `pharma_chem_validate.py` — `/pharma-chem/*`
  (lookup, analyze, protein, compare, validate against
  `reference_hf_energies.py`). `GET /pharma-chem/validate/badge` —
  **public, no-auth**, cached 6h, live blind-validation summary
  against 48 reference molecules (renders on `/login` and the public
  landing `/`). `POST /pharma-chem/validate` accepts an opt-in
  `use_ab_initio_homo_lumo` flag (K-364/365, default `False`) — real
  RHF/PySCF orbital energies + total energy instead of
  `vita_engine.py`'s heuristics; materially slower (real Hartree-Fock
  per molecule), pair with `subset` for a fast response. Blind-
  validated: HOMO-LUMO gap Pearson r **-0.358 → +0.766**; two real
  bugs found and fixed along the way (O2 computed in the wrong
  electronic state — K-366; CO2 hit the same MMFF94-corrupts-small-
  inorganic-geometry bug as N2/F2, K-99/K-100 — K-367).
- `pharma_library.py`, `pharma_sdf.py`, `pharma_vqe_universal.py`,
  `synthesis.py` (`/pharma/synthesis/worklist` — Strateos/Emerald
  CSV export, honest stub for the API connection).

### Universal Cascade (`universal_cascade.py`)
`POST /universal-cascade/screen` — domain-agnostic 5-mode cascade
(STANDARD/CALIBRATE/ITERATIVE/VALIDATE/CUSTOM) over 5 template
presets (pharma/antibiotic/antiviral/materials/genomics). Takes
`Request` only to resolve the caller's own `compound_library` — no
tier logic in the handler (K-173).

### Genomics (`genomics_pipeline.py`)
`POST /genomics/{optimize-codon,rna-fold,crispr-screen,analyze}`,
`GET /genomics/organisms`. Pure O(1) computation — no `Request`
param at all, zero tier logic (K-172).

### Compliance / EU AI Act (`compliance.py`)
11 live checks under `/compliance/*`: `article9/full-package`,
`data-provenance/check`, `human-oversight/check`, `data-bias/check`,
`uncertainty-quantification/check`, `audit-trail/check`,
`genomic-sanitizer/check`, `representation-robustness/check`,
`feature-attribution/check`, `engine-consensus/check`,
`pipeline-drift/scan`. Every response ships a `legal_note`/
`methodology_note` disclaimer inline — not just in docs (see
`WORK_DISCIPLINE.md` Principle 4).

### Genomics-adjacent gap analysis (`compliance.py` continued)
`GET /compliance/article9/report/{id}`,
`GET /compliance/article9/gap-analysis/{id}` (Annex IV sections).

### Auth / License / Billing
- `auth.py` — register/login/refresh/2FA (TOTP)/phone OTP/GDPR
  delete. See `Auth-and-Licensing.md`.
- `license.py` — `/license/info`, `/license/sessions` — requires a
  real key by design; medicine-portal's home page handles the
  missing-key case gracefully (`Promise.allSettled`).
- `subscriptions.py`, `credits.py`, `stripe_connect.py` — billing,
  under `/billing/*`.
- `engine_settings.py` — `/engine-settings*`, per-account compute
  engine preference (auto/rust_native/wasm/...). Fixed K-171
  (2026-08-29): now works without a license key via a stable
  per-account pseudo-key.

### Lab Assistant (`lab_assistant.py`)
`/lab/session/*`, `/lab/auto/run`, `/lab/credentials`. Free tier:
`manual` mode only, 1 credit/turn (`api/utils/credit_manager.py`);
`semi_auto`/`auto` require a paid tier — the 403 on attempt carries a
full Ukrainian explanation surfaced verbatim by the frontend's
`extractApiError()`, by design (not a bug).

### Developer Platform (`developer.py`)
`/developer/keys`, `/developer/tiers`, `/developer/usage`,
`/developer/partners/{apply,status}`, `/developer/marketplace`. Not
gated by `license_checker.py` at all (handler-level auth only).

## Full route module inventory

`admin.py`, `admin_ai_stats.py`, `admin_ecosystem.py`,
`ai_collaborative.py`, `ai_pipeline.py`, `ai_school.py`, `ai_train.py`,
`ai_training.py`, `aqoe_certified.py`, `aqoe_marketplace.py`,
`architecture_monitor.py`, `batch.py`, `benchmark.py`, `blockchain.py`,
`chemistry.py`, `climate.py`, `coalition.py`, `compute.py`,
`compute_db.py`, `compute_history.py`, `dashboard_stats.py`, `demo.py`,
`dialogue.py`, `energy_grid.py`, `federated.py`, `finance.py`,
`government.py`, `holomisha_certify.py`, `hybrid_pipeline.py`,
`identity.py`, `industrial_dashboard.py`, `kernel_route.py`,
`knowledge_base.py`, `link16.py`, `logistics.py`, `marketplace.py`,
`math_tools.py`, `module_config.py`, `optimize.py`, `organizations.py`,
`preferences.py`, `prometheus_metrics.py`, `publication_pack.py`,
`reproducibility.py`, `rls_policies.py`, `roi.py`, `security.py`,
`sovereign.py`, `sync.py`, `synergy.py`, `telemetry.py`, `uit.py` —
most of these back `web-platform`'s non-medicine industry dashboards
or internal infra, not medicine-portal. Grep
`medicine-portal/app/(dashboard)/*/page.tsx` for `apiClient\.` to
confirm what's actually live-called before assuming a route is
medicine-relevant.
