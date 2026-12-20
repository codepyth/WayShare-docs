# PROJECT_CONTEXT.md

**Single source of truth for WayShare.** Hand this file to an AI assistant or a new developer
instead of re-explaining the project.

- **Last updated:** 2026-12-20 (implementation sections re-verified against `WayShare-be@c4cf9f8` and `WayShare-fe@1dd5db3`)
- **Sources:** the specification documents (see §12), the backend and frontend source trees.
- **Precedence:** this file beats `README.md`, `REQUIREMENTS.md`, `ARCHITECTURE.md`,
  `DECISIONS.md` and `CHANGELOG.md`. Those are short focused views of what is here.

> **Labels used throughout.** `CONFIRMED` = stated in a specification document or verified in
> code. `NOT PROVIDED` / `UNKNOWN` / `NEEDS CONFIRMATION` = nobody has decided it. Suggestions
> in §22 are suggestions, not requirements.

---

> **Two standing notes.**
>
> **1. This file is the WayShare v1 specification** — the final, complete statement of
> requirements, confirmed by the user 2026-10-04. `E:\Life\ws\documents\` holds a copy of these six files,
> the phase-1 prototype (reference for screens, copy and the cost-share cap) and
> `WayShare_MVP final phase1.docx`, the plain-English product document, rewritten to match v1 on
> 2026-10-12 (§12.1). Where anything differs from this file, this file wins.
>
> **2. The code in `apps/accounts/` is throwaway scaffolding.** The `User` model, the
> `all_users` view and the current URLs were written to get Django running and **will be
> replaced** by the real phase 0 build. Treat them as a starting point, not as code to
> preserve (§11).
>
> *Note 2026-12-20:* since this was written, the full auth API, soft-delete behaviour and the
> places/vehicles/trips/bookings schema have been built on this code (§11). Whether D34 still
> stands needs confirming (§20 Q29).

---

## 1. PROJECT OVERVIEW

| | |
|---|---|
| **Name** | WayShare |
| **Backend** | `wayshare_backend` (Django) |
| **Market** | United Kingdom only |
| **Launch corridor** | London ↔ Manchester |
| **Stage** | Phase 0 (Foundations), in progress |
| **Version control** | git. Public backend repo, pushed manually by Waseem. Project docs live outside it, in `E:\Life\ws\documents\` (private repo `WayShare-docs`) |
| **Backend developer** | Waseem (Python, Django + DRF) |
| **Frontend** | Separate repository (`WayShare-fe`, Next.js), separate developer (Mateen). Covered in §11 and `ARCHITECTURE.md` §4a |

### Purpose

WayShare connects people making intercity journeys in the UK with people who need to travel
the same route, and later with people who need to send a parcel. Drivers already making a
journey offer their empty seats on a **cost-sharing basis**; passengers pay a share of the
running cost, well below coach or rail. One verified account can both travel and drive.

**Not a taxi service, not a courier.** That is a legal position (§9.1), not just marketing.

### Problems solved

1. **Travel.** Intercity rail and coach is expensive for budget travellers, while drivers make
   the same journeys alone paying full fuel costs.
2. **Parcels** (phase 4). Courier cost for a small item can exceed the item's value, while
   thousands of cars make the journey daily with empty boot space.

**Core gap:** ride-sharing apps ignore parcels; couriers ignore empty vehicle space. WayShare
connects both sides of the same unused capacity.

### Users, in launch order

1. **Drivers making regular intercity journeys** — commuters, students, people visiting family.
   They want to offset fuel, not turn professional. **Supply first:** without them there is
   nothing to book.
2. **Students and budget travellers** on the launch corridor — price-sensitive, repeat the same
   route.
3. **Parcel senders** (phase 4), including diaspora communities already using informal networks.

### The pitch, sayable without notes

> WayShare connects people making intercity journeys in the UK with people who need to travel
> the same route, and later with people who need to send a parcel. Drivers already making a
> journey offer their empty seats on a cost-sharing basis; passengers pay a share of the
> running cost, well below coach or rail. Every user is one verified account that can both
> travel and drive. The product is not a taxi service and not a courier — it is a way for
> ordinary people to share capacity they already have.

---

## 2. PROJECT REQUIREMENTS

### 2.1 The phase model (CONFIRMED — the spine of the project)

| Phase | Ships | Live to | Money |
|---|---|---|---|
| 0 | Foundations: company, hosting, **full schema**, auth, design system, API contract | nobody | — |
| 1 | Rides: post a trip, book a seat, travel, confirm | invite only | cash, recorded |
| 2 | Trust & compliance: verification, reviews, reporting, terms, accessibility | **public, one corridor** | cash, recorded |
| 3 | Payments: Stripe, hold & release, commission, refunds | public | held, commission |
| 4 | Parcels: boot space, photo handoff, receiver PIN, disputes | public | held, commission |
| 5 | Hybrid trips, messaging, ID verification, more corridors | public | held, commission |
| 6 | Mobile apps, matching, scale | public | held, commission |

**Why rides before parcels.** The parcel trust model *is* held payment — photo, receiver
confirmation, funds released. Remove held payment and the promise is empty. Payments arrive in
phase 3, so parcels before that get built twice. Parcels also carry a heavier legal load: no
cost-sharing relief exists for goods. Rides work on cash because of the UK cost-sharing basis.

**Accepted consequence:** phases 1 and 2 earn nothing. Revenue starts in phase 3.

**Timing:** week numbers are deliberately **NOT PROVIDED**. The order and the gates are fixed;
estimates are not, because an invented one becomes fiction to feel behind against.

### 2.2 Phase scope

Full checklists live in `REQUIREMENTS.md`. Summary, with the **deliberately out** list — which
matters more, because it is what stops six things shipping at forty per cent:

| Phase | In | Deliberately out | Done when |
|---|---|---|---|
| **0** | Company + ICO fee; UK/EEA hosting + Postgres; repo, CI, 3 environments, error tracking; **the entire schema**; real auth; design system; committed OpenAPI; auth seam decided; `docker compose`; `AuditLog`; seed script | Every user-facing feature; anything to do with money; admin tooling; tests beyond auth | Empty app deployed at the real domain, register + log in works, both developers push without conflicts |
| **1** | Register/login/profile with **18+**; add vehicle; post a trip; **cost-share cap, client and server**; browse, request a seat; accept/decline; **contact details only on acceptance**; cancel either side with a reason; **both sides confirm completion and the cash amount**; 5 transactional emails | Payments; reviews; ID and phone verification; parcels; in-app messaging; push; filters beyond route + date; admin console | Five real journeys posted, booked, travelled and confirmed by both sides with no intervention, and nobody had to ask how anything worked |
| **2** | Phone verification by SMS; DVLA licence share code; MOT + tax checks from the registration; timestamped driver declarations; two-way reviews; report/block/suspend; ToS, privacy, cookies, prohibited conduct; OSA risk assessment + complaints route; **WCAG 2.2 AA**; account deletion + export; minimal admin console | Payments (still cash); ID document/selfie verification; parcels; more corridors; messaging | A stranger can register, verify, be checked as a driver, post or book, travel, review and report — and you can suspend an account and answer a report the same day |
| **3** | Stripe Connect; charge → hold → release; written cancellation policy as refunds; commission; cap enforced server side; reconcilable ledger + receipts; HMRC platform-reporting readiness; "held securely", never "escrow" | Parcels; wallets or stored balances; subscriptions; promo credit | Money moved end to end, a cancellation refunded correctly, one dispute resolved, ledger balances against Stripe |
| **4** | Boot-space browsing; prohibited-items declaration per parcel; collection + delivery photos; **receiver PIN releases payment**; status timeline; human dispute process with a filing window; value cap; insurance declarations; exclude vehicles >3,500 kg | Live GPS tracking; automated fraud detection; own insurance; cross-border | Ten parcels delivered and confirmed, one dispute resolved from photo evidence alone |
| **5** | Passenger + parcel on one trip, priced separately; in-app messaging; ID + selfie verification; notification preferences; Birmingham, Leeds, Glasgow; saved/recurring routes | — | A driver completed one journey carrying both, paid correctly for both |
| **6** | React Native apps, route matching, payout statements, referrals, bulk sending | — | Let real usage choose the list |

**Gates.** Phase 1 is invite-only: no verification, no reporting route, no terms.
**Phase 2 is the public launch gate — do not market before it is finished.**

### 2.3 Non-functional requirements

| Area | Requirement | Phase | Status |
|---|---|---|---|
| Accessibility | WCAG 2.2 AA from the first component — keyboard access, visible focus, real labels, 4.5:1 contrast, semantic headings. Equality Act 2010 makes AA the defensible target | 0 build / 2 audit | NOT STARTED |
| Data residency | App and database in UK or EEA, chosen deliberately | 0 | NOT STARTED |
| Security | See §8.5 — consolidated | 0 onward | **PARTIALLY VIOLATED** |
| Money | Integer pence everywhere, never float | all | N/A yet |
| Time | `timestamptz` UTC, `USE_TZ=True`, no naive datetimes | all | `USE_TZ=True` ✓ |
| Concurrency | Seat acceptance transactional with a row lock | 1 | NOT STARTED |
| Auditability | `AuditLog` on every state transition | 0 | NOT STARTED |
| Observability | Error tracking; every email send logged against the booking | 0 / 1 | NOT STARTED |
| Scalability | Explicitly **not** a phase 0–5 concern | 6 | — |

### 2.4 Constraints

**Legal — these shape the product, not just the terms:**

- Passenger carriage must stay within the **UK cost-sharing basis**: contributions must not
  exceed the running costs of the journey, and the driver must not profit. Within that, no
  taxi, private hire or PSV operator licensing is engaged.
- The product **must not let** a driver price above running cost.
- **18+ only**, enforced at registration — removes a large tier of children's-risk duties.
- Reviews and profiles make WayShare a **user-to-user service under the Online Safety Act
  2023**: documented risk assessment, terms, working complaints route with a human behind it.
- **Fake reviews are specifically prohibited under UK consumer law**, enforcement is active.
  Reviews cannot be seeded, written in-house or incentivised. An empty section is fine.
- Holding customer funds yourself is a **regulated activity** — Stripe holds everything.
- Goods vehicle operator's licence threshold: **3,500 kg gross plated weight** (phase 4).

**Team:** Waseem builds the backend (Django + DRF). The frontend lives in a separate repository (`WayShare-fe`) with its own developer (Mateen).

**Scope:** one corridor at launch. Every screen is built for many routes; only the marketing is
narrow. "If it is not in the current phase's in-scope column, it does not get a screen."

---

## 3. CURRENT TECHNOLOGY STACK

Re-verified 2026-12-20 from `requirements.txt` and `package.json` on `main`/`master`.

| Area | Technology | Version | Status | Notes |
|---|---|---|---|---|
| Backend | Django | 6.1.1 | **IN USE** | Published CVEs; 6.1.4 fixes them (§17.4 H2) |
| API | Django REST Framework | 3.18.1 | **IN USE** | Session auth, `IsAuthenticated` by default. 3.18.2 fixes published CVEs |
| Language | Python | 3.14 | IN USE | `.python-version`; Docker image `python:3.14-slim` |
| API contract | drf-spectacular | 0.30.0 | **IN USE** | `openapi.json` committed; CI fails if stale |
| Config | django-environ | 0.14.0 | **IN USE** | `SECRET_KEY` has no default |
| Images | Pillow | 13.0.0 | IN USE | For `User.avatar` |
| CORS | django-cors-headers | 4.9.0 | Installed, unused | The proxy makes CORS unnecessary |
| Database | SQLite | bundled | **IN USE** | Locally and in Docker (volume `db-data`). `psycopg` was **removed** 2026-11-09, so a Postgres `DATABASE_URL` cannot work on `main` (§15) |
| Database (server) | PostgreSQL on Neon | — | **RETIRED** 2026-12-20 | Used 2026-10-15 → 2026-12-20; no server database now |
| Frontend | Next.js (App Router) / React | 16.3.8 / 19.2.8 | **IN USE** (`WayShare-fe`, Mateen) | Critical advisories; ≥ 16.5.3 fixes them (§17.4 C1). Calls the API through a same-origin rewrite — §4 |
| Frontend language | TypeScript (strict) | ~6.0 | IN USE | Type-aware strict ESLint, Prettier |
| Frontend data | TanStack Query 5, axios 1.20, Zod 4, React Hook Form 7 | — | IN USE | Every response validated with Zod |
| Styling | Tailwind CSS v4 | 4 | IN USE | Tokens ported from the prototype into `app/globals.css` |
| Frontend types | openapi-typescript | 7.13.0 | **IN USE** | `npm run api:types` → `types/api.ts`; the script still points at the retired Render URL (§17.4 M9) |
| Auth | Django sessions + Argon2 | — | **COMPLETE** | Register, login, logout, me, change and reset password, on both sides |
| Infrastructure | Docker / compose | — | **IN USE** since 2026-11-05 — the way the project runs | `runserver` in the container |
| Hosting | None | — | **NO DEPLOYMENT** (decided 2026-12-20) | Render retired; Docker locally (§15) |
| CI/CD | GitHub Actions (backend only) | — | IN USE | Check, missing migrations, `openapi.json` diff. No frontend CI |
| Email | Gmail SMTP / console | — | IN USE (dev) | Console backend unless `EMAIL_USER` is set |
| Error tracking, jobs, transactional email, routing API, SMS, storage | — | — | **NOT CHOSEN** | Env names reserved in `.env.example` |
| Payments | Stripe Connect | — | PLANNED (phase 3) | |
| AI/LLM | **None** | — | N/A | |
| Testing | — | — | **NONE** | Backend: 0 tests. Frontend: Vitest removed 2026-10-20 |

**Installed** — backend `requirements.txt`, pinned: `Django==6.1.1`, `djangorestframework==3.18.1`,
`drf-spectacular==0.30.0`, `django-environ==0.14.0`, `argon2-cffi==25.1.0`, `Pillow==13.0.0`,
`django-cors-headers==4.9.0`. `gunicorn`, `whitenoise` and `psycopg[binary]` were removed on
2026-11-09.

---

## 4. PROJECT ARCHITECTURE

Target architecture — **not yet built**. Diagrams and detail in `ARCHITECTURE.md`.

```mermaid
graph TD
    B[Browser] -->|same-site session cookie| W[Next.js app - frontend repo]
    W -->|server-side fetch, no CORS| A[Python API - this repo - Django + DRF]
    A --> DB[(PostgreSQL - UK or EEA)]
    A --> Q[Background jobs: email + request expiry]
    A -.phase 3.-> S[Stripe Connect]
    A -.phase 2.-> G[DVLA share code + DVSA MOT + DVLA vehicle APIs]
    A -.phase 4.-> ST[Photo storage]
    A -->|drf-spectacular| O[openapi.json - committed]
    O -->|openapi-typescript| T[Generated TS types]
    T --> W
    M[Phase 6: React Native] -.direct.-> A
