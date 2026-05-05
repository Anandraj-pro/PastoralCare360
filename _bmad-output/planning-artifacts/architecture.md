---
stepsCompleted: ['step-01-init', 'step-02-context', 'step-03-starter', 'step-04-decisions', 'step-05-patterns', 'step-06-structure', 'step-07-validation', 'step-08-complete']
inputDocuments:
  - _bmad-output/planning-artifacts/prd.md
  - _bmad-output/planning-artifacts/product-brief-pastoralcare360-2026-03-22.md
  - docs/BRD.md
workflowType: 'architecture'
lastStep: 8
status: 'complete'
completedAt: '2026-05-05'
project_name: 'pastoralcare360'
user_name: 'Bhargavigunnam'
date: '2026-05-05'
---

# Architecture Decision Document

_This document builds collaboratively through step-by-step discovery. Sections are appended as we work through each architectural decision together._

## Project Context Analysis

### Requirements Overview

**Functional Requirements: 52 FRs across 8 capability areas**

| Capability Area | FR Range | Scope |
|---|---|---|
| Member Management | FR1–FR8 | Full CRUD, 5 categories, service schedule config |
| Spiritual Journey & Pastoral Notes | FR9–FR16 | 6 entry types, offline note sync |
| RFID Attendance & Check-in | FR17–FR26 | Dual reader, offline, household, session mgmt |
| RFID Card Lifecycle | FR27–FR31 | 6-state machine, Pastor-only approval |
| Reporting & Dashboards | FR32–FR38 | Auto post-service report, Bishop views, AI (v1.2) |
| User & Access Management | FR39–FR44 | RBAC, audit trail, session controls |
| Data Migration | FR45–FR47 | Salesforce ETL, dedup, flag-not-block |
| Compliance & Data Privacy | FR48–FR52 | DSAR anonymisation, bilingual PDF |

**Non-Functional Requirements: 29 NFRs across 6 categories**

Critical NFRs that drive architecture:
- NFR1: RFID scan → photo < 300ms
- NFR6: 500 scans in 15 minutes, 2 simultaneous readers, no loss
- NFR7: 99%+ uptime on service days (Fri + Sun); maintenance Tue–Thu only
- NFR8: Zero attendance records lost to internet outage — ever
- NFR12: RLS enforced at database layer, not UI layer
- NFR26: No hard deletes — deactivation only
- NFR27: PII fields isolated from operational fields in schema
- NFR28: Duplicate scan protection at DB constraint level (not app level)

**Scale & Complexity:**

- Complexity level: **High**
- Primary domain: Full-stack web (FastAPI + HTMX + Supabase) with hardware integration
- User base: 5,000+ members, 4 campuses, ~20 internal users (staff + pastors + admin)
- Peak concurrent load: 500 RFID scans in 15 minutes across 4 simultaneous campus sessions
- Regulatory: DPDPA 2023 (India) — schema blocker

### Technical Constraints & Dependencies

| Constraint | Impact | Non-Negotiable |
|---|---|---|
| `supabase-py` SDK exclusively | No direct PostgreSQL connections — RLS would be bypassed | Yes |
| FastAPI `--workers 1` on check-in computers | RFID two-process architecture — multiple workers each claim USB device | Yes |
| `/rfid/scan` binds to 127.0.0.1 only | Network isolation — RFID endpoint never exposed externally | Yes |
| Babel i18n from first template | Cannot retrofit; full-codebase touch if added late | Yes |
| PII fields isolated in `members` table | DPDPA anonymisation — cannot mix PII and operational columns | Yes |
| $0 infrastructure through v1.0 | Render free tier only (Railway removed free tier 2024); UptimeRobot health ping required | Yes |
| Supabase region: ap-south-1 (Mumbai) | DPDPA data localisation — must be decided before project creation | Yes |
| NotoSansTelugu bundled in app/static/fonts/ | Linux containers have no Telugu fonts; PDF rendering fails without it | Yes |
| SQLite WAL mode on check-in computers | 30-second sync interval; crash safety for offline attendance data | Yes |

### Cross-Cutting Concerns Identified

1. **Authentication & Authorization** — Supabase Auth (JWT), session inactivity timeout, failed login throttling, RLS policies on every member-related table
2. **Audit Trail** — append-only log on every significant action (create/update/deactivate/approve/open/close/login/logout) spanning all modules
3. **No Hard Deletes** — `is_active = false` pattern enforced across application code, ETL scripts, and any admin tooling
4. **Offline Resilience** — two independent subsystems (SQLite server-side, localStorage browser-side) that must not be unified; each has distinct sync triggers and failure modes
5. **Bilingual Output** — `_()` wrapper on all user-facing strings; Babel compile step in CI; Telugu font in PDF pipeline
6. **Security Headers** — CSP (`script-src 'self'`), HSTS, X-Frame-Options on every response; Jinja2 auto-escape for all file extensions
7. **RFID Replay Protection** — unique DB constraint `(card_id, session_id)`, `ON CONFLICT DO NOTHING`; enforced at DB not application layer
8. **DPDPA Compliance** — PII column isolation in `members` table; DSAR anonymisation flow; consent statement in walk-in capture UI
9. **Free-Tier Dyno Management** — APScheduler in-process; all jobs idempotent; UptimeRobot pings `GET /health` every 5 minutes
10. **Member Photo Pipeline** — one photo per member, URL precomputed on member record, served via Supabase Storage CDN (sub-300ms constraint)

---

## Starter Template Evaluation

### Primary Technology Domain

Full-stack Python web application — server-rendered MPA with hardware integration. Tech stack pre-decided in PRD and CLAUDE.md.

### Starter Options Considered

