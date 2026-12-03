# UR GURU — Cross-Team Decision Log

**Folder:** `19-CHAT-MEMORY/SHARED-DECISIONS/`  
**Purpose:** Record decisions made by one developer that impact other team members (API contracts, DB schemas, auth tokens, business rules).

---

## Decision Protocol
When any developer makes a decision affecting another module:
1. Add an entry to the table below.
2. Tag the affected developer IDs (`@DEV_2`, `@DEV_3`, etc.).
3. Wait for acknowledgment before finalizing dependent code.

---

## Cross-Team Log

| Date | Log ID | Author | Affected Devs | Decision / Change Summary | Status |
|---|---|---|---|---|---|
| 2026-11-17 | XDEC-001 | DEV_1 | All | Adopted BRD V6.1 as Level 1 Truth. Responsive Web only; A/L Grade 12/13 only. | `Adopted` |
| 2026-11-17 | XDEC-002 | DEV_4 | DEV_2, DEV_5 | 26-Entity ERD with 7 Critical Fixes finalized. QuestionVersion snapshotting enforced. | `Adopted` |
| 2026-11-17 | XDEC-003 | DEV_1 | DEV_2, DEV_3 | Safeguarding & Consent (`BR-21`) confirmed as Phase 1 Must. No personal phone exchange. | `Adopted` |
| 2026-11-17 | XDEC-004 | DEV_5 | DEV_2, DEV_3 | Exam Munnodi canonical translation model (`C-04`): zero silent fallback to other languages. | `Adopted` |
| 2026-11-24 | XDEC-005 | DEV_2 | DEV_3, DEV_5, DEV_6 | Finalized Identity & Profile APIs (MVP-01-010..013): GET /users/me, PATCH /students/me/profile, PATCH /teachers/me/profile, POST /teachers/me/identity-documents. | `Adopted` |
| 2026-11-30 | XDEC-006 | DEV_3 | DEV_1, DEV_2 | Student Registration (`/student/register`) enforces required School/District, defaults Academic Level to GCE A/L (`grade: 12`), links `/student/register/terms` (`BR-21`), proceeds to `/student/verify-email`, and auto-signs into `/student/dashboard` immediately upon 6-digit OTP verification. | `Adopted` |
| 2026-12-01 | XDEC-007 | DEV_3 | DEV_1, DEV_2 | Added `POST /api/v1/auth/verify-student` returning `TokenResponse` on valid student OTP verification (keeping `POST /verify-contact` `204` intact for Teachers), raised default `IdentityEmail:TimeoutSeconds` to `45s` for IPv6-fallback SMTP delivery, removed student topbar language dropdown, and aligned `/login` with Prototype `ST-03`. | `Adopted` |

---

### [XDEC-005] Identity & Profiles API Contracts Finalized
- **Date:** 2026-11-24
- **Author:** DEV_2
- **Impacted Members:** @DEV_3, @DEV_5, @DEV_6
- **Context:** Completed all 13 Identity Module APIs in the backend with full integration test suites.
- **Decision:**
  - Strict form field whitelisting on PATCH /students/me/profile and PATCH /teachers/me/profile.
  - POST /teachers/me/identity-documents accepts multipart/form-data with `documentType` (NIC_Front, NIC_Back, Degree_Cert, NIC) and `file` (PDF/JPEG/PNG <= 5MB).
  - Storage keys are server-generated opaque keys; private storage is non-public outside wwwroot.
  - DisableAntiforgery is applied to the identity-documents endpoint with Bearer header authentication.
- **Action Required by Others:**
  - `@DEV_3` (Student Frontend) can integrate `/auth/*`, `GET /users/me`, and `PATCH /students/me/profile`.
  - `@DEV_5` (Teacher Frontend) can integrate `/auth/*`, `PATCH /teachers/me/profile`, and `POST /teachers/me/identity-documents`.
  - `@DEV_6` (Admin Frontend) can integrate `/admin/login` and prepare the verification queue shell.

---

### [XDEC-006] Student Registration Consent Flow & Post-OTP Direct Dashboard Entry
- **Date:** 2026-11-30
- **Author:** DEV_3
- **Impacted Members:** @DEV_1, @DEV_2
- **Context:** Product UX requested that Student Registration lock Academic Level to GCE A/L, require School and District, provide a dedicated clickable Terms of Service & Privacy Policy page (`/student/register/terms`), proceed to `/student/verify-email`, and open `/student/dashboard` immediately once the email OTP code is verified (without sending the student back to `/student/login`).
- **Decision:** Implemented `/student/register/terms` from BRD v6.2.2 student clauses (`BR-21` guardian consent explicit) with in-memory form preservation (`StudentRegistrationDraftService`), kept `/student/register` → `/student/verify-email`, and updated `VerifyEmailComponent` + `AuthService.completeStudentRegistrationSession()` to auto-login and route straight to `/student/dashboard` upon OTP verification.
- **Action Required by Others:**
  - `@DEV_1`: Review student-facing Terms & Privacy wording on `/student/register/terms` for stakeholder sign-off.

---

### [XDEC-007] Server-Backed Student OTP Session Exchange (`POST /verify-student`), SMTP Timeout & `ST-03` Alignment
- **Date:** 2026-12-01
- **Author:** DEV_3
- **Impacted Members:** @DEV_1, @DEV_2
- **Context:** Refreshing `/student/verify-email?email=...` drops any in-memory registration password (passwords must never be stored in URLs or browser storage), and local IPv6-to-IPv4 fallback against `smtp.gmail.com:587` took ~26s (exceeding the previous 15s `IdentityEmail:TimeoutSeconds`). Additionally, UI review requested removing the topbar language dropdown in Student Portal, making `GCE A/L` non-clickable on `/student/register`, and matching `/login` & Teacher entry buttons to Prototype `ST-03`.
- **Decision:** Added `POST /api/v1/auth/verify-student` in `URGuru.Api` to atomically validate the 6-digit OTP for active `Student` accounts and return `200 OK` `TokenResponse` (leaving `POST /api/v1/auth/verify-contact` `204 No Content` untouched for Teacher onboarding), updated `IdentityEmail:TimeoutSeconds` default to `45s`, removed `select.lang-switcher` from `LayoutComponent`, made `GCE A/L` static on `/student/register`, and aligned `/login` & `WelcomeRoleComponent` with Prototype `ST-03`.
- **Action Required by Others:**
  - `@DEV_2`: Pull/include `POST /api/v1/auth/verify-student` and `TimeoutSeconds = 45` when merging backend `thenu` branch.

---

## Log Entry Template
```markdown
### [XDEC-XXX] <Short Title>
- **Date:** YYYY-MM-DD
- **Author:** DEV_X
- **Impacted Members:** @DEV_X, @DEV_Y
- **Context:** <Why was this decision needed?>
- **Decision:** <What was agreed or changed?>
- **Action Required by Others:** <What do affected devs need to update?>
```


## Resources implementation handoff — 2026-11-30

Backend APIs MVP-08-001–004 implemented locally; contract approval and frontend integration pending. Upload uses raw application/pdf, not multipart; protected file requests require Bearer authorization even with the five-minute link. 32 integration/regression tests passed. See [Resources handoff](../RESOURCES-2026-11-30.md) for request parameters, evidence and deployment limitations. No external messages were sent.
