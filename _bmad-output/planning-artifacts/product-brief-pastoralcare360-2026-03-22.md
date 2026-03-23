---
stepsCompleted: [1, 2, 3, 4]
inputDocuments: ['docs/BRD.md']
date: 2026-03-22
author: Bhargavigunnam
---

# Product Brief: pastoralcare360

## Executive Summary

King's Temple Church has 5,000+ members across 4 campuses and no way to systematically track who needs pastoral attention. PastoralCare360 is a system-augmented shepherding platform — free, vendor-portable, and purpose-built for Indian church context — that ensures no member falls through the cracks. The MVP delivers member management, RFID attendance intelligence, and a spiritual journey timeline as the foundation for WhatsApp automation, AI insights, and full pastoral care.

---

## Core Vision

### Problem Statement

**At scale, shepherding breaks without a system.**

At 5,000+ members across 4 campuses, pastoral care becomes impossible without systemic support. King's Temple Church currently relies on expensive, poorly-fitting tools and disconnected manual processes — Salesforce for member data, broken RFID for attendance, WhatsApp for ad-hoc communication, and verbal updates for leadership decisions. There is no structured way to track a member's spiritual journey, no system to flag when someone is drifting, and no data-driven insights to guide pastoral priorities. The church's ability to shepherd is limited by what humans can remember and notice — and at this scale, critical needs go unseen. The church's most critical operations — Sunday attendance and member care — depend on systems they don't own, can't control, and can't adapt to their needs.

### Problem Impact

- **Bishop & Leadership:** No visibility into congregation health; pastoral priorities based on anecdotal information rather than early warning signals
- **Pastors:** Manage 500-800 members each and cannot recall when half last attended — members drift away unnoticed with no systematic way to track journeys or identify who needs attention
- **Staff:** Daily frustration with unreliable RFID check-in during peak services (500 members in 15 minutes)
- **Members:** Inconsistent pastoral care; new visitors and seeders fall through the cracks without structured follow-up
- **Cost of Inaction:** Every month without this system, seeders go unvisited, pastoral opportunities are permanently lost, and the church pays significant annual licensing costs for a tool that doesn't even solve the core problem.

### Why Existing Solutions Fall Short

- **Salesforce:** Expensive and not tailored for church operations — treats members as "contacts" not souls on a spiritual journey
- **ChurchTools / Planning Center:** Paid, no RFID integration, no Telugu support, no AI capabilities, built for Western church contexts
- **WordPress + plugins:** Not a real CRM, plugin sprawl, security concerns
- **Firebase-based solutions:** Vendor lock-in, poorly suited for relational church data with row-level security needs
- **All existing solutions:** None treat pastoral care as the primary design principle — they are data systems first, not shepherding tools. None are built for the Indian church context.

### Proposed Solution

When a pastor opens PastoralCare360, they see their flock — not a database. Every member's story, every signal, every need — surfaced so the pastor can do what they do best: care.

#### What It Does

A purpose-built pastoral memory and attention system that extends the church's capacity to care at scale.

**Core Capabilities (phased delivery):**
- **v1.0:** Member management (1 profile photo, no facial recognition), RFID attendance (dual-reader, offline-resilient), simplified spiritual journey timeline (First Visit + Home Visit entries, with full data model for all 6 entry types designed upfront). 3 effective roles (Admin, Pastor, Staff) with full 7-role granularity in v1.1. *v1.0 scope is ambitious for a solo developer — sprint planning will define internal milestones to deliver incrementally within v1.0.*
- **v1.1:** WhatsApp-native communication and automated registration
- **v1.2:** AI-powered dashboards and pastoral early-warning alerts
- **v2.0:** Full pastoral care services (marriages, dedications, counselling, hospital visits)

Designed for minimal input, maximum context. Pastors see a member's full journey instantly. Staff capture walk-ins with a name and photo. Offline access ensures pastors arrive at home visits prepared, regardless of network conditions. Designed to serve up to 10,000 members before requiring paid tier upgrades.

#### How We Launch

Parallel-run alongside existing processes for 2-3 services before full cutover — zero disruption to Sunday operations. Salesforce data audited, cleaned, and validated by pastoral staff in a staging environment before go-live — because first impressions determine adoption. Minimum viable migration thresholds defined upfront — records missing critical fields (name, phone) are flagged for staff review post-launch, not blocked pre-launch. Data cleanup must not delay system go-live.