```

### The Next.js ↔ Python seam

Two languages means no shared schema package, so the contract lives where both sides read it.

**OpenAPI, generated from Python, committed to the repo.** The Python models are the single
source of truth for every request and response shape. The frontend generates its TypeScript
types from that file — **nobody hand-writes a type on the frontend**. A contract change becomes
a PR diff instead of a runtime surprise. Regenerate in CI so a stale client fails the build.

**Auth across two origins — DECIDED 2026-10-16: option 1, the Next.js proxy.** Confirmed by the
frontend developer's integration notes (`E:\Life\ws\BACKEND_AUTH_NOTES.md`). Consequences: the
browser only talks to the frontend's origin; cookies are first-party on that origin
(`SameSite=Lax`); **CORS is not used**; Django still sees the browser's `Origin` on writes, so
**every frontend origin must be in `CSRF_TRUSTED_ORIGINS`**; the proxy must keep the trailing
slash on `/api/...` paths.

1. **Next.js as a thin proxy** (spec's recommendation for phases 1–5). Browser talks only to
   the Next.js origin; route handlers forward server-side. No CORS, simple same-site session
   cookie, no tokens in client JS. Phase 6 mobile apps still call Python directly.
2. **Browser straight to Python.** One parent domain (`www.` + `api.`) so a parent-scoped
   cookie stays same-site; CORS with credentials.

Either way, **sessions and password hashing live in Python. Do not implement auth twice.**

### The rule that holds it together

> **No business logic in the Next.js layer.** The cost-share cap is the test case: the frontend
> shows the limit live as the driver types, but **Python decides whether a fare is allowed**.
> If the rule exists in two places it will eventually differ, and the copy that matters legally
> is the one on the server.

### Current actual architecture

Re-verified 2026-12-20. Browser → Next.js (`WayShare-fe`) → `next.config.ts` rewrites `/api/:path*`
to `${API_ORIGIN}/api/:path*/` → Django + DRF (`WayShare-be`) → SQLite. `proxy.ts` (Next 16's
middleware) redirects on the presence of the `sessionid` cookie only; Django authorises every
call. Three Django apps: `core` (shared base model, no tables), `accounts` (user + auth API),
`rides` (models only, no API). Local run is Docker with `runserver`. No external services or jobs.
Deployment unknown (§15). Diagrams and request lifecycle: `ARCHITECTURE.md`.

---

## 5. PROJECT STRUCTURE

Three repositories (re-verified 2026-12-20):

| Repo | Default branch | Work branches | Visibility |
|---|---|---|---|
| `codepyth/WayShare-be` | `main` | `wdev` | public |
| `codepyth/WayShare-fe` | `master` | `dev`, `mateen_dev` | public |
| `codepyth/WayShare-docs` | `master` | — | **public since 2026-12-20** (documented as private — §20 Q31) |

```text
WayShare-be/
├── manage.py  requirements.txt  openapi.json  Dockerfile  compose.yaml  .env.example  .python-version
├── .github/workflows/ci.yml
├── wayshare_backend/          settings.py urls.py wsgi.py asgi.py
└── apps/
    ├── core/                  models.py (BaseModel, soft delete, UniqueReferenceMixin) · utils.py (references)
    ├── accounts/              models managers serializers views urls throttles admin · migrations 0001–0004
    └── rides/                 models.py constants.py · views.py/admin.py empty · migrations 0001–0003

WayShare-fe/
├── app/                       layout, providers, page (home), profile/, (auth)/{login,register,forgot-password,reset-password}
├── features/                  auth/ profile/ home/ — each: api/ hooks/ lib/ types/ ui/{atoms,molecules,organisms,templates}
├── components/                ui/{atoms,molecules} · shell/ · assets/svgs/
├── hooks/  lib/  contexts/    useApiForm, useFieldBinder · api client, endpoint(), form-errors, seo · modal context
├── types/api.ts               generated from the OpenAPI schema
└── proxy.ts  next.config.ts   route guard · /api rewrite

WayShare-docs/                 this specification, engineering guides, ERD, prototype, trackers
```

There is no `tests.py` in any app any more. Both code repos gitignore `/docs/` so internal
documents never reach the public repos.

---

## 6. DATABASE

**Current:** SQLite (local file, or the Docker volume `db-data`). **Target:** PostgreSQL in a
UK/EEA region — needs `psycopg` back in `requirements.txt` (§17.4 M7).

### 6.1 What exists

Re-verified 2026-12-20 on `main@c4cf9f8`; all migrations apply cleanly and
`makemigrations --check` reports no drift.

Project tables: `users`, `cities`, `pickup_points`, `route_distances`, `vehicles`, `trips`,
`bookings`, plus Django's `auth_*`, `django_session`, `django_admin_log`, `django_content_type`,
`django_migrations` and the user group/permission tables.

Migrations: `accounts` 0001 initial · 0002 timestamps · 0003 table renamed to `users` · 0004
`bio`/`avatar`; `rides` 0001 places · 0002 live-rows-only uniqueness · 0003 vehicles, trips,
bookings (2026-11-17). Every foreign key is `PROTECT`.

Constraints built in `rides.0003` (all verified by reading the migration; the cap verified by
inserting rows): `trip_cities_differ`, `trip_distance_positive`, `trip_seats_total_range` (1–8),
`trip_seats_taken_within_total`, **`trip_fare_within_cap`** —
`fare_pence × (seats_total + 1) ≤ distance_miles × mileage_rate_pence`, the integer-safe form of
the §9.1 formula (25 miles, 3 seats: 343p accepted, 344p rejected); `booking_seat_needs_seats`;
`one_open_booking_per_trip` (unique trip + user + kind while requested/accepted and not deleted);
`unique_vehicle_registration` (live rows). Indexes: `trip_search_idx` (origin, destination,
departs_at), `booking_trip_status_idx`, `booking_user_status_idx`. Table-by-table detail:
the DBML in `database/` (the built tables match it except where §6.3 notes).

### 6.2 `accounts.User` — IMPLEMENTED

`AbstractBaseUser` + `PermissionsMixin`, `USERNAME_FIELD="email"`, `REQUIRED_FIELDS=["name"]`.

| Field | Type | Phase | Notes |
|---|---|---|---|
| `id` | UUID PK, `default=uuid.uuid4`, `editable=False` | 0 | ✓ |
| `password`, `last_login` | inherited | 0 | Argon2; PBKDF2 kept only to verify old hashes (§8.3) |
| `is_superuser`, `groups`, `user_permissions` | inherited | — | ✓ |
| `email` | EmailField, unique | 0 | Lowercased in the manager |
| `name` | CharField(120) | 1 | ✓ |
| `phone` | CharField(20), blank | 1 | Spec requires **E.164**; no validator |
| `driver_enabled` | Boolean, default False | 1 | A capability, **not a role** |
| `is_adult_confirmed` | Boolean, default False | 1 | 18+ gate; must be `true` at registration |
| `phone_verified_at` | DateTime, null | 2 | One account per verified number |
| `licence_checked_at` | DateTime, null | 2 | DVLA share code |
| `id_verified_at` | DateTime, null | 5 | Document + selfie; needs a DPIA |
| `suspended_at`, `suspended_reason` | DateTime null, Text blank | 2 | Admin action |
| `deleted_at` | DateTime, null | 2 | Soft delete |
| `is_active`, `is_staff` | Boolean | — | Django convention, not in the spec table |
| `stripe_account_id` | text | 3 | **MISSING** |
| `created_at`, `updated_at` | timestamptz | 0 | **IMPLEMENTED** via `BaseModel` (`accounts.0002`) |
| `bio`, `avatar` | text (500), image | 1 | **IMPLEMENTED** (`accounts.0004`); not exposed by the API, no upload endpoint |

`UserManager.create_user(email, name, password=None, **extra)` raises `ValueError` on a missing
email, normalises and lowercases it, calls `set_password`. `create_superuser` defaults
`is_staff`, `is_superuser` and `is_adult_confirmed` to True.

### 6.3 Tables specified — build status

**Built (2026-10-31 → 2026-11-17):** `cities`, `pickup_points`, `route_distances`, `vehicles`,
`trips`, `bookings` — fields as in the DBML, with `Trip.seats_left` derived (property). Rules that
span tables live in `Trip.clean()` (pickup point in its city, vehicle owned by the driver) and
`Booking.clean()` (not your own trip); `clean()` only runs when a serializer or form calls
`full_clean()`. Gaps to close when the APIs arrive (§17.4 M3): `distance_miles` is not tied to
`route_distances`, `amount_pence` is not tied to `fare_pence × seats`, nothing links
`seats_taken` to accepted bookings.

**Not built:** everything in the table at the end of this section, plus `users.stripe_account_id`. The specification text below is unchanged.

**Phase 0 builds all of them now, later-phase columns nullable.** "Writing all the tables now
costs a day. Getting it wrong costs weeks in phase 4."

**Two structural decisions:** (1) **one account, two capabilities** — no separate driver
account; (2) **one booking table, two kinds** — `Booking.kind='seat'|'parcel'` shares the
lifecycle, parcel data in a 1:1 `ParcelDetail`. That is why phase 4 is an extension, not a
second product.

**Vehicle** — `id`, `user_id`; `make`, `model`, `colour`; `registration` *(stored normalised
uppercase no spaces, displayed with the space: `LM19 XKR`)*; `boot_size` enum
`small|medium|large`; `mot_status`, `mot_expiry`, `tax_status`, `checks_run_at` (phase 2, re-run
periodically — MOT expires); `gross_plated_weight_kg` (phase 4, to exclude O-licence vehicles).

**Trip** — `id`, `driver_id`, `vehicle_id`; `reference` (`WS-1042`, **never expose the uuid**);
`origin_city`/`origin_point`, `destination_city`/`destination_point`; `departs_at` (entered as
London local, stored as an instant); `arrives_estimate` (labelled an estimate in the UI);
`distance_miles` (drives the cap); `seats_total`, `seats_taken` (**never store `seats_left` —
derive it**); `fare_pence`; `boot_space_offered` + `parcel_fee_pence` (phase 4, but collect the
checkbox from phase 1 — saves a migration); `status`; `cancelled_at`, `cancel_reason`.

**Booking** — `id`, `trip_id`, `user_id` (passenger or sender); `reference` (`BK-2001`); `kind`;
`seats`; `amount_pence`; `status`; `requested_at`, `accepted_at`, `declined_at`; `cancelled_at`,
`cancelled_by`, `cancel_reason`; `completed_by_passenger_at`, `completed_by_driver_at` (**both
sides confirm independently**); `cash_amount_confirmed_pence` (phase 1 record, retired in phase
3); `payment_id` (phase 3).

| Table | Phase | Purpose |
|---|---|---|
| `AuditLog` | **0** | `actor_id`, action, entity, `entity_id`, before, after, `at`, `ip`. **Build first — history cannot be backfilled** |
| `Review` | 2 | `booking_id`, `author_id`, `subject_id`, rating 1–5, comment, `published_at`. One per person per booking, after completion only |
| `Report` | 2 | `reporter_id`, `subject_id`, `booking_id`, category, detail, status, `resolved_by`, `resolved_at` |
| `Declaration` | 2 | `user_id`, kind (insurance/MOT/licence/prohibited items), `text_version`, `accepted_at`, `ip`. **Store the version agreed to, not a boolean** |
| `Payment` | 3 | `booking_id`, `stripe_payment_intent`, `amount_pence`, `commission_pence`, `status`, `held_at`, `released_at`, `refunded_at` |
| `ParcelDetail` | 4 | 1:1 with a parcel booking — description, size, declared value, collection/delivery points, prohibited-items declaration, receiver name + phone, delivery PIN |
| `HandoffPhoto` | 4 | `booking_id`, `stage` (`collection|delivery`), storage key, `taken_at`, `taken_by`. **Not deletable while a dispute window is open** |
| `Dispute` | 4 | `booking_id`, `raised_by`, category, detail, evidence, outcome, `resolved_at` |
| `Message` | 5 | `booking_id`, `sender_id`, body, `sent_at`, `read_at` |

### 6.3a ERD — the complete schema (FINAL for now, approved 2026-10-25)

`E:\Life\ws\documents\database\`: `WayShare_ERD.dbml` (source — paste into dbdiagram.io),
`WayShare_ERD.drawio` (two pages, grouped grid layout; opens in draw.io, imports into Lucidchart
via File → Import), `WayShare_ERD_compressed.xml` (same diagram in draw.io's compressed format —
Lucid rejected the plain file on 2026-10-25 because it only accepts files exported by draw.io;
the sure route is open in app.diagrams.net → File → Export as → VSDX, then import that),
`WayShare_ERD_lucidchart.csv` (Lucid's ERD import — only via Shapes → Entity Relationship → Import),
`WayShare_ERD_full.pdf/.png` (all 18 tables) and `WayShare_ERD_core.pdf/.png` (the 9 tables phase
0–1 builds) — Lucidchart-style: PK/FK key column, crow's-foot ends, shared connectors with junction
dots (redrawn 2026-10-25; the .drawio keeps the earlier layout). Progress one-pager:
`documents\WayShare_Progress.pdf`. **The DBML is the source of truth for step B; regenerate the images from it if it
changes.** Choices the ERD makes beyond §6.3 (all from the step B review, 2026-10-20):

- Added tables: `cities`, `pickup_points`, `route_distances` (city pair → miles, unique pair),
  `blocks` (unique blocker/blocked pair), `email_logs` (every email, against its booking).
- `trips` adds `mileage_rate_pence` + `cap_formula_version` (D22); `bookings` adds
  `request_message`; accepting adds `booking.seats` to `seats_taken` (fixes §9.3).
- `payments.booking_id` is unique (1:1) **instead of** `bookings.payment_id` — one direction only,
  no circular foreign key.
- `parcel_details.delivery_pin_hash` — the receiver PIN is stored hashed, like a password.
- References are **random** (`WS-7KQ4MX2P` trips, `BK-3HV9TP6R` bookings): prefix + **8**
  characters from a 32-character alphabet without `0/O/1/I` (32^8 ≈ 1.1 trillion codes), stored in
  a unique `CharField(max_length=11)`, retry on a clash. Generated by `apps/core/utils.py`
  (`secrets`). **DECIDED 2026-10-25 (random), length changed 6 → 8 on 2026-10-31** (Waseem: fewer
  collisions). D19: sequential leaks volume and is guessable.
- Every table inherits `BaseModel` (`created_at`, `updated_at`, `deleted_at`) except
  `audit_logs`, which is append-only.
- **Soft delete behaviour (2026-11-03, D42):** `Model.objects` returns live rows only;
  `Model.all_objects` returns every row (admin, audits, restores). `obj.soft_delete()` /
  `obj.restore()` and `queryset.soft_delete()`; `.delete()` stays a real delete (GDPR erasure).
  Unique rules on places count **live rows only**, so a deleted city can be created again.
  `users.email` stays unique across all rows; erasure (phase 2) anonymises it. Trips and bookings
  are never deleted — they end in a status. Soft-deleted users can't log in and their sessions end.
- **Profile and preferences (2026-11-03, D43):** `users.bio` (max 500) and `users.avatar`
  (`ImageField`, random file names under `avatars/`) **built 2026-11-03**; live uploads need
  object storage (Q10). Ride preferences on `vehicles`: `smoking_allowed`, `pets_allowed`,
  `music_allowed`, `chattiness` (B5). Trips-completed is **counted, not stored**.

### 6.4 Status enums (define once in phase 0)

> "Most marketplace bugs are a status reachable in a way nobody drew."

```ts
type TripStatus = 'draft' | 'published' | 'full' | 'departed' | 'completed' | 'cancelled'
// published ↔ full (full returns to published if a passenger cancels)
// published | full → cancelled. A trip is never deleted; cancellation is a state.

