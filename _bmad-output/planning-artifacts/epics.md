---
stepsCompleted: ['step-01-validate-prerequisites', 'step-02-design-epics']
inputDocuments:
  - _bmad-output/planning-artifacts/prd.md
  - _bmad-output/planning-artifacts/architecture.md
---

# pastoralcare360 - Epic Breakdown

## Overview

This document provides the complete epic and story breakdown for pastoralcare360, decomposing the requirements from the PRD and Architecture into implementable stories.

## Requirements Inventory

### Functional Requirements

FR1: Staff can register a new member with name, phone number, photo, and member category
FR2: Staff can capture a photo of a walk-in visitor at the time of logging their first visit
FR3: Pastors can search for a member by name and receive a preview card showing last attendance date, last visit note, and current prayer request before opening the full profile
FR4: Pastors can view a member's full profile including all spiritual journey entries, attendance history, and current prayer requests
FR5: Pastors can update a member's profile information and member category
FR6: Admins and Bishop/Sr. Pastors can deactivate a member, removing them from all active views while preserving their complete record
FR7: System automatically flags members as MC-4 (Online Viewer) based on attendance pattern without manual staff action
FR8: Admins can configure the service schedule (campus, day, time, service type) without code changes
FR9: Pastors can log a Home Visit entry on a member's timeline, including visiting pastor, date, prayer requests, and notes
FR10: Pastors can log a Phone Call / Prayer entry on a member's timeline
FR11: Pastors can log a Milestone entry (baptism, membership, care group join) on a member's timeline
FR12: Pastors can log a Salvation entry on a member's timeline
FR13: Pastors can log a First Visit entry capturing how the member heard about the church
FR14: Pastors can view a member's complete spiritual journey as a single unified chronological feed of all entry types
FR15: Pastors can enter visit notes while offline, with visible confirmation that the note is saved locally and will sync when online
FR16: System syncs locally-saved pastoral notes to the central database automatically when connectivity is restored
FR17: Staff can open a service session for a specific campus and scheduled time slot
FR18: System displays a warning when a session type does not match the current day and time, requiring explicit confirmation before check-in begins
FR19: System records an attendance entry and displays the member's photo within 300ms when a registered member scans their RFID card during an open session
FR20: System handles simultaneous scans from two RFID readers writing to the same session without data loss or duplicate records
FR21: System continues recording attendance during internet outages, storing scans locally and syncing automatically when connectivity restores
FR22: Staff can log a walk-in visitor with no card during an open session, capturing photo, name, and phone number
FR23: Staff can check in household members linked to a primary cardholder as a grouped action during an open session
FR24: System always tracks Seeders individually — never as a grouped household addition
FR25: Staff can close a service session, triggering automatic generation of the post-service report
FR26: Admins can reassign scans from an incorrectly opened session to the correct session
FR27: System creates a card request in Pending Approval state when a Seeder is eligible after a Home Visit is logged on their timeline
FR28: Pastors can approve or reject a pending RFID card request
FR29: Admins can advance a card through print workflow states (Sent to Print → Printed → Issued)
FR30: Admins can deactivate a lost or damaged card and create a replacement card record for the same member
FR31: Each RFID card is linked to exactly one member; a member can have only one active card at a time
FR32: System generates a post-service report automatically on session close, showing total attendance, first-timers, Seeders present, and registered members absent
FR33: Pastors can view a list of their assigned members who have missed 3 or more consecutive services
FR34: Bishops can view attendance summaries across all campuses
FR35: Bishops can view a list of Seeders who have not yet received a home visit, grouped by assigned pastor
FR36: Admins can view the connection status of RFID readers across all campuses from a central health dashboard
FR37: System sends a weekly WhatsApp summary to the Bishop with attendance vs. average, unvisited Seeders, and members with 3+ consecutive misses (v1.1)
FR38: Bishops can view AI-generated attendance trend analysis and follow-up suggestions (v1.2)
FR39: Admins can create, update, and deactivate user accounts for Pastors and Staff
FR40: System restricts sensitive member fields (DOB, workplace, address) so they are not visible to Staff role users
FR41: System restricts counselling notes and home visit details so they are only visible to the assigned Pastor and above
FR42: System records an audit log entry for every significant action, capturing actor, action type, entity affected, and before/after state
FR43: Users are automatically logged out after a configurable period of inactivity
FR44: System throttles repeated failed login attempts for a given account
FR45: Admins can import member records from a Salesforce CSV export, with records missing required fields flagged for staff review rather than rejected
FR46: Migration produces a post-import report listing total records imported, records flagged for review, and detected duplicates
FR47: System deduplicates imported records by matching on phone number and name, merging rather than creating separate entries
FR48: Admins can process a data erasure request by anonymising all PII fields for a specified member and deleting their stored photo
FR49: Anonymised member records retain their spiritual journey timeline structure with all personal identifiers replaced by a neutral placeholder
FR50: System records an audit log entry when a member record is anonymised, capturing who initiated the action and when
FR51: All user-facing interface text can be displayed in English or Telugu, switchable per user session
FR52: Post-service PDF reports render Telugu script correctly regardless of the deployment environment's installed fonts