| Option | Status | Reason Excluded |
|---|---|---|
| FastAPI Full-Stack Template (official) | Excluded | React frontend — incompatible with Jinja2/HTMX paradigm |
| fastapi-scaffold CLI | Excluded | No HTMX/Jinja2, no Supabase integration |
| fastapi-scaffold-base | Excluded | MongoDB-specific, not PostgreSQL/Supabase |
| fastapi-htmx (PyPI decorator library) | Include as dependency | Reduces HTMX endpoint boilerplate |

### Selected Approach: Custom Scaffold

**Rationale:** No maintained starter template combines FastAPI + Jinja2 + HTMX + Supabase. The project structure is fully defined in CLAUDE.md and must be treated as the scaffold specification. A manual bootstrap prevents inheriting architectural decisions from a mismatched starter.

**Initialization Commands:**

```bash
# Create virtual environment and install dependencies
python -m venv .venv
source .venv/bin/activate
pip install fastapi uvicorn jinja2 python-multipart supabase \
    fastapi-htmx apscheduler babel weasyprint pillow \
    evdev pyserial aiofiles python-dotenv

# Babel i18n setup (must run before first template)
pybabel extract -F babel.cfg -o app/i18n/messages.pot .
pybabel init -i app/i18n/messages.pot -d app/i18n -l en
pybabel init -i app/i18n/messages.pot -d app/i18n -l te
```

**Directory Structure (per CLAUDE.md):**

```
pastoralcare360/
├── app/
│   ├── main.py              # FastAPI app factory
│   ├── config.py            # pydantic-settings
│   ├── database.py          # Supabase client init
│   ├── modules/
│   │   ├── members/         # routes.py, models.py, service.py
│   │   ├── attendance/
│   │   ├── rfid/
│   │   ├── auth/
│   │   ├── whatsapp/
│   │   ├── ai/
│   │   └── pastoral_care/
│   ├── templates/
│   ├── static/
│   │   └── fonts/           # NotoSansTelugu-Regular.ttf MUST be here
│   └── i18n/en/ + i18n/te/
├── migrations/
├── scripts/
│   ├── rfid_reader.py       # Separate process per USB device
│   └── etl/
└── tests/
```

**Architectural Decisions Established by Custom Scaffold:**

- **Language:** Python 3.11+
- **Framework:** FastAPI (async-first, single worker on check-in computers)
- **Templating:** Jinja2 with auto-escape enforced for ALL file extensions
- **Frontend interactivity:** HTMX (partial HTML responses only — no JSONResponse for UI endpoints)
- **Database client:** supabase-py exclusively (never asyncpg/psycopg2)
- **i18n:** Babel (English + Telugu) wired before first template written
- **PDF:** WeasyPrint + Pillow + NotoSansTelugu font bundled in app/static/fonts/
- **Offline (RFID):** SQLite with WAL mode on check-in computers
- **Offline (pastor notes):** localStorage via vanilla JS snippet in Jinja2 templates
- **Process management:** Two processes per check-in computer (FastAPI + rfid_reader.py per USB device)
- **Scheduling:** APScheduler in-process with UptimeRobot health ping

**Note:** Project scaffold creation is the first implementation story (Epic 1, Story 1).

---

## Core Architectural Decisions

### Decision Priority Analysis

**Critical Decisions (Block Implementation):**
- Hosting: Render (Railway free tier removed 2024 — $0 constraint requires Render)
- Supabase region: ap-south-1 (Mumbai) — must be set before project creation
- Migration tool: Supabase CLI — must be installed before schema work begins
- CSS framework: Tailwind CSS v4 — must be chosen before first template

**Important Decisions (Shape Architecture):**
- HTMX error pattern: HTTP 422 + error partial into #error-banner div
- Logging: Loguru (structured output, zero-config)
- CI/CD: Render auto-deploy on push to main + GitHub Actions for pytest only

**Deferred Decisions (Post-MVP):**
- Caching layer (Redis) — not needed at 5,000 members on free tier
- API rate limiting — internal tool, no public API in v1.0
- HTMX 4.0 upgrade — wait for stable release; 2.x is production-ready

### Data Architecture

**Database:** Supabase PostgreSQL (managed, ap-south-1 region)
- Client: supabase-py 2.29.0 (service role key server-side only)
- Migrations: Supabase CLI (`supabase db push`) — SQL files in `/migrations/`
- No ORM: supabase-py SDK handles all queries; no SQLAlchemy, no asyncpg
- Offline store: SQLite (WAL mode) on check-in computers only — `scripts/rfid_reader.py`

**Data validation:** Pydantic v2 models for all request/response schemas (included with FastAPI 0.136.1)

**Caching:** None in v1.0. Photo URLs precomputed on member record and served from Supabase Storage CDN — no application-level cache required at this scale.

**Backup:** Supabase point-in-time recovery (built-in) + weekly Google Drive CSV snapshot via APScheduler job.

### Authentication & Security

**Auth provider:** Supabase Auth — Email/Password primary; Google SSO optional; Phone OTP for staff
**JWT handling:** Supabase Auth issues JWTs; FastAPI middleware validates on every request using Supabase public key
**Session storage:** HttpOnly cookie (not localStorage) — prevents XSS token theft; compatible with HTMX partial requests
**Session expiry:** 8 hours inactivity timeout (configurable by Admin via Supabase Auth settings)
**RLS:** All member tables have RLS policies enforced at database layer. Role mapped from JWT custom claim (`role`: admin / pastor / staff)
**Login throttling:** Supabase Auth built-in rate limiting on failed login attempts
**Security headers middleware:** Applied as FastAPI middleware on all responses

### API & Communication Patterns

**Pattern:** HTMX MPA — all UI endpoints return `TemplateResponse` (HTML partials), never `JSONResponse`

**JSON endpoints (exceptions):**
- `POST /rfid/scan` — RFID reader process webhook (localhost only, X-Reader-Secret required)
- `POST /whatsapp/webhook` — Meta webhook (X-Hub-Signature-256 verified before processing)

