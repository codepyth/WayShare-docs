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

The other four are short focused views. **Where they disagree with `PROJECT_CONTEXT.md`, that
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

**Phase 0 (Foundations), in progress.** **Live:** `https://wayshare-be.onrender.com/api/docs/`
(Render + Neon, CI on GitHub Actions). Public GitHub repo, pushed
manually. **These docs live in `E:\Life\ws\documents\` (private repo `WayShare-docs`), never in the
backend repo.** Backend: Waseem (Django +
DRF). Frontend: separate repo.

**Exists:** settings from env, DRF + `drf-spectacular` (deny by default), Argon2, register /
login / logout / me APIs, a committed `openapi.json`, production settings, and a scaffolding
`User` model that the schema pass finalises. **Before writing an endpoint, read
`PROJECT_CONTEXT.md` §17.3 (mistakes not to repeat).**

**Phase 0 still needs:** change and reset password, local PostgreSQL via `docker compose`
(deferred), the twelve tables including `AuditLog`, a staging/production split, error tracking,
a seed script.

Full state: `PROJECT_CONTEXT.md` §21.

---

## Running it locally

```bash
source ../myenv/Scripts/activate      # Git Bash on Windows
# or: ..\myenv\Scripts\Activate.ps1   # PowerShell

pip install -r requirements.txt
cp .env.example .env                  # first time only — then set DJANGO_SECRET_KEY
python manage.py migrate
python manage.py runserver            # http://127.0.0.1:8000/
```

Endpoints today:

- `/admin/` — Django admin
- `POST /api/accounts/register/`, `login/`, `logout/`, `GET me/` — session auth (writes need `X-CSRFToken`)
- `/api/schema/`, `/api/docs/` — OpenAPI schema and Swagger UI (when `API_DOCS_ENABLED`; on, on Render)

Regenerate the committed contract after any API change:

```bash
python manage.py spectacular --format openapi-json --file openapi.json --validate
```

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