### NonFunctional Requirements

NFR1: RFID card scan to member photo display completes in under 300ms under normal network conditions
NFR2: Member search returns preview card results in under 1 second for queries of 3 or more characters
NFR3: Authenticated page loads complete in under 2 seconds on a standard mobile data connection (4G)
NFR4: Post-service report generates in under 5 seconds for sessions with up to 1,000 scans
NFR5: Offline SQLite attendance records sync to Supabase within 30 seconds of network connectivity being restored
NFR6: The system sustains 500 RFID scan writes in a 15-minute window across 2 simultaneous readers without scan loss or performance degradation
NFR7: The system achieves 99% or greater uptime on service days (Fridays and Sundays); scheduled maintenance windows are restricted to Tuesday–Thursday
NFR8: Zero attendance records are lost due to internet outages during any service session — offline mode activates transparently with no staff intervention required
NFR9: All APScheduler jobs are idempotent — if the hosting dyno restarts mid-execution, the same job may fire twice without causing duplicate writes or double notifications
NFR10: The system deploys on free-tier hosting (Render) with $0 operational cost through v1.0; architecture supports migration to paid tiers without code rewrites
NFR11: All data is encrypted in transit (TLS 1.2 minimum); Supabase manages encryption at rest
NFR12: Row-level security policies enforce data access at the database layer for all member data — UI-layer access controls are not sufficient on their own
NFR13: Sensitive member fields (DOB, workplace, address) are excluded at the query layer for Staff role users — never filtered in application code after retrieval
NFR14: All HTTP responses include security headers: Content-Security-Policy (script-src 'self'), X-Frame-Options (DENY), X-Content-Type-Options (nosniff), Strict-Transport-Security (max-age=31536000)
NFR15: The /rfid/scan endpoint binds to 127.0.0.1 only and rejects requests missing the X-Reader-Secret shared secret header
NFR16: WhatsApp webhook payloads are rejected with HTTP 403 before any database operation if the X-Hub-Signature-256 HMAC header is missing or invalid
NFR17: Failed login attempts for a single account are rate-limited to prevent brute-force attacks
NFR18: User sessions expire after 8 hours of inactivity (configurable by Admin)
NFR19: The complete audit trail is append-only — no audit log entry can be modified or deleted by any role including System Admin
NFR20: The system supports all 5,000+ active member records with no degradation in search or profile load times compared to a 500-record dataset
NFR21: The system supports 4 campuses operating simultaneous service sessions without cross-campus data interference
NFR22: The attendance table handles a write rate of at least 35 scans per minute across 2 simultaneous readers without table lock contention; the unique constraint on (card_id, session_id) uses ON CONFLICT DO NOTHING semantics enforced at the database layer
NFR23: All user-facing interfaces meet WCAG 2.1 Level AA compliance
NFR24: Interactive elements on the check-in screen have a minimum tap target size of 44×44px to support accurate touch input under time pressure
NFR25: All key workflows (member search, profile view, visit note entry, session management) are fully operable at 375px viewport width without horizontal scrolling or pinch zoom
NFR26: No member record is ever permanently deleted — deactivation (is_active = false) is the only removal mechanism; this applies to migration scripts and application code equally
NFR27: PII fields in the members table (name, phone, email, address, dob, photo_url) are isolated from operational fields (is_active, member_status, care_group_id, assigned_pastor_id) to enable clean anonymisation without breaking referential integrity
NFR28: RFID card scan deduplication is enforced by a unique database constraint on (card_id, session_id) — application-level deduplication alone is insufficient
NFR29: Member data is backed up weekly to Google Drive as a CSV snapshot; Supabase provides point-in-time recovery for the primary database

