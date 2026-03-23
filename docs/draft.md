/# King's Temple Church 360 — Product Requirements Document (v0.1)

> **Branding note:** Name may change per Bishop's direction.

---

## 1. Member Management

### Member Categories

| Category | Description |
|---|---|
| **Registered Member** | Has filled form, RFID card issued |
| **Seeder** | First-time visitor OR first-time accepted Jesus as Lord |
| **Occasional Visitor** | Attends irregularly, no RFID card |
| **Online Viewer** | Flagged when attendance pattern is sporadic/online only |
| **Unregistered** | Walked in, photo captured, no form yet |

### Member Profile Fields

- Name (First, Last), Email, Phone, WhatsApp number
- House Address, Area
- Care Group assignment + Care Group Leader name
- Date of Birth *(role-restricted — see permissions)*
- Workplace, Age *(role-restricted)*
- **First church attendance date**
- Member status (Seeder -> Active -> etc.)
- RFID Card number + card status (Pending / Printed / Issued / Inactive)
- Profile photo

### Spiritual Journey Timeline

A chronological timeline per member showing:

- First visit / salvation date
- Every pastor / team home visit (date, who visited, comments, prayer requests, spiritual needs)
- Every phone call or prayer log entry (date, who called, notes)
- Milestones: baptism, membership, care group join, etc.

### Data Policies

- **No hard deletes** — members are deactivated (`is_active = false`), never permanently deleted
- Only Bishop, Sr. Pastor, and System Admin can deactivate a member
- Deactivated records are hidden from all views but preserved in the database
- Sensitive spiritual journey / counselling notes are visible to **all Pastor-level roles and above only**

---

## 2. Attendance Tracking

### Service Schedule

| Campus | Day | Time | Language |
|---|---|---|---|
| Central | Friday | Evening | — |
| Central | Sunday | 7:00 AM | English |
| Central | Sunday | 10:30 AM | Bi-language |
| West | Sunday | 10:30 AM | — |
| East | Sunday | 10:30 AM | — |
| Hitech City | Sunday | 10:30 AM | — |

### RFID Attendance

- Primary RFID reader + secondary reader (both must sync to same session)
- **Fix required:** Photo must always load on card scan regardless of which reader picks up the card
- **Fix required:** Secondary computer reader must push to same backend session in real-time
- RFID readers connected via **USB (plug and play)**
- Image capture at point of attendance check-in (live camera feed)
- Visitor walk-ins: capture photo -> create unregistered/visitor record

### Offline Mode

- If internet goes down during a service, RFID check-in continues working offline
- Attendance stored locally in a lightweight SQLite file
- Auto-syncs to cloud database once internet is restored
- Zero attendance data lost

### Post-Service Dashboard Report

After each service closes, auto-generate:

- Total attendance by campus & service slot
- First-time visitors this session
- Seeders present
- Absentee members (regular but missed)
- Online viewers flagged

---

## 3. RFID Card Workflow

1. Member onboarded -> Seeder status
2. Pastor completes home visit -> logs visit
3. Pastor approves card issuance in app
4. App generates card printing request -> sent to 3rd party vendor
5. Card status tracked: *Pending Approval -> Approved -> Sent to Print -> Printed -> Issued*
6. Card linked to member profile with photo

---

## 4. WhatsApp Integration

- Staff triggers registration link from CRM -> WhatsApp message sent to prospect's number
- Tokenized unique link per person (one-time or expiring) — no member login required
- Handles flows for:
  - **New member** — full onboarding form
  - **Existing member** — update/verify details
  - **Occasional visitor** — lightweight interest form
  - **Unregistered** — simple "Who are you?" capture
- Received form data flows back into CRM automatically
- Replace current manual process entirely

---

## 5. Role-Based Access & Dashboards

### Permission Tiers

| Field / Feature | Bishop | Sr. Pastor | Pastor | Pastor's Team | Staff |
|---|---|---|---|---|---|
| Full profile (DOB, workplace, age, address) | Yes | Yes | Yes | No | No |
| Birthday, Area, Care Group | Yes | Yes | Yes | Yes | Yes |
| Spiritual journey timeline | Yes | Yes | Yes | Yes | No |
| Sensitive counselling notes | Yes | Yes | Yes | No | No |
| Attendance reports | Yes | Yes | Yes | Read-only | No |
| RFID card approval | Yes | Yes | Yes | No | No |
| AI Editorial / Messages | Yes | Yes | View only | No | No |
| Pastoral Care services | Yes | Yes | Yes | Partial | No |
| Deactivate member | Yes | Yes | No | No | No |

### AI-Powered Dashboard Features

- **Bishop View:** AI-generated weekly editorial summarizing congregation's spiritual health, members needing attention, birthday/anniversary highlights, attendance trends, guidance notes "led by the Spirit"
- **Sr. Pastor / Pastor View:** Member follow-up suggestions, Seeder progress, care group health, upcoming pastoral care events
- **Short AI Messages:** Encouraging messages for specific members Bishop/Pastor can send via WhatsApp
- **Attendance Insights:** AI flags members with declining attendance or long absences

