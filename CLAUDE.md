# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Status

PastoralCare360 is in pre-development/planning phase. The BRD (`docs/BRD.md`) and product brief (`_bmad-output/planning-artifacts/product-brief-pastoralcare360-2026-03-22.md`) are the source of truth. `main.py` is a PyCharm placeholder — no application code exists yet.

## What We're Building

A church CRM replacing Salesforce for King's Temple Church (5,000+ members, 4 campuses). Core features: member management with spiritual journey tracking, dual-reader RFID attendance (500 scans in 15 min), offline resilience, WhatsApp-native communication, and AI-powered pastoral dashboards.

**Phased delivery:**
- v1.0: Member management + RFID attendance (3 effective roles: Admin, Pastor, Staff)
- v1.1: WhatsApp automation + full 7-role RBAC
- v1.2: AI dashboards + automated alerts
- v2.0: Pastoral care services (marriages, dedications, counselling)

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | FastAPI (Python) |
| Frontend | Jinja2 + HTMX (server-rendered, no JS framework) |
| Database | Supabase (PostgreSQL + Auth + Row-Level Security) |
| Offline sync | SQLite (on check-in computer, auto-sync to cloud) |
| Auth | Supabase Auth (Email/Password + Google SSO + Phone OTP, JWT) |
| Scheduling | APScheduler (in-process, for alerts/reminders) |
| i18n | Babel (English + Telugu) |
| PDF/Screenshot | WeasyPrint + Pillow |
| WhatsApp | Meta WhatsApp Cloud API |
| RFID | evdev / pyserial (USB plug-and-play readers) |
| AI | Claude API |
| Hosting | Railway or Render (free tier) |
| Backup | Supabase weekly + Google Drive CSV snapshot |

## Architecture

```
Client Layer
  ├── Browser (HTMX/Jinja2)
  ├── RFID Readers (USB → evdev/pyserial)
  └── WhatsApp Forms (tokenized URLs, no member login)

Application Layer (FastAPI — see Project Structure for module breakdown)

Data Layer
  ├── Supabase (PostgreSQL + RLS — primary store)
  ├── SQLite (local offline attendance — check-in computers only)
  ├── Supabase Storage (member profile photos)
  └── Google Drive (weekly CSV backup)
```

## Critical Domain Rules

These are non-negotiable constraints that affect every data model and API design:

- **No hard deletes.** Members are deactivated (`is_active = false`), never deleted. Deactivated records are hidden from all views but preserved in the database.
- **Row-level security enforced at the database layer** (Supabase RLS), not just the UI. Care Group Leaders see only their own group members.
- **Sensitive fields** (DOB, workplace, address, age) are hidden at the query level for roles below Pastor.
- **Counselling notes** are restricted to Pastor and above only. Consider field-level encryption for counselling note content — Supabase RLS restricts row access but a database administrator with direct dashboard access can still read plaintext counselling notes. At minimum, document this risk and get pastoral leadership sign-off before launch.
- **Offline attendance is guaranteed.** RFID check-in must work when internet is down (SQLite local store), auto-syncing within 30 seconds of reconnect. Zero attendance data lost.
- **All member-facing messages are pastor-triggered** — no automated outbound messages to members.
- **Full audit trail** on every significant action: who, what, when, before/after state.
- **All user-facing strings must use `_()` from the very first template.** Babel i18n (English + Telugu) must be wired in before any UI is written — retrofitting is a full-codebase touch.
- **1 profile photo per member in v1.0. Facial recognition is deferred entirely** — no multi-photo storage, no ML pipeline. RFID is the sole attendance identification mechanism.

## Role Hierarchy

```
Bishop → Sr. Pastor → Pastor → Pastor's Team / Care Group Leader
Staff (parallel)
System Admin (technical)
```

**v1.0 role mapping (3 effective roles):**

| v1.0 Role | Covers | Sensitive fields (DOB, address, workplace) |
|---|---|---|
| Pastor | Bishop, Sr. Pastor, Pastor | Full access |
| Staff | Staff, Church Secretary | No access |
| Admin | System Admin | Full access |