type BookingStatus =
  | 'requested' | 'accepted' | 'declined' | 'expired'
  | 'cancelled_by_passenger' | 'cancelled_by_driver'
  | 'travelled'   // ONE side confirmed
  | 'completed'   // BOTH sides confirmed
  | 'disputed'    // phase 4, within the dispute window
// A timeout MUST move requested → expired, or passengers wait forever.

type ParcelStatus =        // phase 4
  | 'requested' | 'accepted' | 'collected' | 'in_transit' | 'delivered' | 'confirmed'
// collected requires a collection photo; delivered requires a delivery photo;
// confirmed requires the receiver PIN and is the ONLY transition releasing payment.
// Nothing skips a state. Every transition writes an AuditLog row.
```

### 6.5 Indexes and constraints

No index strategy appears in any spec. What is built is listed in §6.1. Still to add with their
tables: uniqueness on verified phone (phase 2); unique (`booking_id`, `author_id`) on `Review`;
`(entity, entity_id)` on `audit_logs`. Soft-delete note: related-object access (`booking.trip`)
uses Django's base manager and returns soft-deleted rows; querysets via `objects` do not.

---

## 7. API SPECIFICATION

### 7.1 Implemented

| Method | Endpoint | Purpose | Auth | Status |
|---|---|---|---|---|
| any | `/admin/` | Django admin; `User` registered with a bare `ModelAdmin` | staff session | WORKING |
| `POST` | `/api/accounts/register/` | `RegisterAPI` → `RegisterSerializer`. Body: `name`, `email`, `password`, `is_adult_confirmed`. Returns `201` with `id`, `name`, `email`. Email lowercased + duplicate check, Django password validators, 18+ must be `true` | none (`AllowAny`) | **WORKING** 2026-10-09 |
| `POST` | `/api/accounts/login/` | `LoginAPI` → `UserLoginSerializer` (`authenticate()`; rejects suspended/deleted; one generic error) → `login()`. Returns `200` `{user, csrf_token}`; sets `sessionid` (HttpOnly) + `csrftoken` cookies | none (`AllowAny`) | **WORKING** 2026-10-09 |
| `POST` | `/api/accounts/logout/` | `LogoutAPI(APIView)` → `logout()`. Returns `200` `{message}`. Needs `X-CSRFToken` header | session | **WORKING** 2026-10-09 |
| `GET` | `/api/accounts/me/` | `MeAPI(RetrieveAPIView)` → `UserSerializer` of `request.user`. Logged out → `403` `{detail}` (DRF session auth answers 403, not 401) | session | **WORKING** — verified locally 2026-12-20 |
| `POST` | `/api/accounts/change-password/` | `ChangePasswordView(GenericAPIView)` → `ChangePasswordSerializer` (`old_password` checked with `check_password`; `new_password` through Django's validators with `user=`; must differ from the old one) → `set_password` + `update_session_auth_hash` → `200 {message}` (`MessageSerializer`). Needs `X-CSRFToken`. Other devices' sessions end; this one stays | session + CSRF | **WORKING** — verified locally 2026-12-20 |
| `POST` | `/api/accounts/password-reset/` | `PasswordResetView` → `PasswordResetSerializer.save()`: emails `{FRONTEND_URL}/reset-password?uid=…&token=…` (Django `default_token_generator`, 1 h via `PASSWORD_RESET_TIMEOUT`) only to an active, not suspended, not deleted account. **Always `200` with the same message.** Throttled 5/hour **per email** (`PasswordResetThrottle`) | none | **WORKING** — verified locally 2026-12-20; console email unless Gmail is set |
| `POST` | `/api/accounts/password-reset/confirm/` | `PasswordResetConfirmView` → `PasswordResetConfirmSerializer`: decodes `uid`, `check_token`, Django validators with `user=`; bad/expired/used link → `400 {token}`, weak password → `400 {new_password}`; `200 {message}`. Link works once (token tied to the password hash); other sessions end. Throttled 10/hour per `uid` | none | **WORKING** — verified locally 2026-12-20 |
| `GET` | `/api/schema/`, `/api/docs/` | Live OpenAPI schema and Swagger UI | none | when `API_DOCS_ENABLED` (default = `DEBUG`, on in Docker) |

*Re-verified 2026-12-20* on `main@c4cf9f8` with a local run: all seven endpoints behave as above, `openapi.json` matches a fresh generation, and the frontend calls each of them (map and mismatches in §7.5).

Every API route lives under **`/api/`** (decided 2026-10-04). DRF denies by default
(`IsAuthenticated`); a public endpoint must opt out explicitly. The old scaffolding endpoint
`/apps/user_list/` was deleted 2026-10-04.

### 7.2 Planned API — NOT PROVIDED, by design

No endpoint list exists in any specification, deliberately: the Python models are the source of
truth and the OpenAPI schema is *generated* from them, then committed. The API surface is
defined by building models and serializers, not by writing an endpoint list first.

**Process requirement:** agree endpoints and shapes for a phase *before* either side starts.
Python models first, schema generated, then both sides build in parallel against it.

### 7.3 Frontend routes (from the prototype — indicative, not an API spec)

```
#/register  #/login  #/  #/trips  #/trips/:id  #/bookings  #/bookings/:ref
#/drive  #/drive/new  #/drive/vehicle  #/drive/trips/:id  #/all-trips  #/parcel
#/profile  #/logout
```

Note `#/bookings/:ref` is keyed by the **human reference**, not the uuid.

### 7.4 External APIs (planned)

| API | Phase | Purpose |
|---|---|---|
| DVLA share code | 2 | Driving licence entitlement |
| DVSA MOT History API | 2 | MOT status and history from the registration |
| DVLA developer APIs | 2 | Tax status and vehicle details |
| Stripe Connect | 3 | Onboarding, identity, hold/release, refunds, commission |
| Routing/distance | 1 | `distance_miles` — **provider not chosen, phase 1 critical path** |
| SMS | 2 | Phone verification codes — provider not chosen |
| Transactional email | 1 | 5 templates — provider not chosen |

### 7.5 Frontend callers, error shapes and mismatches (verified 2026-12-20)

The browser calls `/api/accounts/<name>` on the Next.js origin (no trailing slash); the rewrite
forwards to Django's `/api/accounts/<name>/`. Paths are type-checked against `types/api.ts` by
`endpoint()` in `features/auth/api/endpoints.ts`; responses are parsed with Zod.

| Endpoint | Frontend caller |
|---|---|
| `register/` | `authApi.register` ← `useRegisterForm` ← `/register` → `/login?reason=registered` (registration does not log in) |
| `login/` | `authApi.login` ← `useLoginForm` ← `/login`; seeds the user cache, then `safeNextPath(next)` |
| `logout/` | `authApi.logout` ← `useLogout` ← top-bar `LogoutButton`; cookies cleared locally whatever the result |
| `me/` | `authApi.me` ← `useCurrentUserQuery` ← `AccountNav`, `ProfileSummary` |
| `change-password/` | `authApi.changePassword` ← `ChangePasswordModal` ← `/profile` |
| `password-reset/` | `authApi.passwordReset` ← `/forgot-password` (same confirmation whatever the outcome) |
| `password-reset/confirm/` | `authApi.passwordResetConfirm` ← `/reset-password?uid=…&token=…` → `/login?reason=password-reset` |

**Error shapes (DRF defaults, no custom handler):** `400 {field: [msgs]}` or
`{non_field_errors: [..]}` → mapped onto inputs by `lib/form-errors.ts`, the rest becomes one form
error; `403 {"detail": "Authentication credentials were not provided."}` → session ended, login with
"Your session has ended"; `403 {"detail": "CSRF Failed: …"}`; `429 {"detail": "Request was throttled…"}`.
Network errors and 5xx → "Something went wrong. Check your connection and try again."

**Mismatches:**
1. `bio` and `avatar` exist on `User` but not in `UserSerializer`; the profile shows initials.
2. The profile shows "Mobile number — not added yet", but nothing can set `phone` (step D, `PATCH me/`).
3. Duplicate-email copy differs by letter case ("user with this email already exists." vs "An account with this email already exists.").
4. A signed-in user opening a reset link is redirected to `/` (reset is guest-only in `proxy.ts`).
5. `csrf_token` in the login response is unused; axios reads the `csrftoken` cookie.
6. Expiry is detected by matching DRF's English message on 403 (works; brittle).
7. `npm run api:types` downloads the schema from the retired Render URL (§17.4 M9). `types/api.ts` as committed matches `openapi.json` on `main`.

---

## 8. AUTHENTICATION, AUTHORIZATION & SECURITY

### 8.1 Current decision

**Session cookies**, hashed passwords, password reset. Sessions and password hashing live in
Python. The frontend uses the Next.js proxy (§4): the session cookie lives on the frontend's
origin and Next.js forwards it server-side; it does not run its own auth.

**Session settings (2026-10-16):** `SESSION_COOKIE_AGE` = 14 days, `SESSION_SAVE_EVERY_REQUEST =
True` (sliding — only inactive users expire), `HttpOnly`, `Secure` and `SameSite=Lax` in
production. Login returns `{user, csrf_token}`; writes send `X-CSRFToken`. `GET /me/` while
logged out returns **403** (DRF session auth sends no `WWW-Authenticate`, so never 401).

### 8.2 Not JWT

The original MVP brief says "JWT tokens with refresh rotation". **v1 uses session cookies** —
no tokens in client-side JavaScript, and auth lives in one place. Recorded because an assistant
reading only the brief would build JWT.

*Open:* phase 6 React Native apps call the Python API directly. Whether that needs a token
scheme alongside sessions is **NOT ADDRESSED** by any document. Not a phase 0–5 problem.

### 8.3 Implementation status

