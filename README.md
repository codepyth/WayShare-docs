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
| Work on the Django API | [BACKEND_GUIDE.md](BACKEND_GUIDE.md) |
| Work on the Next.js app | [FRONTEND_GUIDE.md](FRONTEND_GUIDE.md) |
| Look up an endpoint and its frontend caller | [API_REFERENCE.md](API_REFERENCE.md) |
| Set up, check and ship a change | [DEVELOPMENT_GUIDE.md](DEVELOPMENT_GUIDE.md) |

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

**Deployment:** Render + Neon went live 2026-10-15 (`https://wayshare-be.onrender.com/api/docs/`),
but the production files were removed from `main` on 2026-11-09, so what is live is **unknown**
(`PROJECT_CONTEXT.md` §15).

**Phase 0 still needs:** `AuditLog` and the remaining tables, Postgres, a hardened deployment,
staging/production split, error tracking, seed script, tests. Priorities from the 2026-12-20
review: `PROJECT_CONTEXT.md` §17.4 and §22. **Before writing an endpoint, read §17.3.**

---

## Running it locally

```bash
# Backend (WayShare-be)
docker compose up --build             # API http://localhost:8000/api/, Swagger /api/docs/
docker compose exec api python manage.py createsuperuser

# Frontend (WayShare-fe)
npm ci && cp .env.example .env.local  # set API_ORIGIN=http://127.0.0.1:8000 for a local backend
npm run dev                           # http://localhost:3000
```

Without Docker, setup, checks and the API-change workflow: `DEVELOPMENT_GUIDE.md`. Endpoints:
`API_REFERENCE.md`.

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