### Additional Requirements

From Architecture (implementation-impacting technical requirements):

- ARCH-1: No suitable starter template exists for FastAPI + Jinja2 + HTMX + Supabase; the project must be scaffolded manually per the directory structure defined in the architecture document. Epic 1, Story 1 covers this scaffold setup.
- ARCH-2: Supabase project must be created in region ap-south-1 (Mumbai) BEFORE any code is written — DPDPA data localisation requirement; migrating regions post-launch requires full data export and re-import.
- ARCH-3: Babel i18n (English + Telugu) must be wired into the project BEFORE the first Jinja2 template is written — retrofitting requires a full-codebase touch.
- ARCH-4: All database migrations use Supabase CLI (`supabase db push`), not Alembic or any ORM migration tool. SQL files live in `/migrations/` with `{timestamp}_{seq}_{description}.sql` naming.
- ARCH-5: Auth middleware and RLS policies must be implemented BEFORE any member CRUD operations — RLS cannot be retrofitted without re-testing all endpoints.
- ARCH-6: Audit trail service must be implemented BEFORE any module that performs writes — audit log on every create/update/deactivate/approve/open/close action.
- ARCH-7: Two-process RFID architecture: `scripts/rfid_reader.py` is a separate process per USB device, posting to `POST /rfid/scan` on localhost with `X-Reader-Secret`. FastAPI must run `--workers 1` on check-in computers; never attempt to read USB inside the FastAPI process.
- ARCH-8: JWT sessions stored as HttpOnly cookies (not localStorage) — prevents XSS token theft; compatible with HTMX partial requests.
- ARCH-9: APScheduler runs in-process; all APScheduler jobs must be idempotent. UptimeRobot free plan must be configured to ping `GET /health` every 5 minutes to prevent Render dyno sleep.
- ARCH-10: Render free-tier Web Service is the deployment target (Railway removed free tier in 2024). Auto-deploy on push to `main`; GitHub Actions runs `pytest` on every PR.
- ARCH-11: SQLite in WAL mode is used for RFID offline attendance on check-in computers only. Syncs to Supabase immediately on network reconnect (not deferred to session close).
- ARCH-12: NotoSansTelugu-Regular.ttf must be bundled in `app/static/fonts/` and declared via `@font-face` in base CSS. Linux deployment containers (Render) have no Telugu system fonts — WeasyPrint will silently render squares without this file.
- ARCH-13: supabase-py SDK (service role key, server-side only) is the exclusive database access method. asyncpg, psycopg2, and SQLAlchemy are forbidden — they bypass RLS entirely.
- ARCH-14: HTMX endpoints return `TemplateResponse` (HTML partials) only. `JSONResponse` is reserved exclusively for `/rfid/scan` and `/whatsapp/webhook`.
- ARCH-15: Jinja2 auto-escape must be explicitly enabled for ALL template file extensions (.html, .htm, .xml, .txt) — default Jinja2 settings do not auto-escape .txt files.

### UX Design Requirements

No UX design specification document exists for this project. UX requirements are embedded within the PRD user journeys and functional requirements above.

Key UX constraints to carry into story acceptance criteria:
- UX-1: Member search preview card must show 3 key data points (last attendance date, last visit note, current prayer request) — this is the "WhatsApp test" make-or-break moment
- UX-2: Member search autocomplete triggers on 3 keystrokes; preview card appears in under 1 second; full profile load target is under 5 seconds from search to full context
- UX-3: Check-in session screen must use large tap targets (minimum 44×44px) — staff operate under time pressure on touch devices on Sunday morning
- UX-4: Offline indicator on check-in screen must be visible but non-alarming — a small indicator only; staff workflow must not change when internet drops
- UX-5: Pastor visit note offline save must show explicit "Saved locally — will sync when online" confirmation — pastors in low connectivity must know their work is not lost
- UX-6: All key workflows must be fully operable at 375px viewport width without horizontal scrolling — phone browser is the primary device for pastors on home visits

### FR Coverage Map