| Item | Status |
|---|---|
| Custom user model, email as username | **COMPLETE** |
| `UserManager` | **COMPLETE** |
| Password hashing | **Argon2** (`argon2-cffi`). PBKDF2 kept second only so existing hashes verify; rehashed on login |
| Register / login / logout | **COMPLETE** 2026-10-09 — §7.1 |
| Current user (`me/`) | **COMPLETE** 2026-10-20 |
| Change password, password reset | **COMPLETE** on both sides; console email (or Gmail) until a provider is chosen (Q5) |
| Session cookie configuration | 14 days, sliding, HttpOnly, Lax. `Secure` returns with production settings when deployment does (§17.4 M8) |
| 18+ enforcement | **Enforced at registration** — `is_adult_confirmed` must be `true` |
| Permissions / RBAC | `PermissionsMixin` available; no project-specific permissions defined |

### 8.4 Authorization model

**There are no roles.** One `User` with capabilities: `driver_enabled` plus an optional
`Vehicle`. "Driver", "Passenger" and "Sender" are *relationships to a booking*, not account
types. `is_staff` gates the admin console. Admin must be able to **suspend within minutes**
(phase 2).

**Contact details are revealed only on acceptance** — an authorization rule on the API
response, not a UI choice.

### 8.5 Security requirements and current posture

Consolidated here because security obligations are spread across legal, data-protection and
engineering requirements.