**Error handling standard:**
- HTTP 422 → FastAPI validation errors → rendered into `partials/error_banner.html`
- HTTP 403/401 → redirect to login page
- HTTP 500 → rendered into `partials/error_banner.html` with generic message (no stack trace exposed)
- HTMX target: `#error-banner` div present in base template; auto-clears on next successful response

**API versioning:** None — internal tool only, no external consumers in v1.0

### Frontend Architecture

**Templating:** Jinja2 (auto-escape enabled for ALL extensions: .html, .htm, .xml, .txt)
**Interactivity:** HTMX 2.0.9 — loaded from CDN in base template
**CSS:** Tailwind CSS v4 — CDN in development; CLI build for production (purged ~10KB output)
**Fonts:** System font stack for UI; NotoSansTelugu-Regular.ttf bundled for PDF only
**Offline (pastor notes):** Vanilla JS snippet in Jinja2 template using localStorage — no framework, ~20 lines
**Real-time (check-in feed):** HTMX polling `hx-trigger="every 1s"` on `#scan-feed` div — no WebSockets

**Component conventions:**
- Partial templates in `app/templates/partials/`
- Base layout in `app/templates/base.html`
- Module templates in `app/templates/modules/<module_name>/`

### Infrastructure & Deployment

**Hosting:** Render (free tier — 750 hours/month web service)
- FastAPI app: Render Web Service
- APScheduler runs in-process (no separate worker on Render)
- Check-in computers: FastAPI runs locally (`uvicorn app.main:app --workers 1 --host 127.0.0.1`)

**Dyno sleep prevention:** UptimeRobot pings `GET /health` every 5 minutes (free plan)

**CI/CD:**
- Render: Auto-deploy on push to `main` branch (native Render integration)
- GitHub Actions: Single workflow — `pytest` on every PR; no deployment pipeline needed

**Environment management:** `.env` file (local) + Render environment variables (production). pydantic-settings loads from environment with type validation.

**Logging:** Loguru — structured JSON output in production, human-readable in development. Log level controlled by `ENVIRONMENT` env var.

**Monitoring:** UptimeRobot (free) for uptime + Render built-in metrics for memory/CPU

### Technology Version Registry

| Technology | Version | Pinned |
|---|---|---|
| Python | 3.12 | Yes |
| FastAPI | 0.136.1 | Yes |
| supabase-py | 2.29.0 | Yes |
| HTMX | 2.0.9 | Yes (CDN) |
| Tailwind CSS | v4 (latest) | CDN dev / CLI prod |
| Pydantic | v2 (bundled with FastAPI) | Yes |
| Babel | 2.x (latest) | Yes |
| WeasyPrint | latest stable | Yes |
| Loguru | latest stable | Yes |
| APScheduler | 3.x | Yes |
| SQLite | Built-in Python | N/A |

### Decision Impact Analysis

**Implementation Sequence (order matters):**
1. Create Supabase project in ap-south-1 region
2. Scaffold project directory per CLAUDE.md structure
3. Wire Babel i18n before writing any template
4. Set up Supabase CLI and run initial migrations
5. Implement auth middleware + RLS policies before any member data is written
6. Implement audit trail model before any CRUD operations
7. Build RFID reader process before attendance UI

**Cross-Component Dependencies:**
- Supabase Auth → all modules (JWT validation in middleware)
- Audit trail → all write operations (must exist before members, attendance, RFID modules)
- Babel → all templates (must be wired before first template)
- SQLite offline → RFID attendance only (isolated from main app)
- NotoSansTelugu font → PDF reports only (WeasyPrint pipeline)

---

## Implementation Patterns & Consistency Rules

### Naming Patterns

**Database Naming Conventions:**
- Tables: `snake_case`, plural — `members`, `rfid_cards`, `service_sessions`, `audit_logs`
- Columns: `snake_case` — `member_id`, `is_active`, `created_at`, `pii_anonymized`
- Foreign keys: `{referenced_table_singular}_id` — `member_id`, `session_id`, `pastor_id`
- Primary keys: always `id` (UUID type)
- Indexes: `idx_{table}_{column(s)}` — `idx_members_phone`, `idx_attendance_session_card`
- Unique constraints: `uq_{table}_{column(s)}` — `uq_attendance_session_card`

**API / Route Naming Conventions:**
- Resource routes: plural, snake_case path segments — `/members`, `/rfid_cards`, `/service_sessions`
- Route parameters: `{id}` format — `/members/{member_id}`
- Query parameters: snake_case — `?search_query=`, `?campus_id=`
- HTMX partial endpoints: prefix with `partials/` in template path, not in URL
- Webhook endpoints: `/webhooks/{provider}` — `/webhooks/rfid`, `/webhooks/whatsapp`

**Python Code Naming:**
- Functions/methods: `snake_case` — `get_member_by_id()`, `log_home_visit()`
- Classes: `PascalCase` — `MemberService`, `AttendanceRouter`
- Pydantic models: `PascalCase` with suffix — `MemberCreate`, `MemberUpdate`, `MemberResponse`
- Constants: `UPPER_SNAKE_CASE` — `MAX_SCAN_RATE`, `OFFLINE_SYNC_INTERVAL`
- Template variables passed to Jinja2: `snake_case` — `{"member": member, "session_id": sid}`

**File Naming:**
- Python modules: `snake_case.py` — `routes.py`, `service.py`, `models.py`
- Templates: `snake_case.html` — `member_profile.html`, `scan_feed.html`
- Partial templates: prefixed with `_` — `_member_card.html`, `_error_banner.html`
- Migration files: `{timestamp}_{description}.sql` — `20260505_001_create_members.sql`

### Structure Patterns