FR1 → Epic 2 — Register new member with name, phone, photo, category
FR2 → Epic 2 — Capture walk-in visitor photo at first visit
FR3 → Epic 2 — Search preview card (last attendance, last note, current prayer request)
FR4 → Epic 2 — Full member profile view (spiritual journey, attendance, prayer requests)
FR5 → Epic 2 — Update member profile and category
FR6 → Epic 2 — Deactivate member (Admin/Bishop/Sr. Pastor only; record preserved)
FR7 → Epic 2 — Auto-flag MC-4 (Online Viewer) based on attendance pattern
FR8 → Epic 2 — Configure service schedule (campus, day, time, type) without code changes
FR9 → Epic 3 — Log Home Visit (date, pastor, prayer requests, notes)
FR10 → Epic 3 — Log Phone Call / Prayer entry
FR11 → Epic 3 — Log Milestone (baptism, membership, care group join)
FR12 → Epic 3 — Log Salvation entry
FR13 → Epic 3 — Log First Visit (how member heard about church)
FR14 → Epic 3 — Unified chronological spiritual journey feed (all 6 entry types)
FR15 → Epic 3 — Offline visit note entry with "Saved locally" confirmation
FR16 → Epic 3 — Auto-sync locally-saved notes on connectivity restore
FR17 → Epic 4 — Open service session for specific campus and time slot
FR18 → Epic 4 — Time-match safeguard warning when session type mismatches current day/time
FR19 → Epic 4 — RFID scan to photo display within 300ms during open session
FR20 → Epic 4 — Simultaneous dual-reader writes without data loss or duplicates
FR21 → Epic 4 — Offline attendance recording (SQLite) with auto-sync on reconnect
FR22 → Epic 4 — Walk-in visitor log during session (photo, name, phone)
FR23 → Epic 4 — Household member grouped check-in linked to primary cardholder
FR24 → Epic 4 — Seeder always tracked individually (never grouped)
FR25 → Epic 4 — Close session triggering automatic post-service report generation
FR26 → Epic 4 — Admin reassigns scans from incorrect session to correct session
FR27 → Epic 5 — Card request created in Pending state after Home Visit logged for Seeder
FR28 → Epic 5 — Pastor approves or rejects pending RFID card request
FR29 → Epic 5 — Admin advances card through print workflow (Sent to Print → Printed → Issued)
FR30 → Epic 5 — Admin deactivates lost/damaged card and creates replacement record
FR31 → Epic 5 — One active card per member; each card linked to exactly one member
FR32 → Epic 6 — Post-service report auto-generated on session close (totals + absentees)
FR33 → Epic 6 — Pastor views assigned members with 3+ consecutive missed services
FR34 → Epic 6 — Bishop views attendance summaries across all campuses
FR35 → Epic 6 — Bishop views unvisited Seeder list grouped by assigned pastor
FR36 → Epic 6 — Admin views RFID reader connection status across all campuses
FR37 → Epic 9 — Weekly WhatsApp summary pushed to Bishop (v1.1)
FR38 → Epic 10 — AI-generated attendance trends and follow-up suggestions (v1.2)
FR39 → Epic 1 — Admin creates, updates, deactivates user accounts for Pastors and Staff
FR40 → Epic 1 — Sensitive fields (DOB, workplace, address) hidden from Staff at query layer
FR41 → Epic 1 — Counselling notes and home visit details restricted to assigned Pastor+
FR42 → Epic 1 — Audit log on every significant action (actor, action, entity, before/after)
FR43 → Epic 1 — Auto-logout after configurable inactivity period
FR44 → Epic 1 — Login throttling on repeated failed attempts
FR45 → Epic 7 — Import Salesforce CSV (flag missing fields; never reject)
FR46 → Epic 7 — Post-import report (total imported, flagged, duplicates)
FR47 → Epic 7 — Deduplication by phone + name (merge, not duplicate)
FR48 → Epic 8 — DSAR: anonymise all PII fields + delete stored photo
FR49 → Epic 8 — Anonymised record retains timeline structure with neutral placeholder
FR50 → Epic 8 — Audit log entry for every anonymisation action
FR51 → Epic 2 — Language switching UI per user session (English / Telugu)
FR52 → Epic 6 — Telugu script renders correctly in PDF reports (NotoSansTelugu)

## Epic List

