# CHANGELOG.md

Newest first.

> Entries before 2026-10-04 predate git; their dates come from document metadata and migration
> timestamps. From now on this file records releases and significant changes; git records
> commits. Decision changes also go in `PROJECT_CONTEXT.md` → Context Update Log.

---

## 2026-10-25 — core and rides apps

**Added** — `apps.core` (shared models; `BaseModel` moved here) and `apps.rides` (registered,
`apps.py` fixed). `apps/base_models.py` removed. No migration needed.

## 2026-10-25 — ERD final, references decided, tracker

**Decided** — random references `WS-7KQ4MX` / `BK-3HV9TP`; ERD final for now.
**Added** — `WayShare_Tracker.xlsx` (Tracker + Decisions sheets) and `WayShare_Progress.pdf`
(one page). ERD redrawn Lucidchart-style as PDF/PNG.

## 2026-10-23 — ERD

**Added** — `documents\database\`: the complete v1 schema as DBML (opens in dbdiagram.io) and as
images (full, 18 tables; core, the 9 tables for phase 0–1). For review before step B.

## 2026-10-21 — Gmail SMTP

**Added** — Gmail SMTP for email when `EMAIL_USER` / `EMAIL_PASSWORD` are set (console otherwise),
`EMAIL_TIMEOUT`, From = the Gmail address. Reset emails that fail to send are logged and the
endpoint still answers 200. Works locally; Render's free tier blocks SMTP, so nothing sends from
Render yet.

## 2026-10-21 — Password reset

**Added** — `POST /api/accounts/password-reset/` (always 200, same message; emails a 1-hour link to
`{FRONTEND_URL}/reset-password?uid=…&token=…` only for an active account) and
`POST /api/accounts/password-reset/confirm/` (`uid`, `token`, `new_password`; 400 `{token}` for a
bad, expired or used link). Throttled per email / per uid (5 and 10 an hour). New settings
`PASSWORD_RESET_TIMEOUT`, `FRONTEND_URL`, `DEFAULT_FROM_EMAIL`. Logout schema fixed
(`request=None`); `openapi.json` has 0 errors. Change password is live. Reset is local, not merged.

## 2026-10-20 — Change password

**Added** — `POST /api/accounts/change-password/` (logged in + `X-CSRFToken`): checks the current
password, runs Django's password validators on the new one, rejects reusing the old one, then
`set_password` + `update_session_auth_hash`, so this session stays logged in and every other device
is logged out. Returns `200 {"message": ...}`; new reusable `MessageSerializer` for message-only
responses. Migration `0002` (`created_at`/`updated_at`) generated. `EMAIL_BACKEND` set to the
console backend for development. On `wdev`, not yet live.

## 2026-10-20 — `BaseModel`

**Added** — `apps/base_models.py`: abstract `BaseModel` (UUID `id`, `created_at`, `updated_at`,
`deleted_at`). `User` inherits it, gaining `created_at`/`updated_at`. Migration pending.

## 2026-10-12 — Documentation synced

**Changed** — `WayShare_MVP final phase1.docx` rewritten to match v1 (it was the May 2026 brief: parcels
first, escrow, JWT, week numbers). The documents folder moved to `E:\Life\ws\documents\` and
holds a copy of the six specification files. Stale statements in the Markdown files fixed: auth
endpoints, 18+ enforcement, GitHub repo, password hashing, folder paths. No code changed.

---

## 2026-10-20 — Frontend fixes live

`wdev` merged to `main`; Render deployed it. Verified on the live server: `/me/` → 403 when
logged out; schema shows register → 201 and login → `LoginResponse {user, csrf_token}`;
`csrftoken` cookie `Secure; SameSite=Lax`; `localhost:3000` trusted for CSRF, unknown origins
403; DRF error shape unchanged.

---

## 2026-10-20 — Status correction: frontend fixes not yet live

The 2026-10-16 fixes (`me/`, sessions, `SameSite=Lax`, OpenAPI) are committed on `wdev`
(`fa5f23b`) but were never merged to `main`, so Render still runs the old code. Docs corrected;
lesson added to `PROJECT_CONTEXT.md` §17.3. `CSRF_TRUSTED_ORIGINS` **is** set on Render
(`localhost:3000` verified live).

---

## 2026-10-19 — Docs brought up to date; lessons recorded

**Added** — `PROJECT_CONTEXT.md` §17.3, mistakes not to repeat; §23 rule 17 (sync to
`E:\Life\ws\documents\` after every change). **Changed** — every file now reflects the
deployment and the frontend-integration decisions. No code changed.

---

## 2026-10-14/15 — Deployed: Render + Neon + GitHub Actions

**Added** — `gunicorn`, `whitenoise`, `django-cors-headers`; `build.sh`; `.python-version`;
`.github/workflows/ci.yml`. Settings: `RENDER_EXTERNAL_HOSTNAME`, `API_DOCS_ENABLED`,
`DATABASE_URL` required when `DEBUG` is off, WhiteNoise + `STATIC_ROOT`, CORS/CSRF origins from
env, HTTPS block (`SECURE_PROXY_SSL_HEADER`, SSL redirect, secure cookies). Live at
`https://wayshare-be.onrender.com` on 2026-10-15 after the Render env vars and `bash build.sh`
were set.

