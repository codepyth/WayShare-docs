# ARCHITECTURE.md

> A focused view of `PROJECT_CONTEXT.md` §4–§8. **If the two disagree, `PROJECT_CONTEXT.md`
> wins.** Most of this is the **target** architecture and is **not yet built** — §6 below says
> what actually exists.

---

## 1. Shape

Two services, two languages, two repositories, one generated contract between them.

```mermaid
graph TD
    B[Browser] -->|same-site session cookie| W[Next.js app - frontend repo]
    W -->|server-side fetch, no CORS| A[Python API - this repo - Django + DRF]
    A --> DB[(PostgreSQL - UK or EEA region)]
    A --> Q[Background jobs: transactional email + request expiry]
    A -.phase 3.-> S[Stripe Connect]
    A -.phase 2.-> G[DVLA share code + DVSA MOT + DVLA vehicle APIs]
    A -.phase 4.-> ST[Photo storage]
    A -->|drf-spectacular generates| O[openapi.json - committed]
    O -->|openapi-typescript| T[Generated TS types]
    T --> W
    M[Phase 6: React Native apps] -.call Python directly.-> A
```

---

## 2. The Next.js ↔ Python seam

The decision that makes or breaks a two-language, two-developer build. Right in phase 0 and the
split costs nothing; wrong and every phase is spent reconciling types by hand.

### The contract

**OpenAPI, generated from Python, committed to the repo.** The Python models are the single
source of truth for every request and response shape. The frontend generates its TypeScript
types from that file. **Nobody hand-writes a type on the frontend.** A contract change appears
as a **diff in a pull request** instead of a runtime surprise, and regenerating in CI means a
stale client fails the build.

Tooling: `drf-spectacular` on the Python side (DRF needs it plus annotation discipline);
`openapi-typescript` and a typed fetch client on the frontend.

### Why Django + DRF rather than FastAPI

**The reason is phase 2, not phase 1.** The Django admin gives you the admin console — users,
trips, bookings, reports, suspend — almost for free, and that is a real line item on the public
launch gate. Migrations, auth and the ORM are mature, and the original MVP document already
assumed Django.

FastAPI is the nicer API-writing experience and generates a cleaner schema. It was a legitimate
alternative, but it means budgeting real time to build the admin console yourself — and not
discovering that in phase 2.

### Auth across two origins — DECIDED 2026-10-16: Option A

The frontend uses the Next.js proxy. Cookies are first-party (`SameSite=Lax`), CORS is unused,
and every frontend origin is in `CSRF_TRUSTED_ORIGINS` because the proxy forwards the browser's
`Origin` header. Option B is kept below for reference.