**Module Organization (all modules follow this pattern):**

```
app/modules/{module_name}/
├── routes.py      # FastAPI router — only HTTP handling, no business logic
├── service.py     # Business logic — calls supabase-py, returns domain objects
└── models.py      # Pydantic models for request validation and response schemas
```

**Template Organization:**

```
app/templates/
├── base.html                          # Base layout with #error-banner, #flash div
├── modules/{module_name}/
│   ├── index.html                     # Full page for module list view
│   ├── detail.html                    # Full page for single record view
│   └── _partials/
│       ├── _card.html                 # Preview card (used by search)
│       ├── _form.html                 # Create/edit form partial
│       └── _timeline_entry.html       # Reusable timeline entry partial
└── partials/
    ├── _error_banner.html             # Shared error display (HTMX target)
    └── _flash.html                    # Shared success flash message
```

**Test Organization:**

```
tests/
├── unit/{module_name}/                # Pure function tests, no DB
├── integration/{module_name}/         # Tests against real Supabase (test project)
└── conftest.py                        # Shared fixtures, test Supabase client
```

### Format Patterns

**HTMX Response Rule (non-negotiable):**

```python
# CORRECT — HTMX endpoint
@router.get("/members/search")
async def search_members(q: str, request: Request):
    members = await member_service.search(q)
    return templates.TemplateResponse(
        "modules/members/_partials/_card.html",
        {"request": request, "members": members}
    )

# WRONG — never for UI endpoints
@router.get("/members/search")
async def search_members(q: str):
    return {"members": [...]}  # ❌
```

**Error Response Pattern:**

```python
async def render_error(request: Request, message: str, status: int = 422):
    return templates.TemplateResponse(
        "partials/_error_banner.html",
        {"request": request, "message": message},
        status_code=status
    )
```

**Supabase Query Pattern:**

```python
# CORRECT — supabase-py SDK only
result = supabase.table("members").select("*").eq("id", member_id).execute()

# WRONG — bypasses RLS
conn = await asyncpg.connect(...)  # ❌
engine = create_engine(...)        # ❌
```

**Date/Time Format:**
- Database: ISO 8601 UTC — `2026-05-05T10:30:00Z`
- Templates: format via Babel `format_datetime()` per locale
- Python: always `datetime.utcnow()` — never `datetime.now()`
- Booleans: `True`/`False` in Python, `true`/`false` in SQL — never 1/0

### Process Patterns

**Authentication — every protected route:**

```python
@router.get("/members")
async def list_members(
    request: Request,
    current_user: dict = Depends(get_current_user)  # Always inject, never skip
):
    ...
```

**Audit Trail — every write operation:**

```python
await audit_service.log(
    user_id=current_user["id"],
    action="update",              # create | update | deactivate | approve | open | close
    entity_type="member",
    entity_id=member_id,
    before=before_state,
    after=after_state
)
```

**No Hard Delete:**

```python
# CORRECT
await supabase.table("members").update({"is_active": False}).eq("id", id).execute()

# WRONG — never
await supabase.table("members").delete().eq("id", id).execute()  # ❌
```

**i18n — every user-facing string:**

```python
# Python
from babel.support import gettext as _
message = _("Member not found")

# Jinja2
{{ _("Search members") }}
```

**RFID Webhook Security — validate secret first:**

```python
@router.post("/rfid/scan")
async def rfid_scan(request: Request, payload: RFIDScanPayload):
    if request.headers.get("X-Reader-Secret") != settings.rfid_reader_secret:
        raise HTTPException(403)  # Must be first — before any DB access
    ...
```

**APScheduler Jobs — all jobs must be idempotent:**

```python
@scheduler.scheduled_job("cron", day_of_week="mon", hour=7)
async def weekly_bishop_summary():
    logger.info("weekly_bishop_summary: start")
    # Idempotent logic — safe to run twice
    logger.info("weekly_bishop_summary: complete")
```

### Enforcement Guidelines

**All AI Agents MUST:**
- Use `supabase-py` SDK for all DB operations — never asyncpg, never raw SQL via other drivers
- Return `TemplateResponse` for all UI routes — never `JSONResponse` for UI endpoints
- Wrap all user-facing strings in `_()` — no hardcoded English strings in templates or Python
- Log to audit table on every write operation before returning a response
- Use `is_active = False` for deactivation — never issue a `DELETE` statement on member data
- Validate `X-Reader-Secret` as the FIRST operation in `/rfid/scan`
- Validate `X-Hub-Signature-256` as the FIRST operation in `/whatsapp/webhook`
- Never expose stack traces or internal error details in HTTP responses
- Use `async def` for all route handlers; sync def only for CPU-bound pure functions

**Anti-Patterns (forbidden):**
```python
import asyncpg                          # ❌ bypasses RLS
return JSONResponse({"member": data})   # ❌ for UI endpoints
<button>Search</button>                 # ❌ not i18n wrapped
supabase.table("x").delete()...         # ❌ hard delete
# (write without audit log)             # ❌ audit trail missing
time.sleep(5)                           # ❌ blocks event loop in async context
```

---

## Project Structure & Boundaries

### Complete Project Directory Structure

