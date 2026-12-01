# Technical Decisions — DEV_3 (Frontend Responsive Web)

**Developer:** `DEV_3` (`thulasi970` / Thulasi)
**Repository:** `UR-GURU-FRONTEND` (`feature/student-dev3`)
**Last Updated:** `2026-11-30`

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

## DEC-DEV3-003 — Fixed GCE A/L Level & Mandatory School/District on Registration
- **Date:** `2026-11-30`
- **Decision:** Display Academic Level as read-only **`GCE A/L`** (`grade: 12` default in API payload; exact A/L year 12/13 remains configurable in `/student/onboarding`) and enforce **School** and **District** as required controls (`Validators.required`).
- **Rationale:** Aligns registration form with UR GURU's strict GCE A/L scope (`BR-01`) and `BUG-001` zero-validation-bypass rule.

---

## DEC-DEV3-004 — In-Memory Registration Draft & Clean Student Terms Screen
- **Date:** `2026-11-30`
- **Decision:** Implement `/student/register/terms` (`StudentTermsComponent`) with student-facing Terms of Service & Privacy Policy (`#privacy`) derived from BRD v6.2.2 (`BR-21` safeguarding & minor guardian consent explicit, internal BRD citations stored only in code comments), backed by `StudentRegistrationDraftService` in memory.
- **Rationale:** Preserves in-progress form inputs across `/student/register` ↔ `/student/register/terms` while guaranteeing passwords are never written to URLs, `localStorage`, or `sessionStorage`, and keeping consent state neutral on "Back to registration".

---

## DEC-DEV3-005 — Registration → Email OTP Verification → Direct Dashboard Entry
- **Date:** `2026-11-30`
- **Decision:** Keep `StudentRegisterComponent` redirecting to `/student/verify-email?email=...` (storing registration details in memory via `AuthService.pendingRegistration`), and once `VerifyEmailComponent.onVerify()` confirms the 6-digit OTP code, immediately run `completeStudentRegistrationSession()` and navigate to `/student/dashboard` (never bouncing back to `/student/login`).
- **Rationale:** Preserves email OTP verification in `UR-GURU-BACKEND` (`EmailConfirmed = true`) while taking verified students directly into their Student Dashboard upon code confirmation.
