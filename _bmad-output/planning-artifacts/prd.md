---
stepsCompleted: ['step-01-init', 'step-02-discovery', 'step-02b-vision', 'step-02c-executive-summary', 'step-03-success', 'step-04-journeys', 'step-05-domain', 'step-06-innovation', 'step-07-project-type', 'step-08-scoping', 'step-09-functional', 'step-10-nonfunctional']
classification:
  projectType: web_app
  domain: Religious Organization CRM / Community Management
  complexity: medium-high
  projectContext: brownfield
inputDocuments:
  - _bmad-output/planning-artifacts/product-brief-pastoralcare360-2026-03-22.md
  - _bmad-output/brainstorming/brainstorming-session-2026-03-22-091032.md
  - docs/BRD.md
workflowType: 'prd'
---

# Product Requirements Document - pastoralcare360

**Author:** Bhargavigunnam
**Date:** 2026-05-03

## Executive Summary

King's Temple Church (5,000+ members, 4 campuses, Hyderabad) operates with a God-given pastoral vision: that every member is known, visited, and prayed for. That vision is being systematically defeated by broken tools — Salesforce that treats members as contacts rather than souls, and RFID hardware that fails 60% of the time on Sunday morning. PastoralCare360 is a purpose-built pastoral memory system that removes these obstacles so pastors can fulfil what they were called to do.

The system is not designed to tell pastors what to do — the Holy Spirit does that. It is designed to ensure that when a pastor acts on their spiritual instincts, they have the context they need: who this person is, when they last attended, what was discussed, what they are believing for. At 5,000+ members across 4 campuses, that context cannot live in memory alone. PastoralCare360 holds it.

**Target users (by priority):**
- **Staff (Check-in Team, 8–15 across campuses):** Operate Sunday check-in under peak pressure (500 members in 15 minutes). Need RFID that never fails — including when internet drops.
- **Pastors (3–5, each shepherding 500–800 members):** Need instant member context before any interaction — last attendance, last discussion, current prayer requests — faster than a WhatsApp search.
- **Bishop / Sr. Pastor:** Congregation-wide visibility to steward the pastoral calling. Three numbers every Monday morning: attendance trends, unvisited seeders, members missing 3+ consecutive weeks.

**The migration:** Salesforce retired on go-live. All 5,000+ member records migrated before the first Sunday.

### What Makes This Special

No existing church CRM was designed around the pastoral relationship. They are data systems first — contact databases, attendance logs, event calendars. PastoralCare360 is designed around the shepherd, not the spreadsheet.

**Four differentiators:**

1. **Pastoral memory, not data entry.** A pastor opens a profile and sees the member's full story in seconds — not a form. Every interaction, every prayer request, every milestone, in one chronological feed. The system gives more than it takes.

2. **Built for the Indian church context.** WhatsApp as the primary communication channel. Telugu alongside English. The Bishop → Sr. Pastor → Pastor → Care Group Leader hierarchy, the concept of a Seeder, the care group sync meeting — none of these exist in Western church tools. PastoralCare360 is built for how this church actually operates.

3. **Attendance intelligence that never fails.** Dual USB RFID readers with automatic offline resilience — zero attendance data lost, ever. Not a feature. A promise. When the system fails on Sunday morning, members go untracked, pastors lose context, and the calling suffers.

4. **Vendor-portable, $0 operational cost.** The church owns all code and all data. Free-tier cloud infrastructure. Architecture designed to migrate to paid tiers without rewriting code — because a God-given mission cannot depend on a vendor's pricing decision.

## Project Classification

| Dimension | Value |
|---|---|
| **Project Type** | Web application — server-rendered (FastAPI + Jinja2 + HTMX), no mobile app in v1.0 |
| **Domain** | Religious Organization CRM / Community Management |
| **Complexity** | Medium-High — DPDPA 2023 compliance, RFID hardware integration, offline sync, bilingual (English + Telugu), Salesforce migration (5,000+ records) |
| **Project Context** | Brownfield — replacing Salesforce; BRD and product brief completed; Bishop approval pending before development begins |

## Success Criteria

### User Success

- **The WhatsApp test (non-negotiable):** A pastor searching for a member in PastoralCare360 must get their last attendance date, last visit notes, and current prayer requests faster and more clearly than searching WhatsApp. If pastors continue using WhatsApp for member context after go-live, it is a product failure — not a training problem.
- **Simplicity bar:** Any staff member can operate Sunday check-in after watching a 2-minute video. Any pastor can find and update a member profile without instruction.
- **Clean reports:** Post-service reports are generated automatically when a session is closed — no manual compilation by staff.

### Business Success

| Milestone | Target | Timeframe |
|---|---|---|
| Salesforce retired | Zero staff logins for 30 consecutive days | 12 months post-launch |
| All campuses live | 4/4 campuses using PastoralCare360 | Launch day |
| RFID coverage | 100% of registered members have active RFID cards | 60 days post-launch |
| Walk-in capture | 100% of non-registered visitors identified and logged at check-in | From first Sunday |
| Member data complete | 95%+ of 5,000 records migrated and verified | Go-live |
| Infrastructure cost | $0 maintained | Ongoing |