```
pastoralcare360/
│
├── .env.example                        # Required env vars (no values)
├── .env                                # Local secrets (gitignored)
├── .gitignore
├── requirements.txt                    # Pinned versions
├── babel.cfg                           # Babel extraction config
├── render.yaml                         # Render deployment config
├── pytest.ini
│
├── .github/
│   └── workflows/
│       └── test.yml                    # pytest on every PR
│
├── app/
│   ├── main.py                         # FastAPI app factory, middleware, router mounts
│   ├── config.py                       # pydantic-settings: all env vars typed
│   ├── database.py                     # Supabase client singleton (service role key)
│   ├── deps.py                         # Shared FastAPI dependencies (get_current_user, etc.)
│   │
│   ├── middleware/
│   │   ├── auth.py                     # JWT validation from HttpOnly cookie
│   │   └── security_headers.py         # CSP, HSTS, X-Frame-Options on all responses
│   │
│   ├── modules/
│   │   ├── auth/                       # FR39–FR44: User & Access Management
│   │   │   ├── routes.py               # /auth/login, /auth/logout, /auth/callback
│   │   │   ├── service.py              # Supabase Auth wrapper, role extraction from JWT
│   │   │   └── models.py               # LoginRequest, UserSession
│   │   │
│   │   ├── members/                    # FR1–FR16: Member Management + Spiritual Journey
│   │   │   ├── routes.py               # /members, /members/{id}, /members/search
│   │   │   ├── service.py              # CRUD, search, deactivation, MC-4 auto-flag
│   │   │   ├── models.py               # MemberCreate, MemberUpdate, MemberResponse
│   │   │   └── timeline/
│   │   │       ├── routes.py           # /members/{id}/timeline, /members/{id}/timeline/entries
│   │   │       ├── service.py          # log_home_visit, log_phone_call, log_milestone, etc.
│   │   │       └── models.py           # HomeVisitCreate, MilestoneCreate, TimelineEntryResponse
│   │   │
│   │   ├── attendance/                 # FR17–FR26: RFID Attendance & Check-in
│   │   │   ├── routes.py               # /sessions, /sessions/{id}/open, /sessions/{id}/close
│   │   │   │                           # /rfid/scan (127.0.0.1 only), /sessions/{id}/walkin
│   │   │   ├── service.py              # Session lifecycle, household check-in, Seeder tracking
│   │   │   └── models.py               # SessionCreate, ScanPayload, WalkInCreate
│   │   │
│   │   ├── rfid/                       # FR27–FR31: RFID Card Lifecycle
│   │   │   ├── routes.py               # /rfid/cards, /rfid/cards/{id}/approve
│   │   │   ├── service.py              # Card state machine, print workflow
│   │   │   └── models.py               # RFIDCardCreate, RFIDCardUpdate, CardStatus enum
│   │   │
│   │   ├── reports/                    # FR32–FR36: Reporting & Dashboards
│   │   │   ├── routes.py               # /reports/session/{id}, /reports/bishop, /reports/pastor/{id}
│   │   │   ├── service.py              # Post-service delta query, missed attendance, Seeder pipeline
│   │   │   └── models.py               # SessionReport, BishopDashboard, PastorAlert
│   │   │
│   │   ├── admin/                      # FR39, FR48–FR50: Admin + DSAR
│   │   │   ├── routes.py               # /admin/users, /admin/dsar/{member_id}, /admin/health
│   │   │   ├── service.py              # User management, PII anonymisation, reader health
│   │   │   └── models.py               # UserCreate, DSARRequest, HealthStatus
│   │   │
│   │   ├── whatsapp/                   # FR37 (v1.1): WhatsApp integration
│   │   │   ├── routes.py               # /webhooks/whatsapp (X-Hub-Signature-256 verified first)
│   │   │   ├── service.py              # Token generation, webhook processing, bishop push
│   │   │   └── models.py               # WebhookPayload, RegistrationToken
│   │   │
│   │   ├── ai/                         # FR38 (v1.2): AI dashboards
│   │   │   ├── routes.py               # /ai/bishop-dashboard
│   │   │   ├── service.py              # Claude API calls, trend analysis
│   │   │   └── models.py               # AIInsight, TrendAnalysis
│   │   │
│   │   └── pastoral_care/              # v2.0+: Marriages, dedications, hospital visits
│   │       ├── routes.py
│   │       ├── service.py
│   │       └── models.py
│   │
│   ├── templates/
│   │   ├── base.html                   # Layout: nav, #error-banner, #flash, Tailwind, HTMX CDN
│   │   ├── modules/
│   │   │   ├── auth/
│   │   │   │   └── login.html
│   │   │   ├── members/
│   │   │   │   ├── index.html          # Member list with search
│   │   │   │   ├── detail.html         # Full member profile + timeline
│   │   │   │   ├── create.html
│   │   │   │   └── _partials/
│   │   │   │       ├── _card.html      # Preview card (3 key data points)
│   │   │   │       ├── _form.html      # Create/edit form partial
│   │   │   │       ├── _timeline.html  # Unified chronological feed
│   │   │   │       └── _timeline_entry.html
│   │   │   ├── attendance/
│   │   │   │   ├── session.html        # Check-in screen (HTMX poll, offline indicator)
│   │   │   │   └── _partials/
│   │   │   │       ├── _scan_feed.html # Live scan list (hx-trigger="every 1s")
│   │   │   │       └── _walkin_form.html
│   │   │   ├── rfid/
│   │   │   │   └── _partials/
│   │   │   │       └── _card_approval.html
│   │   │   ├── reports/
│   │   │   │   ├── session_report.html
│   │   │   │   └── bishop_dashboard.html
│   │   │   └── admin/
│   │   │       ├── users.html
│   │   │       ├── health.html
│   │   │       └── dsar.html
│   │   └── partials/
│   │       ├── _error_banner.html      # HTMX swap target for all errors
│   │       └── _flash.html             # Success messages
│   │
│   ├── static/
│   │   ├── css/
│   │   │   └── main.css               # Tailwind CLI output (production)
│   │   ├── js/
│   │   │   └── offline_notes.js       # localStorage snippet for pastor offline notes
│   │   └── fonts/
│   │       └── NotoSansTelugu-Regular.ttf  # MUST exist — WeasyPrint Telugu PDF
│   │
│   └── i18n/
│       ├── messages.pot               # Extracted strings (generated by pybabel extract)
│       ├── en/LC_MESSAGES/
│       │   ├── messages.po
│       │   └── messages.mo            # Compiled (generated by pybabel compile)
│       └── te/LC_MESSAGES/
│           ├── messages.po            # Telugu translations
│           └── messages.mo            # Compiled
│
├── migrations/                        # Supabase CLI SQL migrations (ordered)
│   ├── 20260505_001_create_members.sql
│   ├── 20260505_002_create_audit_logs.sql
│   ├── 20260505_003_create_rfid_cards.sql
│   ├── 20260505_004_create_service_sessions.sql
│   ├── 20260505_005_create_attendance.sql
│   ├── 20260505_006_create_service_schedule.sql
│   └── 20260505_007_create_rls_policies.sql
│
├── scripts/
│   ├── rfid_reader.py                  # USB reader process — one instance per device
│   └── etl/                            # FR45–FR47: Salesforce migration
│       ├── salesforce_export.py        # Read Salesforce CSV export
│       ├── transform.py                # Dedup by phone+name, flag missing fields
│       ├── load.py                     # Insert to Supabase via service role key
│       └── migration_report.py         # Post-import report
│
└── tests/
    ├── conftest.py                     # Supabase test client, shared fixtures
    ├── unit/
    │   ├── members/test_member_service.py
    │   ├── attendance/test_session_service.py
    │   └── rfid/test_card_state_machine.py
    └── integration/
        ├── members/test_member_routes.py
        └── attendance/test_rfid_scan.py
```

