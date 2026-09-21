# Auth & Licensing

## Auth endpoints (`api/routes/auth.py`)

| Endpoint | Auth | Notes |
|---|---|---|
| `POST /auth/register` | — | password: 12+ chars, uppercase, digit, special |
| `POST /auth/login` | — | issues JWT access+refresh as httpOnly cookies; `claims` include `role` |
| `POST /auth/logout` | JWT | Redis blacklist revocation |
| `POST /auth/refresh` | refresh cookie | new access token |
| `GET/PUT /auth/me` | JWT | profile |
| `POST /auth/change-password` | JWT | requires current password |
| `POST /auth/send-verification` / `verify-phone` | JWT | Twilio or dev-mode OTP |
| `POST /auth/2fa/totp/setup` / `verify` | JWT | real `pyotp` + server-side QR PNG; secret never leaves the server |
| `DELETE /auth/account` | JWT | GDPR Art. 17 erasure |

**No SMS 2FA backend** — `medicine-portal`'s `auth-service.ts`
declares `sendSMSCode`/`verifySMSCode` but no such route exists;
those calls 404 by design (documented gap, not a bug to chase).

## JWT payload shape

`sub` (user_id), `iat`, `exp`, `type`, `jti`, plus `role` (added at
login time from `auth.get_user_role()`). **No `tier` claim** — code
that reads `user.get("tier", ...)` from the JWT is always wrong (this
caused K-171's RESET bug: silently fell back to `"free"` while
GET/PUT used `"starter"` via `request.state.license`, so RESET
evicted the wrong Redis key for years).

## License-key gating (`api/middleware/license_checker.py`)

Two independent lists decide whether a request needs `X-License-Key`:

- `quantum_paths` (~30 prefixes) — mandatory-license by default.
- `_OPTIONAL_LICENSE_PATHS` — a prefix in `quantum_paths` **and**
  here means "middleware passes through with no key; the route
  handler decides" (most handlers then run their free-tier logic, or
  in genomics/universal-cascade's case, have no tier logic at all).

A prefix in `quantum_paths` but **missing** from
`_OPTIONAL_LICENSE_PATHS` silently 401s every real (license-less)
account with a bare `{"error": "License key required"}` — no
disclosure, no graceful fallback. This exact gap has been found and
fixed **three times**: `/reproducibility` (2026-08-13),
`/genomics` (K-172, 2026-08-29), `/universal-cascade` (K-173,
2026-08-29). **Before adding a new route prefix, check both lists —
this is the single highest-recurrence bug class in the medicine
contour.**

A separate, third gate exists: `public_paths` inside
`_is_quantum_endpoint()` — prefixes here (`/engine-settings`,
`/billing/credits/*`, `/dashboard/*`) are never quantum-gated at all;
the handler is fully responsible for its own auth. `engine_settings.py`
uses this path — see its `_resolve_identity()` for the
pseudo-license-key-fallback pattern (K-171), the reusable template
for "JWT is enough, no license key required" endpoints.

## Real accounts have no license key

`licenses` table holds only 2 seed rows
(`STARTER-TEST-KEY-001`, `UNLIMITED-TEST-KEY-DEV`,
`docs/TESTING.md`). `auth.py::register()` does not provision one.
**Any code that assumes a logged-in user has `X-License-Key` is
assuming something false for ~100% of real medicine-portal users.**
An authenticated caller with no license key instead runs a
balance-based credit system (`api/utils/credit_manager.py::
deduct_credit`, gated via `_gate_free_tier()`) — exhausted balance
returns HTTP 402, not a silent failure.

## Real license tiers (verified 2026-09-21, `api/utils/license_v2.py`)

| Tier | $/mo | Max qubits | Calls/day | EU AI Act certs/mo |
|---|---:|---:|---:|---:|
| starter | 29 | 20,000 | 10,000 | 1 |
| professional | 49 | 200,000 | 100,000 | 10 |
| enterprise | 79 | 1,000,000 | 1,000,000 | 100 |
| unlimited | private contract | 5,000,000,000 | — | — |

Re-priced 2026-09-06 (K-243, partner directive) from
$500/$2,500/$12,500 to make the platform affordable for under-funded
academic labs and small clinics, not just enterprise buyers.

## Admin-configurable thresholds that already exist

`api/db/config_manager.py` — PostgreSQL-backed config with in-memory
cache, already wired to a real admin API
(`GET /admin/config`, `GET/PUT /admin/config/{key}`,
`POST /admin/config/reload}` in `api/routes/admin.py`). The
`specnaz.*` group (10 keys — SpecnazGuard threat-scoring thresholds
and weights, holomisha agentic-defense layer) is explicitly
admin-tunable through this API today; `medicine-portal` has no UI
for it yet.
