# System Architecture

## Three-Engine Computation Model

Every industry route (`api/routes/pharma*.py`, `genomics_pipeline.py`,
`universal_cascade.py`, `compliance.py`, ...) routes each amplitude
computation through the same three-tier engine, chosen by qubit count:

| Engine | Qubit range | Throughput (batch 10k, warm) | Complexity |
|---|---|---|---|
| Rust Native (`OmegaNativeEngine`) | ≤ 1,023 | ~1.25B ops/sec avg | O(1) |
| WASM SIMD128 | ≤ 5,000,000,000 | ~135M ops/sec avg | O(1) |
| WASM Unlimited Sovereign | > 5B | scales with batch | O(1) |
| Python fallback | any | ~22.8M ops/sec avg | O(1) |

Core formula: `P = cos²(2εθ)` where `ε = k − k_raw` (rounding
overshoot) — the exact identity `sin²((2k+1)θ) = cos²(2εθ)`, chosen
specifically to avoid catastrophic cancellation for large N (where
`θ → 0` and the naive `sin²((2k+1)θ)` form loses precision). This
formula is **off-limits for replacement** regardless of benchmark
wins elsewhere — it is the platform's core guarantee, not a
swappable implementation detail.

Full derivation and the empirically-verified log-scalar failure
theorem (0% error at 100-digit precision, no π in the formula) live
in `docs/ARCHITECTURE.md` — read that before touching anything in
`core/`.

## `core/` — frozen, hash-verified, one-directional dependency

`core/` (114 modules: amplitude engines, molecular screening
sentinels, QUBO/SAT/TSP solvers, PoT-framework certainty checks,
crypto primitives, geometry) is a **frozen, hash-verified** layer —
see `core/CORE_FREEZE_CERTIFICATE.md`. The dependency direction is
always consumer → core, never the reverse: `core/` must never import
anything from `api/`, domain modules, or web frameworks. Read
`docs/CORE_GLOSSARY.md` before adding anything that touches
`core/*.py`.

Medicine-relevant modules a new agent will actually touch:
`molecular_screening.py`/`molecular_screening_sentinel.py`,
`compound_similarity.py`, `target_reference_screening.py`,
`reference_hf_energies.py` (canonical HF energy source for VQE),
`aqua_toxicity_predictor.py`, `cns_penetration_predictor.py`,
`dili_herg_predictor.py`, `synthesis_executor.py`,
`plate_layout_qap.py`, `grover_approx.py` (`fast_approx_phase()`),
`math_bridge.py` (float64↔Decimal transport for cross-engine
verification).

`engines/universal_vqe_engine.py` (not `core/` — Linux-only, pyscf/
openfermion have no Windows wheel) gained a real, independent ab-
initio path in 2026-09-21 (K-364/365):
`compute_ab_initio_homo_lumo_gap()` runs actual Hartree-Fock via
`openfermionpyscf.run_pyscf()` and reads the real canonical orbital
energies + total energy — opt-in only (`use_ab_initio_homo_lumo` on
`POST /pharma-chem/validate`), the fast O(1) production screening
path is untouched. Same file also gained a generalized fix (K-367)
for MMFF94 corrupting small hydrogen-free molecules' geometry
(`smiles_to_geometry()`'s UFF-instead-of-MMFF94 guard, previously
diatomics-only per K-99/K-100, now any H-free molecule).

## Request Flow

```
HTTP Request
  → security_headers → performance_monitor → piracy_detector
  → license_checker (X-License-Key, optional on most medicine
    prefixes — see Auth-and-Licensing.md)
  → rate_limiter (Redis sliding window)
  → CSRF protection (Origin/Referer + Redis token store)
  → RLS enforcement (PostgreSQL row-level security)
  → JWT auth (HS256 + bcrypt+SHA3-512)
  → api/gateway.py route handler
  → industry module: _amplitude(qubits) → _dominant(x,y) → domain
    logic → typed Response
```

## Module Pattern (industry routes)

Every industry module (`pharma.py`, `genomics_pipeline.py`,
`universal_cascade.py`, ...) follows the same shape:
constants (`_RUST_MAX_QUBITS`, `_LICENSE_LIMITS`) → helpers
(`_amplitude()`, `_dominant()`, `_check_license()`) → Pydantic
Request/Response models → router endpoints → a `GET .../capabilities`
introspection endpoint. Follow this pattern for new modules rather
than inventing a new one — see `docs/ARCHITECTURE.md` for the
canonical code sample.

## Frontend: two Next.js apps, one backend

- `medicine-portal/` — **the product**. Public front door, port
  3000. See `Frontend-Structure.md`.
- `web-platform/` — legacy general-purpose admin dashboard (licenses,
  users, industry dashboards for logistics/finance/defense/government
  that have no medicine-portal equivalent). Internal-only, port 3001,
  not in nginx, not deployed in production. Both talk to the same
  `api/` FastAPI backend on :8000 — there is no separate backend for
  either frontend.