### Architectural Boundaries

**API Boundaries:**

| Boundary | Direction | Auth | Notes |
|---|---|---|---|
| Browser → FastAPI | HTMX requests | HttpOnly JWT cookie | All UI interactions |
| rfid_reader.py → FastAPI `/rfid/scan` | localhost POST | X-Reader-Secret header | Bound to 127.0.0.1 only |
| Meta → FastAPI `/webhooks/whatsapp` | Inbound POST | X-Hub-Signature-256 HMAC | Verified before DB access |
| FastAPI → Supabase | supabase-py SDK | Service role key | Server-side only |
| FastAPI → Supabase Storage | supabase-py SDK | Service role key | Photo upload/CDN URL |
| APScheduler → FastAPI internals | In-process call | N/A | Weekly bishop push, CSV backup |

**Data Boundaries:**

| Store | Owner | Access Pattern |
|---|---|---|
| Supabase PostgreSQL | All modules | supabase-py SDK + RLS — service role server-side |
| Supabase Storage | `members/` module | Photo upload on registration; CDN URL on member record |
| SQLite (check-in computer) | `scripts/rfid_reader.py` | Writes during offline; syncs to Supabase on reconnect |
| localStorage (browser) | `offline_notes.js` | Pastor visit note buffer; syncs to timeline API on reconnect |
| Google Drive | APScheduler backup job | Append-only weekly CSV snapshot |

### Requirements to Structure Mapping

| FR Range | Capability Area | Primary Location |
|---|---|---|
| FR1–FR8 | Member Management | `app/modules/members/` |
| FR9–FR16 | Spiritual Journey & Notes | `app/modules/members/timeline/` |
| FR17–FR26 | RFID Attendance & Check-in | `app/modules/attendance/` + `scripts/rfid_reader.py` |
| FR27–FR31 | RFID Card Lifecycle | `app/modules/rfid/` |
| FR32–FR36 | Reporting & Dashboards | `app/modules/reports/` |
| FR37 (v1.1) | WhatsApp Bishop Push | `app/modules/whatsapp/` |
| FR38 (v1.2) | AI Dashboard | `app/modules/ai/` |
| FR39–FR44 | User & Access Management | `app/modules/auth/` + `app/modules/admin/` |
| FR45–FR47 | Data Migration | `scripts/etl/` |
| FR48–FR50 | DSAR Anonymisation | `app/modules/admin/` |
| FR51–FR52 | Internationalisation | `app/i18n/` + all templates |

**Cross-Cutting Concerns → Locations:**

| Concern | Location |
|---|---|
| JWT auth validation | `app/middleware/auth.py` + `app/deps.py` |
| Security headers | `app/middleware/security_headers.py` |
| Audit trail | `app/modules/admin/service.py` (audit_service) — imported by all write modules |
| Error banner | `app/templates/partials/_error_banner.html` |
| i18n | `app/i18n/` — `_()` in all Python + Jinja2 files |
| Health endpoint | `app/main.py` — `GET /health` (UptimeRobot ping target) |

### Data Flow

**RFID Check-in (online):**
```
USB scan → rfid_reader.py → POST /rfid/scan (localhost, X-Reader-Secret)
→ attendance service → Supabase INSERT attendance (ON CONFLICT DO NOTHING)
→ return member photo URL → HTMX swaps into #scan-feed
```

**RFID Check-in (offline):**
```
USB scan → rfid_reader.py → SQLite INSERT (WAL mode)
→ [network restored] → sync job: POST /rfid/scan per queued scan
→ Supabase INSERT (ON CONFLICT DO NOTHING) → SQLite record cleared
```

**Pastor Visit Note (offline):**
```
Pastor enters note on phone → localStorage save → "Saved locally" shown
→ [next API call succeeds] → offline_notes.js → POST /members/{id}/timeline
→ Supabase INSERT timeline entry → localStorage cleared
```

**Post-Service Report:**
```
Staff closes session → POST /sessions/{id}/close
→ report service: SELECT active MC-1 members EXCEPT session attendees (delta query)
→ WeasyPrint renders PDF (NotoSansTelugu for Telugu names)
→ report served at GET /reports/session/{id}
```

---

## Architecture Validation Results

### Coherence Validation ✅