---

## 2026-10-16 — Frontend integration fixes (from the frontend developer's auth notes)

**Added** — `GET /api/accounts/me/`. `LoginResponseSerializer` + `@extend_schema` so the contract
shows login → `{user, csrf_token}` and register → `201`.

**Changed** — `SESSION_COOKIE_AGE` = 14 days (explicit), `SESSION_SAVE_EVERY_REQUEST = True`
(sliding expiry). Cookies back to `SameSite=Lax` — the frontend uses a Next.js same-origin
proxy, so cookies are first-party. *(Previously `SameSite=None`.)* Auth seam decided (Q2).

---

## 2026-10-09 — Login and logout APIs

**Added** — `POST /api/accounts/login/` (returns `{user, csrf_token}`, sets the session cookie) and
`POST /api/accounts/logout/` (returns `{message}`, needs `X-CSRFToken`). `UserSerializer` with an
explicit field allowlist. `openapi.json` regenerated, 0 errors.

---

## 2026-10-09 — Register API

**Added** — `POST /api/accounts/register/` (`RegisterAPI`, `RegisterSerializer`,
`apps/accounts/urls.py`, included at `api/accounts/`). Validates: email lowercased and unique,
Django password validators, `is_adult_confirmed` required and `true`. Returns `201` with `id`,
`name`, `email` — no token (session auth; login creates the session). `openapi.json`
regenerated.

**Changed** — `create_superuser` now rejects `is_staff=False` / `is_superuser=False`.

---

## 2026-10-07 — Public repo cleanup

**Changed** — `docs/` is gitignored and never pushed; the backend is its own public repo and
the frontend lives in a separate repo (D11, D31). Waseem is the backend developer (D30). The
earlier public repo, which contained `docs/`, was deleted.

**Added** — public-facing `README.md`; internal index moved to `docs/README.md`.

---

## 2026-10-04 — v1 baseline; phase 0 step 1

**Changed**

- The project docs are now **the WayShare v1 specification**, final and complete, labelled v1
  throughout. `../../documents/` is background (the phase-1 prototype and the original MVP brief).
- `settings.py` rewritten: `DJANGO_SECRET_KEY`, `DJANGO_DEBUG`, `DJANGO_ALLOWED_HOSTS` and
  `DATABASE_URL` read from `.env` via `django-environ`. The old hardcoded key was discarded and a
  new one generated. *(Previously: hardcoded key, `DEBUG=True`, `ALLOWED_HOSTS=[]`.)*