| Control | Requirement | Phase | Current state |
|---|---|---|---|
| **Secrets** | Environment variables from day one, never in the repo. Separate keys per environment | 0 | ✓ Read from `.env` (gitignored); no default; key rotated 2026-10-04 |
| **Debug** | `DEBUG=False` outside development; real `ALLOWED_HOSTS` | 0 | ✓ Env-driven; `DEBUG` is false unless set |
| **Password storage** | Argon2 or bcrypt, "never reversible" | 0 | ✓ Argon2 |
| **Transport** | HTTPS everywhere; `SECURE_SSL_REDIRECT`, `SECURE_HSTS_SECONDS`, `SESSION_COOKIE_SECURE`, `CSRF_COOKIE_SECURE` | 0 | ⚠ Not needed while nothing is deployed. The `if not DEBUG` block (`SECURE_PROXY_SSL_HEADER`, `SECURE_SSL_REDIRECT`, secure cookies) was removed from `main` 2026-11-09 and must return before any deployment (§17.4 M8). HSTS never set |
| **Session cookies** | `HttpOnly` (Django default), `Secure`, `SameSite=Lax`, a deliberate age | 0 | ⚠ `HttpOnly`, `Lax`, 14 days sliding; `Secure` returns with the production settings (§17.4 M8) |
| **CSRF** | Django middleware is enabled; keep it on for cookie-authenticated writes. Every frontend origin in `CSRF_TRUSTED_ORIGINS` (the proxy forwards the browser's `Origin`) | 0 | ✓ Middleware on; `CSRF_TRUSTED_ORIGINS` from env — `http://localhost:3000` in `compose.yaml` |
| **Authorization on every endpoint** | Default-deny; no endpoint exposes user data without a check | 0 | ✓ DRF default `IsAuthenticated`; open test endpoint deleted |
| **PII exposure** | Contact details only after acceptance; never leak soft-deleted or suspended users | 1 | ✓ `UserSerializer` uses an explicit field allowlist; login rejects suspended and deleted users |
| **Enumeration** | uuid PKs plus human references so sequential ids never leak volume | 0 | ⚠ `User.id` is a uuid; references not built |
| **Audit** | `AuditLog` on every transition, with actor and IP | 0 | ❌ Not built |
| **Data minimisation** | Collect only what a phase needs. ID documents and selfies deferred to phase 5 precisely to avoid holding special-category data early | 5 | ✓ By sequencing |
| **Biometric data** | Selfie matching is special category under UK GDPR — explicit consent, DPIA, short retention | 5 | Deferred |
| **Retention & deletion** | Soft delete; hard delete is a scheduled job honouring a written retention schedule; account deletion + data export routes | 2 | ⚠ `deleted_at` exists; no job, no schedule |
| **Data residency** | UK or EEA for app and database | 0 | — No hosting now (2026-12-20); choose UK/EEA regions when deployment returns |
| **Payment data** | Never touch card data — Stripe holds funds and PAN. Do not build wallets or stored balances | 3 | By design |
| **File uploads** | Handoff photos: validate type and size, store outside the web root, serve via signed URLs, and **block deletion while a dispute window is open** | 4 | Not started |
| **Rate limiting / abuse** | **NOT SPECIFIED** in any document. Needed at least on login, registration, password reset and SMS verification | 2 | ⚠ Password reset and confirm throttled per email/uid; **login and registration unthrottled** (§17.4 H3, §20 Q24) |
| **Dependency hygiene** | Curated `requirements.txt` inside the project, pinned, with an update path | 0 | ⚠ Pinned, but no update path: Django 6.1.1, DRF 3.18.1 and Next.js 16.3.8 have published advisories (§17.4 C1, H2) |
| **Error tracking** | Configured in phase 0, without logging PII or secrets | 0 | ❌ Not chosen |

**The expensive mistake to avoid:** a leaked Stripe key in git history. `.gitignore` and
environment variables were set up *before* `git init` (2026-10-04), so no secret is in history.
Keep it that way: new secrets go in `.env` and `.env.example` gets the name only.

---

## 9. BUSINESS LOGIC

### 9.1 THE COST-SHARE CAP — the most important rule in the build

UK cost-sharing relief holds only while the driver does not profit — total passenger
contributions must not exceed the running costs of that journey. **So the product must not
*let* a driver price above that.**

```
max_fare_per_seat_pence = floor( (distance_miles × 55) / (seats_total + 1) )
```

55p is HMRC's approved mileage rate for the first 10,000 miles in a tax year (25p thereafter),
the accepted proxy for full running cost. Dividing by `seats_total + 1` treats the driver as one
of the occupants, keeping total receipts **strictly below** running cost even at full capacity —
the outcome you must be able to demonstrate.

| Route | Miles | Seats | Running cost | Cap/seat | Prototype fare |
|---|---:|---:|---:|---:|---:|
| London → Manchester | 199 | 4 | £109.45 | £21.89 | £14.00 |
| London → Birmingham | 126 | 3 | £69.30 | £17.33 | £12.00 |
| Birmingham → Manchester | 88 | 2 | £48.40 | £16.13 | £9.50 |
| London → Glasgow | 412 | 4 | £226.60 | £45.32 | £26.00 |

**Requirements:**

1. Show the suggested fare and the maximum **live as the driver types**: *"Kept within a fair
   share of running costs, so your trip stays within UK cost-sharing rules."*
2. **Reject above-cap values in the form AND on the server.** A client-side-only cap is not a
   control.
3. **Store the rate and formula version per trip**, so a 2026 fare is explainable in 2028.
4. **Never use "fare", "price", "earnings" or "profit"** on the driver side in a way implying
   profit. "Cost share" and "contribution" are the correct register — a legal point as much as
   a copy one.

Reference implementation, from the prototype:

```js
const MILEAGE_RATE_PENCE = 55;
function runningCostPence(miles){ return miles * MILEAGE_RATE_PENCE; }
function capPerSeatPence(miles, seatsTotal){
  return Math.floor(runningCostPence(miles) / (seatsTotal + 1));
}
```

### 9.2 THE ONE RACE CONDITION

Two passengers requesting the last seat simultaneously must not both succeed. Check and
decrement `seats_taken` inside a **single transaction with the row locked, on the server** —
`select_for_update()` inside `transaction.atomic()`.

The prototype checks client-side because there is only one client. "This is the sort of bug
that appears once you have users and is very hard to reproduce."

### 9.3 Phase 1 workflows (end-to-end in the prototype)

**Driver.** Register (name, email, phone, 18+) → add vehicle once (make, model, colour,
registration uppercased, boot size) → post a trip. Distance comes from the route; **no distance
→ no cap → cannot post**. Above-cap fare is rejected. Trip gets `WS-nnnn`. Review inbound
requests — each shows name, trips completed, cancellation count — then accept or decline.
Accept: `seats_taken += 1`, status `accepted`, **contact details shared both ways**. Accept with
no seats left is refused ("Decline this request or cancel another"). Decline: "They have been
told. No money changed hands." Coordinate **by phone**. After the journey, confirm completion
and the cash amount. Cancelling the trip moves every `requested`/`accepted` booking to
`cancelled_by_driver`; **cancellations show on the driver's profile**.

**Passenger.** Register → browse by route and date (no other filters) → view trip details →
request a seat with an optional message; booking gets `BK-nnnn`. Copy: *"You will hear back by
email. **Nothing is agreed until they accept.**"* On acceptance the phone number is revealed.
Travel, then confirm the trip happened and enter the cash amount → `travelled`. When the driver
confirms too → `completed`. Cancelling an `accepted` booking decrements `seats_taken`.

**Dual confirmation.** `travelled` = one side confirmed; `completed` = both. Both sides record
the cash amount independently (the prototype defaults to the trip fare if the driver confirms
and none was recorded). This produces an agreed record, a dispute trail, and the data to price
phase 3. **It is NOT financial protection and the wording must never suggest it is** — in phases
1 and 2 the cash record is *evidence*, not a guarantee, and UK consumer law prohibits
overstating protection.

### 9.4 Legal rules implemented as logic

| Rule | Phase |
|---|---|
| Cost-share cap, server-enforced | 1 |
| 18+ only, enforced at registration | 1 |
| Contact details only on acceptance | 1 |
| One account per verified phone number | 2 |
| Driver declarations with the text version stored | 2 |
| No seeded or incentivised reviews; only from completed bookings, one per person | 2 |
| Total price up front including commission | 3 |
| "Payment is held securely", never "escrow" | 3 |
| Drivers set their own fare within the cap and may decline anyone (worker-status, *Uber v Aslam*) | 3 |
| Prohibited-items declaration recorded per parcel; photos undeletable during a dispute window | 4 |
| Exclude vehicles over 3,500 kg gross plated weight | 4 |

---

## 10. FEATURES

Status re-verified 2026-12-20 against both code repos.

| Feature | Phase | Status |
|---|---|---|
| Custom `User` model (UUID PK, capabilities, verification timestamps, soft delete, bio, avatar) | 0 | **COMPLETED** — `stripe_account_id` missing; phone not E.164-validated |
| `UserManager` (lowercased email, soft-delete aware) | 0 | **COMPLETED** |
| Django admin | 0/2 | **PARTIAL** — bare `ModelAdmin` for `User` (§17.4 M4); rides models not registered |
| Shared base model, soft delete, random references with retry | 0 | **COMPLETED** (`apps/core`) |
| Places: cities, pickup points, route distances | 0 | **SCHEMA ONLY** — no seed data, no API |
| Vehicles, trips (cost-share cap as a DB constraint), bookings | 0/1 | **SCHEMA ONLY** (2026-11-17) — no API, admin or screens |
| Remaining ERD tables, `AuditLog` | 0 | **NOT STARTED** |
| PostgreSQL | 0 | **REMOVED from `main`** 2026-11-09 (SQLite only) |
| Env-based settings | 0 | **COMPLETED** |
| DRF + OpenAPI contract | 0 | **COMPLETED** — CI-checked |
| CI | 0 | **BACKEND ONLY** — no frontend CI |
| Deployment | 0 | **UNKNOWN** (§15) |
| 3 environments, error tracking, seed script | 0 | **NOT STARTED** |
| `docker compose` | 0 | **DONE** 2026-11-05 (SQLite, `runserver`) |
| Design system | 0 | **PARTIAL in `WayShare-fe`** — tokens, button, fields, checkbox, panel, notice, skeleton, avatar, modal, page header; phase 1 components not yet |
| Auth: register (18+), login, logout, me, change password, password reset | 0 | **COMPLETED on both sides**; verified end to end locally 2026-12-20 |
| Profile | 1 | **READ-ONLY** — `/profile` shows name, email, phone; no edit endpoint (step D) |
| Phase 1 ride loop | 1 | **NOT STARTED** beyond the schema |
| Transactional email (5 templates), request expiry job | 1 | **NOT STARTED** (reset email only, Gmail or console) |
| Phases 2–6 | 2–6 | **NOT STARTED** |

Placeholders found in code: the frontend site description (`"WayShare"`, TODO), the default OG
image (TODO) and the home page text. `apps/rides/views.py` and both `admin.py` files are stubs.

---

## 11. CURRENT IMPLEMENTATION

Read directly from source, 2026-12-20. Frontend detail: `ARCHITECTURE.md` §4a. Local setup and conventions: `README.md`.

**`wayshare_backend/settings.py`** — `django-environ` reads `.env`. `DJANGO_SECRET_KEY` (required),
`DJANGO_DEBUG` (default false), `DJANGO_ALLOWED_HOSTS`; `DATABASES` from `DATABASE_URL`
(default SQLite, also when `DEBUG` is off); `API_DOCS_ENABLED` (default = `DEBUG`);
`INSTALLED_APPS` = contrib + `rest_framework`, `drf_spectacular`, `corsheaders`, `apps.core`,
`apps.accounts`, `apps.rides`; Argon2 first; `REST_FRAMEWORK` = session auth, `IsAuthenticated`,
throttle rates `password_reset 5/hour`, `password_reset_confirm 10/hour`; `MEDIA_ROOT` (not
served); Gmail SMTP when `EMAIL_USER` is set, else console; `CSRF_TRUSTED_ORIGINS` /
`CORS_ALLOWED_ORIGINS` from env; sessions 14 days sliding; `PASSWORD_RESET_TIMEOUT=3600`;
`FRONTEND_URL`. **Removed 2026-11-09:** WhiteNoise, `STATIC_ROOT`, `RENDER_EXTERNAL_HOSTNAME`,
"`DATABASE_URL` required when `DEBUG` is off", and the production security block. **Never
configured:** `LOGGING`, `CACHES` (throttles use per-process LocMem).

**`wayshare_backend/urls.py`** — `admin/`, `api/accounts/`, plus `api/schema/` and `api/docs/`
when `API_DOCS_ENABLED`. `apps.rides` has no URLs.

**`apps/core/`** — `BaseModel` (UUID, timestamps, `deleted_at`; `objects` live, `all_objects` all;
`soft_delete()`, `restore()`), `SoftDeleteQuerySet`/`Manager`, `UniqueReferenceMixin` (savepoint +
up to 5 retries on a reference clash); `utils.py` `generate_reference()`, `gen_trip_reference`
(`WS-`), `gen_booking_reference` (`BK-`).

**`apps/accounts/`** — `User` (§6.2) · `UserManager` · serializers `RegisterSerializer`,
`UserLoginSerializer`, `UserSerializer` (allowlist), `LoginResponseSerializer`,
`ChangePasswordSerializer`, `PasswordResetSerializer` (sends the email in `save()`, swallows and
logs mail errors), `PasswordResetConfirmSerializer`, `MessageSerializer` · views `RegisterAPI`,
`LoginAPI`, `LogoutAPI`, `MeAPI`, `ChangePasswordView`, `PasswordResetView`,
`PasswordResetConfirmView` · `throttles.py` `BodyFieldRateThrottle` (per body field, because every
request comes from the Next.js server's IP) · `admin.py` bare `ModelAdmin`.

**`apps/rides/`** — `City`, `PickupPoint`, `RouteDistance`, `Vehicle` (registration normalised in
`save()`), `Trip`, `Booking`; `constants.py` with the status enums (§6.4), `BookingKind`,
`BootSize`, `Chattiness`, `MILEAGE_RATE_PENCE=55`, `CAP_FORMULA_VERSION="2026-1"`, `MAX_SEATS=8`.

**`WayShare-fe`** — `lib/api.ts` (axios on `/api`, `X-CSRFToken` from the cookie, 120 s timeout,
`ApiError`, global "session gone" handler, Zod-validated `api.get/post`) · `lib/endpoint.ts`
(only contract paths type-check) · `features/auth` (API, TanStack Query mutations, form hooks, Zod
form schemas, UI) · `hooks/useApiForm.ts` + `lib/form-errors.ts` (DRF errors mapped onto inputs) ·
`proxy.ts` (cookie-presence route guard; guest-only pages: login, register, forgot/reset password)
· server action `clearSessionCookies` · modal context with a typed registry.

**Not implemented anywhere:** service layer, custom permission classes, signals, management
commands, background tasks, email templates, fixtures, seed scripts, tests.

---

## 12. FILES AND DOCUMENTS

### 12.1 `E:\Life\ws\documents\`

**The single home of the project documentation** (since 2026-10-19; the duplicate
`wayshare_backend\docs\` was deleted). The six specification files, plus the two files below.
Its own private repo, `github.com/codepyth/WayShare-docs`. Update these files directly.

**`wayshare-phase1-prototype.html`** — **CURRENT reference implementation.** 1,786 lines, single
file, no build step, unchanged since 2026-09-10. A complete phase-1 flow in `localStorage`:
register, login, vehicle, post trip, browse, request, accept/decline, cancel, dual confirmation
with cash record.

Take from it: the **design token block** (lines ~18–60, "UK road signage palette", light and
dark, marked *"Copy this whole block into globals.css"*); fonts **Archivo** and **IBM Plex Mono**
(plates); the **cost-share cap** and its live panel (`renderCapBox`); one JS function per future
Next.js route; every empty state, loading state and piece of copy; seed data (10 cities, named
pickup points, a 26-pair distance lookup, 6 trips).

Do **not** take: client-side seat checking (the file says so — "there is only one client"),
`localStorage` persistence, or its login, which accepts any password for a matching email.

**`WayShare_MVP final phase1.docx`** — **the product document, v1.** It started as the original MVP
brief (May 2026) and was rewritten on 2026-10-12 to match this file: rides first, the seven
phases, the cost-share cap, trust features by phase, current status, and a table of changes
from the brief (its §14). Plain English, for internal and investor readers. It keeps the
brief's commission percentages, £200 parcel value cap, prohibited items list, launch plan and
success targets, each marked *to be confirmed* (§20 Q11–Q13, Q21). Where it differs from this
file, this file wins. The original May 2026 brief is superseded; §12.2 records how it differed.

### 12.2 Where the original MVP brief differs — v1 wins

Following the brief would undo most of the project's decisions. This table exists so that
cannot happen by accident. Reasoning for each is in `DECISIONS.md`.

| Topic | Original MVP brief | **v1 (this file)** |
|---|---|---|
| Order | Parcels first | **Rides first; parcels phase 4** |
| Payments | Escrow in the MVP | **Cash phases 1–2; Stripe phase 3; never say "escrow"** |
| ID verification | In the MVP | **Phase 5, after a DPIA** |
| Messaging | In the MVP | **Phase 5; phone reveal in phase 1** |
| Auth | JWT + refresh rotation | **Session cookies in Python** |
| Mobile | React Native in the MVP | **Phase 6** |
| Rollout | Weeks 1–8, 9–16, months 4–5, 6+ | **Seven gated phases, no week numbers** |
| Phase 4 | *Adds passenger bookings* after parcels | **The exact inversion v1 corrects** |

### 12.3 Documentation and config

| File | Purpose |
|---|---|
| **In `E:\Life\ws\documents\` (private)** | |
| `PROJECT_CONTEXT.md` | This file — **primary**, self-contained, the v1 specification |
| `README.md` | Internal index: orientation, local run, the rules that do not bend, conventions |
| `REQUIREMENTS.md` | Phase checklists in copy-into-an-issue form + legal register |
| `ARCHITECTURE.md` | Diagrams, the Next.js↔Python seam, data architecture |
| `DECISIONS.md` | Decisions made · rejected approaches · open questions |
| `CHANGELOG.md` | What changed and when |
| **In the backend repo (public)** | |
| `README.md` | Public, portfolio-facing — contains nothing confidential |
| `.gitignore` | Written **before** `git init` so secrets and the SQLite file never entered history |
| `requirements.txt` | Direct dependencies, pinned |
| `openapi.json` | The API contract, generated by `manage.py spectacular`, committed. CI fails if stale |
| `Dockerfile`, `compose.yaml` | Local run with Docker (`build.sh` was removed 2026-11-09) |
| `.python-version` | Python 3.14 for GitHub Actions |
| `.github/workflows/ci.yml` | CI on every push to `main`/`wdev` and every PR |
| `.env.example` | Variable names and placeholders. The real `.env` is local and gitignored |

---

## 13. ENVIRONMENT & CONFIGURATION

| Item | Value |
|---|---|
| OS | Windows 10 Pro 10.0.19045 (developer machine); Docker since 2026-11-09 |
| Python | 3.14.7 |
| Virtualenv | `E:\Life\ws\start\myenv` |
| Project root | `E:\Life\ws\start\wayshare_backend` |
| Settings module | `wayshare_backend.settings` |
| Dev server | `python manage.py runserver` → `http://127.0.0.1:8000/` |
| Admin account | Create with `docker compose exec api python manage.py createsuperuser` — credentials never stored here |

### Environment variables

Read by `django-environ` from `.env` in the project root (gitignored). A local `.env` exists
with a freshly generated key. `.env.example` is the template. **Values are never stored here.**

| Variable | Purpose | Phase |
|---|---|---|
| `DJANGO_SECRET_KEY` | Signing key — **in use, required** | 0 |
| `DJANGO_DEBUG` | Debug toggle per environment — **in use** | 0 |
| `DJANGO_ALLOWED_HOSTS` | Host allowlist — **in use** | 0 |
| `DATABASE_URL` | Database URL; default SQLite file; Docker sets `sqlite:////app/data/db.sqlite3` | 0 |
| `API_DOCS_ENABLED` | Swagger at `/api/docs/` — default = `DJANGO_DEBUG` | 0 |
| `CSRF_TRUSTED_ORIGINS` | Every frontend origin, comma-separated, no trailing slash — `http://localhost:3000` + production URL | 0 |
| `CORS_ALLOWED_ORIGINS` | Only needed if a browser calls the API directly; unused with the proxy | 0 |
| `FRONTEND_URL` | Base of password-reset links; default `http://localhost:3000` | 0 |
| `EMAIL_USER`, `EMAIL_PASSWORD` | Gmail SMTP (App Password); console backend when empty | 1 |
| Frontend: `NEXT_PUBLIC_SITE_ENV`, `NEXT_PUBLIC_SITE_URL`, `API_ORIGIN` | Indexing, canonical URL, Django origin for the `/api` rewrite (server only) | 0 |
| Error tracking DSN | Error reporting | 0 |
| Email provider key | Transactional email | 1 |
| Routing/distance API key | `distance_miles` | 1 |
| SMS provider credentials | Phone verification | 2 |
| DVLA / DVSA credentials | Licence, MOT, tax checks | 2 |
| `STRIPE_SECRET_KEY` + webhook secret | Payments | 3 |
| Object storage credentials | Handoff photos | 4 |

**Environments:** local only — Docker (`compose.yaml` values) or a `.env` for running without Docker. No server environment since 2026-12-20 (§15).

---

## 14. DEPENDENCIES

Installed: see §3. **Needed and not yet installed:**

**Python** — a background job runner · Stripe SDK (phase 3) · email and SMS SDKs · dev
tooling (linter, test runner) when wanted.

**JavaScript** — Next.js, React, `openapi-typescript`, and a mocking tool (Prism or MSW) to
serve responses straight from `openapi.json` so the frontend never waits for a real endpoint.
These belong to the separate frontend repo.

`requirements.txt` lives in the project, direct dependencies only. Split dev/prod when dev
tooling arrives. The old flat `pip freeze` at `E:\Life\ws\start\requirements.txt` is unused.

---

## 15. DEPLOYMENT

**DECIDED 2026-12-20: no deployment for now; Docker is the way the project runs.** The Render
service and Neon database were stopped and detached by the user (they were live from 2026-10-15
until then; D39 retired). The backend's production files had already been removed from `main` on
2026-11-09 (`e6b344d`): `build.sh`, `gunicorn`, `whitenoise`, `psycopg[binary]`,
`RENDER_EXTERNAL_HOSTNAME`, `STATIC_ROOT` + WhiteNoise storage, the rule that `DATABASE_URL` is
required when `DEBUG` is off, and the production security block.

| Item | Status |
|---|---|
| Backend | `docker compose up --build` → `migrate` + `runserver` on :8000; SQLite in volume `db-data`, uploads in `media`; values in `compose.yaml` are local-only |
| Frontend | `npm run dev` on :3000 with `API_ORIGIN=http://127.0.0.1:8000` (or `http://host.docker.internal:8000` from a container). Its code still defaults to the retired Render URL — §17.4 M9 |
| Admin user | `docker compose exec api python manage.py createsuperuser` |
| Reset data | `docker compose down -v` |
| CI | GitHub Actions `ci.yml` (backend) — check, missing migrations, `openapi.json` up to date. Frontend: none |
| Branching | Backend `wdev` → `main`; frontend `mateen_dev` → `dev` → `master` |
| Hosting, domain, staging/production, error tracking | **NONE for now** — to be decided when deployment returns (Q1, Q20, Q6) |

**When deployment returns** (suggestion, not scheduled): env-gated production settings
(`SECURE_*` block, secure cookies, HSTS with a real domain, `STATIC_ROOT` + WhiteNoise,
`DATABASE_URL` required), a production command in the image (`gunicorn`), and Postgres
(`psycopg`) in a UK/EEA region — §17.4 M8.

**Phase 0 done-when** (spec, unchanged): an empty app deployed at the real domain on UK/EEA
infrastructure, where a user can register and log in.

---

## 16. TESTING

Re-verified 2026-12-20: **no automated tests in either repo.** Backend `manage.py test` runs 0
tests (no `tests.py` remains). Frontend: Vitest and its tests were removed on 2026-10-20; there is
no CI workflow. `npm run build`, `typecheck` and `lint` pass (typecheck needs `next typegen` or a
build first on a fresh clone).

**What will matter most** (derived, not from the spec): the cost-share cap and its server-side
rejection, because it is a legal control · the seat race under concurrency (needs Postgres —
SQLite ignores `select_for_update()`) · which booking transitions are *illegal* · the
`requested` → `expired` job · soft-deleted and suspended users never leaking into responses ·
contact details never appearing before acceptance · the auth endpoints, including the
enumeration-safe reset.

**Process gate (CONFIRMED):** nobody merges a phase's last piece without walking the whole flow
together on staging, as a passenger and as a driver. Every phase is defined by a flow
completing, not by endpoints existing, and flows break at the joins between two people's work.

---

## 17. KNOWN BUGS & ISSUES

Verified 2026-10-04, after phase 0 step 1. Split into two groups, because they need different responses.

### 17.1 Real issues — these persist past the scaffolding

| # | Issue | Description | Status | Fix |
|---|---|---|---|---|
| 1 | **Secret key in source** | `SECRET_KEY = 'django-insecure-…'` literal in `settings.py` | **FIXED 2026-10-04** | Read from `DJANGO_SECRET_KEY`; old key discarded; done before `git init` |
| 2 | **`DEBUG=True`, `ALLOWED_HOSTS=[]`** | `startproject` defaults never replaced | **FIXED 2026-10-04** | Env-driven per environment |
| 3 | **No HTTPS or cookie hardening** | No `SECURE_SSL_REDIRECT`, `SECURE_HSTS_SECONDS`, `SESSION_COOKIE_SECURE`, `CSRF_COOKIE_SECURE` | **REMOVED 2026-11-09** (fixed 2026-10-14) — not needed while nothing is deployed | Restore before any deployment — §17.4 M8 |
| 4 | **No version control** | `git rev-parse` → "not a git repository". No history, branches, PRs or CI | **FIXED 2026-10-04** | Local git initialised after env vars; public GitHub repo since 2026-10-07 |
| 5 | **No `AuditLog`** | Phase 0 requires a row on every state transition | **OPEN — blocking** | Build with the schema. **History cannot be backfilled** |
| 6 | **SQLite, not Postgres** | Contradicts the target architecture | **OPEN** — Neon retired; `main` is SQLite-only | Postgres service in `docker compose`; author the remaining models against Postgres (§17.4 M7) |
| 7 | **DRF installed but not wired** | Importable, absent from `INSTALLED_APPS`; no serializers or routers | **FIXED 2026-10-04** | In `INSTALLED_APPS` with `drf-spectacular` |
| 8 | **Password hashing not per spec** | Spec says Argon2 or bcrypt; Django default is PBKDF2 | **FIXED 2026-10-04** | Argon2 first in `PASSWORD_HASHERS` |
| 9 | **`apps/` has no `__init__.py`** | Resolves only as an implicit namespace package | **FIXED 2026-10-04** | File added |
| 10 | **`requirements.txt` outside the project** | Flat `pip freeze` at `E:\Life\ws\start\` | **FIXED 2026-10-04** | Curated, pinned file in the project |
| 11 | **Settings docstring says "Django 5.0"** | Actual version is 6.1.1 | **FIXED 2026-10-04** | Settings rewritten |

### 17.2 Scaffolding — superseded by the phase 0 build, not worth fixing in place

Everything in `apps/accounts/` is throwaway. These are recorded so nothing is carried forward
by accident, **not** as a work queue.

| Observation | Why it does not need fixing now |
|---|---|
| `GET /apps/user_list/` returned every user with no authentication | **Deleted 2026-10-04** |
| `User` lacks `stripe_account_id` (`created_at`/`updated_at` now come from `BaseModel`) | The phase 0 schema pass rewrites `User` anyway |
| `is_adult_confirmed` exists but nothing sets or checks it | **Done 2026-10-09** — registration requires it to be `true` |
| `phone` is a plain `CharField(20)` with no E.164 validation | Add the validator with the real model; matters for phase 2 uniqueness-per-number |
| URL prefix was `apps/` | **Decided: `/api/`** — the `apps/` include was removed 2026-10-04 |
| `admin.py` registers `User` with a bare `ModelAdmin` | The phase 2 admin console needs `list_display`, filters, search and readonly fields regardless |

**What the scaffolding did get right, and should be kept:** the two structural decisions —
**one account with capabilities** (`driver_enabled`, not a role enum) and a **UUID primary
key** — plus `en-gb` / `Europe/London` / `USE_TZ=True`. The v1 `User` field list in §6.2 is
a good starting point for the real model.

### 17.3 Mistakes made — do not repeat

Each was caught in review, by the frontend developer, or in production. **Read before writing
an endpoint or touching settings.**

| Mistake | How it showed | Rule from now on |
|---|---|---|
| No profile photo in the schema, and `deleted_at` added without the behaviour (no manager, unique rules blocking re-creation) | Waseem's review, 2026-11-02 | Review each table against what a real product of this kind needs, not only the spec; raise trust features (photo, bio) as questions. A column is not a feature until queries, uniqueness and auth respect it |
| Configured cookies and CORS for direct browser→API calls (`SameSite=None`) without asking how the frontend calls the API | Frontend notes, 2026-10-16: it uses a Next.js proxy | **Confirm the frontend's call path first.** Proxy → `SameSite=Lax`, no CORS, frontend origins in `CSRF_TRUSTED_ORIGINS` |
| Frontend origin missing from `CSRF_TRUSTED_ORIGINS` | Logout → 403 "Origin checking failed" through the proxy | Every frontend origin (local + production) goes in `CSRF_TRUSTED_ORIGINS` on **every** environment |
| `openapi.json` documented register as 200 and login as its *input* serializer | Frontend's generated types were wrong | drf-spectacular infers the response from `serializer_class`. When the response differs or the status isn't 200, add `@extend_schema(responses=...)`. **Check documented codes after every endpoint** — the frontend builds its types from them |
| No `GET /me/`; session age left implicit and fixed | Frontend couldn't validate a session; active users logged out after 14 days | An auth API is at least register + login + logout + me. Set `SESSION_COOKIE_AGE` and `SESSION_SAVE_EVERY_REQUEST` deliberately |
| `UserSerializer` with `fields = '__all__'` | Login returned the password hash | **Allowlist** fields in every response serializer; never `'__all__'` or `exclude` |
| Logout as `GET`; logout returning `204` with a body; a trailing comma making the response a tuple | Review, 2026-10-09 | State changes are `POST`. `204` has no body — use `200` for a message. Read what `Response(...)` actually serialises |
| Positional arguments to `create_user(email, name, password)` in the wrong order | Review — would have created users with name and email swapped, silently | Call managers with **keyword** arguments |
| `docs/` pushed to the public repo | Business spec public for 3 days (2026-10-04 → 07); repo deleted and recreated | Project docs live **outside** the backend repo, in `E:\Life\ws\documents\` (private `WayShare-docs`); `/docs/` stays gitignored as a safety net |
| Frontend fixes committed to `wdev` but never merged to `main`, so Render never deployed them — while the docs said "working" | Found 2026-10-20 by checking the live server (`/me/` 404, old schema, `SameSite=None`) | **Done = live.** After merging to `main`, check the live URL (new endpoint answers, `/api/schema/` shows the change) before calling anything finished or telling the frontend |
| Docs not updated after the deployment and frontend fixes; `E:\Life\ws\documents\` not synced | Found 2026-10-19 | After every change, update `E:\Life\ws\documents\` (§23 rule 17). Two copies drift — keep one (done 2026-10-19) |
| Email settings: `env.get(...)` (no such method in django-environ), `EMAIL_PASS` read while `.env` had `EMAIL_PASSWORD`, `.env` lines written `KEY = value`, backend left on console | Django crashed on start; once fixed, environ rejected the spaced lines and printed the values as warnings | `env("NAME", default="")`; same names in `.env` and settings; `.env` lines are `KEY=value` with no spaces; check `EMAIL_BACKEND` |

### 17.4 Review findings — 2026-12-20

From a full read of `WayShare-be@c4cf9f8` and `WayShare-fe@1dd5db3`, `npm audit`, `pip-audit`, and a
local run of both apps. "Verified" = reproduced. Updated the same day for the decision to run on Docker only (§15).

| # | Priority | Finding | Where | Fix |
|---|---|---|---|---|
| C1 | **Critical** | Next.js 16.3.8 has critical advisories: GHSA-2464-fhr4-w9xw (unauthenticated RCE in the Image Optimization API with SVG), GHSA-p3m5-59mp-jv5r (DoS with Server Actions — the app has one), GHSA-673q-mjm6-r5xr (`use cache`, unused). Nothing is deployed now, so nothing is exposed today; it matters the moment the frontend is reachable, and the fix is cheap | `WayShare-fe/package.json` (exact pin) | Upgrade `next` + `eslint-config-next` to ≥ 16.5.3 |
| H2 | High | Django 6.1.1: CVEs fixed in 6.1.2–6.1.4, incl. CVE-2026-132092 (SQL injection in `range`/`in` lookups); many others are GIS/cache/admin and do not apply. DRF 3.18.1: CVE-2026-114136 (unauthenticated memory exhaustion), CVE-2026-114138 (Accept-header DoS) | `requirements.txt` | `Django==6.1.4`, `djangorestframework==3.18.2` |
| H3 | High | No throttling on login or registration; throttle state in per-process LocMem | `LoginAPI`, `RegisterAPI`, settings | Per-email login throttle, per-client limit using the real IP forwarded by the Next.js server, shared cache |
| H4 | High | No automated tests anywhere; no frontend CI | both repos | Backend API + constraint tests in CI; frontend CI (typecheck, lint, build) and a Playwright smoke test |
| M1 | Medium | **Open redirect (verified):** `/login?next=%2F%09%2Fexample.org%2F` passes `safeNextPath`; the URL parser strips the tab, Next treats `//example.org/` as external, and the user lands there after a real login | `WayShare-fe/features/auth/lib/paths.ts` | Resolve with `new URL(next, location.origin)` and accept same-origin only |
| M2 | Medium | Suspended users keep existing sessions — only login checks `suspended_at` | `UserLoginSerializer`, `UserManager` | Auth backend that rejects suspended users, or delete sessions on suspend |
| M3 | Medium | Rides schema gaps: `distance_miles` (drives the legal cap) not tied to `route_distances`; `amount_pence` not tied to fare × seats; `seats_taken` not linked to bookings; `clean()` rules not enforced on save; no `AuditLog` (D16) | `apps/rides/models.py` | Service layer: derive distance, compute amounts, lock on accept, `full_clean()`, audit rows. Build `AuditLog` first |
| M4 | Medium | Bare `ModelAdmin` for `User` saves a typed password unhashed and hides soft-deleted users | `apps/accounts/admin.py` | Subclass `django.contrib.auth.admin.UserAdmin`; `get_queryset` via `all_objects` |
| M5 | Medium | These docs had drifted from the code since 2026-11-03 | `WayShare-docs` | Updated 2026-12-20; update with every merge (rule 17) |
| M6 | Medium | No `LOGGING`, no error tracking — the swallowed reset-mail error reaches stderr only | `settings.py` | JSON logging to stdout + a provider (Q6) |
| M7 | Medium | SQLite only, against D37; seat locking needs Postgres | `settings.py`, `compose.yaml` | Postgres service in compose and CI |
| M8 | Medium | No production configuration: the production files were removed 2026-11-09 and the Dockerfile runs `runserver`. Not a risk while nothing is deployed (§15); a blocker for any future deployment | `WayShare-be` commit `e6b344d` | Before deploying: env-gated production settings, `gunicorn` command, Postgres |
| M9 | Medium | The frontend still points at the retired Render backend: `API_ORIGIN` defaults to `https://wayshare-be.onrender.com` (`next.config.ts`, `.env.example`), `npm run api:types` downloads its schema, and the README links its docs. A fresh setup without an override calls a dead URL | `WayShare-fe` | Default `API_ORIGIN` to `http://127.0.0.1:8000`; generate types from the backend repo's `openapi.json`; update the README |
| L1 | Low | Unauthenticated = 403; the frontend detects expiry by DRF's English message | `lib/api.ts` | Optional: `authenticate_header()` so DRF sends 401 |
| L2 | Low | Duplicate-email copy differs by letter case; a concurrent duplicate register can 500 | `RegisterSerializer` | One message; catch `IntegrityError` |
| L3 | Low | Signed-in user opening a reset link is redirected to `/` | `features/auth/lib/session.ts` | Allow `/reset-password` when signed in |
| L5 | Low | Reset throttle per email lets anyone block one user's resets for an hour | `throttles.py` | Add a per-client limit; keep per-email |
| L4 | Low | The 120 s request timeout and "server may be starting up" notice exist for Render cold starts, which no longer apply | `lib/timeouts.ts`, `slow-request-notice.tsx` | Shorten when convenient |
| L6 | Low | No `error.tsx`/`not-found.tsx`/`loading.tsx`; placeholder site description and OG image; `zod` 4.6.5 advisory (fix 4.6.6) | `WayShare-fe` | Small follow-ups |

Frontend ↔ backend mismatches: profile shows a phone field with no endpoint to set it (step D);
`bio`/`avatar` not in the API; see §7.5. No secrets were found in either code repo's
history.

---

## 18. IMPORTANT DECISIONS

Full log with reasoning in `DECISIONS.md`. The ones that constrain everything else:

| Decision | Status | Why |
|---|---|---|
| **Rides before parcels** | CURRENT — **a reversal** | *The original brief put parcels first.* Inverted once cash was chosen for the first live version: the parcel trust model *is* held payment, which arrives in phase 3 |
| **Cash phases 1–2, payments phase 3** | CURRENT | The platform stays a noticeboard plus a record, not a payment institution. Phases 1–2 earn nothing by design |
| **Phase 2 is the public launch gate** | CURRENT | Opening to strangers without verification, reporting and terms is the first-time-founder mistake |
| **Django + DRF**, not FastAPI | **IMPLEMENTED** | The reason is phase 2: Django admin gives the admin console almost free, and that is a real line item on the launch gate |
| **PostgreSQL**, UK/EEA | **NOT IN USE** — Neon retired 2026-12-20; SQLite in Docker for now | Postgres service in docker compose next (§17.4 M7) |
| **Render + Neon** for hosting and database; GitHub Actions for CI | **RETIRED 2026-12-20** (Render/Neon); CI stays | User stopped the deployment; Docker is the setup, no deployment for now (§15) |
| **Session cookies**, not JWT | CURRENT | Sessions and hashing live in Python; do not implement auth twice |
| **Argon2 password hashing** | **IMPLEMENTED** | Spec requirement; PBKDF2 kept only to verify old hashes |
| **All API routes under `/api/`** | **IMPLEMENTED** | Conventional; keeps the package name out of the URL space |
| **One account with capabilities** | **IMPLEMENTED** | A role model changed after launch rewrites every query, screen and permission check — the #1 way time gets wasted |
| **One `Booking` table with `kind`** | CURRENT | Makes phase 4 an extension, not a second product |
| **Whole schema in phase 0** | CURRENT — **not implemented** | A day now; weeks in phase 4 otherwise |
| **`AuditLog` from phase 0** | CURRENT — **not implemented** | Cannot be backfilled |
| **Integer pence** | CURRENT | Floats lose pennies; pennies become phase 3 reconciliation failures |
| **`timestamptz` UTC, rendered `Europe/London`** | PARTIAL ✓ | 09:00 must read 09:00 across both clock changes |
| **uuid PKs + human references** | PARTIAL | Sequential ids leak volume; uuids are unusable over the phone |
| **Soft delete** | FIELD DONE | Needed for disputes and rights requests |
| **Python owns every business rule** | CURRENT | Two copies of a rule become two different rules; only one is enforceable |
| **OpenAPI generated from Python, committed** | **IMPLEMENTED** — CI fails if stale | A contract change becomes a PR diff, not a runtime surprise |
| **Backend in its own public repo; frontend in a separate repo** | CONFIRMED 2026-10-07 | Different developers, different repos; `openapi.json` is the contract between them |
| **Project docs outside the backend repo** — `E:\Life\ws\documents\`, private `WayShare-docs` | CONFIRMED 2026-10-19 | The backend repo is public; the spec holds the business plan. One copy, so nothing drifts |
| **Cost-share cap, client and server** | CURRENT — **not implemented** | A client-side-only cap is not a control |
| **18+ only** | ENFORCED at registration | Removes a tier of OSA children's-risk duties |
| **WCAG 2.2 AA from the first component** | CURRENT | Equality Act 2010 makes AA defensible; retrofitting is expensive |
| **One corridor at launch** | CURRENT | Launched broadly, a marketplace has density nowhere |
| **No week-number estimates** | CURRENT | An invented estimate becomes fiction to feel behind against |
| **Next.js as a thin proxy** (phases 1–5) | **CONFIRMED 2026-10-16** by the frontend | No CORS, first-party `Lax` cookie, no tokens in client JS; frontend origins in `CSRF_TRUSTED_ORIGINS` |
| **Sessions: 14 days, sliding** | **IMPLEMENTED** 2026-10-16 | Active users stay logged in; deleting a session revokes access immediately (phase 2 "suspend within minutes") |
| **These files are the v1 specification** | CONFIRMED 2026-10-04 | Final and complete. The product .docx was rewritten to match on 2026-10-12 (§12.1) |
| **Waseem is the backend developer** (Django + DRF) | CONFIRMED 2026-10-07 | Answers Q16 |
| **Phase 0: foundations before the schema** | CONFIRMED 2026-10-04 | Migrations get written against Postgres, not rewritten |

---

## 19. REJECTED APPROACHES

**Do not re-propose these.** Reasoning in `DECISIONS.md`.

Parcels in phase 1 · separate driver accounts or a `role` enum · a separate parcel
product/table · floating-point money · JWT with refresh rotation · wallets, stored balances or
credits · the word "escrow" · seeded, in-house or incentivised reviews · ID document + selfie
verification in the MVP · in-app messaging in phase 1 · live GPS tracking · a client-side-only
fare cap · business logic in the Next.js layer · hand-written TypeScript
types on the frontend · week-number estimates · marketing before phase 2 completes · launching
on multiple corridors · retrofitting accessibility · designing screens for features two phases
away · operating as a sole trader · cross-border trips and parcels · automated fraud detection
· own insurance products · subscriptions and premium tiers · promo codes and referral credit ·
priority listing · multi-language support.

---

## 20. OPEN QUESTIONS

### Blocking phase 0

| # | Question |
|---|---|
| Q1 | **Hosting and regions** — Render + Neon retired 2026-12-20; choose a UK/EEA host when deployment returns |
| Q4 | **Background job runner** — Celery + Redis, or lighter. Needed from phase 1 |
| Q5 | **Transactional email provider** |
| Q6 | **Error tracking provider** |
| Q7 | **Routing/distance API provider** — phase 1 critical path, because it feeds the cap |

### Later phases

| # | Question |
|---|---|
| Q9 | SMS provider (phase 2) |
| Q10 | Object storage provider (phase 4) |
| Q11 | **Commission percentages** — only the original brief gives figures (10–12% rides, 12–15% parcels); not confirmed for v1 |
| Q12 | **Per-parcel value cap** — the original brief said £200; v1 says only "a value cap, stated in the terms" |
| Q13 | Prohibited items list — needs review and legal sign-off |
| Q14 | Cancellation and refund policy — must exist in writing before being implemented as refunds |
| Q15 | Request-expiry timeout duration |

### Project and process

| # | Question |
|---|---|
| Q20 | Domain name |
| Q21 | Are the original brief's launch strategy and success metrics still current? (community channels, no paid ads, first 50 transactions fee-free; 50 transactions in 8 weeks, >4.2 rating, 30% driver repeat, zero unresolved disputes at 30 days, 10 testimonials) |

### Raised by the 2026-12-20 review

| # | Question |
|---|---|
| Q29 | Does D34 ("`apps/accounts` is throwaway scaffolding") still stand, now that the auth API and soft-delete model are built on it? |
| Q31 | `WayShare-docs` was made public on 2026-12-20. It holds the business specification that §17.3 says must stay private. Keep it public? |
| Q33 | Move local development and CI to Postgres now (D37), before the booking logic? |
| Q34 | Fix the §17.4 Critical/High items before continuing the step order, or in parallel? |

*Answered 2026-12-20:* the Render + Neon deployment is stopped and detached; no deployment for now, Docker is the setup (§15, D39).

### Answered

Q2 (2026-10-16) **Next.js thin proxy**: the browser calls the frontend's origin, which forwards `/api/*` to Django; cookies first-party, CORS unused, frontend origins in `CSRF_TRUSTED_ORIGINS` · Q3 backend in its own public repo, frontend in a separate repo · Q8 Argon2 · Q16 Waseem builds
the backend (Django + DRF) · Q17 foundations before the schema · Q18 the frontend has its own
developer and repo · Q19 `/api/`.

### Not addressed by any document

Q23 index strategy, constraints and field lengths for unbuilt tables · Q24 **rate limiting and
abuse prevention** (login, registration, password reset, SMS) · Q25 API error-response
conventions · Q26 data retention durations (the requirement is stated, the values are not) ·
Q27 how phase 6 React Native apps authenticate against a session-cookie API · Q28 whether the
company/legal steps have started (Companies House, ICO fee, solicitor, broker, accountant).

---

## 21. CURRENT TASK

**Objective:** complete phase 0 so phase 1 can be built without rework.

**Done (as of 2026-12-20):** settings from env · DRF + OpenAPI contract with CI · Argon2 · full
auth API (register with 18+, login, logout, me, change password, password reset) **and** its
frontend · shared base model with soft delete and random references · places, vehicles, trips and
bookings schema with the cost-share cap as a database constraint (2026-11-17) · Docker for local
work · frontend design tokens and core components.

**Remaining for phase 0:** `AuditLog` and the other ERD tables · Postgres in Docker · tests ·
error tracking · seed script · the company/ICO steps. Deployment, environments and the domain are
deferred by decision (§15). Build order on both sides: `changes-fe/NEXT_STEPS.md` (step A
done; B partly done — schema built, `AuditLog` and design-system components not).

**Blockers:** none technical.

---

## 22. NEXT STEPS

> Suggestions from the 2026-12-20 review and the phase 0 checklist — **not instructions the user
> has given.** Effort: S < 1 day, M 1–3 days, L > 3 days. No rewrites: the auth stack, the
> contract workflow and the schema are sound.

**1. Critical fixes**
1. Upgrade Next.js to ≥ 16.5.3 (C1) — S.
2. Upgrade Django 6.1.4 and DRF 3.18.2 (H2) — S.
3. Point the frontend at the local backend by default and generate types from the repo's `openapi.json` (M9) — S.

**2. Security**
4. Production settings and a production command — only when deployment returns (M8).
5. Fix the open redirect in `safeNextPath` (M1) — S.
6. Throttle login and registration with a shared cache (H3) — M.
7. End suspended users' sessions (M2); proper `UserAdmin` (M4) — S.
8. Dependabot/Renovate on both code repos — S.

**3. Tests and CI**
9. Frontend CI: `next typegen`, typecheck, lint, format, build — S.
10. Backend API tests for the auth endpoints and model tests for every rides constraint, in CI — M.
11. Playwright smoke test of register → login → profile → logout — S.

**4. Database and architecture**
12. Postgres in `docker compose` and CI before more migrations (M7, D37) — M.
13. `AuditLog` + `record_transition()` (D16), then the remaining ERD tables, later-phase columns nullable — M.
14. Service layer for trips and bookings: distance from `route_distances`, server-computed amounts, `select_for_update()` on accept, `full_clean()` (M3) — M.
15. `LOGGING` (M6); an error tracker when deployment returns (Q6) — S.

**5. Product steps (in `changes-fe/NEXT_STEPS.md` order)**
16. Step B frontend: phase 1 design-system components. Step C: seed data (environments deferred).
17. Step D: `PATCH /api/accounts/me/` (name, E.164 phone) and profile edit.
18. Steps E–K: vehicles, trips with the server-side cap, browse and request, accept/decline with
    contact reveal, cancel, dual completion, emails and the expiry job.

**6. Frontend polish:** `error.tsx`/`not-found.tsx`/`loading.tsx`, reset link while signed in (L3),
final site description and OG image.

**Performance** is not a phase 0–5 concern; when list endpoints arrive use `select_related`,
pagination and the existing `trip_search_idx`.

**Business (unchanged):** book the solicitor and insurance broker while phase 1 is built;
accountant before phase 3; solicitor + broker before phase 4.

**Suggested order:** 1 → 2 → 3 → 5 → 9 → 10 → 6 → 7 → 12 → 13 → 14 → product steps; 4 when deployment returns.

---

## 23. DEVELOPMENT RULES FOR FUTURE AI ASSISTANCE

1. **This file is the primary source of context.** It beats the other five Markdown files; fix
   any disagreement rather than working around it.
2. **Specification hierarchy:** this file is the v1 specification and is final → the phase-1
   prototype is the reference implementation for screens, copy and the cap → the product
   document (`WayShare_MVP final phase1.docx`) is a plain-English summary of this file. The original
   May 2026 brief is superseded; §12.2 lists where it differed.
3. **Read the existing implementation before changing it.** The `User` model is scaffolding
   (§17.2), but its structure is right and the auth endpoints are built on it; the phase 0
   schema pass finalises it (§6.2 lists the missing fields).
4. **Do not rewrite working code unnecessarily**, and prefer incremental changes.
5. **Check §19 before proposing anything** — many plausible suggestions are already ruled out.
6. **Do not change confirmed decisions** (§18) without discussing the consequences.
7. **Do not assume missing requirements.** §20 lists what is undecided; mark new gaps the same
   way rather than filling them.
8. **Ask only when the missing information materially changes the work.** Make routine judgment
   calls.
9. **Respect phase boundaries.** If it is not in the current phase's in-scope list, it does not
   get built and it does not get a screen — the single biggest stated source of half-finished
   features.
10. **Python owns every business rule.** Never let the cost-share cap, seat availability or a
    state transition be decided in the frontend.
11. **Hold the non-negotiables:** integer pence · `timestamptz` UTC · uuid PK + human reference
    · soft delete · `AuditLog` on every transition · server-side validation · one account with
    capabilities · one `Booking` table with `kind`.
12. **Treat §8.5 as a checklist on every change.** Several legal obligations are implemented as
    validation, and several security controls are still missing.
13. **Explain what changed and why**, and identify affected files before significant changes.
14. **Surface conflicts rather than silently resolving them** — §8.2, §12.2 and §17 are the
    model.
15. **Never put secrets in this file, the repo, or any generated document.**
16. **Keep this file current** and append to the Context Update Log below.
17. **After every change, update the files in `E:\Life\ws\documents\`** (the only copy).
    Read §17.3 before writing an endpoint or touching settings.

---

## CONTEXT UPDATE LOG

### 2026-12-20 — Full code review; implementation sections re-verified

**Change:** §3, §5, §6.1–6.3, §6.5, §10, §11, §13, §15, §16, §21 and §22 rewritten from the
code (`WayShare-be@c4cf9f8`, `WayShare-fe@1dd5db3`); §8.5 posture corrected; §17.4 review findings
and §20 Q29–Q34 added; §7.5 frontend callers and mismatches. Same day: the user stopped and
detached the Render + Neon deployment — §15 rewritten for Docker only, D39 retired, Q30/Q32
dropped, deployment findings downgraded (§17.4 M8, M9).

**Previous:** implementation sections dated 2026-10-19; they described Render + Neon + Gunicorn
as live, Docker as not started, the rides tables as not created and the frontend as out of
scope.

**Reason:** onboarding review requested by the user. Findings: dependency advisories (Next.js critical; Django and DRF), no tests, no
login throttling, a verified open redirect on the login page.


### 2026-11-03 (later) — Profile photo and bio on User; Docker next

**Change:** `User.avatar` (`ImageField`, blank, stored as `avatars/<random>.<ext>`) and
`User.bio` (max 500) added — migration `accounts.0004_user_profile`. Pillow 13.0.0 added to
`requirements.txt`; `MEDIA_URL`/`MEDIA_ROOT` set (local disk; `/media/` already gitignored). No
upload endpoint yet. Tracker: freeze pane removed, rows B4a, B4b, 0.4 Dockerize (Next) added.

**Previous:** avatar was only in the ERD, planned for B6 — the request had been made, so that was
a miss. Neon dev branch planned for local Postgres.

**Reason:** Waseem asked for the photo field. Waseem chose to Dockerize next; docker compose with
Postgres replaces the Neon dev branch for local work.

### 2026-11-03 — Soft delete behaviour (B4a); users table renamed; profile fields planned

**Change:** `apps/core/models.py` gained `SoftDeleteQuerySet` and `SoftDeleteManager`;
`BaseModel` now has `objects` (live rows), `all_objects` (all rows), `soft_delete()`,
`restore()`, `is_deleted`. `UserManager` is soft-delete aware, so deleted users can't log in and
their open sessions stop. Register checks email against `all_objects` (a deleted account's email
would otherwise pass validation and crash with a 500). City name/slug, pickup point per city and
route uniqueness now apply to live rows only (`rides.0002_soft_delete_unique`). `User` table
renamed to `users` (`accounts.0003_users_table`) to match the ERD and `Meta.db_table` style.
Verified: 15 checks in a rolled-back transaction. ERD updated: `users.bio`, `users.avatar`,
vehicle preference columns, pickup point unique index.

**Previous:** `deleted_at` existed but nothing used it; table `accounts_user`; no profile fields.

**Reason:** Waseem's review (missing profile photo and soft-delete behaviour). Waseem placed bio,
preferences and trip count under vehicles; preferences stay on vehicles, bio moves to users
(it describes the person, and passengers have one too), trip count is derived (D21 rule).

### 2026-10-31 — Places models (B4); references now 8 characters

**Change:** `City`, `PickupPoint`, `RouteDistance` built in `apps.rides` with migration
`rides.0001_initial` — unique city name/slug, unique pickup name per city, unique route, origin ≠
destination, miles > 0, all foreign keys `PROTECT`. Verified against the database (each rule
blocks bad data; deleting a city in use is refused). Reference length changed **6 → 8**
(`WS-7KQ4MX2P`): 32^8 ≈ 1.1 trillion codes, so clashes become negligible; the retry stays as a
safety net. Reference fields in B5 are `max_length=11`.

**Previous:** 6 characters (`WS-7KQ4MX`), decided 2026-10-25.

**Reason:** Waseem's choice — fewer collisions (a 100,000-code test at 6 gave 5 clashes).

### 2026-10-25 — App structure: core, accounts, rides

**Change:** three Django apps, one job each (matching the ERD groups):
- `apps.core` — shared models: `BaseModel` (moved here from `apps/base_models.py`), later
  `AuditLog` + `record_transition()` and `EmailLog` (tables used by every app).
- `apps.accounts` — users and auth (unchanged).
- `apps.rides` — `City`, `PickupPoint`, `RouteDistance`, `Vehicle`, `Trip`, `Booking`, plus
  `constants.py` (status lists) and the reference generator.
Later phases add their own apps (e.g. `payments`, `parcels`). Tables keep the ERD names via
`Meta.db_table` (e.g. `trips`, not `rides_trip`).

**Previous:** a `core` app was rejected on 2026-10-20 when it would only have held the abstract
`BaseModel` (no table). It now owns real shared tables, so it earns its place.

**Affected:** `apps/core/` (new), `apps/rides/` (created by Waseem; `apps.py` name fixed to
`apps.rides`), `INSTALLED_APPS`, `accounts/models.py` import. No migration needed — moving an
abstract model changes no table.

### 2026-10-25 — ERD final; random references; progress tracker

**Change:** the ERD is approved as final for now (changes from here go through migrations).
References are random 6-character codes (`WS-7KQ4MX`, `BK-3HV9TP`). Progress is tracked by
Waseem himself in `documents\WayShare_Tracker.xlsx` (status dropdowns, automatic per-phase %);
`WayShare_Progress.pdf` is a one-page snapshot.

**Clarified:** seed data (step C) comes after step B on purpose — B creates the `cities`,
`pickup_points`, `route_distances` tables; C fills them.

**Next:** step B — B2 status lists, then B3 reference generator, B4 places tables.

### 2026-10-23 — ERD for step B

**Change:** a complete ERD of the v1 schema (§6.3a), in DBML plus rendered images.
**Reason:** Waseem asked for a company-style ERD to approve before building the models.
**Affected:** new folder `documents\database\`; no code changed.

### 2026-10-21 — Gmail SMTP for development email

**Change:** emails go through Gmail SMTP (`smtp.gmail.com:587`, TLS) when `EMAIL_USER` /
`EMAIL_PASSWORD` (a Google App Password) are in `.env`; otherwise the console backend. `From` is
the Gmail address (Gmail rewrites it anyway). `EMAIL_TIMEOUT = 10`. A failed send is logged
(user id only) and the reset endpoint still answers 200, so a mail outage can't reveal accounts.

**Limit:** Render's **free** tier blocks outbound SMTP (ports 25/465/587, since Sept 2025). On
Render, Gmail SMTP will not send; the endpoint still returns 200 and logs the failure. To send
from Render: a paid instance, or an HTTP-API email provider. Gmail is also not a production
sender (daily cap, personal address, no UK/EEA data terms). **Q5 (email provider) stays open.**

**Affected:** `settings.py`, `apps/accounts/serializers.py`, `.env.example`
(`EMAIL_USER`, `EMAIL_PASSWORD` replace the unused `EMAIL_PROVIDER_API_KEY` / `EMAIL_FROM_ADDRESS`).

### 2026-10-21 — Password reset; throttle by email, not IP

**Change:** password reset built to the frontend's plan (`password-reset/`, `password-reset/confirm/`,
1-hour links to `FRONTEND_URL`). The first DRF throttles: keyed on the request's `email` / `uid`.

**Previous:** the frontend plan asked for 5/hour **per IP**.

**Reason:** every request reaches Django through the Next.js proxy, so all users share one IP — a
per-IP limit would cap the whole site at 5 resets an hour. Per-email still stops anyone flooding
one inbox. Throttle counts live in Django's default local-memory cache: per process and reset on
deploy — acceptable now; a shared cache (Redis/DB) comes with the background-job runner.

**Known gaps (accepted for now):** sending the email takes longer than not sending it, a timing
signal; it goes away when emails move to background jobs (step K). Rate limiting elsewhere is
still phase 2 (Q24).

**Affected:** `apps/accounts/serializers.py`, `views.py`, `urls.py`, new `throttles.py`;
`settings.py` (`PASSWORD_RESET_TIMEOUT`, `FRONTEND_URL`, `DEFAULT_FROM_EMAIL`,
`DEFAULT_THROTTLE_RATES`); `.env.example` (`FRONTEND_URL`); logout `@extend_schema(request=None, ...)`
— schema now generates with 0 errors.

### 2026-10-20 — Shared base model, no `core` app

**Change:** the shared columns (`id` UUID, `created_at`, `updated_at`, `deleted_at`) live in one
abstract `BaseModel` in `apps/base_models.py`. Every model inherits it; `User` does now
(`User(BaseModel, AbstractBaseUser, PermissionsMixin)`). No separate `core` app — an abstract
model creates no table, so it needs no app. Concrete shared models (`AuditLog`) go in the app
that owns them.

**Also decided:** Render/Neon region check deferred — all current data is test data (Waseem).
Migrations may be regenerated freely until real users exist.

**Affected:** `apps/base_models.py` (new), `apps/accounts/models.py`. Migration `0002` to be
generated by Waseem (`makemigrations` asks a one-off default for `created_at`: `timezone.now`).

### 2026-10-19 — One home for the docs

**Change:** `E:\Life\ws\documents\` is now the only copy of the project documentation. The
identical duplicate in `wayshare_backend\docs\` was deleted.

**Previous:** Two copies that had to be synced by hand — and drifted (§17.3).

**Reason:** the user asked to keep project information in one folder, outside the backend repo.

**Affected:** path references in all docs. No code changed.

### 2026-10-19 — Deployment, frontend integration and lessons recorded

**Change:** Recorded the Render + Neon + GitHub Actions deployment (2026-10-14/15) and the
frontend-integration fixes (2026-10-16): Next.js proxy confirmed (Q2), `SameSite=Lax`,
`CSRF_TRUSTED_ORIGINS`, sessions 14 days sliding, `GET /me/`, accurate OpenAPI for register and
login. Added §17.3, the list of mistakes not to repeat, and §23 rule 17.

**Previous:** These files said nothing was deployed, Q1/Q2 were open and cookies were defaults;
`E:\Life\ws\documents\` had not been synced since 2026-10-12.

**Reason:** the user asked for every change to be recorded so the same mistakes are not repeated.

**Affected:** all six Markdown files, in `docs/` and `E:\Life\ws\documents\`. No code changed.

### 2026-10-12 — Files synced; product document rewritten

**Change:** `WayShare_MVP final phase1.docx` rewritten to match v1. The documents folder moved to
`E:\Life\ws\documents\` and holds a copy of these six files. Stale statements fixed: auth
endpoints, 18+ enforcement, GitHub repo, password hashing.

**Previous:** The .docx was the original May 2026 brief (parcels first, escrow, JWT,
week-numbered rollout), described here as background only. Several sections still said no auth
endpoints existed and the GitHub repo was still to be created.

**Reason:** the user asked for every project file to agree before moving on to code.

**Affected:** all six Markdown files (in `docs/` and the documents folder) and the .docx. No code
changed.

### 2026-10-07 — Repo split and team

**Change:** Waseem is the backend developer. The backend is its own public GitHub repository;
the frontend is a separate repository with its own developer. `docs/` is gitignored and never
pushed.

**Previous:** one repo with `/api` + `/web` planned; frontend owner open (Q29); `docs/` was
tracked and had been pushed publicly. The earlier public repo was deleted by Waseem.

**Reason:** the repo is public for portfolio activity, and the spec holds the business plan.

**Affected:** `.gitignore`, the docs. No code changed.

### 2026-10-04 (third pass) — v1 baseline and phase 0 step 1

**Change:** These files are now **the WayShare v1 specification**, final and complete. Phase 0
step 1 was built.

**Previous:** The files described themselves as carrying a later specification version and
pointed at a PDF that is not in `../../documents/`. Q3, Q8, Q16–Q19 were open. Settings hardcoded
the secret key; an open test endpoint listed every user.

**New:** One baseline, labelled v1 everywhere; `../../documents/` is background (prototype + the
original MVP brief). Waseem is the backend developer; foundations before the
schema; backend in its own repo; Argon2; `/api/` prefix. Code: env-based
settings with a rotated key, test endpoint deleted, DRF + drf-spectacular wired deny-by-default,
`requirements.txt` and `openapi.json` in the project, local git with a first commit.

**Reason:** the user confirmed these files are the final requirements and answered the open
process questions.

**Affected:** all six Markdown files, `.env.example`; `settings.py`, `urls.py`,
`apps/accounts/views.py`, `apps/accounts/urls.py` (deleted), `apps/__init__.py`,
`requirements.txt`, `openapi.json` (new).

### 2026-10-04 (second pass)

**Change:** Reframed around the documents actually present, and reclassified the existing app
code as scaffolding.

**Previous:** A warning block at the top of this file about specification files being absent
from `../../documents/`, an issue (#7) and an open question (Q22) tracking their return, and a
single 17-row issue table that mixed throwaway scaffolding in with real problems.

**New:** The warning is gone, stated once at the top. §17 is split: **17.1** eleven real issues that persist past the scaffolding, **17.2**
six scaffolding observations recorded so nothing is carried forward by accident, plus what the
scaffolding got right and should be kept. §11 and §5 are marked as scaffolding. Added
`.gitignore` and `.env.example`.

**Reason:** the user confirmed the missing files should be dropped as a concern — work from
what is in the folder — and that the `User` model, `all_users` view and current URLs are
starting-point test code that the real build will overwrite. Flagging them as defects
overstated their importance. The table of differences from the original brief stays (§12.2).

**Affected:** all six Markdown files; two new config files. **No code or configuration was
changed.**

### 2026-10-04 (first pass)

**Change:** Documentation set rewritten and tightened.

**Previous:** Six files, 2,629 lines, with heavy duplication between `PROJECT_CONTEXT.md` and
the four satellites.

**New:** Roughly 45% shorter with more content. `PROJECT_CONTEXT.md` stays self-contained; the
satellites became short focused views. Added a consolidated security section (§8.5), the
table of differences from the original brief, and open questions on rate limiting, API error
conventions and phase 6 mobile auth.

**Reason:** the user reported the previous set was over-complicated. The original MVP brief
was renamed `…phase1.docx` with no change to its text.

**Affected:** all six Markdown files. No code changed.

### 2026-10-03

**Change:** Initial consolidation — `PROJECT_CONTEXT.md` plus five supporting documents.

**Previous:** No consolidated context; knowledge lived in the specification documents and
conversation history.

**New:** A single source of truth in the project root.

**Reason:** to stop re-explaining the project every session.

**Affected:** six new Markdown files. No code changed.

---

### Template for future entries

```text
### YYYY-MM-DD
Change:    what changed
Previous:  the state before
New:       the state after
Reason:    why
Affected:  components and files
```

---

## CONTEXT COMPLETENESS

**HIGH** for requirements, business logic, architecture and decisions — this file is the v1
specification.
**HIGH** for implementation as of 2026-12-20 — every source file in both code repos was read and
the apps were run together locally. **UNKNOWN:** what is deployed (§15).

### Known missing information

Hosting provider, region and domain · background job runner, email, SMS, error tracking,
routing and storage providers · commission percentages and the parcel value cap · cancellation
and refund policy text · retention durations · request-expiry timeout · index strategy,
constraints and field lengths for the unbuilt tables · API error conventions · rate-limiting
policy · whether the company and legal steps have started · where and how the frontend is
deployed · test strategy beyond phase 0's auth flow.

### Areas requiring confirmation

Hosting regions (Q1) · whether the original brief's launch strategy and success metrics
still apply (Q21).
