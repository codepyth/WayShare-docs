# DECISIONS.md

Decisions made · approaches rejected · decisions still open.

> A focused view of `PROJECT_CONTEXT.md` §18–§20, with the reasoning kept in full. **If the two
> disagree, `PROJECT_CONTEXT.md` wins.**

Status: **IMPLEMENTED** · **CONFIRMED** (decided, not built) · **RECOMMENDED** (the spec's
recommendation, not yet accepted).

---

## Part 1 — Decisions made

### Product and sequencing

| # | Decision | Status | Reason |
|---|---|---|---|
| D1 | **Rides before parcels.** Parcels move to phase 4 | CONFIRMED — **a reversal** | *The original MVP brief put parcels first*, because they are the differentiator. Inverted once cash between the two people was chosen for the first live version. The parcel trust model **is** held payment — photo, receiver confirmation, funds released. Remove held payment and the promise is empty. Payments arrive in phase 3, so building parcels earlier means building them twice. Parcels also carry a heavier legal load: carrying someone else's goods for payment is straightforwardly commercial, with no cost-sharing relief |
| D2 | **Cash off-platform in phases 1–2**; payments from phase 3 | CONFIRMED | The platform stays a noticeboard plus a record, not a payment institution. **Accepted consequence: phases 1 and 2 earn nothing.** They buy proof the model works, plus the reviews and testimonials that make phase 3 possible |
| D3 | **Phase 2 is the public launch gate** | CONFIRMED | Opening to strangers with no verification, no reporting route and no terms is the mistake first-time founders make |
| D4 | **One corridor at launch**: London ↔ Manchester | CONFIRMED | A marketplace launched broadly has density nowhere, and a passenger who searches and finds nothing does not come back. Every screen is built for many routes; only the marketing is narrow |
| D5 | **18 and over only** | **IMPLEMENTED** — enforced at registration 2026-10-09 | Removes a large tier of children's-risk duties under the Online Safety Act, and is the right call for strangers sharing cars |
| D6 | **No week-number estimates** | CONFIRMED | With a small team working around other commitments, an invented estimate becomes fiction to feel behind against. The order and the gates are what matter |
| D33 | **These project files are the WayShare v1 specification** — final and complete | CONFIRMED 2026-10-04 | Confirmed by the user. A copy lives in `E:\Life\ws\documents\` with the phase-1 prototype (reference for screens, copy, the cap) and the product document (`WayShare_MVP final phase1.docx`), rewritten to match v1 on 2026-10-12. Where anything differs, these files win — `PROJECT_CONTEXT.md` §12 |
| D34 | **The code in `apps/accounts/` is throwaway scaffolding** | CONFIRMED 2026-10-04 | The user confirmed the `User` model, the `all_users` view and the current URLs are starting-point test code that the real phase 0 build overwrites. Keep the two structural decisions (one account with capabilities, UUID PK) and the locale/timezone settings; discard the rest |

### Stack

| # | Decision | Status | Reason |
|---|---|---|---|
| D7 | **Django + DRF**, not FastAPI | **IMPLEMENTED** — DRF wired 2026-10-04 | The reason is phase 2, not phase 1: Django admin gives the admin console — users, trips, bookings, reports, suspend — almost for free, and that is a real line item on the launch gate. Migrations, auth and the ORM are mature. FastAPI is the nicer API experience with a cleaner schema, but means building the admin console yourself |
| D8 | **PostgreSQL**, UK or EEA region | **NOT IN USE** — Neon retired 2026-12-20; SQLite in Docker | *Next: a Postgres service in docker compose.* Also simplifies UK GDPR transfer obligations, and migrating a live database between regions later is miserable |
| D9 | **Next.js** frontend | CONFIRMED — not started | |
| D10 | **Session cookies in Python**, not JWT | CONFIRMED | *The original MVP brief named JWT with refresh rotation.* Sessions and password hashing live in Python. Do not implement auth twice. No tokens in client-side JavaScript |
| D11 | **Backend in its own public GitHub repo; frontend in a separate repo**; `openapi.json` committed here as the contract. project docs live outside it, in the private `WayShare-docs` repo (`E:\Life\ws\documents\`) | CONFIRMED 2026-10-07 — *replaces the earlier one-repo `/api` + `/web` plan* | Different developers own each side; the repo is public, so the business spec stays local |
| D12 | **Stripe Connect**; Stripe holds all funds | CONFIRMED — phase 3 | Holding customer funds yourself is a regulated activity |

### Data model

| # | Decision | Status | Reason |
|---|---|---|---|
| D13 | **One account with capabilities** (`driver_enabled` + optional `Vehicle`), not roles | **IMPLEMENTED** | Changing the role model after launch means every query, screen and permission check changes. The **#1** way development time gets wasted |
| D14 | **One `Booking` table** with `kind`; parcel data in a 1:1 `ParcelDetail` | CONFIRMED | Makes phase 4 an extension rather than a second product |
| D15 | **Entire schema in phase 0**, later-phase columns nullable | CONFIRMED — **NOT IMPLEMENTED** | "Writing all the tables now costs a day. Getting it wrong costs weeks in phase 4" |
| D16 | **`AuditLog` from phase 0**, on every state transition | CONFIRMED — **NOT IMPLEMENTED** | You cannot backfill history. "The first serious dispute is the moment you discover whether you have this" |
| D17 | **Integer pence everywhere** | CONFIRMED | Floats lose pennies, and pennies become phase 3 reconciliation failures — discovered when it is already in every row you have |
| D18 | **`timestamptz` UTC**, entered as London local, rendered `Europe/London` | PARTIAL ✓ | A trip posted for 09:00 must still read 09:00 across the March and October clock changes |
| D19 | **uuid PKs + a human reference** for anything a user sees | PARTIAL | Sequential public ids leak volume and invite enumeration; uuids are unusable over the phone. **Format decided 2026-10-25: random** — `WS-7KQ4MX2P` (trips), `BK-3HV9TP6R` (bookings), **8 chars** (6 → 8 on 2026-10-31) without `0/O/1/I`; `max_length=11`, unique |
| D20 | **Soft delete** via `deleted_at`; hard deletion is a scheduled job | **IMPLEMENTED** 2026-11-03 (behaviour: D42) | You need history for disputes and rights requests, and you cannot recover what a cascade removed |
| D21 | **Never store `seats_left`** — derive it | CONFIRMED | Two sources of truth for one number |
| D42 | **Soft delete by default manager**: `objects` = live rows, `all_objects` = all; `soft_delete()`/`restore()`; `.delete()` stays real; unique rules on re-creatable rows are conditional on `deleted_at IS NULL`; trips/bookings never deleted, audit logs append-only | **IMPLEMENTED** 2026-11-03 | One forgotten `.filter(deleted_at__isnull=True)` would leak deleted data; an explicit method keeps hard deletes possible for GDPR erasure |
| D43 | **Profile on `users`** (`bio`, `avatar`), **ride preferences on `vehicles`** (smoking, pets, music, chattiness); trips-completed **derived** | CONFIRMED 2026-11-03 — bio/avatar **IMPLEMENTED**; preferences in B5 | Bio describes the person (passengers too); preferences are car rules; a stored count drifts from the trips table (same rule as D21). Avatar waits for object storage (Q10) |

### Rules and process

| # | Decision | Status | Reason |
|---|---|---|---|
| D22 | **Cost-share cap** `floor((miles × 55) / (seats_total + 1))` pence, enforced **client and server**, rate and formula version stored per trip | CONFIRMED — **NOT IMPLEMENTED** | The cost-sharing basis holds only while the driver does not profit, so the product must not *let* a driver price above running cost. A client-side-only cap is not a control. Storing the version means a 2026 fare is explainable in 2028 |
| D23 | **Python owns every business rule** | CONFIRMED | Two copies of a rule become two different rules, and only one is enforceable |
| D24 | **OpenAPI generated from Python and committed**; CI fails on a stale client | **IMPLEMENTED** 2026-10-14 — GitHub Actions fails if `openapi.json` is stale | Two languages means no shared schema package |
| D25 | **WCAG 2.2 AA from the first component** | CONFIRMED | The Equality Act 2010 duty makes AA the defensible target. Cheap per component, expensive to retrofit across forty screens |
| D26 | **Secrets in environment variables from day one**, separate keys per environment | **IMPLEMENTED** 2026-10-04 | A leaked Stripe key in git history is a very expensive lesson. Done *before* `git init`, with the old key discarded |
| D27 | **Contact details revealed only on acceptance** | CONFIRMED — not implemented | The trip must be able to happen, but not before there is a booking |
| D28 | **Drivers set their own fare within the cap and may decline anyone** | CONFIRMED | A meaningful part of the worker-status answer once commission starts (*Uber v Aslam*) |
| D29 | **Next.js as a thin proxy** for phases 1–5 | **CONFIRMED 2026-10-16** by the frontend developer | No CORS, a first-party `SameSite=Lax` session cookie, no tokens in client JS — and phase 6 mobile apps still call Python directly. Requires every frontend origin in `CSRF_TRUSTED_ORIGINS` |
| D39 | **Render (hosting) + Neon (Postgres) + GitHub Actions (CI)**, free tiers | **RETIRED 2026-12-20** (Render, Neon); GitHub Actions CI stays | Used 2026-10-14 → 2026-12-20. The user stopped and detached the deployment: no deployment for now, Docker is the way the project runs (`PROJECT_CONTEXT.md` §15) |
| D40 | **Sessions: 14 days, sliding** (`SESSION_COOKIE_AGE`, `SESSION_SAVE_EVERY_REQUEST`) | IMPLEMENTED 2026-10-16 | Active users stay logged in; revocation stays instant. Cost: one session write per request |
| D41 | **`@extend_schema` only where the inferred contract is wrong** | IMPLEMENTED 2026-10-16 | Register (201) and login (`{user, csrf_token}`) need it; logout does not — the frontend reads only its status |
| D35 | **Argon2 password hashing**; PBKDF2 kept second only to verify existing hashes | **IMPLEMENTED** 2026-10-04 | The spec asks for Argon2 or bcrypt. Django rehashes old PBKDF2 passwords on next login |
| D36 | **All API routes under `/api/`** | **IMPLEMENTED** 2026-10-04 | The old `apps/` prefix leaked the Python package name into the URL space |
| D37 | **Phase 0: foundations before the schema** | CONFIRMED 2026-10-04 | Migrations are written against Postgres rather than written on SQLite and redone |
| D38 | **DRF denies by default** (`IsAuthenticated`); public endpoints opt out explicitly | **IMPLEMENTED** 2026-10-04 | No endpoint can expose user data by forgetting a permission class |

### Division of work

| # | Decision | Status |
|---|---|---|
| D30 | **Waseem: Python backend** (Django + DRF) — models, migrations, API, auth, jobs, Stripe, admin console, and **every business rule** | **CONFIRMED** 2026-10-07 |
| D31 | **Frontend** — the Next.js app, design system and screens live in a separate repo with their own developer; out of scope here | **CONFIRMED** 2026-10-07 |
| D32 | **Both own the OpenAPI schema.** It is the contract; changes are discussed, not pushed | CONFIRMED |

---

## Part 2 — Rejected approaches

**Do not re-propose these.**

| Rejected | In favour of | Why |
|---|---|---|
| Parcels in phase 1 | Rides in phase 1, parcels in phase 4 | The parcel trust model *is* held payment, which arrives in phase 3 |
| Separate driver accounts / a `role` enum | One `User` with `driver_enabled` + optional `Vehicle` | Discovering people want to do both means every query, screen and permission check changes |
| A separate parcel product or second booking table | One `Booking` with `kind` + `ParcelDetail` | Makes phase 4 an extension, not a second product |
| Floating-point money | Integer pence | Discovered in phase 3 during reconciliation, when it is already in every row |
| JWT with refresh rotation (original brief) | Session cookies in Python | No tokens in client-side JavaScript; auth lives in one place |
| Wallets, stored balances, credits | Let Stripe hold everything | Holding customer funds yourself is a regulated activity |
| The word "escrow" | "Payment is held securely" | Customer-facing wording requirement |
| Seeded, in-house or incentivised reviews | Genuine reviews only; an empty section is fine | Specifically prohibited under UK consumer law, enforcement is active |
| ID document + selfie verification in the MVP | Phase 5, after a DPIA | Biometric = special category data under UK GDPR. Phone + licence + vehicle is proportionate for phase 2 |
| In-app messaging in phase 1 | Phone numbers revealed on acceptance | Phone numbers do the job; messaging raises Online Safety Act duties — moderation, message reporting, children's-risk controls |
| Live GPS tracking | Honest status updates | "Status updates are honest; a moving map you cannot back up is not" |
| A client-side-only fare cap | Server-side enforcement, with client display | "A client-side-only cap is not a control" |
| Business logic in the Next.js layer | Python decides, the frontend displays | If the rule exists in two places it will eventually differ, and the copy that matters legally is on the server |
| Hand-written TypeScript types | Types generated from the committed `openapi.json` | A contract change should be a PR diff, not a runtime surprise |
| Week-number estimates | Order + gates only | An invented estimate becomes fiction to feel behind against |
| Marketing before phase 2 completes | Invite-only through phase 1 | No verification, no reporting route, no terms |
| Launching on multiple corridors | One corridor, proven first | No density anywhere; a passenger who finds nothing does not return |
| Retrofitting accessibility | WCAG 2.2 AA from the first component | Cheap per component, expensive across a finished app |
| Designing screens for features two phases away | Current-phase scope only | "The single biggest source of the half-finished-features outcome you described" |
| Operating as a sole trader | A limited company | On a platform where strangers meet, the liability separation is the entire point |
| Cross-border trips and parcels | UK only | Customs is a different product with significant legal complexity |
| Automated fraud detection · own insurance products · subscriptions and premium tiers · promo codes and referral credit · priority listing · multi-language support | — | Explicitly out of scope |

---

## Part 3 — Decisions still open

### Blocking phase 0

| # | Question |
|---|---|
| Q1 | **Hosting and regions** — Render + Neon retired 2026-12-20 (D39); choose a UK/EEA host when deployment returns |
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
| Q12 | **Per-parcel value cap** — the original brief said £200; v1 gives no figure |
| Q13 | Prohibited items list — needs review and legal sign-off |
| Q14 | Cancellation and refund policy text |
| Q15 | Request-expiry timeout duration |

### Project and process

| # | Question |
|---|---|
| Q20 | Domain name |
| Q21 | Are the original brief's launch strategy and success metrics still current? |

**Answered:** Q2 → D29 · Q3 → D11 · Q8 → D35 · Q16 → D30 (Waseem) · Q18 → D31 (frontend has its own
developer and repo) · Q17 → D37 · Q19 → D36.

### Not addressed by any document

| # | Question |
|---|---|
| Q23 | Index strategy, constraints and field lengths for the unbuilt tables |
| Q24 | **Rate limiting and abuse prevention** — login, registration, password reset, SMS verification |
| Q25 | API error-response conventions (shape, codes) |
| Q26 | Data retention durations — the requirement is stated, the values are not |
| Q27 | How phase 6 React Native apps authenticate against a session-cookie API |
| Q28 | Whether the company and legal steps have started (Companies House, ICO fee, solicitor, broker, accountant) |