- DRF and `drf-spectacular` in `INSTALLED_APPS`; session auth, `IsAuthenticated` by default.
- Password hashing: Argon2 first, PBKDF2 kept to verify existing hashes.

**Added** — `requirements.txt` (pinned, in the project) · `openapi.json` · `apps/__init__.py` ·
local `.env` (gitignored) · `/api/schema/` and `/api/docs/` (DEBUG only) · local git repository.

**Removed** — `GET /apps/user_list/` and `apps/accounts/urls.py`. *(Fixes `PROJECT_CONTEXT.md`
§17 issues 1, 2, 4, 7–11.)*

**Decisions recorded** — D30 backend developer named · D33 these files are the v1
specification · D35 Argon2 · D36 `/api/` · D37 foundations before the schema · D38 deny by
default.

---

## 2026-10-04 (earlier) — Documentation tightened, scaffolding reclassified

**Changed**

- All six Markdown files rewritten, roughly 45% shorter with more content.
  `PROJECT_CONTEXT.md` stays self-contained; `REQUIREMENTS.md`, `ARCHITECTURE.md` and
  `DECISIONS.md` became short focused views instead of near-copies, with a stated precedence
  rule.
- **The existing app code is now documented as throwaway scaffolding.** The `User` model, the
  `all_users` view and the current URLs were written to get Django running; the phase 0 build
  replaces them. `PROJECT_CONTEXT.md` §17 is split accordingly: **17.1** eleven real issues
  that persist past the scaffolding, **17.2** six scaffolding observations recorded so nothing
  is carried forward by accident, plus what the scaffolding got right and should be kept (the
  two structural decisions — one account with capabilities, UUID PK — and the locale/timezone
  settings).
- Documents folder: the original MVP brief was renamed `…phase1.docx` with no change to its
  text. Despite the filename it describes the whole original MVP, not this plan's phase 1.

**Added**

- `.gitignore` — covers `.env`, `db.sqlite3`, `__pycache__/`, virtualenvs, `node_modules/`,
  static and media roots. Written **before** `git init`, because a secret committed once stays
  in history.
- `.env.example` — every variable the project will need, grouped by the phase that introduces
  it, with notes on which provider is still unchosen. Nothing reads these yet.
- `PROJECT_CONTEXT.md` **§8.5, a consolidated security section** — secrets, debug, password
  storage, transport, cookie flags, CSRF, default-deny authorization, PII exposure,
  enumeration, audit, data minimisation, biometrics, retention, residency, payment data, file
  uploads, rate limiting, dependency hygiene, error tracking — each with its phase and current
  state.
- §12.2, a table of every point where the original MVP brief differs from the plan, so it
  cannot be followed by accident.
- Open questions Q24 (rate limiting — addressed by no specification), Q25 (API error
  conventions), Q27 (how phase 6 mobile apps authenticate against a session-cookie API).

**Decisions recorded**

- **D34** — the code in `apps/accounts/` is throwaway scaffolding.

**No code or configuration was changed.** Backend source is unchanged since 2026-09-22.

---

## 2026-10-03 — Project context consolidated

**Added** — `PROJECT_CONTEXT.md` (single source of truth), `README.md`, `REQUIREMENTS.md`,
`ARCHITECTURE.md`, `DECISIONS.md`, `CHANGELOG.md`.

**Reason** — so the project does not have to be re-explained at the start of every session.

**Changed** — nothing. No code touched.

---

## 2026-09-22 — Backend scaffolding

**Added**

- Django project `wayshare_backend` (Django 6.1.1, Python 3.14.7).
- App `apps.accounts`, with an explicit `label = "accounts"`.
- Custom `User` model on `AbstractBaseUser` + `PermissionsMixin`: UUID primary key, email as the
  username field, `name`, `phone`, `driver_enabled`, `is_adult_confirmed`, `phone_verified_at`,
  `licence_checked_at`, `id_verified_at`, `suspended_at` / `suspended_reason`, `deleted_at`,
  `is_active`, `is_staff`. Matches the v1 `User` table except `stripe_account_id`,
  `created_at` and `updated_at`.
