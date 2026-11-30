> **22 Nov 2026 correction notice:** Refer to root README and BRD v6.2.2 for active scope. Earlier counts, approvals and legacy references below are historical until reconciled.

# 11-SPRINT-AND-TASKS — Sprint & Delivery Management

**Sprint Duration:** 17 November 2026 – 29 November 2026 (12 Days)  
**Project Lead:** Jochim (`DEV_1`)  
**Status:** Active 12-Day Sprint Roadmap

---

## Sprint Planning Artifacts

- 🎯 **[12-DAY-MILESTONE-PLAN.md](12-DAY-MILESTONE-PLAN.md):** Complete day-by-day roadmap, Gantt chart, milestones, gates, and daily standup protocol.
- 📋 **[Task-Assignment.md](Task-Assignment.md):** Granular task breakdown for each of the 6 developers (`DEV_1` to `DEV_6`) with BR IDs and target milestones.
- 📊 **[Product-Backlog.csv](Product-Backlog.csv):** Backlog items mapped to requirements.

---

## 4 Milestone Gates Overview

| Milestone | Target Dates | Core Deliverable | Gate Criterion |
|---|---|---|---|
| **M1: Scaffolding & DB** | Nov 17 – Nov 19 | Solution Architecture, 26 Entities DB, JWT Auth, Base UI Shell | End-to-end Register & Login working |
| **M2: Profiles & Classes**| Nov 20 – Nov 22 | Student/Teacher Profiles, Admin Vetting, Class Scheduling, Mock Generator | Teacher publishes class; student generates mock |
| **M3: Bookings & Mocks** | Nov 23 – Nov 25 | Class Booking, Webhook Payments (GMV), Mock Taking & Scoring, Paper Builder | Paid booking verified; exam graded server-side |
| **M4: Hardening & RC-1** | Nov 26 – Nov 29 | Safeguarding (`BR-21`), Low-bandwidth video, AC-01..20 QA Sign-off | **Release Candidate RC-1 Ready** |


## 104-API MVP override (22 Nov 2026)
Use `ACTIVE-MVP-104-API-BACKLOG.csv` for the current implementation scope. `Product-Backlog.csv` (292 entries) and historical developer allocations remain archival and MUST NOT be used as the current sprint assignment. Re-estimate and assign the 104 active endpoints; verify required non-API work separately.

## Current 104-API ownership
**Current team allocation:** [CURRENT-6-DEVELOPER-EXECUTION-PLAN.md](CURRENT-6-DEVELOPER-EXECUTION-PLAN.md): two backend and four frontend developers. Per-endpoint ownership remains to be agreed in the active tracker. The superseded 3+3 workbook was removed; its historical version is available in Git history.

The documents `Task-Assignment.md`, `PROPOSED-6-DEVELOPER-ALLOCATION.md` and `12-DAY-MILESTONE-PLAN.md` below are **historical plans, not current assignments**. Their older team roles, dates, 292-API scope, trial-booking mentions, and legacy BRD/ERD references must not override the current execution plan or BRD v6.2.2. The 7-day schedule is proposed, not a delivery guarantee.

