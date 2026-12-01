# DEV_3: Frontend Specialist (Responsive Web) — Context & Starter

**Developer ID:** `DEV_3` (`thulasi970` / Thulasi)
**Role:** Frontend Developer (Responsive Web Application)
**Active Branch (`UR-GURU-FRONTEND`):** `feature/student-dev3`
**Last Updated:** `2026-11-30`
**Primary Focus:** Student & Teacher responsive web portal, separate Admin portal, forms validation, error handling UX, and theme fidelity.

---

## 1. My Core Responsibilities
- **Responsive Web UI:** Implement the approved responsive web interface (Student, Teacher, Admin) based on prototypes:
  - `MergedScreens2.html`
  - `UR_GURU_Admin_Web_Only_Updated.html`
- **Zero Validation Bypass (BUG-001 Prevention):** Form submit buttons must ALWAYS validate required fields, highlight inline errors, focus on the first invalid field, and NEVER navigate on empty/invalid inputs.
- **Student Journeys:** Build the student journeys (`SJ-01` to `SJ-30`) covering auth, onboarding, subject focus, teacher discovery, optional demo viewing, paid enrollment, waiting room, live classroom UI, and results.
- **Design Tokens:** Strict adherence to UR GURU Indigo/Royal-Blue & Violet theme (`#4F46E5` / `#1D4ED8`, `#7C3AED`, responsive widths 390px mobile to 1440px desktop).
- **XACT (formerly Exam Munnodi) UI:** Question viewer with LaTeX/math rendering, option selection, timer, autosave indicators, and topic result breakdown.
- **Video Player:** Responsive HLS/DASH video playback supporting low-bandwidth 240p/360p options with written explanation fallback.

---

## 2. Current Implementation Snapshot (as of 2026-11-30)
- **Auth & Onboarding (`apps/web/src/app/features/auth/`):**
  - Built full auth route suite: Splash, Language Selection (`en`/`si`/`ta`), Welcome/Role Selection, Student Sign-In (`/student/login`), Student Registration (`/student/register`), Student Terms & Privacy (`/student/register/terms`), Email OTP Verification (`/student/verify-email`), Parent/Guardian Consent, and Account Recovery.
  - Redesigned `/student/login` and `/student/register` as single-screen responsive split-panel layouts with custom hero artwork and adjusted background contrast.
  - Locked Student Registration academic level to read-only **GCE A/L** (`grade: 12` default payload) and enforced **School** and **District** as required fields (`BR-01`, `BUG-001`).
  - Added dedicated `/student/register/terms` screen (`StudentTermsComponent`) sourced from BRD v6.2.2 (`BR-21` minor/guardian safeguarding explicit, clean student-facing copy with internal BRD citations kept strictly in code comments) + in-memory form preservation (`StudentRegistrationDraftService`, zero password persistence in URLs or storage).
  - Configured post-verification flow (`VerifyEmailComponent` + `completeStudentRegistrationSession`) so submitting `/student/register` proceeds to `/student/verify-email`, and verifying the 6-digit OTP code immediately opens `/student/dashboard` without returning to Sign-In.
- **Student Portal (`apps/web/src/app/features/student/`):**
  - Delivered full student portal & prototype-mapped screens across Dashboard (`HO-01`), Academic Setup (`/student/onboarding`), Subjects, Teachers, Teacher Matching, Saved List, Demo Videos, Enrollment, Payments (`PY-01`..`PY-06`, `RG-01`..`RG-03`), Notifications, Student Forum (`SF-01`..`SF-03`), AI Learning Assistant (`AI-01`..`AI-04`), My Progress (`PR-01`..`PR-02`), Exam Readiness, Extended Services (Academic Guidance `CN-01`..`CN-03`), Support (`SP-01`..`SP-03`, `FB-02`), Profile, Account Settings, and Continuation Feedback.
  - Upgraded Student Layout topbar with live search (`HO-02`), interface language switcher (`en`/`ta`/`si`), profile menu dropdown, and accessible Logout confirmation dialog (`ur-guru-logout`), and renamed `"Career Counselling"` to `"Academic Guidance"`.
  - Hardened `/student/onboarding` reactive stream/subject loading, error retry UX, `SessionService.updateUserProfile()` sync, and Vitest specs (`16/16` web tests + `1/1` admin test passing).