### Technical Success

- Sub-300ms RFID scan-to-photo display
- Zero failed scans per service (both readers active simultaneously)
- Offline failover invisible to staff — zero attendance data lost
- Mobile-responsive web interface — all key workflows usable on a phone browser without pinching or horizontal scrolling
- 99%+ uptime on service days (Fridays and Sundays)

### Measurable Outcomes

| Outcome | Metric | Target |
|---|---|---|
| Pastor adoption | Profile views per pastor per week | ≥ 3 within 30 days of launch |
| Visit notes logged | Notes per pastor per week | ≥ 2, trending up over first 2 months |
| Bishop confidence | Uses system data in pastor meetings | 75%+ of weekly meetings by month 3 |
| Bishop demo | Sees unvisited seeders + attendance trends live | 3 months post-launch |
| Staff check-in | 100% of services opened and closed in system | From first Sunday |

## Product Scope

### MVP — v1.0 (Minimum Viable Product)

- Member management (full CRUD, all 5 member categories, spiritual journey timeline)
- RFID attendance (dual-reader, offline resilience, post-service report with absentees)
- RFID card lifecycle (Pending → Approved → Issued → Inactive)
- Salesforce data migration (5,000+ records)
- 3 effective roles: Admin, Pastor, Staff
- Mobile-responsive web design (phone browser — no native app)
- Bilingual: English + Telugu
- $0 infrastructure cost

### Growth Features — v1.1 / v1.2

