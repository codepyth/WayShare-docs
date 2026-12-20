# WayShare — internal specification (private)

Peer-to-peer intercity ride sharing for the United Kingdom, with parcel sharing from phase 4.
Drivers already making a journey offer their empty seats on a **cost-sharing basis**;
passengers pay a share of the running cost. Not a taxi service, not a courier.

**Launch corridor:** London ↔ Manchester. **Market:** UK only.

---

## Start here

| If you want to… | Read |
|---|---|
| Understand the whole project | **[PROJECT_CONTEXT.md](PROJECT_CONTEXT.md)** — the single source of truth |
| Know what to build, in what order | [REQUIREMENTS.md](REQUIREMENTS.md) |
| Understand how the pieces fit | [ARCHITECTURE.md](ARCHITECTURE.md) |
| Know why something was decided, or rejected | [DECISIONS.md](DECISIONS.md) |
| See what changed | [CHANGELOG.md](CHANGELOG.md) |
| Run the apps, check and ship a change | [Running it locally](#running-it-locally) below |

The other files are focused views. **Where they disagree with `PROJECT_CONTEXT.md`, that
file wins.**

> **These files are the WayShare v1 specification** — final and complete. A copy lives in
> `E:\Life\ws\documents\` with the phase-1 prototype and the product document
> (`WayShare_MVP final phase1.docx`, rewritten to match v1). Where anything differs, these files win.
> `WayShare_Backend_Learning_Notes.docx` is Waseem's study copy of the build conversation
> (4–20 Oct 2026): a topic guide with interview answers, then the full chat. Not part of the spec.
> `WayShare_Tracker.xlsx` — Waseem's own progress tracker (mark steps done there).
> `database\` holds the ERD (`WayShare_ERD.dbml` + PNG/SVG images) — see PROJECT_CONTEXT §6.3a.

---

## Status

**Phase 0 (Foundations), in progress.** Re-verified against the code on 2026-12-20.

**Exists:** the full auth slice on both sides (register with 18+, login, logout, me, change
password, password reset); shared base model with soft delete and random references; the
places, vehicles, trips and bookings schema with the cost-share cap as a database constraint
(models only, no API yet); Docker for local work; frontend auth pages and profile on Next.js 16.

**Deployment:** none for now (decided 2026-12-20). The Render + Neon deployment (live
2026-10-15 → 2026-12-20) was stopped; the project runs with Docker (`PROJECT_CONTEXT.md` §15).

**Phase 0 still needs:** `AuditLog` and the remaining tables, Postgres in Docker, seed script,
tests, logging. Deployment and environments are deferred. Priorities from the 2026-12-20
review: `PROJECT_CONTEXT.md` §17.4 and §22. **Before writing an endpoint, read §17.3.**

---

## Running it locally

Docker is the way the project runs; there is no deployment for now (`PROJECT_CONTEXT.md` §15).

```bash
# Backend (WayShare-be)
docker compose up --build             # API http://localhost:8000/api/, Swagger /api/docs/
docker compose exec api python manage.py createsuperuser
docker compose logs -f api            # password-reset emails print here
docker compose down -v                # wipe the database volume

# Frontend (WayShare-fe)
npm ci && cp .env.example .env.local
# .env.local: API_ORIGIN=http://127.0.0.1:8000  (the default still points at the retired Render URL)
npm run dev                           # http://localhost:3000
```

The backend's `CSRF_TRUSTED_ORIGINS` must include `http://localhost:3000` (it does in
`compose.yaml`), or every signed-in write through the proxy fails with "Origin checking failed".
Without Docker: Python 3.14, `pip install -r requirements.txt`, `cp .env.example .env` and set
`DJANGO_SECRET_KEY`, then `migrate` and `runserver`.

### Checks before pushing

```bash
# Backend (the same as CI)
python manage.py check
python manage.py makemigrations --check --dry-run
python manage.py spectacular --format openapi-json --file openapi.json --validate
python manage.py test                 # no tests exist yet

# Frontend (no CI yet)
npx next typegen && npm run typecheck && npm run lint && npm run format:check && npm run build
```

### Changing the API

1. Change models, serializers, views; add `@extend_schema(responses=…)` wherever the response
   differs from the input serializer or the status is not 200 (§17.3).