### Epic 1: Project Foundation, Security & Secure Access
Admin, Pastor, and Staff users can authenticate securely with role-based access enforced at the database layer. The project is scaffolded, deployed to Render with CI/CD, and protected by security headers, RLS policies, and a complete audit trail. Admins can create and manage user accounts.
**FRs covered:** FR39, FR40, FR41, FR42, FR43, FR44
**ARCH covered:** ARCH-1 through ARCH-15
**NFRs covered:** NFR7, NFR9, NFR10, NFR11, NFR12, NFR13, NFR14, NFR17, NFR18, NFR19, NFR29

### Epic 2: Member Management & Profiles
Staff can register members and capture walk-in visitors. Pastors can search for a member and receive the preview card with 3 key data points in under 1 second — passing the WhatsApp test. Pastors can view and update full member profiles. Language switching (English/Telugu) is available per user session.
**FRs covered:** FR1, FR2, FR3, FR4, FR5, FR6, FR7, FR8, FR51
**UX covered:** UX-1, UX-2, UX-6
**NFRs covered:** NFR2, NFR3, NFR20, NFR21, NFR23, NFR25, NFR26, NFR27

### Epic 3: Spiritual Journey & Pastoral Memory
Pastors can log all 6 types of spiritual journey entries on a unified chronological timeline. Offline visit notes entered on a phone or tablet save locally with visible confirmation and sync automatically on reconnect. Pastors arrive at every home visit fully prepared.
**FRs covered:** FR9, FR10, FR11, FR12, FR13, FR14, FR15, FR16
**UX covered:** UX-5

### Epic 4: RFID Attendance & Service Sessions
Staff can run a full Sunday check-in with dual USB readers operating simultaneously. Household members check in as a group; Seeders are tracked individually. Walk-in visitors are captured with photo. Internet drops are invisible to staff — offline attendance syncs on reconnect within 30 seconds. Sessions open with a time-match safeguard.
**FRs covered:** FR17, FR18, FR19, FR20, FR21, FR22, FR23, FR24, FR25, FR26
**ARCH covered:** ARCH-7, ARCH-11
**UX covered:** UX-3, UX-4
**NFRs covered:** NFR1, NFR5, NFR6, NFR8, NFR21, NFR22, NFR24, NFR28

### Epic 5: RFID Card Lifecycle
Pastors can approve RFID card requests for eligible Seeders (triggered automatically after a Home Visit is logged). Admins can advance cards through the full 6-state print workflow. Lost or damaged cards are deactivated with a replacement record created — no card history is ever deleted.
**FRs covered:** FR27, FR28, FR29, FR30, FR31

### Epic 6: Reporting & Pastoral Dashboards
Staff get automatic post-service absentee reports on session close. Pastors see members with 3+ consecutive misses. Bishops see cross-campus attendance summaries and unvisited Seeder lists by pastor. Admins monitor RFID reader health across all campuses. All reports render correctly in English and Telugu.
**FRs covered:** FR32, FR33, FR34, FR35, FR36, FR52
**ARCH covered:** ARCH-12
**NFRs covered:** NFR4

### Epic 7: Salesforce Data Migration
Admins can run the ETL migration of 5,000+ member records from a Salesforce CSV export. Records with missing fields are flagged for staff review — not blocked. The migration report validates the import. No hard deletes in migration scripts. Salesforce can be retired on launch day.
**FRs covered:** FR45, FR46, FR47
**NFRs covered:** NFR26

### Epic 8: Data Privacy & DPDPA Compliance
Admins can process DPDPA 2023 data erasure requests by anonymising all PII fields for a specified member and deleting their stored photo. The spiritual journey timeline structure is preserved with a neutral placeholder. Every anonymisation action is audit-logged with full traceability.
**FRs covered:** FR48, FR49, FR50
**NFRs covered:** NFR27

### Epic 9: WhatsApp Integration & Full RBAC *(v1.1)*
System sends a weekly WhatsApp summary to the Bishop with 3 key numbers. Pastor's Team and Care Group Leader become distinct roles with RLS scoped to care_group_id. Tokenized registration links (UUID, expire on first load) are generated and shared by staff via WhatsApp.
**FRs covered:** FR37

### Epic 10: AI Pastoral Intelligence *(v1.2)*
Bishops can view AI-generated attendance trend analysis and follow-up suggestions powered by the Claude API. Care Group health scores and Seeder pipeline status are surfaced in a single editorial dashboard.
**FRs covered:** FR38