---

## 3. Key References I Must Read
1. [`06-UI-UX-DESIGN/MergedScreens2.html`](../../06-UI-UX-DESIGN/MergedScreens2.html)
2. [`06-UI-UX-DESIGN/UR_GURU_Admin_Web_Only_Updated.html`](../../06-UI-UX-DESIGN/UR_GURU_Admin_Web_Only_Updated.html)
3. [`05-USER-JOURNEYS/README.md`](../../05-USER-JOURNEYS/README.md)
4. [`15-ISSUES-AND-CHANGELOG/ISSUES_AND_CHANGELOG.md`](../../15-ISSUES-AND-CHANGELOG/ISSUES_AND_CHANGELOG.md) (BUG-001 analysis)
5. [`02-BRD-AND-REQUIREMENTS/UR_GURU_Full_Corrected_BRD_v6.2.2.pdf`](../../02-BRD-AND-REQUIREMENTS/UR_GURU_Full_Corrected_BRD_v6.2.2.pdf) & [`UR_GURU_BRD_V6_1_CORRECTED_BASELINE.md`](../../02-BRD-AND-REQUIREMENTS/UR_GURU_BRD_V6_1_CORRECTED_BASELINE.md)
6. [`11-SPRINT-AND-TASKS/DEVELOPMENT_TEAM_104_API_PAIR_PLAN.md`](../../11-SPRINT-AND-TASKS/DEVELOPMENT_TEAM_104_API_PAIR_PLAN.md)

---

## 4. AI Starter Prompt (Copy-paste this when starting a new session)
```markdown
I am DEV_3 (Frontend Developer) working on the UR GURU Responsive Web Application (`UR-GURU-FRONTEND`, branch `feature/student-dev3`).
Please read my context and latest work logs:
- UR-GURU-SECOND-BRAIN/19-CHAT-MEMORY/DEV_3/CONTEXT.md
- UR-GURU-SECOND-BRAIN/19-CHAT-MEMORY/DEV_3/WORK-LOG-2026-11-30.md
- UR-GURU-SECOND-BRAIN/19-CHAT-MEMORY/DEV_3/DECISIONS.md
And our UI prototype:
- UR-GURU-SECOND-BRAIN/06-UI-UX-DESIGN/MergedScreens2.html

Today I am building/refactoring [SCREEN ID / JOURNEY / COMPONENT].
Maintain the official UR GURU theme, robust form validation with inline errors, accessible labels, responsive layout, and never navigate on invalid inputs.
```

---

## 5. My Work Logs & Memory Index
- [`WORK-LOG-2026-11-27.md`](WORK-LOG-2026-11-27.md) — First 54 Student & Auth screens, trilingual i18n (`en`/`si`/`ta`), core auth/session services, PR #4 merge.
- [`WORK-LOG-2026-11-28.md`](WORK-LOG-2026-11-28.md) — Full-screen Student Sign-In & Registration UI redesign, background contrast tuning, Academic Onboarding UI refresh, PR #6 merge.
- [`WORK-LOG-2026-11-30.md`](WORK-LOG-2026-11-30.md) — Registration GCE A/L lock & required School/District, `/student/register/terms` consent flow, Onboarding reactive fixes, `"Academic Guidance"` sidebar rename, direct Registration → Dashboard session flow.
- [`DECISIONS.md`](DECISIONS.md) — Frontend technical decisions & rationale.
- [`BLOCKERS.md`](BLOCKERS.md) — Active cross-team items & backend dependencies.
- Log any UI state adjustments or API expectation changes in [`../SHARED-DECISIONS/CROSS-TEAM-LOG.md`](../SHARED-DECISIONS/CROSS-TEAM-LOG.md).