Training plan: identify one campus champion per location for go-live support. Create a 2-minute video walkthrough for staff. The developer cannot be at all 4 campuses on launch Sunday. Change management: staff replacing a familiar tool need acknowledgment that the transition is hard. Schedule hands-on practice sessions before go-live, not just a parallel-run.

#### How It's Built

Python/PostgreSQL stack — simple enough for any developer to maintain, documented enough for handoff. Specialized components (RFID integration, offline sync) include dedicated technical documentation. Includes Salesforce data migration for 5,000+ members on day one. Architecture is migration-friendly — upgrade from free to paid tiers without code rewrites.

### Key Differentiators

1. **Vendor-Portable with Full Data Ownership** — $0 cost on free-tier cloud services. The church owns all code and data — if any provider changes terms, move without losing data or rewriting code.
2. **Attendance Intelligence** — Knows who showed up and who didn't, reliably, every service. Leveraging the church's existing RFID hardware and staff familiarity, with dual-reader sync, photo-on-scan, and offline resilience — and architecture ready for QR code, mobile check-in, or facial recognition as future alternatives. What matters is that absence is detected automatically so pastors can respond. Zero tolerance for Sunday morning failures — no attendance data is ever lost.
3. **Spiritual Journey Tracking** — Structured timeline from first visit through salvation, home visits, milestones, and care group participation. No existing church CRM offers this — because none were designed around the shepherding relationship.
4. **Built for Indian Church Context** — Integrates with WhatsApp rather than depending on it, bilingual English + Telugu interface, and a role hierarchy reflecting the pastoral structure of Indian churches. This contextual fit is the true moat — generic Western church tools cannot replicate it without fundamental redesign.

### Success Criteria

- All 5,000+ member records migrated from Salesforce with <1% data quality issues
- RFID check-in operates reliably for 4 consecutive Sundays across all campuses
- Pastors access member profiles at least weekly within 30 days of launch
- Zero attendance data loss — including during offline scenarios
- Staff can complete a full Sunday check-in service without reverting to manual processes
- *Note: measuring pastor adoption and migration quality requires basic usage analytics and data audit tooling scoped into v1.0*

### Notes for Future Workflow Steps