- `UserManager` with `create_user` and `create_superuser`.
- `AUTH_USER_MODEL = "accounts.User"`.
- Migration `accounts.0001_initial`, applied 01:27 against SQLite.
- `User` registered in the Django admin with a bare `ModelAdmin`.
- `GET /apps/user_list/` — a plain Django view returning every user as JSON.
- `LANGUAGE_CODE = 'en-gb'`, `TIME_ZONE = 'Europe/London'`, `USE_TZ = True`.
- One superuser account.

**Known issues introduced** — see `PROJECT_CONTEXT.md` §17:
`/apps/user_list/` is unauthenticated and returns every user · `SECRET_KEY` hardcoded ·
`DEBUG = True` · no HTTPS or cookie hardening · SQLite rather than PostgreSQL · DRF installed
but not in `INSTALLED_APPS` · `apps/` has no `__init__.py` · no `AuditLog` · no version control.

---

## 2026-09-19 — Product plan revised

The plan that became the v1 specification. It reverses parts of the original MVP brief:

| Original MVP brief (May 2026) | v1 | Reason |
|---|---|---|
| Parcels first | **Rides first; parcels phase 4** | The parcel trust model *is* held payment. Once cash was chosen for the first live version, parcels could not stand alone — they would be built twice |
| ID verification in the MVP | **Phase 5, after a DPIA** | Selfie matching is biometric, special category under UK GDPR |
| Escrow in the MVP | **Phase 3**, and never called "escrow" | Phases 1–2 run on recorded cash |
| JWT + refresh rotation | **Session cookies in Python** | Do not implement auth twice |
| React Native in the MVP | **Phase 6** | |
| Week-numbered rollout | **Seven gated phases, no estimates** | An invented estimate becomes fiction to feel behind against |

**Introduced:** the cost-share cap as a product feature · the full domain model with per-field
phase annotations · three status enums with their legal transitions · the "decisions to make
once" register · the Next.js↔Python seam · the UK legal register by area and phase · the nine
ways development time gets wasted · the professional-advice checklist.

---

## 2026-09-10 — Phase 1 prototype

**Added** — `wayshare-phase1-prototype.html`, 1,786 lines, single file, no build step.

A complete working phase-1 flow backed by `localStorage`: register, log in, add vehicle, post a
trip with the live cost-share panel, browse, request a seat, accept/decline, cancel from either
side, dual confirmation with the cash record.

Also establishes: the design token block ("UK road signage palette", light and dark, marked
*"Copy this whole block into globals.css"*) · Archivo + IBM Plex Mono · one JS function per
future Next.js route · every empty and loading state and piece of copy · seed data (10 cities,
named pickup points, a 26-pair distance lookup, 6 trips).

---

## 2026-05-26 — Original MVP brief

**Added** — `WayShare_MVP_Documentation.docx`: the original product definition — the two
problems, the hybrid advantage, five user personas, MVP scope, user flows, trust and safety,
business model, tech stack, launch strategy, risk register, success metrics.

Background only since the 2026-09-19 revision. Renamed `…phase1.docx` on 2026-10-04 with no
change to its text. Still the only source for the commission percentages (10–12% rides, 12–15%
parcels), the £200 parcel value cap and the prohibited items list — **all of which need
confirmation**, since v1 states those requirements without the figures.

---

## Entry format

```text
## YYYY-MM-DD — Short title

**Added**   — new features, files, dependencies
**Changed** — modified behaviour; state the previous behaviour
**Fixed**   — bugs resolved; reference the issue number in PROJECT_CONTEXT.md §17
**Removed** — deleted features or files
**Reason**  — why, when not obvious
```