- WhatsApp automation (tokenized registration links, webhook data flow)
- Full 7-role RBAC (Pastor's Team, Care Group Leader as distinct roles)
- AI dashboards (Bishop editorial, follow-up suggestions, attendance trends)
- Automated alerts (3 consecutive misses, unvisited seeders, birthday notifications)

### Vision — v2.0+

- Full pastoral care module (marriages, dedications, hospital visits, counselling)
- Native mobile app for pastors on home visits
- Facial recognition for walk-in identification

## User Journeys

### Journey 1 — Ruth (Staff, Check-in Lead, West Campus)
*"The Front Line"*

**Opening scene:** It's Sunday 10:15 AM at West Campus. Ruth has 15 minutes before 500 members start arriving. She opens PastoralCare360 on the check-in laptop and taps **Open Session → Sunday 10:30 AM West**. The system shows a time-match confirmation — green. Both USB readers show as connected. She's ready.

**Rising action:** The doors open. Cards swipe at Reader 1 and Reader 2 simultaneously. Each scan shows the member's photo within 300ms. A family arrives — the husband has a card, the wife doesn't. The system shows her the wife as a linked household member with a tap-to-check-in button. The teenage daughter is a Seeder — flagged individually, not as "+1."

At 10:42 AM the internet drops. Ruth doesn't notice. The check-in screen stays live. Members keep swiping. The system shows a small offline indicator — nothing else changes.

**Climax:** A man walks in — no card, no face she recognises. Ruth taps **New Visitor**, takes a quick photo on the tablet, enters a name and phone number. 45 seconds. Done. Logged as MC-5 Unregistered.

**Resolution:** At 11:45 AM Ruth closes the session. The post-service report generates in seconds: 347 attended, 12 first-timers, 4 Seeders present, 23 regulars absent. Internet restored — offline scans synced automatically. No Google Sheet. No manual count. She's never felt this calm after a service.

**Capabilities revealed:** Session open/close with time-match safeguard, dual-reader RFID, household check-in, Seeder individual tracking, offline mode, walk-in capture, auto post-service report with absentees.

---

### Journey 2 — Timothy (Pastor, Central Campus)
*"The Shepherd"*

**Opening scene:** Timothy is driving to a home visit. He has 8 minutes before he arrives. He pulls up PastoralCare360 on his phone browser. He types three letters and the member's preview card appears: last attended 3 weeks ago, last home visit 4 months ago, current prayer request: *"believing for son's job."* He arrives prepared.

**Rising action:** After the visit, sitting in his car in low signal, Timothy logs a Home Visit entry on his phone. The screen shows *"Saved locally — will sync when online."* He drives away without worrying.

Later that week, a member calls upset. Timothy searches their profile — finds the Home Visit log from 6 weeks ago, the prayer request, his follow-up note. He responds from knowledge, not guesswork.

**Climax:** Timothy opens the RFID card approval screen for a Seeder he visited last month. Home visit logged ✓. He taps **Approve Card**. Card request sent to print. Seeder's journey continues.

**Resolution:** At the weekly pastor meeting, the Bishop asks about members missing 3+ weeks. Timothy already knows — the system flagged two of his members on Monday. He walks in with answers, not apologies.

**Capabilities revealed:** Mobile-responsive member search with preview card, unified spiritual journey timeline, offline visit note entry with local sync, RFID card approval, missed attendance alerts.

---

### Journey 3 — Solomon (Bishop)
*"The Strategic Shepherd"*

**Opening scene:** Monday morning. Solomon's WhatsApp receives three numbers from PastoralCare360: attendance last week vs. month average, Seeders not yet visited, members missing 3+ consecutive Sundays. He reads it before he gets out of bed.

**Rising action:** Seven Seeders from the last 6 weeks with no home visit logged. He opens the dashboard and sees their names, assigned pastors, and days since first visit. At the pastor meeting he says: *"Nathaniel hasn't had a home visit since his first Sunday 5 weeks ago. Who's following up?"* It gets assigned. It gets done.

**Climax:** Three months post-launch, the Bishop demo runs with real data. Solomon sees attendance trends across all 4 campuses, a Care Group with declining engagement, a Seeder who's attended 7 consecutive Sundays and is ready for membership. He makes decisions backed by data he couldn't access before.

**Resolution:** *"We know every member. We know who needs attention. We are shepherding with the same heart — but now nothing falls through the cracks."*

**Capabilities revealed:** WhatsApp weekly push with 3 key numbers, Bishop dashboard, cross-campus attendance trends, unvisited Seeder list by pastor, Care Group health visibility.

---

### Journey 4 — Ezra (System Admin)
*"The Builder"*

**Opening scene:** Friday before go-live Sunday. Ezra has migrated 5,147 member records from Salesforce. 23 records flagged for missing phone numbers — exported for staff to resolve post-launch. The migration didn't block.

**Rising action:** Sunday morning, East Campus calls — their RFID reader isn't connecting. Ezra opens the admin health dashboard remotely. He can see East Campus's reader status. He walks the staff member through re-plugging the USB. Reader reconnects. He never had to travel.

**Climax:** Six weeks post-launch, a member requests their data be deleted. Ezra runs the anonymisation process: PII fields nulled, photo deleted, `pii_anonymized = true`. Timeline structure remains. Audit log records the action. DPDPA complied with.

**Resolution:** Three months in, the system hasn't crashed on a single service day. Ezra's on-call phone hasn't rung on a Sunday. He adds a new user account in 2 minutes, rotates the Supabase key in 5. He's sleeping on Sunday mornings for the first time in years.

**Capabilities revealed:** Salesforce ETL with flag-not-block, multi-campus remote health monitoring, RFID reader status dashboard, DSAR anonymisation flow, user account management.

---

### Journey Requirements Summary

| Journey | Capabilities Required |
|---|---|
| Ruth (Staff) | Session management, dual-reader RFID, household check-in, Seeder tracking, offline mode, walk-in capture, auto post-service report with absentees |
| Timothy (Pastor) | Mobile-responsive search + preview card, spiritual journey timeline, offline visit notes with sync, RFID card approval, missed attendance alerts |
| Solomon (Bishop) | WhatsApp Monday push, Bishop dashboard, cross-campus trends, Care Group health, Seeder tracking by pastor |
| Ezra (Admin) | Salesforce ETL with flag report, multi-campus health dashboard, RFID remote diagnostics, DSAR anonymisation, user management |

---

## Domain-Specific Requirements

### Compliance & Regulatory

**DPDPA 2023 (India's Digital Personal Data Protection Act)**
- Spiritual journey data — salvation records, counselling notes, home visit logs, prayer requests — constitutes sensitive personal data. Member consent is established through the registration process; the system must not collect pastoral data on individuals who have not registered or been logged as visitors.
- The no-hard-deletes policy must coexist with the right to erasure: the approved resolution path is **anonymisation on DSAR request** — null all PII fields (`name`, `phone`, `email`, `address`, `dob`, `photo_url`), delete photo from Supabase Storage, set `pii_anonymized = true`. All timeline entries display "Member [Removed]." Audit log records the anonymisation action with timestamp, initiating admin, and scope.
- PII fields must be physically isolated from operational fields (`is_active`, `member_status`, `care_group_id`, `assigned_pastor_id`) in the `members` table schema from day one. Mixed-column anonymisation breaks referential integrity — this is a schema constraint, not an application concern.
- **Data localisation:** Supabase region must be `ap-south-1` (Mumbai) or equivalent India-resident region to satisfy DPDPA data localisation provisions. This decision must be made before the Supabase project is created — migrating regions post-launch requires a full data export and re-import.
- **Consent at registration:** Walk-in visitors (MC-5) have their photo and name captured without a formal registration form. The church's privacy notice must cover this use case. Staff-facing UI should display a brief consent statement when logging a new visitor.

**WhatsApp Cloud API (Meta Platform Policy)**
- Outbound messaging to members requires opt-in consent. All WhatsApp communication in v1.1 is pastor-initiated (not automated) — this keeps the system below the threshold that triggers Meta's messaging policy enforcement.
- Tokenized registration links must use UUIDs (never sequential IDs). Tokens expire and are invalidated on first load — a forwarded link cannot be opened a second time.
- Incoming webhook payloads must have `X-Hub-Signature-256` HMAC verified before any processing. Reject with 403 on missing or invalid signature — no payload touches the database before verification.

### Technical Constraints

**RFID Hardware Integration**
- USB HID readers behave as keyboard emulators — card scans are injected as keystrokes into the active input. The `evdev` library (Linux) intercepts this at the kernel level; `pyserial` is the cross-platform fallback.
- Two-process architecture is non-negotiable: `scripts/rfid_reader.py` runs as a separate process per USB device and posts to `POST /rfid/scan` on localhost. FastAPI must never attempt to read USB devices directly — multiple uvicorn workers would each try to claim the device.
- `/rfid/scan` binds to `127.0.0.1` only, protected by `X-Reader-Secret` shared secret header. Reachable only from the same machine — never exposed to the network.
- Replay protection enforced at the database layer: unique constraint on `(card_id, session_id)`, `ON CONFLICT DO NOTHING` semantics. Application-level deduplication is insufficient.
- RFID compatibility with actual church hardware (card frequency, encoding) must be validated before development begins — flagged as high-impact risk R-4 in BRD.

**Offline Resilience (Two-Tier)**
- RFID check-in offline: SQLite on the check-in computer (server-side, `scripts/rfid_reader.py`). Syncs to Supabase immediately on network reconnect — not deferred to session close. A member who scans while offline must appear in the post-service report.
- Pastor visit notes offline: `localStorage` via vanilla JS snippet in the Jinja2 template (browser-side, tablet). Visible "Saved locally — will sync when online" confirmation. Syncs on next successful API call.
- These two offline subsystems must NOT be unified — they serve different contexts, devices, and failure modes.

**Bilingual Output (English + Telugu)**
- All user-facing strings use `_()` from the first template written. Babel i18n must be wired before any UI exists — retrofitting requires a full-codebase touch.
- Telugu characters in PDF reports require WeasyPrint + `NotoSansTelugu-Regular.ttf` bundled in `app/static/fonts/` and declared via `@font-face` in base CSS. Linux deployment containers have no Telugu system fonts — do not rely on system fonts.
- PDF report generation uses WeasyPrint + Pillow. Telugu script rendering must be tested on the actual deployment container, not local macOS, before go-live.

**Performance Constraints**
- Sub-300ms scan-to-photo display: member photo URL must be stored as a precomputed field on the member record — never generated or transformed at scan time. Photo served directly from Supabase Storage CDN.
- Peak load: 500 RFID scans in 15 minutes across 2 simultaneous readers. The `attendance` table must be indexed on `(session_id, card_id)` to support this write rate without degradation.
- Mobile-responsive web: all key workflows — member search, profile view, visit note entry — must be fully usable on a phone browser without horizontal scrolling or pinch zoom. Tested at 375px viewport width minimum.

### Integration Requirements

| Integration | Scope | Version / Notes |
|---|---|---|
| Supabase | Primary store (PostgreSQL + Auth + RLS + Storage) | Use `supabase-py` SDK exclusively — never `asyncpg` or `psycopg2` (bypasses RLS) |
| WhatsApp Cloud API | Outbound tokenized links (v1.1), inbound webhook (v1.1) | Meta Graph API v18+ |
| Salesforce ETL | One-time migration of 5,000+ records | `scripts/etl/` — flag-not-block on missing fields |
| RFID USB readers | Local hardware on each check-in computer | `evdev` (Linux primary), `pyserial` (fallback) |
| Google Drive | Weekly CSV backup snapshot | Service account, append-only |
| APScheduler | In-process job scheduler (alerts, Monday push) | Requires UptimeRobot health ping to prevent free-tier dyno sleep |
| Claude API | AI dashboards (v1.2) | Anthropic SDK |

### Data Sensitivity & Access Controls

**Counselling notes** are the most sensitive data in the system. A database administrator with direct Supabase dashboard access can read plaintext counselling notes even with RLS in place — RLS operates at the query layer, not the storage layer. The approved mitigation path is field-level encryption for counselling note content. This risk must be documented and signed off by pastoral leadership before launch; the encryption decision can be deferred to v1.1 if leadership accepts the risk with the understanding of its scope.

**Spiritual journey data visibility by role:**

| Data Type | Admin | Pastor (assigned) | Pastor (other) | Staff | Care Group Leader |
|---|---|---|---|---|---|
| Attendance history | Full | Full | Full | Read (own campus) | Own group only |
| Home visit notes | Full | Full | No | No | No |
| Counselling notes | Full | Full | No | No | No |
| Prayer requests | Full | Full | No | No | Own group only |
| Salvation record | Full | Full | Full | No | Own group only |

**Sensitive fields** (DOB, workplace, address) hidden at the query level for roles below Pastor. RLS policies enforce this at the database layer — not the UI layer.

### Risk Mitigations

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| RFID hardware incompatibility with actual church cards | Medium | High | Test against physical hardware before development. Do not assume HID keyboard emulation is universal |
| DPDPA 2023 schema blocker | High | High | Isolate PII fields in `members` table before any schema is finalised. Get legal input before go-live |
| Pastoral accountability data used as surveillance | Medium | High | Bishop dashboard shows aggregate trends, not individual pastor activity logs. Design framing matters as much as data access |
| Dyno sleep on free-tier hosting kills APScheduler jobs | High | Medium | UptimeRobot pings `GET /health` every 5 minutes. All scheduled jobs are idempotent — safe to fire twice on recovery |
| Member-to-pastor assignment missing in Salesforce export | Unknown | High | Verify before migration design. If absent, 5,000 manual assignments are a go-live blocker |
| Offline SQLite scans lost if check-in computer crashes before sync | Low | High | SQLite WAL mode enabled. Sync is triggered every 30 seconds, not only on session close |
| Youth (under 18) receiving WhatsApp communications | Medium | Medium | Track date of birth. Flag members under 18 for parental consent before WhatsApp link generation (v1.1 scope) |

---

## Innovation & Novel Patterns

### Detected Innovation Areas

1. **Pastoral memory as organizing principle** — Every existing church tool organizes data around the record (member record, attendance record, giving record). PastoralCare360 organizes around the relationship: what does a pastor need to know before walking into a home visit? The spiritual journey timeline — a unified chronological feed of every interaction type — is the product. The database is what persists it.

2. **Indian church operational model as first-class schema design** — Seeder, Care Group, Sync Meeting, the Bishop → Sr. Pastor → Pastor → Care Group Leader hierarchy are not translations of Western concepts. They are the actual operating model of a large Indian Pentecostal church, built in from the schema level. No Western church CRM has these concepts. No Indian church is building their own. PastoralCare360 occupies genuine whitespace.

3. **Zero-member-login architecture** — Members never log in. All member interaction happens through two channels only: RFID cards (physical presence) and WhatsApp tokenized links (digital registration). This removes the tech-barrier that would exclude older or less tech-savvy members while keeping data complete for pastors.

4. **WhatsApp as native communication substrate** — Not a WhatsApp integration bolted onto a CRM. WhatsApp is the channel. The Monday morning Bishop push, tokenized registration links, all member communication — WhatsApp-native. At 5,000 members in Hyderabad, this is the correct design for the actual user, not a feature addition.

### Market Context & Competitive Landscape

No existing church CRM targets the Indian church operating model. Western tools (Planning Center, ChurchSuite, Salesforce NPSP) assume English, Western church hierarchy, and member self-service portals. PastoralCare360 is purpose-built for a context that no vendor is addressing. The closest category is "faith-based CRM" but every player in that space is building for North American or European megachurches.

**Competitor gap analysis:**

| Tool | What it does well | What it misses |
|---|---|---|
| Planning Center | Volunteer scheduling, giving, events | No pastoral relationship model, no Indian hierarchy, no WhatsApp |
| Salesforce NPSP | Powerful data model, reporting | Treats members as contacts, expensive, no church-specific workflows |
| ChurchSuite | Attendance tracking, groups | Western-only, no Telugu, no RFID, no WhatsApp |
| Google Sheets + WhatsApp | What King's Temple is using today | No searchable history, no alerts, no structured pastoral data |

### Validation Approach

**The WhatsApp test (primary):** A pastor finds a member's last attendance date, last visit notes, and current prayer request faster in PastoralCare360 than in WhatsApp. Binary, measurable, testable on Day 1 of staging. If pastors continue using WhatsApp for member context after go-live, it is a product failure — not a training problem.

**The preview card test:** 3 keystrokes → member preview card with 3 key data points in under 5 seconds. Test with 2–3 actual pastors in the first week of staging before declaring the search interaction complete.

**Staff check-in confidence test:** Any staff member can operate Sunday check-in after watching a 2-minute video. No instruction needed. Validate with a staff member who has never seen the system.

### Risk Mitigation

The primary innovation risk is UX, not technology. The preview card interaction is the make-or-break moment. A technically correct system that loses the WhatsApp test on Day 1 will not be adopted — pastors will return to what already works. Early pastor feedback on the search interaction (before full feature completion) is the single highest-leverage validation activity in the project.

---

## Web Application Specific Requirements

### Project-Type Overview

PastoralCare360 is a server-rendered multi-page application (MPA) built on FastAPI + Jinja2 + HTMX. HTMX provides partial page updates for dynamic interactions (search autocomplete, RFID scan feed, inline edits) without a JavaScript framework. The architecture optimises for simplicity, security, and deployability over interactive richness.

### Browser & Responsive Design

**Browser matrix (supported):**
- Chrome 110+ (desktop + Android)
- Safari 15+ (desktop + iOS — primary mobile target for pastors)
- Firefox 110+ (desktop)
- Edge 110+ (desktop)
- No IE support. No legacy browser polyfills.

**Responsive breakpoints:**
- 375px — phone (pastor home visit, staff check-in on phone)
- 768px — tablet (check-in laptop, pastor iPad)
- 1280px+ — desktop (Bishop dashboard, admin screens)

All key workflows — member search, profile view, visit note entry, check-in session management — must be fully usable at 375px without horizontal scrolling or pinch zoom.

### Performance Targets

| Interaction | Target | Notes |
|---|---|---|
| RFID scan → photo display | < 300ms | Photo URL precomputed on member record |
| Member search (3 keystrokes) | < 1s | Autocomplete via HTMX, indexed DB query |
| Page load (authenticated) | < 2s | Server-rendered, no JS bundle to parse |
| Post-service report generation | < 5s | Delta query + PDF render via WeasyPrint |
| Offline scan sync on reconnect | < 30s | SQLite → Supabase on network restore |

### Real-Time Requirements

Only the RFID check-in screen requires real-time updates. Implementation:
- HTMX polling (`hx-trigger="every 1s"`) on the active session scan feed
- Renders a partial template (`partials/scan_feed.html`) appending new scans
- No WebSockets required in v1.0
- Offline indicator updates via same polling mechanism (shows/hides based on server response availability)

### SEO & Discoverability

Not applicable. The entire application is authentication-gated. No public pages. No search engine indexing required or desired.

### Accessibility

WCAG 2.1 AA compliance:
- Minimum contrast ratio 4.5:1 for normal text, 3:1 for large text
- All interactive elements keyboard-navigable
- Form labels associated with inputs (not placeholder-only)
- Error messages announced to screen readers
- Check-in session screen: large tap targets (minimum 44×44px) for rushed Sunday morning use on touch devices

### Security Headers

All responses must include:
- `Content-Security-Policy: default-src 'self'; script-src 'self'` (blocks inline scripts — critical given user-generated content in templates)
- `X-Frame-Options: DENY`
- `X-Content-Type-Options: nosniff`
- `Strict-Transport-Security: max-age=31536000` (HTTPS enforced)

Jinja2 auto-escape enabled for all template file extensions. Member names, prayer requests, and visit notes are user-generated content — treat as untrusted input in all templates.

### Implementation Considerations

- HTMX endpoints return `TemplateResponse` (HTML partials), never `JSONResponse`
- Only JSON responses: `/rfid/scan` (RFID reader webhook), WhatsApp webhook
- FastAPI `--workers 1` on check-in computers (RFID two-process architecture)
- Supabase service role key server-side only — never exposed to browser
- Session inactivity timeout enforced at the application layer
- Failed login attempts throttled (rate limiting on auth endpoints)

---

## Project Scoping & Phased Development

### MVP Strategy & Philosophy

**MVP Approach:** Problem-solving MVP — not a market test, not revenue-driven. The product solves an active, known problem for a defined user group at King's Temple Church. Success is binary: Salesforce retired on launch day, RFID working on the first Sunday, pastors passing the WhatsApp test within 30 days.

**Resource Requirements:** 1 developer (full stack), 1 product owner (System Admin), pastoral leadership (Pastor, Bishop roles) for UAT. No dedicated QA resource — UAT by actual users on staging before launch Sunday.

### MVP Feature Set — v1.0

**Core User Journeys Supported:**
- Ruth (Staff): Session management, dual-reader RFID, household check-in, Seeder tracking, offline mode, walk-in capture, auto post-service report
- Timothy (Pastor): Member search + preview card, spiritual journey timeline, offline visit notes, RFID card approval
- Solomon (Bishop): Attendance summary access (full dashboard in v1.1)
- Ezra (Admin): Salesforce ETL, user management, DSAR anonymisation

**Must-Have Capabilities — v1.0:**
- Member management: full CRUD, all 5 member categories (MC-1 through MC-5), spiritual journey timeline (all 6 entry types in data model, First Visit + Home Visit surfaced in v1.0 UI)
- RFID attendance: dual-reader, sub-300ms scan-to-photo, offline SQLite resilience, auto-sync on reconnect, post-service absentee report
- RFID card lifecycle: Pending → Approved → Sent to Print → Printed → Issued → Inactive (6 states, Pastor-only approval)
- Salesforce ETL: 5,000+ record migration, deduplication by phone + name, flag-not-block on missing fields
- 3 effective roles: Admin, Pastor, Staff (full 7-role RBAC in v1.1)
- Session management: open/close with time-match safeguard, dual-reader simultaneously, session correction flow
- Bilingual: English + Telugu (Babel, NotoSansTelugu for PDF)
- Mobile-responsive web: all key workflows usable at 375px
- $0 infrastructure: Railway/Render free tier + UptimeRobot health ping
- DPDPA 2023 DSAR anonymisation flow (legal requirement)
- Full audit trail on all significant actions

**Descoped from v1.0 (intentional):**
- WhatsApp automation (tokenized links, webhook) — members register via staff-assisted paper forms in v1.0
- Care Group Leader as distinct role — covered by Pastor role in v1.0
- Automated alerts (3 consecutive misses, birthday notifications) — Pastor manually reviews flagged members in v1.0
- Bishop editorial AI dashboard — Solomon reviews raw attendance data in v1.0
- Native mobile app — mobile-responsive web covers the home visit use case

### Post-MVP Features

**v1.1 — WhatsApp & RBAC:**
- WhatsApp automation: tokenized registration links, webhook data flow, X-Hub-Signature-256 verification, token-on-first-load invalidation
- Full 7-role RBAC: Pastor's Team and Care Group Leader as distinct roles with RLS scoped to `care_group_id`
- Automated alerts: 3 consecutive missed services, unvisited Seeders, birthday notifications (pastor-triggered, not automated outbound)

**v1.2 — AI & Intelligence:**
- Bishop AI dashboard: attendance trends, Care Group health scores, follow-up suggestions (Claude API)
- Automated Monday morning WhatsApp push to Bishop: 3 key numbers
- Seeder pipeline report: days-since-first-visit, assigned pastor, visit status

**v2.0+ — Pastoral Care & Mobile:**
- Full pastoral care module: marriages, dedications, hospital visits, counselling session logging
- Native mobile app for pastors (home visit use case)
- Facial recognition for walk-in identification (camera + ML pipeline)

### Risk Mitigation Strategy

**Technical Risks:**
- RFID hardware compatibility: test against actual church hardware (card frequency + encoding) before writing a line of RFID code. Mitigation: obtain 2 readers from the church for week-1 development testing.
- WeasyPrint Telugu rendering: test on actual deployment container (not macOS) early — system font issue will only surface in staging.

**Market Risks (Adoption):**
- Pastor WhatsApp test failure: run search interaction UAT with 2–3 pastors in staging week before launch. If preview card UX fails, delay launch and iterate — do not go live with a product that loses the WhatsApp test.
- Staff check-in confidence: run a dry-run Sunday session in staging with actual check-in staff before the first live Sunday.

**Resource Risks:**
- If development timeline slips: RFID attendance + member management are the irreducible core. Spiritual journey timeline and RFID card lifecycle can launch with reduced UI (data model must be complete on day one).
- Single developer risk: System Admin must be technically capable of environment setup, database access, and basic debugging independently. Document all operational procedures before go-live.
- Member-to-pastor assignment gap: if Salesforce export doesn't include pastor assignments, flag this as a go-live blocker immediately. Do not begin migration design without confirming this data exists.

---

## Functional Requirements

### Member Management

- FR1: Staff can register a new member with name, phone number, photo, and member category
- FR2: Staff can capture a photo of a walk-in visitor at the time of logging their first visit
- FR3: Pastors can search for a member by name and receive a preview card showing last attendance date, last visit note, and current prayer request before opening the full profile
- FR4: Pastors can view a member's full profile including all spiritual journey entries, attendance history, and current prayer requests
- FR5: Pastors can update a member's profile information and member category
- FR6: Admins and Bishop/Sr. Pastors can deactivate a member, removing them from all active views while preserving their complete record
- FR7: System automatically flags members as MC-4 (Online Viewer) based on attendance pattern without manual staff action
- FR8: Admins can configure the service schedule (campus, day, time, service type) without code changes

### Spiritual Journey & Pastoral Notes

- FR9: Pastors can log a Home Visit entry on a member's timeline, including visiting pastor, date, prayer requests, and notes
- FR10: Pastors can log a Phone Call / Prayer entry on a member's timeline
- FR11: Pastors can log a Milestone entry (baptism, membership, care group join) on a member's timeline
- FR12: Pastors can log a Salvation entry on a member's timeline
- FR13: Pastors can log a First Visit entry capturing how the member heard about the church
- FR14: Pastors can view a member's complete spiritual journey as a single unified chronological feed of all entry types
- FR15: Pastors can enter visit notes while offline, with visible confirmation that the note is saved locally and will sync when online
- FR16: System syncs locally-saved pastoral notes to the central database automatically when connectivity is restored

### RFID Attendance & Check-in

- FR17: Staff can open a service session for a specific campus and scheduled time slot
- FR18: System displays a warning when a session type does not match the current day and time, requiring explicit confirmation before check-in begins
- FR19: System records an attendance entry and displays the member's photo within 300ms when a registered member scans their RFID card during an open session
- FR20: System handles simultaneous scans from two RFID readers writing to the same session without data loss or duplicate records
- FR21: System continues recording attendance during internet outages, storing scans locally and syncing automatically when connectivity restores
- FR22: Staff can log a walk-in visitor with no card during an open session, capturing photo, name, and phone number
- FR23: Staff can check in household members linked to a primary cardholder as a grouped action during an open session
- FR24: System always tracks Seeders individually — never as a grouped household addition
- FR25: Staff can close a service session, triggering automatic generation of the post-service report
- FR26: Admins can reassign scans from an incorrectly opened session to the correct session

### RFID Card Lifecycle

- FR27: System creates a card request in Pending Approval state when a Seeder is eligible after a Home Visit is logged on their timeline
- FR28: Pastors can approve or reject a pending RFID card request
- FR29: Admins can advance a card through print workflow states (Sent to Print → Printed → Issued)
- FR30: Admins can deactivate a lost or damaged card and create a replacement card record for the same member
- FR31: Each RFID card is linked to exactly one member; a member can have only one active card at a time

### Reporting & Dashboards

- FR32: System generates a post-service report automatically on session close, showing total attendance, first-timers, Seeders present, and registered members absent
- FR33: Pastors can view a list of their assigned members who have missed 3 or more consecutive services
- FR34: Bishops can view attendance summaries across all campuses
- FR35: Bishops can view a list of Seeders who have not yet received a home visit, grouped by assigned pastor
- FR36: Admins can view the connection status of RFID readers across all campuses from a central health dashboard
- FR37: System sends a weekly WhatsApp summary to the Bishop with attendance vs. average, unvisited Seeders, and members with 3+ consecutive misses *(v1.1)*
- FR38: Bishops can view AI-generated attendance trend analysis and follow-up suggestions *(v1.2)*

### User & Access Management

- FR39: Admins can create, update, and deactivate user accounts for Pastors and Staff
- FR40: System restricts sensitive member fields (DOB, workplace, address) so they are not visible to Staff role users
- FR41: System restricts counselling notes and home visit details so they are only visible to the assigned Pastor and above
- FR42: System records an audit log entry for every significant action, capturing actor, action type, entity affected, and before/after state
- FR43: Users are automatically logged out after a configurable period of inactivity
- FR44: System throttles repeated failed login attempts for a given account

### Data Migration

- FR45: Admins can import member records from a Salesforce CSV export, with records missing required fields flagged for staff review rather than rejected
- FR46: Migration produces a post-import report listing total records imported, records flagged for review, and detected duplicates
- FR47: System deduplicates imported records by matching on phone number and name, merging rather than creating separate entries

### Compliance & Data Privacy

- FR48: Admins can process a data erasure request by anonymising all PII fields for a specified member and deleting their stored photo
- FR49: Anonymised member records retain their spiritual journey timeline structure with all personal identifiers replaced by a neutral placeholder
- FR50: System records an audit log entry when a member record is anonymised, capturing who initiated the action and when

### Internationalisation

- FR51: All user-facing interface text can be displayed in English or Telugu, switchable per user session
- FR52: Post-service PDF reports render Telugu script correctly regardless of the deployment environment's installed fonts

---

## Non-Functional Requirements

### Performance

- NFR1: RFID card scan to member photo display completes in under 300ms under normal network conditions
- NFR2: Member search returns preview card results in under 1 second for queries of 3 or more characters
- NFR3: Authenticated page loads complete in under 2 seconds on a standard mobile data connection (4G)
- NFR4: Post-service report generates in under 5 seconds for sessions with up to 1,000 scans
- NFR5: Offline SQLite attendance records sync to Supabase within 30 seconds of network connectivity being restored
- NFR6: The system sustains 500 RFID scan writes in a 15-minute window across 2 simultaneous readers without scan loss or performance degradation

### Reliability & Availability

- NFR7: The system achieves 99% or greater uptime on service days (Fridays and Sundays); scheduled maintenance windows are restricted to Tuesday–Thursday
- NFR8: Zero attendance records are lost due to internet outages during any service session — offline mode activates transparently with no staff intervention required
- NFR9: All APScheduler jobs are idempotent — if the hosting dyno restarts mid-execution, the same job may fire twice without causing duplicate writes or double notifications
- NFR10: The system deploys on free-tier hosting (Railway or Render) with $0 operational cost through v1.0; architecture supports migration to paid tiers without code rewrites

### Security

- NFR11: All data is encrypted in transit (TLS 1.2 minimum); Supabase manages encryption at rest
- NFR12: Row-level security policies enforce data access at the database layer for all member data — UI-layer access controls are not sufficient on their own
- NFR13: Sensitive member fields (DOB, workplace, address) are excluded at the query layer for Staff role users — never filtered in application code after retrieval
- NFR14: All HTTP responses include security headers: Content-Security-Policy (script-src 'self'), X-Frame-Options (DENY), X-Content-Type-Options (nosniff), Strict-Transport-Security (max-age=31536000)
- NFR15: The /rfid/scan endpoint binds to 127.0.0.1 only and rejects requests missing the X-Reader-Secret shared secret header
- NFR16: WhatsApp webhook payloads are rejected with HTTP 403 before any database operation if the X-Hub-Signature-256 HMAC header is missing or invalid
- NFR17: Failed login attempts for a single account are rate-limited to prevent brute-force attacks
- NFR18: User sessions expire after 8 hours of inactivity (configurable by Admin)
- NFR19: The complete audit trail is append-only — no audit log entry can be modified or deleted by any role including System Admin

### Scalability

- NFR20: The system supports all 5,000+ active member records with no degradation in search or profile load times compared to a 500-record dataset
- NFR21: The system supports 4 campuses operating simultaneous service sessions without cross-campus data interference
- NFR22: The attendance table handles a write rate of at least 35 scans per minute (500 scans / 15 minutes) across 2 simultaneous readers without table lock contention; the unique constraint on (card_id, session_id) uses ON CONFLICT DO NOTHING semantics enforced at the database layer

### Accessibility

- NFR23: All user-facing interfaces meet WCAG 2.1 Level AA compliance
- NFR24: Interactive elements on the check-in screen have a minimum tap target size of 44×44px to support accurate touch input under time pressure
- NFR25: All key workflows (member search, profile view, visit note entry, session management) are fully operable at 375px viewport width without horizontal scrolling or pinch zoom

### Data Integrity & Compliance

- NFR26: No member record is ever permanently deleted — deactivation (is_active = false) is the only removal mechanism; this applies to migration scripts and application code equally
- NFR27: PII fields in the members table (name, phone, email, address, dob, photo_url) are isolated from operational fields (is_active, member_status, care_group_id, assigned_pastor_id) to enable clean anonymisation without breaking referential integrity
- NFR28: RFID card scan deduplication is enforced by a unique database constraint on (card_id, session_id) — application-level deduplication alone is insufficient
- NFR29: Member data is backed up weekly to Google Drive as a CSV snapshot; Supabase provides point-in-time recovery for the primary database