**Design Decisions** (must resolve before building):
1. **UX strategy:** Role-specific patterns (Staff=data-entry, Pastor=context-viewing, Care Group Leader=WhatsApp-native or mobile-minimal). Borrow from existing church CRMs (ChMeetings, ChurchInfo) for standard workflows. Explore whether Care Group Leaders (many 50+ years old) can submit prayer requests and sync meeting notes via a WhatsApp bot rather than a mobile web app — most are comfortable only with WhatsApp. These 10+ users are a critical data input channel; if the interface doesn't match their comfort level, they won't use it. Members interact only via WhatsApp links and RFID cards — no login, no app, no friction. Their experience is invisible simplicity.
2. **Bilingual scope:** Clarify UI internationalization vs. Telugu user-generated content (font rendering, search, database encoding).
3. **Pastoral accountability transparency:** Define what pastor activity data (visit frequency, follow-up rates) is visible to Bishop/Sr. Pastor. Position the system as a support tool, not a surveillance tool — pastoral trust is essential for adoption.
4. **Consider reducing to 3 effective roles for MVP** (Admin, Pastor, Staff) — most permission differences only matter at "sensitive data access" level. Full 7-role granularity (Pastor's Team, Care Group Leader) in v1.1.
5. **Eliminate facial recognition from scope entirely** — 1 profile photo per member, not 3. RFID is the attendance mechanism; facial recognition adds ML complexity, privacy risk, and storage burden for marginal benefit.
6. **Unified member story view:** Single chronological feed mixing attendance, visits, milestones, and care group activity — don't separate into tabs. One scrollable timeline tells the complete member story.
7. **Pastor succession:** Define how members are reassigned when a pastor leaves. Historical visit notes and care records must remain attached to the member, not the departing pastor's account.
8. **Prayer request privacy:** Consider allowing members to mark prayer requests as "pastor-only" to handle situations where Care Group Leaders have personal relationships with group members.

**Design Principles** (guide all decisions):
4. **Core UX principle:** The system must give more than it takes — every input immediately returns visible value.

**Technical Investigations** (validate feasibility):
5. **Offline profile caching for pastors:** Requires technical investigation — define what member data is cached for home visits, freshness policy, and device storage constraints before committing to scope.
6. **Operational monitoring:** Basic health dashboard and error alerting so the admin knows before users report.
7. **Cloud outage blast radius:** Offline mode covers RFID attendance, but a full cloud outage also blocks member profile access and journey timelines. Define what (if anything) should be available locally beyond attendance data.

**Compliance** (legal/ethical):
7. **Data privacy and member consent:** Define how members are informed about spiritual journey tracking, ensure compliance with India's DPDPA 2023, and establish a data retention policy that reconciles "no hard deletes" with potential right-to-erasure requests.

**Deferred Scope** (post-MVP):
11. **AI alert tuning:** Distinguish genuine drift from normal life patterns to avoid false positives and pastor fatigue.
12. **Pastoral attention scoring** (weighted engagement signals) as a simpler alternative to complex AI for early-warning alerts in v1.2.
13. **Push daily summary to Bishop via WhatsApp** instead of requiring dashboard login — meet the user where they already are.

---

## Target Users

### User Priority Matrix

| Priority | User | Frequency | v1.0 Role | Focus |
|---|---|---|---|---|
| P1 | Staff (Check-in Team) | Every service (2-6x/week) | Staff | Reliability |
| P1 | Pastors | Daily | Pastor | Member context |
| P2 | Bishop / Sr. Pastor | Weekly | Pastor (full visibility) | Accountability with evidence |
| P3 | Care Group Leaders | Bi-weekly | Deferred to v1.1 | Data input via WhatsApp |
| P3 | Church Secretary | Weekly | Staff (read-only) | Filtered exports |
| P4 | System Admin | As-needed | Admin | Stability & monitoring |

### Primary Users

**1. Staff (Check-in Team) — "The Front Line"**
- **Who:** 2-5 tech-comfortable staff per campus (8-15 total) operating check-in on Sundays and Fridays
- **Current pain:** RFID breaks under pressure — 500 members in 15 minutes. When it fails, morale crashes, some members are waved through untracked. Fallback is Google Sheets for later upload — manual and error-prone.
- **Two distinct workflows:** (1) RFID check-in — zero-click after swipe (scan → photo → done). (2) New visitor registration — separate screen, not mixed with check-in.
- **What they need:** A system that never fails on Sunday morning. Offline mode that's invisible. Smart family check-in: linked household members appear as tap-to-check-in cards, with adult members (especially seeders) tracked individually — not just as "+1." Rush mode (+count) available for extreme queue pressure. Clear service session confirmation with time-based safeguard to prevent wrong-session errors. Ability to bulk-move scans if wrong session opened.
- **Success moment:** A full service where check-in runs flawlessly, every member and walk-in is captured, and the post-service report generates automatically.
- *Note: "Tech-comfortable" means comfortable with existing tools — not necessarily quick to adapt to new interfaces. Onboarding (2-minute video + campus champion) is critical, not optional.*

**2. Pastors — "The Shepherds"**
- **Who:** 3-5 pastors, each managing 500-800 members
- **Current pain:** Salesforce is a glorified phone book. Before a home visit, they scroll WhatsApp chat history for context. Information is fragmented across 3 places: Salesforce (contacts), WhatsApp (conversations), memory.
- **Three things they need before any interaction:** (1) When did this member last attend? (2) What did we discuss last time? (3) Any current prayer requests or concerns?
- **The UX benchmark:** WhatsApp search. If the member profile can't answer those 3 questions faster, pastors won't switch.
- **Recommended UX:** Auto-complete member search with preview card showing the 3 key data points before full profile opens (4-6 seconds). WhatsApp bot as complementary channel for pastors who resist app-switching.
- **What they need:** One unified member story view answering all 3 questions instantly. Offline data entry that saves locally first and syncs later — visit notes typed in low-connectivity areas must never be lost (visual confirmation: "Saved locally — will sync when online"). Ability to log visits on any member regardless of assignment, with the assigned pastor auto-notified.
- **Success moment:** Opening a profile, seeing everything in 5 seconds, arriving at a home visit more prepared than ever.
- *Note: Home visit preparation is the anchor use case, but the DAILY interaction may be different — checking attendance, responding to Bishop follow-ups, or looking up a member who called. Validate with actual pastors what they do on a typical non-visit day.*
- *Note: The 3 data points are from elicitation — validate with actual pastors.*

**3. Bishop / Sr. Pastor — "The Strategic Shepherds"**
- **Who:** 1 Bishop + 1-2 Sr. Pastors with congregation-wide oversight across 4 campuses. Sr. Pastor shares the Bishop's need for visibility but also performs hands-on pastoral work. In v1.0 (3 roles), both use the Pastor role with full data access.
- **Current pain:** Congregation health updates come only through weekly pastor meetings — filtered through human memory, no data. Cannot hold pastors accountable because there's no evidence.
- **Three numbers they want every Monday morning:** (1) Attendance across all campuses this week vs. last month. (2) Seeders from the last 3 months not yet visited. (3) Members who missed 3+ consecutive weeks.
- **What they need:** Simple, concrete numbers — not AI prose. Data supplements the Bishop's existing intuition and relationships — surfacing things he genuinely didn't know, not challenging what he already understands. Data confidence indicators so they know when numbers might be unreliable (hardware issues, sync delays). Weekly data delivered via WhatsApp push (not requiring login) — dashboard available for drill-down but the 3 key numbers arrive, they don't await.
- **Success moment:** Walking into the pastor meeting with data that reveals something he didn't already know — and using it to direct pastoral care where it's needed most.
- *Note: AI editorials (v1.2) should supplement these numbers, not replace them. Start with simple queries, not ML.*

### Secondary Users

**4. Care Group Leaders — "The Connectors"**
- **Who:** 10+ leaders, each responsible for ~25 members. Age and tech comfort vary — don't stereotype, but WhatsApp is the universal habitat.
- **Current pain:** Report prayer requests to pastors via WhatsApp. Any separate system requires re-typing information that already exists in chat.
- **What they need:** WhatsApp bot supporting message forwarding (not re-typing), scoped to their own care group, with disambiguation for common names (show context: "Anitha S. — West Campus, Care Group 7"). A way to log care group meeting attendance — a second engagement signal beyond Sunday RFID. Care group transfers should appear on the member's timeline with receiving pastor notified.
- **Onboarding:** Hands-on practice WITH their pastor — not verbal explanation. Many CGLs may never have interacted with a WhatsApp bot before.
- **Success moment:** Forwarding a prayer request from the group chat to the bot, knowing it reaches the pastor and appears on the member's timeline — under 60 seconds.
- *Note: WhatsApp bot vs. mobile web needs real user testing with actual CGLs.*

**5. Church Secretary — "The Coordinator" ⚠️ UNVALIDATED**
- **Who:** Administrative role — responsibilities assumed from elicitation, not confirmed by real stakeholder
- **Assumed responsibilities:** Print member lists for events, coordinate birthday celebrations, send bulk communications
- **Assumed needs:** Read access to member data. Filtered list exports (e.g., "birthdays this week," "East Campus care groups").
- **Usage pattern:** Weekly, task-oriented.
- *⚠️ Do not design features for this role until confirmed by actual church staff.*

**6. System Admin (Anand) — "The Builder"**
- **Who:** 1 developer/admin, sole maintainer supporting 4 campuses from 1 location
- **Current pain:** Manages Salesforce config, user accounts, and RFID troubleshooting. User management in Salesforce is painful. Cannot see health of remote campuses.
- **What they need:** Stability above all. Simple user account management (add/remove users, change roles, reassign members). Multi-campus remote monitoring — single dashboard showing health status of all campuses in real-time with push alerts when issues arise. Data subject access request (DSAR) export capability.
- **Success moment (v1.0):** The system doesn't crash on Sunday morning.

### User Journey

**Staff Check-in Journey:**
- **Onboarding:** 2-minute video + hands-on practice. Campus champion on first live Sunday.
- **Pre-service:** Open service session → clear visual confirmation ("SUNDAY 10:30 AM BI-LANGUAGE"). Time-based safeguard if session doesn't match current time.
- **Check-in:** RFID swipe → photo → done (zero-click). Family: linked members appear as tap cards, seeders tracked individually. Rush mode for extreme pressure.
- **Walk-ins:** Separate registration screen — name + photo only.
- **Failure mode:** Internet drops → offline mode activates invisibly → auto-syncs on reconnect.
- **Post-service:** Close session → auto-report with RFID-verified vs. total estimated attendance, first-timers, absentees. Data confidence indicators flag any hardware/sync issues.

**Pastor Journey:**
- **Onboarding:** Campus champion walkthrough during practice session.
- **Before an interaction:** Auto-complete search (3 keystrokes) → preview card → tap → unified member story with 3 key data points. Must be faster than WhatsApp search.
- **During a visit:** Log notes on device. Saves locally first ("Saved locally — will sync when online"). Works for any member regardless of assignment — assigned pastor auto-notified.
- **The test:** Can a pastor get what they need faster than WhatsApp search? If yes, adoption. If no, rejection.
- **Weekly routine:** Review flagged members (v1.2). Arrive at Bishop meeting with data.

**Bishop Journey:**
- **Onboarding:** Admin sets up account, walks through reports.
- **Monday morning:** 3 key numbers arrive via WhatsApp push. Tap link for drill-down dashboard if needed. Data confidence indicators flag unreliable numbers.
- **Pastor meeting:** Assign follow-ups with evidence. Data supplements intuition.

**Care Group Leader Journey:**
- **Onboarding:** Hands-on practice with pastor — try the bot together, troubleshoot.
- **After sync meeting:** Forward prayer requests from group chat to bot (scoped to own care group) → log who attended → done in 60 seconds.
- **Member transfers:** When a member moves to another group, it appears on their timeline. Receiving pastor notified.

### Assumptions Requiring Validation

| # | Assumption | How to Validate | Impact if Wrong |
|---|---|---|---|
| 1 | Pastors' 3 data points are the right ones | Interview 2-3 pastors | Wrong profile design |
| 2 | Home visits are the primary pastor interaction | Ask pastors about daily routine | Wrong UX optimization |
| 3 | Member-to-pastor assignment is formally tracked in Salesforce | Check Salesforce data | 5,000 assignments needed before launch |
| 4 | Church secretary role and responsibilities | Interview actual staff | Features built for nobody |
| 5 | CGLs will use a WhatsApp bot | Test with 2-3 actual CGLs | Need alternative input method |
| 6 | Bishop will welcome data-driven accountability | Discuss with Bishop during approval | System positioned wrong |
| 7 | 8-15 staff is accurate across campuses | Confirm with each campus | Check-in UX scaled wrong |

---

## Success Metrics

### RFID Attendance Performance (v1.0 — Must Hit)

| Metric | Target | Measurement |
|---|---|---|
| Scan-to-photo speed | < 300ms | Automated timing log per scan |
| Failed scans per service | Zero | Error log count |
| Card holder capture rate | 100% | Scanned vs. registered card holders present |
| Offline failover | Invisible to staff | No manual intervention needed during outage |
| Dual-reader sync | Both readers active simultaneously | Health check per service |

### User Adoption (First 3 Months)

| Metric | Target | Measurement |
|---|---|---|
| Pastor login frequency | At least weekly | Usage analytics |
| Pastor member lookups | At least 3x/week per pastor | Profile view count |
| Pastor visit notes logged | At least 2/week per pastor | Visit entry count |
| Staff check-in completion | 100% of services use the system | Session open/close log |
| Data confidence | Bishop trusts the numbers for pastor meetings | Qualitative — Bishop uses data in at least 2 pastor meetings |

### Bishop Demo Milestone (3 Months Post-Launch)

- Live demo with real member data (not test data)
- Show attendance trends across all 4 campuses
- Show member journey timelines with actual visit logs
- Bishop can identify members needing attention from the data
- Demo is compelling enough to confirm full project continuation

### Business Objectives (12 Months)

| Objective | Target | Measurement |
|---|---|---|
| Salesforce fully retired | 100% — no staff using Salesforce | Zero Salesforce logins for 30 consecutive days |
| All campuses live | 4/4 campuses using PastoralCare360 | Active service sessions per campus |
| Member data complete | 95%+ of 5,000 members migrated and active | Database record count vs. Salesforce export |
| Cost savings | $0 infrastructure cost maintained | Monthly hosting bill |
| System stability | 99%+ uptime on service days | Uptime monitoring log |

### Key Performance Indicators (Leading Indicators)

| KPI | What It Predicts | Target |
|---|---|---|
| Staff satisfaction with check-in | Long-term adoption | No requests to revert to old system after parallel-run |
| Pastor profile view frequency | Whether the system beats WhatsApp | Increasing week-over-week for first 2 months |
| Bishop data usage in meetings | Whether data-driven accountability takes hold | References system data in 75%+ of weekly meetings by month 3 |
| Visit notes per pastor per week | Whether offline data entry works | Trending upward, not flat or declining |
| Time to first check-in on service day | Operational readiness | Under 2 minutes from session open to first scan |

### Instrumentation Requirement

*All adoption and performance metrics require basic usage analytics and timing logs built into v1.0. This is not optional — without instrumentation, success criteria cannot be evaluated.*