Full 7-role granularity (Pastor's Team, Care Group Leader as distinct roles) ships in v1.1.

**Auth requirements:** Session inactivity timeout enforced. Failed login attempts throttled. MFA recommended for Pastor-level and above accounts.

**Audit trail schema** — every significant action logs:

| Field | Description |
|---|---|
| `timestamp` | When the action occurred |
| `user_id` | Who performed it |
| `action` | create / update / deactivate / approve / open / close / login / logout |
| `entity_type` | member / rfid_card / service_session / pastoral_event / user_account |
| `entity_id` | Record affected |
| `before` | Previous value (JSON) |
| `after` | New value (JSON) |

**RLS scoping rule for Care Group Leaders:** Enforced via a `care_group_id` column on both the user record and the member record — RLS policy filters member rows where `member.care_group_id = auth.user.care_group_id`.

## Domain Glossary

| Term | Definition |
|---|---|
| **Seeder** | A person who either attended church for the first time OR accepted Jesus as Lord for the first time. Two distinct trigger conditions — both result in Seeder status and begin the pastoral follow-up process |
| **Care Group** | A small group of ~25 members led by a Care Group Leader, meeting bi-weekly for fellowship and spiritual growth |
| **Sync Meeting** | A Care Group's regular bi-weekly gathering — Care Group Leaders log attendance and prayer requests after each sync |
| **Home Visit** | A pastor visiting a member at their home — the primary pastoral engagement event that triggers RFID card approval eligibility |
| **Service Session** | A single scheduled service event (e.g. "Sunday 10:30 AM Central") opened and closed manually by Staff — the unit of attendance tracking |

## Member Status Flow

```
Unregistered/Visitor → Seeder → Active Member → Inactive or Online Viewer
```

- **Deactivation** (`is_active = false`) can only be performed by Bishop, Sr. Pastor, or System Admin — not by Pastor-role users
- **Online Viewer** is auto-flagged by the system based on attendance pattern (sporadic/online-only); it is not set manually by staff

**Member categories** — stored as `member_category` on the member record:

| Code | Category | RFID Card | Notes |
|---|---|---|---|
| MC-1 | Registered Member | Yes | Completed registration form |
| MC-2 | Seeder | Pending | First visit or first salvation |
| MC-3 | Occasional Visitor | No | Attends irregularly |
| MC-4 | Online Viewer | No | Sporadic/online-only — auto-flagged |
| MC-5 | Unregistered | No | Walk-in, photo captured, no form |

The absentee report queries `member_category = MC-1` (Registered) and `is_active = true` — only registered members are expected to attend regularly.

## Member Profile & Spiritual Journey

**Pastor UX benchmark:** The member profile must answer these 3 questions faster than a WhatsApp search — if it can't, pastors won't switch:
1. When did this member last attend?
2. What did we discuss last time?
3. Any current prayer requests or concerns?

**Search UX pattern:** Autocomplete on 3 keystrokes → preview card showing the 3 key data points → tap to open full profile. Total time target: under 5 seconds from search to full context.

**Spiritual journey timeline** — unified chronological feed (not tabs). Six entry types, each with specific fields:

| Entry Type | Key Fields |
|---|---|
| First Visit | Date, how they heard about the church |
| Salvation | Date, notes |
| Home Visit | Date, visiting pastor/team, comments, prayer requests, spiritual needs |
| Phone Call / Prayer | Date, who called, notes |
| Milestone | Type (baptism / membership / care group join), date, officiant, notes |
| Care Group Sync | Date, meeting notes, prayer requests, testimonials (entered by Care Group Leader) |

All pastoral care events (marriages, dedications, hospital visits, counselling) also appear on this same timeline. Design the data model to support all 6 entry types from day one — even if only First Visit and Home Visit are surfaced in v1.0 UI.

**Post-service absentee report:** When staff closes a session, the auto-generated report must include absentees — this is a delta query, not a count. Query: all active registered members (`member_category = Registered`, `is_active = true`) minus members who scanned in that session. This requires joining the full member list against the session's attendance records, not just aggregating scans.

**Offline visit notes:** Visit notes entered by pastors on home visits must save locally first with a visible confirmation ("Saved locally — will sync when online"), never lost in low-connectivity conditions. Implementation: use `localStorage` via a small vanilla JS snippet (no JS framework — consistent with HTMX stack). Sync on next successful API call.

## RFID Check-in Requirements

- Sub-300ms scan-to-photo display
- 2 USB readers per service, both writing to the same session simultaneously
- Peak load: 500 scans in 15 minutes
- **Library:** Use `evdev` on Linux (primary deployment target); `pyserial` as cross-platform fallback. Test against actual church hardware early — BRD flags RFID compatibility as a high-impact risk (R-4)
- **Check-in edge cases to implement:** rush mode (manual +count for extreme queue pressure), family/household check-in (linked members appear as tap-to-confirm cards, seeders always tracked individually), bulk session correction (move scans to correct session if wrong session was opened)
- **Session time-based safeguard (data integrity):** When staff opens a session, validate that the session type matches the current day/time (e.g. warn if "Friday Evening" is opened on a Sunday morning). Wrong-session check-ins corrupt the entire service attendance record — a confirmation prompt with time mismatch warning is required before allowing check-in to begin
- **Replay protection:** The `attendance` table must have a unique constraint on `(card_id, session_id)`. Duplicate scans are silently ignored — use insert-or-ignore / `ON CONFLICT DO NOTHING` semantics. This must be enforced at the database level, not the application level
- **Service schedule:** 6 services/week across 4 campuses (Friday evening Central; Sunday 7AM English Central; Sunday 10:30AM Bi-language Central; Sunday 10:30AM West; Sunday 10:30AM East; Sunday 10:30AM Hitech City). Schedule is configurable by System Admin — stored in the database as a `service_schedule` table, not hardcoded. The "3 consecutive missed services" alert must query this table to determine which sessions a member could have attended

**RFID reader architecture:** Two-process architecture on each check-in computer. Do NOT read USB devices inside the FastAPI process — multiple uvicorn workers would each attempt to claim the same device.

- **Process 1:** FastAPI web server, `--workers 1`, bound to `127.0.0.1` only (never `0.0.0.0` on the check-in computer — `/rfid/scan` must not be reachable from the network)
- **Process 2:** One `scripts/rfid_reader.py` instance per USB device — a simple loop that reads card scans and posts to `POST /rfid/scan` on localhost with a shared secret header (`X-Reader-Secret` from env). Launch one instance per reader (2 per service).

**Two-tier offline architecture:** Two distinct offline subsystems — do not unify them.

| Context | Mechanism | Where |
|---|---|---|
| RFID check-in offline | SQLite on check-in computer (Python, server-side) | `scripts/rfid_reader.py` writes locally |
| Pastor visit notes offline | `localStorage` via vanilla JS snippet (browser-side) | Jinja2 template on tablet |

SQLite syncs to Supabase **immediately on network reconnect** — not deferred to session close. A member who scans while offline must appear in the system as soon as connectivity returns so the post-service report is accurate.

## RFID Card Lifecycle

The `rfid` module's core state machine — `rfid_cards` table has a `status` column with these values:

```
Pending Approval → Approved → Sent to Print → Printed → Issued → Inactive
```

- **Only Pastors can approve cards** (not Staff, not Admin) — approval is triggered after a home visit is logged on the member's timeline
- Lost or damaged cards are set to `Inactive`; a new card record is created — the old record is never deleted
- Each card has a unique `card_number` linked to exactly one member; one-to-one relationship enforced by DB constraint
- Card history is preserved in the audit trail — deactivating a card does not remove its scan history

## Key Design Decisions

- Members have **no login** — they interact via WhatsApp tokenized links and RFID cards only
- Service sessions are **manually opened and closed by Staff** — RFID is only active during an open session
- Architecture must support migration from free to paid tiers without code rewrites
- Target: $0 infrastructure cost through v1.0
- **WhatsApp v1.1 scope:** "WhatsApp automation" means the CRM generates tokenized registration links and staff share them with members — it does NOT mean automated outbound messaging to members. Member-facing messages are always pastor-initiated. Birthday wishes, encouragement messages, and all member communication require a pastor to review and send manually.
- **WhatsApp token security:** Tokens must be UUIDs (never sequential or short codes). Each token carries an expiry timestamp. Token is invalidated on **first form load** — not on submit — so a forwarded WhatsApp link cannot be opened a second time. Pastors generate a new token if a resend is needed.
- **WhatsApp webhook security:** Verify Meta's `X-Hub-Signature-256` HMAC header on every incoming webhook request before processing the payload. Reject and return 403 without processing if the signature is missing or invalid. This prevents arbitrary POST requests from polluting the member database.

## Data Migration (v1.0 scope)

Salesforce export of 5,000+ member records must be migrated before go-live. ETL lives in `scripts/`.

- **Deduplication strategy:** Match on phone number + name. Merge duplicates — never delete records, even during migration.
- **Incomplete records policy:** Records missing name or phone are flagged for staff review post-import, not blocked pre-import. Data cleanup must not delay go-live.
- **No hard deletes in ETL** — the no-hard-deletes rule applies to migration scripts too. Deactivate or flag; never `DELETE`.
- **Validation step:** After import, verify record counts and spot-check against Salesforce export before cutting over.
- **Member-to-pastor assignment (unvalidated):** It is unconfirmed whether Salesforce tracks which pastor is assigned to which member. Verify this before designing the migration — if the data doesn't exist, 5,000 assignments must be entered manually before attendance alerts, follow-up suggestions, and notifications can function. This is a potential go-live blocker.

## Project Structure

```
pastoralcare360/
├── app/
│   ├── main.py              # FastAPI app factory
│   ├── config.py            # Settings via pydantic-settings
│   ├── database.py          # Supabase client init
│   ├── modules/
│   │   ├── members/         # routes.py, models.py, service.py
│   │   ├── attendance/
│   │   ├── rfid/
│   │   ├── auth/
│   │   ├── whatsapp/
│   │   ├── ai/
│   │   └── pastoral_care/
│   ├── templates/           # Jinja2 HTML templates
│   │   ├── base.html
│   │   └── modules/
│   ├── static/              # CSS, JS, assets
│   └── i18n/                # Babel translation catalogs
│       ├── en/
│       └── te/              # Telugu
├── migrations/              # SQL migration files
├── scripts/
│   ├── rfid_reader.py       # USB reader process — one instance per device, posts to /rfid/scan
│   └── etl/                 # Salesforce data migration tools
├── tests/
├── .env.example
└── requirements.txt
```

## Environment Variables

```bash
# .env.example
SUPABASE_URL=
SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=
WHATSAPP_API_TOKEN=
CLAUDE_API_KEY=
APP_SECRET_KEY=
ENVIRONMENT=development
```

**Key usage rule:** FastAPI server-side code always uses `SUPABASE_SERVICE_ROLE_KEY` — it bypasses RLS for legitimate server operations. Never use the anon key server-side; it will be blocked by RLS policies on protected tables. This app has no client-side JS making direct Supabase calls, so the anon key is only used for Supabase Auth token verification.

## Development Patterns

**HTMX + FastAPI:** HTMX expects HTML fragments in response, not JSON. FastAPI endpoints serving HTMX requests must return `TemplateResponse` with a partial template, not `JSONResponse`. Use `hx-target` + partial templates for all dynamic UI updates. Only use JSON responses for non-HTMX API endpoints (e.g. RFID reader webhook, WhatsApp webhook).

```python
# Correct — HTMX endpoint
@router.get("/members/search")
async def search_members(q: str, request: Request):
    members = await member_service.search(q)
    return templates.TemplateResponse("partials/member_list.html", {"request": request, "members": members})
```

**Supabase SDK:** Use `supabase-py` (official SDK) exclusively for all database operations. Never use `asyncpg`, `psycopg2`, or direct PostgreSQL connections — they bypass Supabase RLS entirely, silently exposing all rows regardless of role. The `supabase-py` client initialized with `SUPABASE_SERVICE_ROLE_KEY` is the only approved server-side database access pattern.

**XSS prevention:** Jinja2 auto-escape must be explicitly enabled for all template file extensions in the `Environment` configuration — do not rely on defaults (`.txt` and `.xml` are not auto-escaped by default). Never pass `autoescape=False`. Set a `Content-Security-Policy` response header that blocks inline scripts (`script-src 'self'`). Member names, prayer requests, and visit notes are user-generated content rendered in templates — treat all as untrusted input.

**APScheduler + free-tier hosting:** APScheduler is in-process — if the Railway/Render dyno sleeps (free tier idles after inactivity), all scheduled jobs stop silently with no error. **Decision:** Keep APScheduler in-process and prevent dyno sleep by registering a free uptime monitor (e.g. UptimeRobot) to ping `GET /health` every 5 minutes. No external cron needed for MVP. **Requirement:** All APScheduler jobs must be idempotent — if the dyno restarts mid-job, the same job may fire twice on recovery without causing duplicate emails or double-writes.

**WeasyPrint + Telugu PDF:** WeasyPrint uses system fonts. Linux deployment containers (Railway/Render) have no Telugu fonts installed — Telugu characters render as squares. Bundle `NotoSansTelugu-Regular.ttf` in `app/static/fonts/` and declare it explicitly in base CSS with `@font-face`. Do not rely on system fonts for any PDF output.

## Development Environment

```bash
# Create and activate virtualenv
python -m venv .venv
source .venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Run the FastAPI dev server
uvicorn app.main:app --reload

# Run tests
pytest

# Run a single test
pytest tests/path/to/test_file.py::test_function_name -v

# Babel i18n workflow (run in order)
pybabel extract -F babel.cfg -o app/i18n/messages.pot .   # extract strings
pybabel update -i app/i18n/messages.pot -d app/i18n        # update catalogs
# (translate app/i18n/te/LC_MESSAGES/messages.po)
pybabel compile -d app/i18n                                 # compile to .mo
```

## Open Design Decisions

These must be resolved with the product owner before building the affected modules — do not make assumptions:

| Decision | Impact if assumed wrong |
|---|---|
| **Pastoral accountability visibility:** What pastor activity data (visit frequency, follow-up rates, response times) is visible to Bishop / Sr. Pastor? | Bishop dashboard and pastor profile design. Positioning as a support tool vs surveillance tool affects adoption. |
| **Prayer request visibility flag:** Can a member mark a prayer request as "pastor-only" (hidden from Care Group Leader)? | Adds a `visibility` enum column to the prayer request data model. Missing it on day one requires a schema migration later. |
| **DPDPA 2023 compliance (pre-development schema blocker):** India's Digital Personal Data Protection Act 2023 grants individuals the right to erasure. The system's no-hard-deletes policy conflicts with this. Requires legal advice — do not resolve with a code decision alone. The likely resolution path is **anonymisation on erasure request**: null all PII columns (`name`, `phone`, `email`, `address`, `dob`, `photo_url`), delete the photo from storage, set `pii_anonymized = true`. Timeline and audit entries display "Member [Removed]". **Schema constraint regardless of legal outcome:** PII fields must be isolated from operational fields (`is_active`, `member_status`, `care_group_id`, `assigned_pastor_id`) in the `members` table from day one — mixing them makes clean anonymisation impossible without breaking referential integrity. Do not begin schema design until the legal question is answered. | `members` table schema cannot be finalised. Also requires member consent mechanism for spiritual journey tracking. |

## Planning Artifacts

- `docs/BRD.md` — Full business requirements: roles, permissions matrix, service schedule, data models, security design, versioned roadmap
- `_bmad-output/planning-artifacts/product-brief-pastoralcare360-2026-03-22.md` — Product brief with UX guidance, user journeys, success metrics, and open design decisions to resolve before building