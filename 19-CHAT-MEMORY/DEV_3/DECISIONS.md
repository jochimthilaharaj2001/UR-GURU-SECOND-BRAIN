# Technical Decisions — DEV_3 (Frontend Responsive Web)

**Developer:** `DEV_3` (`thulasi970` / Thulasi)
**Repository:** `UR-GURU-FRONTEND` (`feature/student-dev3`)
**Last Updated:** `2026-12-01`

---

## DEC-DEV3-001 — Signal-Backed `SessionService` & Role Guard Architecture
- **Date:** `2026-11-27`
- **Decision:** Manage client session state (`role`, `accessToken`, `refreshToken`, `user`) in `libs/core/src/auth/session.service.ts` via Angular Signals synced to `localStorage`, paired with `roleGuard` and `authInterceptor`.
- **Rationale:** Provides synchronous reactive reads across Student Portal components (`Dashboard`, `Profile`, `Subjects`, `Onboarding`) while keeping HTTP token attachment centralized.

---

## DEC-DEV3-002 — Single-Viewport Auth Layout with Mobile Scroll Fallback
- **Date:** `2026-11-28`
- **Decision:** Build `/student/login` and `/student/register` as split-panel desktop layouts (`100dvh`) with tuned background brightness/contrast and automatic vertical scroll fallback on narrow or short viewports.
- **Rationale:** Satisfies stakeholder UX preference for a clean single-screen desktop auth flow without compromising accessibility or small-screen usability (`390px+`).

---

## DEC-DEV3-003 — Fixed Non-Clickable GCE A/L Level & Mandatory School/District on Registration
- **Date:** `2026-12-01` *(updated from `2026-11-30`)*
- **Decision:** Render Academic Level on `/student/register` as a non-clickable static display (`<span class="static-level-value">GCE A/L</span>`, `pointer-events: none; user-select: none;`, `grade: 12` default in API payload; exact A/L year 12/13 remains configurable in `/student/onboarding`) and enforce **School** and **District** as required controls (`Validators.required`).
- **Rationale:** Prevents misleading focus/input-cursor states on the fixed GCE A/L field while enforcing UR GURU's strict GCE A/L scope (`BR-01`) and `BUG-001` zero-validation-bypass rule.

---

## DEC-DEV3-004 — In-Memory Registration Draft & Clean Student Terms Screen
- **Date:** `2026-11-30`
- **Decision:** Implement `/student/register/terms` (`StudentTermsComponent`) with student-facing Terms of Service & Privacy Policy (`#privacy`) derived from BRD v6.2.2 (`BR-21` safeguarding & minor guardian consent explicit, internal BRD citations stored only in code comments), backed by `StudentRegistrationDraftService` in memory.
- **Rationale:** Preserves in-progress form inputs across `/student/register` ↔ `/student/register/terms` while guaranteeing passwords are never written to URLs, `localStorage`, or `sessionStorage`, and keeping consent state neutral on "Back to registration".

---

## DEC-DEV3-005 — Server-Backed Student OTP Verification & Direct Dashboard Session (`POST /verify-student`)
- **Date:** `2026-12-01` *(supersedes `2026-11-30` client-only fallback)*
- **Decision:** Pair `AuthService.verifyStudentEmail()` (`VerifyEmailComponent`) with backend `POST /api/v1/auth/verify-student`, which atomically validates the single-use 6-digit email OTP for an active `Student` account, sets `EmailConfirmed = true`, creates a `UserSession`, and returns `{ accessToken, refreshToken, expiresAtUtc }`. Keep `POST /api/v1/auth/verify-contact` (`204 No Content`) intact for Teacher onboarding, keep passwords strictly out of URLs/`localStorage`/`sessionStorage`, and increase `IdentityEmail:TimeoutSeconds` default to `45s` to accommodate IPv6-to-IPv4 SMTP fallback.
- **Rationale:** Guarantees that newly registered students land directly on `/student/dashboard` with a real backend JWT + refresh session even if they refresh `/student/verify-email?email=...` or `/student/dashboard`.

---

## DEC-DEV3-006 — Clean Student Topbar & Unified Prototype `ST-03` Role Entry
- **Date:** `2026-12-01`
- **Decision:** Remove the header language `<select>` from `LayoutComponent` (keeping saved language restoration and `/auth/language` + `AC-02` language selection intact), and align `/login` and `/auth/welcome` with Prototype `ST-03` ("A smarter way to learn") using matching primary blue `Continue as Student →` and `Continue as Teacher →` buttons without dev preview buttons.
- **Rationale:** Eliminates visual clutter in the shared student header and ensures consistent prototype fidelity on role selection screens.