**Option A — Next.js as a thin proxy** *(the spec's recommendation for phases 1–5)*. The browser
only ever talks to the Next.js origin; its route handlers forward server-side to Python. No
CORS, a simple same-site session cookie, no tokens in client-side JavaScript. The Python API
stays the real API, so phase 6's mobile apps call it directly.

**Option B — Browser straight to Python.** Serve both from one parent domain (`www.` and
`api.`) so a parent-scoped cookie stays same-site, and configure CORS with credentials. Fewer
moving parts in the request path, more configuration to get exactly right — including
`CSRF_TRUSTED_ORIGINS`.

**Either way: sessions and password hashing live in Python. Do not implement auth twice.**

### The rule that holds it together

> **No business logic in the Next.js layer.** The cost-share cap is the test case: the frontend
> shows the limit live as the driver types, because that is good interface design, but **Python
> decides whether a fare is allowed**. If the rule exists in two places it will eventually
> differ, and the copy that matters legally is the one on the server.

---

## 3. Repository shape (decided 2026-10-07)

- **This repo — backend, public.** Python models, migrations, API, auth, jobs, admin, and the
  committed `openapi.json`. Pushed manually by Waseem. No project docs in it — they live in `E:\Life\ws\documents\` (private repo `WayShare-docs`).
- **Frontend repo — separate, its own developer.** Generates its TypeScript types from this
  repo's `openapi.json`. Out of scope here.

Because the contract crosses repositories, **a change to `openapi.json` is announced to the
frontend developer**, not just merged.

---

## 4. Python-side specifics

- **Money:** integer pence as `int`. `Decimal` for intermediate arithmetic if needed, never
  `float`. The API sends and receives integers; only the UI formats pounds.
- **Time:** timezone-aware datetimes only. `USE_TZ = True`, never a naive datetime in the
  database. Display via `zoneinfo.ZoneInfo("Europe/London")`. The API speaks ISO 8601 with an
  offset.
- **The seat race:** `select_for_update()` inside `transaction.atomic()` when accepting a
  request. The one piece of concurrency in phase 1 that matters.
- **Background jobs from phase 1:** transactional email, and the timeout moving a request from
  `requested` → `expired`. Celery + Redis, or something lighter — but have one, or passengers
  wait indefinitely on a request the driver never answers.

---

## 5. Data architecture

### Two structural decisions

**One account, two capabilities.** No separate driver account — a `User` has `driver_enabled`
and may have a `Vehicle`. A `role` enum that later has to be both is a painful migration, and
this is the single biggest way development time gets wasted on a product like this.

**One booking table, two kinds.** `Booking` carries `kind = 'seat' | 'parcel'` and shares the
request / accept / cancel / complete lifecycle. Parcel-specific data lives in a one-to-one
`ParcelDetail`. That is why phase 4 is an extension rather than a second product.

### Entities (target)

```mermaid
erDiagram
    User ||--o{ Vehicle : owns
    User ||--o{ Trip : drives
    User ||--o{ Booking : requests
    User ||--o{ Declaration : accepts
    User ||--o{ Report : files
    User ||--o{ AuditLog : acts
    Vehicle ||--o{ Trip : "used for"
    Trip ||--o{ Booking : holds
    Booking ||--o| ParcelDetail : "1:1 when kind=parcel"
    Booking ||--o{ HandoffPhoto : evidences
    Booking ||--o| Payment : "phase 3"
    Booking ||--o{ Review : "one per person"
    Booking ||--o{ Message : "phase 5"
    Booking ||--o| Dispute : "phase 4"
```

**Build every table in phase 0**, later-phase columns present and nullable. Field-level detail:
`PROJECT_CONTEXT.md` §6.3.

### Invariants

| Invariant | Rule |
|---|---|
| Money | Integer pence. `fare_pence`, never `fare`. Never float |
| Time | `timestamptz` UTC; entered as London local, rendered in `Europe/London` |
| Identifiers | uuid PKs **plus** a human reference (`WS-1042`, `BK-2001`) for anything a user sees or quotes. Never expose the uuid |
| Derived values | **Never store `seats_left`** — derive it from `seats_total - seats_taken` |
| Deletion | Soft delete via `deleted_at`; hard deletion is a scheduled job honouring the retention schedule |
| Audit | `AuditLog` on every state transition, from phase 0. Cannot be backfilled |
| Validation | Python owns every rule; the frontend may validate for feedback, the server decides |
| Status | Three enums, defined once in phase 0, changed only deliberately |

---

## 6. What exists today

As of 2026-10-19:

- Django 6.1.1 on Python 3.14. **Live on Render** (Gunicorn + WhiteNoise) with **Neon** PostgreSQL;
  SQLite locally
- Settings from `.env` via `django-environ`; secret key required, `DEBUG` false unless set
- DRF + `drf-spectacular` wired: session auth, `IsAuthenticated` by default, committed
  `openapi.json`; `/api/schema/` and `/api/docs/` when `API_DOCS_ENABLED`
- Argon2 password hashing
- One app, `apps.accounts`, with a **scaffolding** `User` model — UUID PK, email login,
  capability flags, verification timestamps, soft delete. The schema pass finalises it
- Auth API: `POST /api/accounts/register/`, `login/`, `logout/`, `GET me/` — session cookie
  (14 days, sliding, `Lax`) + CSRF
- `LANGUAGE_CODE='en-gb'`, `TIME_ZONE='Europe/London'`, `USE_TZ=True`
- Public GitHub repo; GitHub Actions CI; HTTPS and secure cookies when `DEBUG` is off. No Docker,
  staging/production split or tests yet

Detail and issues: `PROJECT_CONTEXT.md` §11 and §17. Security posture: §8.5.

---

## 7. Deployment (target — live today: Render + Neon, see `PROJECT_CONTEXT.md` §15)

| Component | Requirement |
|---|---|
| Hosting | UK or EEA region. **Render** (free) today — region to confirm |
| Database | PostgreSQL in a UK/EEA region. **Neon** (free) today — region to confirm |
| Environments | dev / staging / prod. **Local + one Render service today** |
| Local dev | `docker compose` bringing up Postgres + API + web, so "works on my machine" stops being a conversation |
| CI | **GitHub Actions** — Django check, missing migrations, `openapi.json` up to date. Frontend type generation lives in its own repo |
| Error tracking | Configured in phase 0, without logging PII or secrets. **NOT CHOSEN** |
| Secrets | Environment variables from day one, separate keys per environment, never in the repo |
| Transport | HTTPS everywhere, HSTS, secure cookies — see `PROJECT_CONTEXT.md` §8.5 |

---

## 8. Process constraints that are architectural

- **Agree endpoints and shapes for a phase before either side starts.** Python models first,
  schema generated, then both sides build in parallel against it.
- **Mock from the committed schema** — Prism or MSW serve responses straight from
  `openapi.json`, so the frontend never waits for a real endpoint. Across two languages this is
  the single highest-value habit available.
- **Backend and frontend developers share the OpenAPI schema.** It is the contract; changes are
  discussed, not pushed.
- **The backend owns every business rule** — cost-share cap, seat availability, which
  transitions are legal. The frontend displays them; it does not decide them.
- **Nobody merges a phase's last piece without walking the whole flow together on staging**, as
  a passenger and as a driver. Every phase is defined by a flow completing, not by endpoints
  existing, and flows break at the joins between two people's work.