**Decision Compatibility:**
All technology choices are compatible. FastAPI 0.136.1 + Python 3.12 + supabase-py 2.29.0 + HTMX 2.0.9 + Tailwind v4 are current stable releases with no version conflicts. The two-process RFID architecture (FastAPI `--workers 1` + `rfid_reader.py` per device) is internally consistent — single worker prevents USB device contention and the localhost-only binding correctly isolates the scan endpoint. HttpOnly cookie JWT is fully compatible with HTMX (cookies are automatically included in all HTMX requests). APScheduler in-process + UptimeRobot health ping is the correct solution for Render free tier dyno sleep prevention.

**Pattern Consistency:**
All patterns align with and enforce architectural decisions. The HTMX `TemplateResponse` rule is documented with an explicit correct example and an explicit wrong example. The `supabase-py` exclusivity rule is enforced at both the pattern level and the anti-pattern list. The no-hard-delete pattern covers application code, ETL scripts, and admin tooling. The audit trail pattern covers all six write action types. Both RFID and WhatsApp webhook handlers specify "validate secret first, before any DB access" — a consistent pattern across all inbound webhook types.

**Structure Alignment:**
The module structure maps directly to FR capability areas with no gaps or overlaps. `app/modules/members/timeline/` correctly separates the spiritual journey sub-concern from member CRUD. `scripts/etl/` sits outside `app/` — correct, as ETL is a run-once migration tool, not a live application module. `app/templates/modules/{module}/` mirrors `app/modules/` exactly, making template ownership unambiguous for all implementers.

### Requirements Coverage Validation ✅

**Functional Requirements (52 FRs):**

| FR Range | Capability Area | Covered By | Status |
|---|---|---|---|
| FR1–FR8 | Member Management | `app/modules/members/` | ✅ Full |
| FR9–FR16 | Spiritual Journey & Notes | `app/modules/members/timeline/` | ✅ Full |
| FR17–FR26 | RFID Attendance & Check-in | `app/modules/attendance/` + `scripts/rfid_reader.py` | ✅ Full |
| FR27–FR31 | RFID Card Lifecycle | `app/modules/rfid/` | ✅ Full |
| FR32–FR36 | Reporting & Dashboards | `app/modules/reports/` | ✅ Full |
| FR37 | WhatsApp (v1.1) | `app/modules/whatsapp/` | ✅ Stubbed |
| FR38 | AI Dashboard (v1.2) | `app/modules/ai/` | ✅ Stubbed |
| FR39–FR44 | User & Access Management | `app/modules/auth/` + `app/modules/admin/` | ✅ Full |
| FR45–FR47 | Data Migration | `scripts/etl/` | ✅ Full |
| FR48–FR50 | DSAR Anonymisation | `app/modules/admin/` | ✅ Full |
| FR51–FR52 | Internationalisation | `app/i18n/` + all templates | ✅ Full |

**Non-Functional Requirements (29 NFRs):**

| NFR | Requirement | Architecture Response | Status |
|---|---|---|---|
| NFR1 | RFID scan → photo < 300ms | Photo URL precomputed on member record; served from Supabase Storage CDN | ✅ |
| NFR6 | 500 scans / 15 min, 2 simultaneous readers | Unique DB constraint + `ON CONFLICT DO NOTHING`; two-process isolation | ✅ |
| NFR7 | 99%+ uptime on service days | Render + UptimeRobot prevents dyno sleep; maintenance window Tue–Thu | ✅ |
| NFR8 | Zero attendance data lost to outage | SQLite WAL mode + sync on network reconnect | ✅ |
| NFR12 | RLS at database layer, not UI | `supabase-py` service role key; RLS policies in migrations/007 | ✅ |
| NFR26 | No hard deletes | `is_active = False` enforced at code, ETL, and anti-pattern level | ✅ |
| NFR27 | PII fields isolated from operational fields | DPDPA constraint documented; PII isolation is a schema design requirement | ✅ |
| NFR28 | Duplicate scan protection at DB level | `uq_attendance_session_card` unique constraint + `ON CONFLICT DO NOTHING` | ✅ |
| NFR (security) | XSS prevention | Jinja2 auto-escape for all extensions + `script-src 'self'` CSP header | ✅ |
| NFR (security) | RFID endpoint isolation | `/rfid/scan` binds to 127.0.0.1 only; `X-Reader-Secret` validated first | ✅ |
| NFR (compliance) | DPDPA data localisation | Supabase region ap-south-1 (Mumbai) — set before project creation | ✅ |

### Implementation Readiness Validation ✅

**Decision Completeness:**
All critical decisions are documented with specific versions (Technology Version Registry). Two-process RFID architecture has exact binding requirements (`127.0.0.1`, `--workers 1`, `X-Reader-Secret`). Implementation sequence is defined with ordering rationale — auth + RLS before member data; audit trail before any CRUD operations. Cross-component dependencies are explicitly mapped.

**Structure Completeness:**
Every file in the directory tree is named and described. Migration files follow the `{timestamp}_{seq}_{description}.sql` pattern. Partial templates follow the `_prefix` convention. The architectural boundaries table covers all six integration points with auth mechanism for each.

**Pattern Completeness:**
All six major process patterns have working code examples. The anti-pattern list covers all known failure modes with inline annotations. APScheduler idempotency requirement is explicit. Both offline subsystems (SQLite server-side, localStorage browser-side) are fully specified with distinct sync triggers and documented as non-unifiable.

### Gap Analysis Results

**Critical Gap — Corrected:**

The Technical Constraints table previously stated `Railway/Render free tier` but Railway removed its free tier in 2024. The constraint table has been corrected to `Render free tier only`. The Core Architectural Decisions section (Hosting) was already correct. This correction closes the inconsistency — all references to hosting now consistently specify Render.

**Important Gaps — Documented for Implementation Phase:**

