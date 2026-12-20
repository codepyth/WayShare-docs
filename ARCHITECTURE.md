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

## 4a. Next.js-side specifics (as built, 2026-12-20)

`WayShare-fe`: Next.js 16 App Router, React 19, TypeScript strict, Tailwind v4, TanStack Query 5,
React Hook Form + Zod, axios. No state library beyond TanStack Query and one modal context.

| Route | Access | Notes |
|---|---|---|
| `/` | signed in | Placeholder home ("Your trips and bookings will appear here") |
| `/profile` | signed in | `ProfileSummary` (name, email, phone) + `SecurityPanel` (change-password modal) |
| `/login` | guest only | Reads `?reason=registered\|expired\|password-reset` and `?next=` |
| `/register`, `/forgot-password` | guest only | |
| `/reset-password` | guest only | Reads `uid`, `token`; `referrer: no-referrer` |
| `robots.txt`, `sitemap.xml`, `opengraph-image`, icons | public | Everything `noindex` unless `NEXT_PUBLIC_SITE_ENV=production` |

- **Layout:** feature folders (`features/<name>/{api,hooks,lib,types,ui/{atoms,molecules,organisms,templates}}`),
  shared primitives in `components/ui`, shell in `components/shell`, shared hooks in `hooks/`.
  Pages are server components that pass `searchParams` to client organisms. All app routes render
  dynamically because the root layout's `TopBar` reads cookies. No custom `error.tsx`/`not-found.tsx`/`loading.tsx`.
- **Data layer:** `lib/api.ts` — axios on `/api`, `X-CSRFToken` from the `csrftoken` cookie, 120 s
  timeout, every failure wrapped in `ApiError`, a global handler when the session is gone (unless a
  request sets `skipSessionRedirect`), every response parsed with its Zod schema. Query defaults:
  staleTime 30 s, one retry except 4xx; mutations never retry; `me/` cached 5 min.
- **Auth on the client:** `proxy.ts` redirects on cookie presence; login → `safeNextPath(next)`;
  logout and expiry → server action `clearSessionCookies` deletes both cookies, the query cache is
  cleared, then `/login`. Guest-only paths live in `features/auth/lib/session.ts`.
- **Forms:** `useApiForm({schema, defaultValues, submit, onSuccess, apiFields})` (RHF + `zodResolver`,
  `mode: "onTouched"`) and `useFieldBinder` (ids, `aria-invalid`, `aria-describedby`). Server errors
  map through `apiFields` (snake_case → form path). Client rules mirror Django's and are feedback only.
- **UI system:** tokens from the prototype in `app/globals.css` (light + dark), native `<dialog>`
  modal with focus return, notices with `role="status"/"alert"`, skeletons, loading buttons that
  keep their width, a "still working" notice after 5 s. New modals: `ModalType` + `ModalPropsMap` +
  the `MODALS` registry.
- **Types:** `npm run api:types` (openapi-typescript 7.13.0) → `types/api.ts`; request types come
  from it, response Zod schemas use `satisfies z.ZodType<Schemas[...]>`.
- **Env:** `NEXT_PUBLIC_SITE_ENV`, `NEXT_PUBLIC_SITE_URL` (required for production builds),
  `API_ORIGIN` (server only; set it to the local backend — the default is the retired Render URL).
- **Tooling:** ESLint 9 with `typescript-eslint` `strictTypeChecked`, Prettier (88 cols). No tests,
  no CI. `npm run typecheck` needs `npx next typegen` (or a build) first on a fresh clone.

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

Re-verified 2026-12-20 against `WayShare-be@c4cf9f8` and `WayShare-fe@1dd5db3`:

- **Backend:** Django 6.1.1 + DRF 3.18.1 on Python 3.14, run locally with Docker (`runserver`) on
  **SQLite**. Settings from env; secret key required; Argon2; `en-gb` / `Europe/London` / `USE_TZ`.
- Three apps: `core` (`BaseModel`, soft delete, random references), `accounts` (user + full auth
  API: register, login, logout, me, change password, password reset), `rides` (places, vehicles,
  trips, bookings — **models only**, cost-share cap as a DB constraint).
- **Frontend:** Next.js 16 App Router, TypeScript strict, Tailwind v4, TanStack Query, React Hook
  Form + Zod, axios. Auth pages, profile and change-password modal, all against the live contract.
- **The seam as built:** the browser calls only the Next.js origin; `next.config.ts` rewrites
  `/api/:path*` → `${API_ORIGIN}/api/:path*/` (adding Django's trailing slash); Django's
  `sessionid` (HttpOnly, Lax) and `csrftoken` become first-party cookies; axios sends
  `X-CSRFToken` from the cookie; `proxy.ts` redirects on cookie presence only; Django authorises
  every call. `endpoint()` only accepts paths from the generated `types/api.ts`, and every response
  is parsed with Zod.
- **Not present:** service layer, `AuditLog`, background jobs, logging config, error tracking,
  tests, frontend CI, Postgres support, production settings (removed 2026-11-09; no deployment by decision).

### Request lifecycle (example: change password)

1. `ChangePasswordForm` → `useApiForm` validates with Zod.
2. `authApi.changePassword` → axios `POST /api/accounts/change-password` with `X-CSRFToken` and cookies.
3. Next.js rewrites to `${API_ORIGIN}/api/accounts/change-password/`.
4. Django: Session → CSRF (Origin must be in `CSRF_TRUSTED_ORIGINS`) → Auth middleware; DRF
   `SessionAuthentication` + `IsAuthenticated`.
5. `ChangePasswordView` → `ChangePasswordSerializer` → `set_password`, `update_session_auth_hash`.
6. `200 {message}` → Zod parse → modal closes. `400` field errors are mapped onto the inputs
   (`lib/form-errors.ts`); `403 "Authentication credentials were not provided."` ends the session
   and opens `/login?reason=expired`.

Detail: §4a above and `PROJECT_CONTEXT.md` §7, §11; issues: `PROJECT_CONTEXT.md`
§17.4. Security posture: §8.5.

---

## 7. Deployment (target — deferred; Docker only for now, see `PROJECT_CONTEXT.md` §15)

| Component | Requirement |
|---|---|
| Hosting | UK or EEA region. **None for now** — Render retired 2026-12-20, Docker only |
| Database | PostgreSQL in a UK/EEA region. **SQLite in Docker for now** — Neon retired 2026-12-20 |
| Environments | dev / staging / prod. **Local Docker only today** |
| Local dev | `docker compose` bringing up Postgres + API + web. **Today:** API + SQLite only |
| CI | **GitHub Actions** (backend) — Django check, missing migrations, `openapi.json` up to date. **Frontend: no CI** |
| Error tracking | Configured in phase 0, without logging PII or secrets. **NOT CHOSEN** |
| Secrets | Environment variables from day one, separate keys per environment, never in the repo |
| Transport | HTTPS everywhere, HSTS, secure cookies — **regressed on `main`**, see `PROJECT_CONTEXT.md` §8.5 |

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
