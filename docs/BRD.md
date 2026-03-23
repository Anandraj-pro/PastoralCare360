# King's Temple Church 360 — Business Requirements Document

**Version:** 1.0
**Status:** Draft — Pending Bishop Approval
**Author:** Anand
**Date:** 2026-03-22
**Project Code:** PastoralCare360

> **Branding note:** Project name may change per Bishop's direction.

---

## Table of Contents

1. [Context & Overview](#1-context--overview)
2. [Goals & Non-Goals](#2-goals--non-goals)
3. [Background](#3-background)
4. [System Users & Roles](#4-system-users--roles)
5. [Functional Requirements](#5-functional-requirements)
   - 5.1 Member Management
   - 5.2 Attendance Tracking & RFID
   - 5.3 RFID Card Workflow
   - 5.4 WhatsApp Integration
   - 5.5 Role-Based Access Control
   - 5.6 AI-Powered Dashboards
   - 5.7 Pastoral Care Module
   - 5.8 Automated Alerts & Notifications
   - 5.9 Audit Trail
6. [Non-Functional Requirements](#6-non-functional-requirements)
7. [System Architecture & Tech Stack](#7-system-architecture--tech-stack)
8. [Data Migration](#8-data-migration)
9. [Security Design](#9-security-design)
10. [Versioned Roadmap](#10-versioned-roadmap)
11. [Alternatives Considered](#11-alternatives-considered)
12. [Open Items & Risks](#12-open-items--risks)
13. [Decisions Log](#13-decisions-log)
14. [Appendix](#14-appendix)

---

## 1. Context & Overview

King's Temple Church currently uses Salesforce as its CRM to manage ~5,000+ church members across 4 campuses (Central, West, East, Hitech City). The system is used by the Bishop, Senior Pastor, Pastors, Pastor's Team, and Staff to track membership, attendance, spiritual journeys, and pastoral care activities.

The current Salesforce setup has limitations:
- RFID attendance integration issues (photo not loading on scan, secondary reader not syncing)
- No spiritual journey timeline tracking
- Manual WhatsApp-based registration process
- No AI-powered insights for church leadership
- Costly — church needs a free/open-source alternative

**King's Temple Church 360** is a custom-built web application to replace Salesforce entirely, starting with an MVP focused on Member Management and Attendance/RFID, then incrementally adding WhatsApp automation, AI dashboards, and the full Pastoral Care module.

---

## 2. Goals & Non-Goals

### Goals

- **G1:** Replace Salesforce with a free, self-hosted CRM tailored to church operations
- **G2:** Fix RFID attendance issues — dual-reader sync, photo display on scan, offline resilience
- **G3:** Track every member's spiritual journey from first visit through milestones
- **G4:** Provide AI-generated insights to help Bishop and Pastors shepherd the congregation
- **G5:** Automate WhatsApp-based member registration and communication
- **G6:** Enforce role-based access so sensitive data is only visible to authorized roles
- **G7:** Migrate 5,000+ existing member records from Salesforce without data loss
- **G8:** Support bilingual interface (English + Telugu)
- **G9:** Enable facial recognition for member identification at check-in (max 3 photos per member)

### Non-Goals

- **NG1:** Mobile app — deferred to v2.x
- **NG2:** Financial/tithing management — out of scope
- **NG3:** Live streaming integration — out of scope
- **NG4:** Public-facing church website — out of scope
- **NG5:** Member self-service portal — staff/pastors manage all data
- **NG6:** Multi-church/multi-organization tenancy — single church only

---

## 3. Background

### Current State

| Area | Current Tool | Problem |
|---|---|---|
| Member data | Salesforce | Expensive, not church-tailored |
| Attendance | RFID + separate app | Photo not loading on scan, secondary reader doesn't sync |
| Registration | Manual WhatsApp links | Time-consuming, error-prone |
| Spiritual tracking | None | No structured way to track a member's journey |
| Leadership insights | None | Bishop relies on verbal updates |
| Pastoral care records | Manual / informal | No centralized log of marriages, dedications, visits |

### Stakeholders

| Stakeholder | Interest |
|---|---|
| Bishop | Overall congregation health, AI editorials, approval authority |
| Sr. Pastor | Member follow-up, care group health, operational oversight |
| Pastors | Home visits, spiritual journey tracking, RFID card approval |
| Pastor's Team | Basic member info, attendance (read-only) |
| Care Group Leaders | Update meeting dates, prayer requests, testimonials |
| Staff | Attendance check-in operations, registration, data entry |
| System Admin (currently Anand) | System configuration, user management, technical operations |

---

## 4. System Users & Roles

### Role Hierarchy

```
Bishop
  └── Sr. Pastor
        └── Pastor
              ├── Pastor's Team
              └── Care Group Leader
Staff
System Admin
```

### Role Definitions

| Role | Description | User Count (est.) |
|---|---|---|
| **Bishop** | Highest authority. Views AI editorials, approves strategic decisions. Can deactivate members. | 1 |
| **Sr. Pastor** | Operational head. Full access to all modules. Can deactivate members. | 1-2 |
| **Pastor** | Manages assigned members, conducts home visits, approves RFID cards, logs pastoral care events. | 3-5 |
| **Pastor's Team** | Assists pastors. Limited view — no sensitive fields (DOB, workplace, age, address). Read-only attendance. | 5-10 |
| **Care Group Leader** | Updates sync meeting dates, prayer requests, testimonials for their care group members. 4 additional fields TBD. | 10+ |
| **Staff** | Operates check-in desks, manages registration forms, basic data entry. No spiritual journey access. | 3-5 |
| **System Admin** | Technical administration — user accounts, system configuration, password resets, system logs. Currently Anand; future IT team post-approval. | 1 |

**Total system users:** 10-30

---

## 5. Functional Requirements

### 5.1 Member Management

#### 5.1.1 Member Categories

| ID | Category | Description | RFID Card |
|---|---|---|---|
| MC-1 | Registered Member | Completed registration form, card issued | Yes |
| MC-2 | Seeder | First-time visitor OR first-time accepted Jesus as Lord | Pending |
| MC-3 | Occasional Visitor | Attends irregularly | No |
| MC-4 | Online Viewer | Sporadic/online-only attendance pattern | No |
| MC-5 | Unregistered | Walked in, photo captured, no form submitted | No |

#### 5.1.2 Member Profile Fields

| Field | Required | Role Restriction |
|---|---|---|
| First Name | Yes | All roles |
| Last Name | Yes | All roles |
| Email | No | All roles |
| Phone | Yes | All roles |
| WhatsApp Number | Yes | All roles |
| House Address | Yes | Bishop, Sr. Pastor, Pastor only |
| Area | Yes | All roles |
| Care Group | Yes (if assigned) | All roles |
| Care Group Leader Name | Yes (if assigned) | All roles |
| Date of Birth | No | Bishop, Sr. Pastor, Pastor only |
| Workplace | No | Bishop, Sr. Pastor, Pastor only |
| Age | Auto-calculated | Bishop, Sr. Pastor, Pastor only |
| First Church Attendance Date | Yes | All roles |
| Member Status | Auto-managed | All roles |
| RFID Card Number | System-generated | All roles |
| RFID Card Status | System-managed | All roles |
| Profile Photos (max 3) | Yes | All roles |
| Is Active | System-managed | Bishop, Sr. Pastor, Admin can change |

#### 5.1.3 Member Status Flow

```
Unregistered / Visitor
        │
        ▼
     Seeder (first visit / accepted Jesus)
        │
        ▼
  Active Member (after pastor visit + RFID card issued)
        │
        ├──▶ Inactive (deactivated by Bishop/Sr. Pastor/Admin)
        └──▶ Online Viewer (flagged by system based on attendance pattern)
```

#### 5.1.4 Spiritual Journey Timeline

Each member has a chronological timeline displaying:

| Entry Type | Fields |
|---|---|
| First Visit | Date, how they heard about the church |
| Salvation | Date, notes |
| Home Visit | Date, who visited (pastor/team), comments, prayer requests, spiritual needs |
| Phone Call / Prayer | Date, who called, notes |
| Milestone | Type (baptism, membership, care group join), date, officiant, notes |
| Care Group Sync | Date, meeting notes, prayer requests, testimonials (entered by Care Group Leader) |

#### 5.1.5 Data Policies

- **No hard deletes** — members are deactivated (`is_active = false`), never permanently removed
- Only Bishop, Sr. Pastor, and System Admin can deactivate a member
- Deactivated records hidden from all views but preserved in database
- All profile changes recorded in audit trail

### 5.2 Attendance Tracking & RFID

#### 5.2.1 Service Schedule

| ID | Campus | Day | Time | Language |
|---|---|---|---|---|
| SVC-1 | Central | Friday | Evening | — |
| SVC-2 | Central | Sunday | 7:00 AM | English |
| SVC-3 | Central | Sunday | 10:30 AM | Bi-language |
| SVC-4 | West | Sunday | 10:30 AM | — |
| SVC-5 | East | Sunday | 10:30 AM | — |
| SVC-6 | Hitech City | Sunday | 10:30 AM | — |

- Members are **not** assigned to a fixed campus — any member can attend any service
- Service schedule is configurable by System Admin

#### 5.2.2 Service Session Management

- Staff **manually** opens and closes each service session in the app
- When a session is open, RFID check-in is active for that session
- When a session is closed, the post-service report auto-generates

#### 5.2.3 RFID Check-in Flow

```
Member arrives
       │
       ▼
Swipes RFID card on Reader 1 or Reader 2
       │
       ▼
System identifies member ──▶ Profile photo displayed on screen
       │
       ▼
Attendance marked for current service session
       │
       ▼
If unknown card / no card:
       │
       ▼
Camera captures photo ──▶ Create Unregistered/Visitor record
```

#### 5.2.4 RFID Reader Requirements

- **2 readers per service** (both USB plug-and-play)
- Both readers push to the **same backend service session** in real-time
- Photo **must load on scan** regardless of which reader is used
- **Peak load:** ~500 check-ins within 15-minute window

#### 5.2.5 Facial Recognition (Future-Ready)

- Store max **3 photos per member** for identification training
- Used to identify members at check-in alongside RFID
- Helps identify unregistered walk-ins

#### 5.2.6 Offline Mode

- If internet goes down during a service, RFID check-in **continues working offline**
- Attendance stored locally in SQLite on the check-in computer
- Auto-syncs to cloud database once internet is restored
- **Zero attendance data lost** — guaranteed

#### 5.2.7 Post-Service Dashboard Report

Auto-generated when staff closes the service session:

| Metric | Description |
|---|---|
| Total Attendance | Count by campus & service slot |
| First-Time Visitors | New faces this session |
| Seeders Present | Seeders who attended |
| Absentees | Regular members who missed |
| Online Viewers | Flagged sporadic attendees |

### 5.3 RFID Card Workflow

#### 5.3.1 Card Lifecycle

```
Step 1: Member onboarded ──▶ Seeder status
Step 2: Pastor completes home visit ──▶ Visit logged in timeline
Step 3: Pastor approves card issuance in app
Step 4: System generates card printing request ──▶ Sent to 3rd party vendor
Step 5: Card printed and returned
Step 6: Card issued to member and linked to profile with photo
```

#### 5.3.2 Card Status Flow

```
Pending Approval ──▶ Approved ──▶ Sent to Print ──▶ Printed ──▶ Issued
                                                                   │
                                                                   ▼
                                                              Inactive
                                                     (lost/damaged/deactivated)
```

#### 5.3.3 Card Management

- Each card has a unique ID linked to exactly one member
- Lost/damaged cards can be deactivated and a new card issued
- Card history maintained in audit trail

### 5.4 WhatsApp Integration

#### 5.4.1 Registration Flows

| Member Type | Flow | Form Complexity |
|---|---|---|
| New Member | Staff sends tokenized link via CRM -> WhatsApp | Full onboarding form |
| Existing Member | Staff sends link for update/verification | Pre-filled, edit fields |
| Occasional Visitor | Staff sends lightweight form | Minimal fields |
| Unregistered | Staff sends "Who are you?" capture | Name + phone only |

#### 5.4.2 Technical Details

- Tokenized unique links per person (one-time or expiring)
- No member login required — link-based access only
- Form data flows back into CRM automatically via webhook
- Replaces current manual process entirely

#### 5.4.3 Pastor-Triggered Messages

- Birthday wishes — pastor reviews, adds personal prayer note, then sends
- Encouragement messages — AI suggests, pastor personalizes and sends
- **No automated member-facing messages** — all messages are pastor-triggered
- Members **cannot opt out** (pastor controls all communication)

### 5.5 Role-Based Access Control

#### 5.5.1 Permission Matrix

| Feature | Bishop | Sr. Pastor | Pastor | Pastor's Team | Care Group Leader | Staff | System Admin |
|---|---|---|---|---|---|---|---|
| Full profile (DOB, workplace, age, address) | Yes | Yes | Yes | No | No | No | Yes |
| Basic profile (name, phone, area, care group) | Yes | Yes | Yes | Yes | Yes (own group) | Yes | Yes |
| Birthday view | Yes | Yes | Yes | Yes | Yes (own group) | Yes | Yes |
| Spiritual journey timeline | Yes | Yes | Yes | Yes | No | No | No |
| Sensitive counselling notes | Yes | Yes | Yes | No | No | No | No |
| Care group updates (sync dates, prayer, testimonials) | Yes | Yes | Yes | Yes | Yes (own group) | No | No |
| Attendance reports | Yes | Yes | Yes | Read-only | No | No | Yes |
| Open/close service session | No | Yes | Yes | No | No | Yes | Yes |
| RFID check-in operation | No | No | No | No | No | Yes | Yes |
| RFID card approval | Yes | Yes | Yes | No | No | No | No |
| AI editorial / messages | Yes | Yes | View only | No | No | No | No |
| Pastoral care services | Yes | Yes | Yes | Partial | No | No | No |
| Deactivate member | Yes | Yes | No | No | No | No | Yes |
| Manage user accounts | No | No | No | No | No | No | Yes |
| System configuration | No | No | No | No | No | No | Yes |
| Dashboard export (screenshot/PDF) | Yes | Yes | Yes | Yes | No | No | Yes |

#### 5.5.2 Data Isolation

- Care Group Leaders see **only their own group members**
- Pastor's Team sees basic info for all members but no sensitive fields
- Row-level security enforced at the **database layer**, not just the UI

### 5.6 AI-Powered Dashboards

#### 5.6.1 Bishop Dashboard

| Feature | Description |
|---|---|
| Weekly Editorial | AI-generated summary of congregation's spiritual health |
| Members Needing Attention | AI-flagged members based on attendance decline, no visits, etc. |
| Birthday/Anniversary Highlights | Upcoming celebrations for the week |
| Attendance Trends | Visual trends across campuses and services |
| Guidance Notes | AI-suggested pastoral focus areas, "led by the Spirit" |

#### 5.6.2 Sr. Pastor / Pastor Dashboard

| Feature | Description |
|---|---|
| Follow-Up Suggestions | Members due for home visit, phone call, or check-in |
| Seeder Progress | Seeders and their journey stage |
| Care Group Health | Activity levels, attendance, leader engagement |
| Upcoming Pastoral Events | Scheduled marriages, dedications, counselling |

#### 5.6.3 AI Short Messages

- AI generates personalized encouraging messages for specific members
- Pastor reviews, edits if needed, and sends via WhatsApp
- Contextual — considers member's spiritual journey, recent attendance, milestones

#### 5.6.4 Dashboard Export

- **Screenshot button** (PNG/JPG) — one-click capture of current dashboard view
- **Print-friendly view** — clean layout optimized for printing
- **PDF export** — downloadable document for sharing

### 5.7 Pastoral Care Module

#### 5.7.1 Service Types

| Service | Fields Captured |
|---|---|
| Marriage | Couple details, date, officiant, venue, notes |
| House Dedication | Family, address, date, pastor, notes |
| Hospital Visit | Member, hospital, date, visiting pastor, condition notes |
| Bereavement Visit | Member/family, date, visiting pastor, notes |
| Baby Dedication / Naming Ceremony | Family, child name, date, officiant, notes |
| Counselling Session | Member, date, pastor, notes (role-restricted) |
| Special Prayer / Intercession | Member(s), date, prayer leader, notes |

#### 5.7.2 Linking

- Every pastoral care event is linked to the member's profile
- Events appear on the member's spiritual journey timeline
- Counselling notes restricted to Pastor-level and above

### 5.8 Automated Alerts & Notifications

| ID | Alert | Trigger | Recipient | Channel |
|---|---|---|---|---|
| ALT-1 | Pending home visit reminder | Visit not completed within set period | Assigned pastor | In-app notification |
| ALT-2 | Missed attendance alert | Member misses 3+ consecutive services | Assigned pastor | In-app notification |
| ALT-3 | Birthday notification | Member's birthday approaching | Assigned pastor | In-app (pastor then sends WhatsApp manually) |
| ALT-4 | Weekly summary | Every week (scheduled) | Bishop | Email |

- All member-facing messages (birthday wishes, encouragement) are **pastor-triggered, not automated**
- System alerts are internal only (in-app + email to Bishop)

### 5.9 Audit Trail

Every significant action is logged with:

| Field | Description |
|---|---|
| Timestamp | When the action occurred |
| User | Who performed the action |
| Action | What was done (create, update, deactivate, approve, etc.) |
| Entity | What was affected (member, RFID card, service session, etc.) |
| Before/After | Previous and new values for data changes |

**Tracked actions include:**
- Member profile create/edit/deactivate
- RFID card approval, status changes
- Service session open/close
- Pastoral care event logging
- Role/permission changes
- Login/logout events

---

## 6. Non-Functional Requirements

### 6.1 Performance

| Metric | Requirement |
|---|---|
| RFID scan to photo display | < 1 second |
| Peak check-in throughput | 500 scans within 15 minutes (2 readers) |
| Dashboard page load | < 3 seconds |
| Offline sync after reconnect | < 30 seconds for a full service worth of data |
| Concurrent staff users | Up to 30 |

### 6.2 Usability

- **Minimal clicks** — tab/page-based navigation, no deep menu trees
- **Bilingual UI** — English + Telugu, switchable per user
- **Responsive design** — works on desktop, tablet (for pastors on home visits)
- i18n built from day one using Babel

### 6.3 Security

- Zero-trust architecture — every request authenticated and authorized
- Row-level security at database layer (Supabase RLS)
- No data leakage between roles
- All sensitive fields encrypted at rest
- HTTPS enforced for all connections
- Session management with JWT tokens (auto-expiry)
- No hard deletes — deactivation only

### 6.4 Authentication

| Method | Supported |
|---|---|
| Email + Password | Yes |
| Google SSO | Yes |
| Phone OTP | Yes |

- Staff choose their preferred login method
- Multi-factor authentication recommended for Bishop/Sr. Pastor accounts

### 6.5 Availability

- Cloud-hosted with 99.5%+ uptime target
- Offline check-in capability ensures attendance is never lost
- Weekly automated database backups (Supabase built-in)
- Weekly CSV/JSON snapshot to Google Drive as secondary backup

### 6.6 Localization

| Language | Scope |
|---|---|
| English | Full CRM interface + member-facing forms |
| Telugu | Full CRM interface + member-facing forms |

### 6.7 Cost

- **$0 operational cost** for MVP — all free-tier services
- Migration-friendly architecture — swap to paid alternatives when funding arrives without rewriting code

---

## 7. System Architecture & Tech Stack

### 7.1 Architecture Overview

```
┌─────────────────────────────────────────────────────┐
│                   Client Layer                       │
│  ┌──────────┐  ┌──────────┐  ┌───────────────────┐  │
│  │ Browser  │  │  RFID    │  │  WhatsApp Forms   │  │
│  │ (HTMX)   │  │ Readers  │  │  (Tokenized URL)  │  │
│  └────┬─────┘  └────┬─────┘  └────────┬──────────┘  │
└───────┼──────────────┼─────────────────┼─────────────┘
        │              │                 │
        ▼              ▼                 ▼
┌─────────────────────────────────────────────────────┐
│              Application Layer (FastAPI)             │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌────────┐ │
│  │ Member   │ │Attendance│ │ WhatsApp │ │   AI   │ │
│  │ Module   │ │ Module   │ │ Module   │ │ Module │ │
│  └──────────┘ └──────────┘ └──────────┘ └────────┘ │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐            │
│  │ RFID     │ │ Pastoral │ │  Auth    │            │
│  │ Module   │ │ Care     │ │ Module   │            │
│  └──────────┘ └──────────┘ └──────────┘            │
│  ┌──────────────────────────────────────┐           │
│  │ APScheduler (Alerts & Reminders)     │           │
│  └──────────────────────────────────────┘           │
└─────────────────────┬───────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────┐
│                  Data Layer                          │
│  ┌──────────────────┐  ┌─────────────────────────┐  │
│  │ Supabase         │  │ SQLite (offline sync)   │  │
│  │ (PostgreSQL +    │  │ On check-in computer    │  │
│  │  Auth + RLS)     │  └─────────────────────────┘  │
│  └──────────────────┘                               │
│  ┌──────────────────┐  ┌─────────────────────────┐  │
│  │ File Storage     │  │ Google Drive            │  │
│  │ (Profile Photos) │  │ (Weekly CSV backup)     │  │
│  └──────────────────┘  └─────────────────────────┘  │
└─────────────────────────────────────────────────────┘
```

### 7.2 Tech Stack

| Layer | Technology | Why |
|---|---|---|
| **Language** | Python | Team familiarity, maintainability |
| **Backend** | FastAPI | High-performance async Python framework |
| **Frontend** | Jinja2 + HTMX | Server-rendered with dynamic interactions, no JS framework needed |
| **Database** | Supabase (PostgreSQL) | Free tier, row-level security, Python SDK |
| **Auth** | Supabase Auth | Google SSO + email/password + OTP, JWT, free |
| **PDF/Screenshot** | WeasyPrint + Pillow | Python-native, no external API |
| **WhatsApp** | Meta WhatsApp Cloud API | Free up to 1,000 conversations/month |
| **RFID** | evdev / pyserial | USB reader support in Python |
| **Scheduling** | APScheduler | In-process job scheduler for alerts |
| **Offline Sync** | SQLite | Local attendance when offline |
| **AI** | Claude API | Dashboards, editorials, messages |
| **Hosting** | Railway / Render | Free tier, simple deployment |
| **i18n** | Babel | English + Telugu |
| **Backup** | Supabase + Google Drive | Automated weekly |

---

## 8. Data Migration

### 8.1 Source

- **Salesforce** — ~5,000+ member records
- Export format: **TBD** (needs investigation — likely CSV or API export)

### 8.2 Migration Strategy

1. Export member data from Salesforce
2. Build Python ETL script to clean, deduplicate, and transform data
3. Map Salesforce fields to King's Temple Church 360 schema
4. Validate migrated data (counts, spot-checks, missing fields)
5. Import into Supabase
6. Verify member records post-migration

### 8.3 Migration Risks

| Risk | Mitigation |
|---|---|
| Duplicate records | Deduplication logic in ETL (match on phone + name) |
| Missing fields | Flag incomplete records for staff review |
| Data format inconsistencies | Normalization rules in ETL |
| Unknown Salesforce export format | Investigate early in v1.0 |

---

## 9. Security Design

### 9.1 Authentication

- Three login methods: Email+Password, Google SSO, Phone OTP
- JWT-based sessions with auto-expiry
- Password policy enforced (minimum length, complexity)
- Failed login attempt throttling

### 9.2 Authorization

- Role-based access control (RBAC) with 7 defined roles
- Row-level security (RLS) in Supabase — enforced at database layer
- Care Group Leaders restricted to their own group members only
- Sensitive fields (DOB, workplace, address) hidden at query level for unauthorized roles

### 9.3 Data Protection

- All data encrypted in transit (HTTPS/TLS)
- Sensitive data encrypted at rest (Supabase default)
- Counselling notes additionally restricted to Pastor+ roles
- No hard deletes — full data preservation
- Weekly backups to two independent locations

### 9.4 Audit & Compliance

- Complete audit trail on all data modifications
- Login/logout tracking
- Session management with inactivity timeout
- Export controls — only authorized roles can export data

---

## 10. Versioned Roadmap

### v1.0 — MVP

**Goal:** Replace Salesforce, fix RFID issues, go live with core functionality

| Module | Features |
|---|---|
| Member Management | Full member CRUD, categories, profile fields, status flow, spiritual journey timeline |
| Attendance & RFID | Dual-reader sync, photo on scan, service session management, offline mode, post-service report |
| RFID Card Workflow | Card lifecycle, approval flow, status tracking |
| Role-Based Access | All 7 roles, permission matrix, row-level security |
| Audit Trail | Full action logging |
| Data Migration | Salesforce export, ETL, import, validation |
| Auth | Email + Google SSO + OTP |
| i18n | English + Telugu |

### v1.1 — WhatsApp Automation

| Module | Features |
|---|---|
| WhatsApp Integration | Tokenized registration links for all 4 member types, webhook data flow, meta cloud API |

### v1.2 — AI Dashboards

| Module | Features |
|---|---|
| Bishop Dashboard | Weekly editorial, members needing attention, birthday highlights, attendance trends |
| Pastor Dashboard | Follow-up suggestions, seeder progress, care group health |
| AI Messages | Suggested encouragement messages for pastor review and send |
| Automated Alerts | Pending visit reminders, missed attendance (3+), birthday notifications, weekly Bishop email |
| Dashboard Export | Screenshot (PNG/JPG), print-friendly, PDF |

### v2.0 — Pastoral Care

| Module | Features |
|---|---|
| Pastoral Care | Marriages, house dedications, hospital/bereavement visits, baby dedications, counselling, special prayers |
| Timeline Integration | All pastoral events linked to member spiritual journey |

### v2.x — Mobile & Future

| Module | Features |
|---|---|
| Mobile App | Native mobile interface for pastors on field visits |
| Future Modules | Scoped with Bishop as the product grows |

---

## 11. Alternatives Considered

| Option | Considered | Why Not |
|---|---|---|
| Continue with Salesforce | Yes | Expensive, not tailored, RFID issues unresolvable |
| ChurchTools / Planning Center | Yes | Paid, no RFID integration, no Telugu support, no AI |
| WordPress + plugins | Yes | Not a real CRM, plugin sprawl, security concerns |
| React frontend | Yes | Team knows Python, not JS — Jinja2+HTMX achieves same UX |
| Self-hosted PostgreSQL | Yes | Supabase provides free hosting + RLS + auth out of box |
| Firebase | Yes | Vendor lock-in, less suited for relational data |

---

## 12. Open Items & Risks

### Open Items

| ID | Item | Owner | Status |
|---|---|---|---|
| OI-1 | Salesforce export format and data quality assessment | Anand | Not started |
| OI-2 | Church domain name — does one exist? | Anand | Unknown |
| OI-3 | Care Group Leader additional 4 fields — to be defined | Anand | Pending |
| OI-4 | WhatsApp Business API verification with Meta | Anand | Not started |
| OI-5 | 3rd party card printing vendor API/integration details | Anand | Not started |
| OI-6 | Facial recognition library selection and accuracy testing | Anand | Not started |
| OI-7 | Bishop approval for project to proceed | Anand | Pending |

### Risks

| ID | Risk | Probability | Impact | Mitigation |
|---|---|---|---|---|
| R-1 | Salesforce data is messy, migration takes longer | High | Medium | Start migration investigation early, build robust ETL |
| R-2 | Free tier limits exceeded as usage grows | Medium | Medium | Architecture designed for easy migration to paid tiers |
| R-3 | WhatsApp Cloud API free tier insufficient | Low | Low | 1,000 conversations/month likely sufficient for church size |
| R-4 | RFID reader compatibility issues with Python libraries | Medium | High | Test with actual church hardware early in development |
| R-5 | 500 check-ins in 15 min overloads free tier hosting | Medium | High | Offline mode as fallback; load test before go-live |
| R-6 | Facial recognition accuracy insufficient | Medium | Medium | RFID remains primary; face recognition is supplementary |

---

## 13. Decisions Log

| # | Decision | Answer | Date |
|---|---|---|---|
| 1 | Platform | Web first, mobile later (v2.x) | 2026-03-21 |
| 2 | Existing data source | Salesforce export (~5,000+ members) | 2026-03-21 |
| 3 | MVP modules | Member Management + Attendance & RFID | 2026-03-21 |
| 4 | Total system users | 10-30 staff users | 2026-03-21 |
| 5 | Hosting | Cloud free tier (Railway/Render) | 2026-03-21 |
| 6 | Member login | No login — WhatsApp tokenized link only | 2026-03-21 |
| 7 | Staff login methods | Email + Password, Google SSO, Phone OTP | 2026-03-21 |
| 8 | UI languages | English + Telugu | 2026-03-21 |
| 9 | Member count | 5,000+ | 2026-03-21 |
| 10 | RFID connection | USB plug-and-play | 2026-03-21 |
| 11 | Export formats | Screenshot (PNG/JPG), Print-friendly, PDF | 2026-03-21 |
| 12 | Domain | TBD | 2026-03-21 |
| 13 | Programming language | Python | 2026-03-21 |
| 14 | Offline check-in | Yes — SQLite local, auto-sync | 2026-03-21 |
| 15 | Backups | Weekly automated (Supabase + Google Drive) | 2026-03-21 |
| 16 | Delete policy | No hard deletes — deactivate only | 2026-03-21 |
| 17 | Sensitive notes access | All Pastor-level and above | 2026-03-21 |
| 18 | Governance | Bishop approval required before dev begins | 2026-03-21 |
| 19 | System Admin | Anand (POC phase), IT team later | 2026-03-22 |
| 20 | Care Group Leader access | Yes — sync meetings, prayer requests, testimonials + 4 TBD fields | 2026-03-22 |
| 21 | Multi-campus | One unified system, member can attend any service | 2026-03-22 |
| 22 | Service session control | Staff manually opens/closes | 2026-03-22 |
| 23 | Photo storage | Max 3 photos per member for facial recognition | 2026-03-22 |
| 24 | Automated messages | Pastor-triggered only, no member opt-out | 2026-03-22 |
| 25 | Member self-service | No — staff/pastors only | 2026-03-22 |
| 26 | RFID readers per service | 2 | 2026-03-22 |
| 27 | Peak check-in load | 500 in 15 minutes | 2026-03-22 |
| 28 | Audit trail | Yes — full action logging | 2026-03-22 |
| 29 | Reporting | Weekly Bishop email sufficient for now | 2026-03-22 |

---

## 14. Appendix

### A. Glossary

| Term | Definition |
|---|---|
| **Seeder** | A first-time church visitor or someone who accepted Jesus as Lord for the first time |
| **Care Group** | A small group of church members led by a Care Group Leader for fellowship and spiritual growth |
| **RFID** | Radio-Frequency Identification — contactless card technology used for attendance tracking |
| **RLS** | Row-Level Security — database-level access control ensuring users only see permitted data |
| **ETL** | Extract, Transform, Load — data migration process |
| **i18n** | Internationalization — designing software to support multiple languages |
| **JWT** | JSON Web Token — secure token-based authentication mechanism |
| **OTP** | One-Time Password — phone-based authentication |
| **SSO** | Single Sign-On — login using an existing account (e.g., Google) |

### B. Campus Locations

1. Central Campus
2. West Campus
3. East Campus
4. Hitech City Campus

### C. Service Count

- 6 services per week across all campuses
- Friday: 1 service (Central)
- Sunday: 5 services (Central x2, West, East, Hitech City)