1. **CSRF posture decision** — HttpOnly cookies protect against XSS token theft but not CSRF. For this internal staff tool with no public-facing endpoints in v1.0, CSRF risk is accepted as low: all consumers of the mutation endpoints are authenticated staff on known devices. This decision must be revisited if any public-facing endpoints are added post-v2.0. No code change required for v1.0; document this risk in `docs/security-decisions.md` before launch.

2. **Unpinned dependency versions** — Babel, WeasyPrint, Loguru, and APScheduler are listed as `latest stable` or `2.x / 3.x` in the Technology Version Registry. Exact versions must be pinned in `requirements.txt` during the scaffold story. Use `pip freeze` after initial install and commit the lockfile output.

3. **RLS policy SQL not specified** — `migrations/007_create_rls_policies.sql` is in the structure but the policy logic (e.g., Care Group Leader filter: `member.care_group_id = auth.uid()`) lives in CLAUDE.md's Role Hierarchy section, not the architecture document. Implementation agents must reference CLAUDE.md during schema migration work. This is resolved in v1.0 implementation, not architecture.

4. **`render.yaml` content not specified** — Minimum required content: start command `uvicorn app.main:app --host 0.0.0.0 --port $PORT`, Python runtime `python-3.12.0`, and the full environment variable list from `.env.example`. Specify during scaffold story.

**Nice-to-Have Gaps:**

- `GET /health` response schema not specified — a `{"status": "ok"}` JSON response is sufficient for UptimeRobot; define during scaffold story
- `conftest.py` test fixture pattern not described — define during first test implementation story
- Session inactivity timeout middleware detail not specified — Supabase Auth handles this via JWT expiry; 8-hour timeout is configured in Supabase Auth dashboard settings, not in application code

### Validation Issues Addressed

**Constraint table Railway/Render inconsistency:** Corrected in this step — constraint table now reads "Render free tier only (Railway removed free tier 2024)".

**CSRF posture:** Explicitly documented as an accepted low risk for this internal tool with a revisit trigger (public-facing features post-v2.0).

**Unpinned versions:** Deferred to scaffold story with specific action (pip freeze → commit). Not a documentation gap in the architecture; it is an implementation-time action.

### Architecture Completeness Checklist

**✅ Requirements Analysis**
- [x] Project context thoroughly analyzed (52 FRs, 29 NFRs, 10 cross-cutting concerns)
- [x] Scale and complexity assessed (High; 5,000 members; 500 scans/15 min peak)
- [x] Technical constraints identified (9 non-negotiable constraints)
- [x] Cross-cutting concerns mapped to specific code locations

**✅ Architectural Decisions**
- [x] Critical decisions documented with versions (Technology Version Registry)
- [x] Technology stack fully specified
- [x] Integration patterns defined (6 API boundaries, 5 data boundaries)
- [x] Performance considerations addressed (CDN photo URL, SQLite WAL, ON CONFLICT DO NOTHING)

**✅ Implementation Patterns**
- [x] Naming conventions established (DB, API, Python, files)
- [x] Structure patterns defined (module, template, test organization)
- [x] Communication patterns specified (HTMX + two JSON webhook exceptions)
- [x] Process patterns documented with code examples (auth, audit, no-delete, i18n, RFID, APScheduler)

**✅ Project Structure**
- [x] Complete directory structure defined (all files named and described)
- [x] Component boundaries established
- [x] Integration points mapped with auth mechanisms
- [x] Requirements to structure mapping complete (every FR range → module location)

### Architecture Readiness Assessment

**Overall Status:** READY FOR IMPLEMENTATION

**Confidence Level:** High

**Key Strengths:**
- Two-tier offline architecture fully specified with distinct sync triggers — the highest implementation risk is mitigated before a line of code is written
- RFID two-process architecture eliminates the USB device contention failure mode entirely
- Audit trail and no-hard-delete are enforced at both "do this" and "anti-pattern" levels — implementation agents cannot accidentally miss them
- FR-to-module mapping gives implementers an unambiguous home for every feature
- DPDPA compliance addressed at schema design level — PII isolation prevents a painful schema migration later
- Implementation sequence is ordered by dependency — auth → audit → members → RFID, not arbitrary

**Areas for Future Enhancement:**
- Pin exact versions for Babel, WeasyPrint, Loguru, APScheduler in `requirements.txt` during scaffold story
- Define RLS policy SQL during schema migration phase before member CRUD is built
- Specify `render.yaml` start command and env vars during scaffold story
- Revisit CSRF posture if any public-facing endpoints are added post-v2.0

### Implementation Handoff

**AI Agent Guidelines:**
- Follow all architectural decisions exactly as documented
- Use implementation patterns consistently across all components
- Refer to the FR-to-module mapping for every new feature — no feature lives outside its designated module
- Run the audit trail log on every write operation before returning a response
- Validate webhook secrets as the first operation — before any database access

**First Implementation Priority:**
```bash
# 1. Create Supabase project in ap-south-1 (Mumbai) BEFORE any code is written
# 2. Scaffold project directory per the complete structure above
python -m venv .venv && source .venv/bin/activate
pip install fastapi uvicorn jinja2 python-multipart supabase \
    fastapi-htmx apscheduler babel weasyprint pillow \
    evdev pyserial aiofiles python-dotenv loguru
pip freeze > requirements.txt   # Pin all versions immediately

# 3. Wire Babel BEFORE the first template is written
pybabel extract -F babel.cfg -o app/i18n/messages.pot .
pybabel init -i app/i18n/messages.pot -d app/i18n -l en
pybabel init -i app/i18n/messages.pot -d app/i18n -l te

# 4. Install Supabase CLI and run initial migrations
supabase init
supabase db push

# 5. Implement auth middleware + RLS policies before any member data is written
# 6. Implement audit trail model before any CRUD operations
# 7. Build rfid_reader.py process before attendance UI
```