2. `makemigrations` if models changed; regenerate `openapi.json` and commit it with the change.
3. In the frontend, regenerate `types/api.ts`, add the Zod response schema with
   `satisfies z.ZodType<Schemas["…"]>`, register the path with `endpoint()` in
   `features/<x>/api/endpoints.ts`, and map new field names in the form's `apiFields`.

### Code conventions

- Backend: every model inherits `BaseModel`; app code calls `soft_delete()`, never `.delete()`;
  uniqueness on re-creatable rows is conditional on `deleted_at IS NULL`; money in `*_pence`
  integers; references via `gen_*_reference` + `UniqueReferenceMixin`; response serializers list
  fields explicitly; managers called with keyword arguments; public endpoints declare
  `AllowAny` explicitly; throttles key on a body field or account, not IP (all traffic comes from
  the Next.js server); `Meta.db_table` names match the ERD.
- Frontend: one folder per feature; never hand-write API types; every form through `useApiForm` +
  `useFieldBinder`; page metadata through `createPageMetadata` (signed-in pages `noIndex`); WCAG
  2.2 AA (labels, `aria-describedby`, visible focus).
- Branches: backend `wdev` → `main`; frontend `mateen_dev` → `dev` → `master`, by PR.
- Both code repos are public and gitignore `/docs/`: internal documents live only here.

**Secrets live only in `.env`**, which is gitignored. Add new variable *names* to
`.env.example`, never values. Full security checklist: `PROJECT_CONTEXT.md` §8.5.

---

## The rules that do not bend

Legal controls as much as engineering preferences. Detail in `PROJECT_CONTEXT.md` §9.

- **The cost-share cap.**
  `max_fare_per_seat_pence = floor((distance_miles × 55) / (seats_total + 1))`
  — enforced in the form **and** on the server, with the rate and formula version stored per
  trip. UK cost-sharing relief holds only while the driver does not profit.
- **Integer pence everywhere.** `fare_pence`, never `fare`. Never a float.
- **`timestamptz` UTC.** Entered as London local, always rendered in `Europe/London`.
- **uuid primary keys plus a human reference** (`WS-1042`, `BK-2001`). Never expose the uuid.
- **Soft delete.** Hard deletion is a scheduled job honouring the retention schedule.
- **`AuditLog` on every state transition, from phase 0.** History cannot be backfilled.
- **Python owns every business rule.** The frontend may validate for feedback; the server
  decides.
- **One account with capabilities** (`driver_enabled`), not driver/passenger roles.
- **One `Booking` table** with `kind = 'seat' | 'parcel'`, not a second product.
- **18+ only**, enforced at registration.
- **The seat race:** `select_for_update()` inside `transaction.atomic()` when accepting.

---

## Phases

| Phase | Ships | Live to | Money |
|---|---|---|---|
| 0 | Foundations | nobody | — |
| 1 | Rides: post, book, travel, confirm | invite only | cash, recorded |
| 2 | Trust & compliance | **public, one corridor** | cash, recorded |
| 3 | Payments (Stripe) | public | held, commission |
| 4 | Parcels | public | held, commission |
| 5 | Hybrid trips, messaging, ID verification | public | held, commission |
| 6 | Mobile apps, matching, scale | public | held, commission |

**Phase 2 is the public launch gate** — everything before it is testing, so do not market until
it is finished. Phases 1 and 2 earn nothing by design; revenue starts in phase 3.

---

## Conventions

- Money: `£14.00`, two decimals, GBP
- Dates: `Sat 12 Sep` in the UI, `YYYY-MM-DD` in data
- Times: 24-hour, `08:30`
- Distance: miles, never kilometres
- Plates: uppercase with the space, `LM19 XKR`, in the mono face
- Roles: **Driver, Passenger, Sender** — one word each, every time. Never "rider"
- Always **"Parcel"**, never "package" or "item"
- Driver side: **"cost share"**, **"contribution"** — never "earnings" or "profit"
- Payments: **"held securely"** — never "escrow"
- Every list has an empty state and a loading state
- Every button says what it does — "Book Seat / Pay", "My Trip Completed", never "OK"
