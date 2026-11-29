# Student and Teacher Rules

> **Document status:** DEVELOPMENT REFERENCE — BRD V6.2.2 is a consolidated review candidate, **NOT stakeholder-approved**. All derived rules remain subject to sign-off. The technical design and implementation contracts are not frozen.

## Scope
G.C.E. A/L Grades 12–13; launch curriculum is **Biological Science (Bio)** and **Physical Science (Maths)** only. The historical V2 register's generic Science/Commerce/Arts/Technology launch statement is superseded. There is no native application or standalone guardian portal in the current release.

## Main rules
| Rule ID | Requirement (review baseline) | BRD source | Related UAT | Approval gate |
|---|---|---|---|---|
| UG-RULE-001 | Student registration must support only G.C.E. A/L Grades 12 and 13; reject unsupported grades. | BRD §2–3 pp.3, §5 p.4 | AC-01 | Review baseline |
| UG-RULE-002 | Initial selectable curriculum is Biological Science and Physical Science (Maths) only; other streams are future/uncommitted, not selectable as launch-available. | BRD §2–3 p.3 | AC-01 | Review baseline |
| UG-RULE-003 | Students may choose one or more supported subjects only if the stream, syllabus availability and academic year permit them. | BRD §3 p.3, §6.1 p.5 | AC-01, AC-32 | Review baseline |
| UG-RULE-004 | Persist each student/subject/academic-year choice in StudentSubject with a uniqueness control against duplicate active selections. | BRD §3 p.3, §6.1 p.5, §10 p.7 | AC-01, AC-32 | Review baseline |
| UG-RULE-005 | Subject selection is not paid class enrollment, and must never itself issue class access or an entitlement. | BRD §3 p.3, §10 p.8 | AC-32 | Review baseline |
| UG-RULE-006 | Account states include Pending Verification, Active, Locked, Suspended and Closed; recovery and logout must invalidate applicable sessions. | BRD §6.1 p.5 | AC-02 | Review baseline |
| UG-RULE-007 | Registration and recovery must not reveal the existence of another person’s account through identity-enumeration responses. | BRD §13 p.9 | AC-02 | Review baseline |
| UG-RULE-008 | Only approved, active teachers and their eligible public class offerings appear in discovery. | BRD §6.2 p.5 | AC-05, AC-06 | Review baseline |
| UG-RULE-009 | Teacher verification follows an 8-stage lifecycle: Personal Registration → Email OTP Confirmation → Teaching Application (Draft/Submitted) → Admin Precheck (`Prechecked`/`MoreInformation`) → HR Interview (`Passed`/`Failed`/`MoreInformation`) → Final Admin Review (`Approve`/`MoreInformation`/`Reject`/`Reopen`). Every stage records reviewer ID, UTC timestamp, and decision reason. | BRD §6.2 p.5, Identity spec | AC-05, AC-05d | Review baseline |
| UG-RULE-009a | Teacher personal registration requires email, password, full name, NIC number, date of birth, contact number, district/city, and optional headline. Duplicate email returns generic 202; potential duplicate NICs (across old and new formats) are flagged for staff review without auto-rejecting. | Identity spec §1 | AC-05a | Review baseline |
| UG-RULE-009b | Automated NIC consistency check evaluates 9-digit+V/X and 12-digit formats and matches encoded DOB against entered DOB (including leap years). Mismatch records a non-blocking "Invalid NIC number" warning; automated checks must NEVER be designated or recorded as official "DRP verified". | Identity spec §2 | AC-03, AC-05b | Review baseline |
| UG-RULE-009c | Teaching application captures current occupation, teaching experience (years/months), intended A/L subjects, medium, and 3 private images (NIC front, NIC back, face photo ≤ 5 MB). Qualification certificates are omitted from this onboarding flow. Images are strictly private and never exposed publicly. | Identity spec §4 | AC-05c | Review baseline |
| UG-RULE-009d | Final administrative approval strictly requires confirmed email, complete submitted application, successful Admin Precheck, and Passed HR Interview (with physical NIC inspection over Google Meet). A recorded Failed HR interview strictly blocks Final Approval. | Identity spec §6–7 | AC-05d | Review baseline |
| UG-RULE-010 | Teachers cannot self-approve identity/qualification verification or publish paid offerings before approval. | BRD §4 p.4, §6.2 p.5 | AC-05 | Review baseline |
| UG-RULE-011 | Teacher listings may expose authorized subjects, medium, schedules, price and approved demo availability, not private evidence, rosters, payments or contacts. | BRD §6.2 p.5 | AC-06 | Review baseline |
| UG-RULE-012 | Ratings remain disabled until a moderation, eligibility and anti-fraud policy is approved. | BRD §6.2 p.5 | — | Pending policy OD-01 |
| UG-RULE-013 | Teacher suspension prevents unauthorized new publishing; treatment of existing paid students requires an approved continuity policy. | BRD §6.2 p.5 | AC-05 | Pending policy OD-01/OD-04 |

## Validation cases to implement later
- Student cannot select a future/unavailable stream or duplicate active subject/year.
- StudentSubject selection cannot create Enrollment or Entitlement.
- Suspended/unverified teacher cannot publish or expose private verification evidence.
- An unknown email address should not be disclosed through account recovery messages.
- Teacher registration captures DOB, contact number, district/city, NIC; non-blocking NIC format/DOB mismatch warning.
- Potential duplicate NICs across old/new formats are flagged for staff review without rejecting registration.
- Teaching application requires 3 private images (NIC front, back, face) without requiring certificate uploads.
- Final approval is blocked if Admin Precheck is missing or HR interview is failed/unconducted.

## Open decisions
Teacher screening and ratings: **OD-01**. Guardian consent and NIC policy: **OD-15, OD-19**.