### Dashboard Export

- Screenshot button (PNG/JPG) for staff to share with Bishop
- Print-friendly view
- PDF export

---

## 6. Pastoral Care Module

A dedicated section to log and track pastoral services rendered:

- **Marriages** — couple details, date, officiant, venue, notes
- **House Dedications** — family, address, date, pastor, notes
- **Hospital / Bereavement Visits**
- **Baby Dedications / Naming Ceremonies**
- **Counselling Sessions** *(role-restricted notes)*
- **Special Prayers / Intercession events**
- Each linked to member profiles and added to their spiritual timeline

---

## 7. Automated Alerts & Reminders

| Alert | Trigger | Channel |
|---|---|---|
| Pending home visit reminder | Visit not completed within set period | In-app notification |
| Missed attendance alert | Member misses 3+ consecutive services | Notify assigned pastor |
| Birthday wishes | Member's birthday | WhatsApp message to member |
| Weekly summary for Bishop | Every week (scheduled) | Email to Bishop |

---

## 8. Key Integration Points

| Integration | Purpose |
|---|---|
| WhatsApp Business API (Meta Cloud API) | Registration links, follow-up messages, birthday wishes |
| RFID Reader (USB) | Attendance check-in, dual-reader sync |
| Camera / Webcam | Live photo capture at check-in |
| 3rd Party Card Printer Vendor | Card order workflow tracking |
| AI (Claude API) | Dashboards, editorials, messages |

---

## 9. Non-Functional Requirements

### UX

- Minimal mouse clicks — tab/page-based navigation
- Advanced views with tabs, not deep navigation trees
- Bilingual UI: **English + Telugu** (i18n from day one)

### Security

- Zero-trust, no data leakage, role-locked at database level
- Row-level security enforced at database layer (not just UI)
- No hard deletes — deactivation only

### Authentication

- **Email + Password**
- **Google SSO**
- **Phone OTP**
- Staff choose their preferred login method

### Data & Backup

- Weekly automated backups
- Additional weekly CSV/JSON snapshot export to Google Drive as second safety net
- ~5,000+ existing members to migrate from Salesforce

### Hosting & Cost

- 100% free/open-source stack for MVP
- Migration-friendly architecture for paid alternatives when funding arrives
- Cloud hosted (free tier)

---

## 10. Technology Stack

| Layer | Technology | Notes |
|---|---|---|
| **Backend** | FastAPI (Python) | APIs, RFID events, WhatsApp webhooks, role-based logic |
| **Frontend** | Jinja2 + HTMX | Server-rendered templates with dynamic interactions, no React/JS framework needed |
| **Database** | Supabase (PostgreSQL) | Free tier, row-level security, Python SDK |
| **Auth** | Supabase Auth | Google SSO + email/password + OTP, JWT sessions |
| **PDF/Screenshot Export** | WeasyPrint + Pillow | Python libraries, no external API needed |
| **WhatsApp** | Meta WhatsApp Cloud API | Free for up to 1,000 conversations/month |
| **RFID** | evdev / pyserial | Python libraries for USB RFID readers |
| **Scheduling** | APScheduler | In-app scheduler for alerts, reminders, weekly summaries |
| **Offline Sync** | SQLite (local) | Local attendance storage when offline, auto-sync on reconnect |
| **Hosting** | Railway / Render | Free tier, simpler than AWS/GCP |
| **Language (i18n)** | Babel | English + Telugu support |

---

## 11. Versioned Roadmap

| Version | Scope |
|---|---|
| **v1.0 MVP** | Member Management, Attendance + RFID (dual-reader & photo-display fixes), role-based permissions, Salesforce data migration (5,000+ members), offline check-in |
| **v1.1** | WhatsApp registration automation — handles all four member types |
| **v1.2** | AI dashboards — Bishop editorial + congregation intelligence, Pastor follow-up suggestions, automated alerts |
| **v2.0** | Full Pastoral Care module — marriages, house dedications, counselling, etc. |
| **v2.x** | Mobile app and future modules |

---

## 12. Decisions Log

| Question | Answer |
|---|---|
| Platform | Web first, mobile later |
| Existing data | Yes — Salesforce export (~5,000+ members) |
| MVP modules | Member Management + Attendance & RFID |
| Users | 10-30 staff users |
| Hosting | Cloud free tier (Railway/Render) |
| Member login | No login — WhatsApp tokenized link only |
| Staff login | Email + password, Google SSO, Phone OTP |
| Language | English + Telugu |
| RFID connection | USB (plug and play) |
| Export formats | Screenshot (PNG/JPG), Print-friendly, PDF |
| Domain | TBD |
| Offline check-in | Yes — local SQLite, auto-sync |
| Backups | Weekly automated |
| Delete policy | No hard deletes — deactivate only (Bishop/Sr. Pastor/Admin) |
| Sensitive notes access | All Pastor-level and above |
| Programming language | Python |
| Governance | Bishop approval required before development begins |