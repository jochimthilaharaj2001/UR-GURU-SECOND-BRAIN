# Teacher Journeys — UR GURU

> **Document status:** Documentation draft based on UR GURU BRD v6.2.2 (19 November 2026); stakeholder sign-off pending.  
> **Controlled source:** [`UR_GURU_Full_Corrected_BRD_v6.2.2.pdf`](../02-BRD-AND-REQUIREMENTS/UR_GURU_Full_Corrected_BRD_v6.2.2.pdf).  
> **Important:** Proposed UI labels and screen splits are *design suggestions*, not verified screen inventory or approved routes. Backend/API/database details require their own approved contracts.

## SJ-02 — Teacher onboarding and verification (R1)

**Source:** BRD §6.2 p. 5, §12 p. 8; Identity & Onboarding Specification. **BR-02/14/22; candidate AC-05, AC-05a–e.**

The prospective A/L teacher completes an 8-stage onboarding, screening, and verification workflow:

1. **Personal Registration:** Teacher provides email, password, full name, Sri Lankan NIC number, date of birth, contact number, district or city of residence, and an optional profile headline. System creates a teacher account in `Pending` state (no automatic sign-in). Duplicate email yields a generic 202 to avoid identity enumeration. Possible duplicate NICs (across 9-digit+V/X and 12-digit formats) are flagged for staff review without auto-rejecting.
2. **NIC Consistency Check:** Automated engine checks NIC structure and matches encoded birth date against entered date of birth (including leap years). Mismatch records an `"Invalid NIC number"` warning. The warning is non-blocking (registration, verification, and application proceed); automated checks are never designated as official "DRP verified".
3. **Email Confirmation:** A 6-digit OTP code is emailed to the teacher. Confirmation is strictly required before signing in and accessing the teaching application. 10-minute expiry, single-use, 60s cooldown. Phone numbers are recorded without SMS OTP in current release.
4. **Teaching Application (Draft / Resume):** Teacher completes application with draft autosave/resume: current occupation, teaching experience (years and additional months), intended A/L subjects (from active catalogue), teaching medium, and 3 private identity images: Front NIC, Back NIC, and Facial photograph (PNG/JPEG ≤ 5 MB). Qualification and certificate uploads are omitted from this flow. Images remain strictly private and are never exposed publicly. Submitting transitions status to `Pending review`.
5. **Administrative Precheck:** Authorized administrator examines submitted details, NIC warnings, duplicate flags, and private images. Admin records reason, staff ID, and UTC timestamp, deciding `Prechecked` (qualifying applicant for HR interview) or `More information` (teacher corrects and resubmits). Teacher holding an admin role cannot review own application.
6. **HR Interview (Google Meet):** After successful precheck, HR contacts teacher and schedules a video interview (Meet link entered manually by HR, stored in UTC, presented to clients in `Asia/Colombo`). During call, HR verifies applicant against their physical NIC. HR records outcome (`Passed`, `Failed`, or `More information required`) with rationale, staff ID, and timestamp. Appointment rescheduling and history are preserved.
7. **Final Administrative Decision:** Authorized administrator evaluates complete dossier and records decision (`Approve`, `Request more information`, `Reject`, or `Reopen` for previously rejected applications) with reason, staff ID, and timestamp. Approval strictly requires: confirmed email, complete submitted application, successful Admin Precheck after latest submission, and Passed HR Interview after that precheck. A failed HR interview strictly blocks approval. Approved flagged NIC requires recorded rationale. Retriable email notification is dispatched.
8. **Access After Decision:** Unapproved teachers retain access only to onboarding, application status, and interview appointment details; class, batch, and demo creation capabilities remain restricted. Upon approval, active teacher signs in again to receive an approved session and access class management. Suspended or inactive accounts are blocked from publishing and active delivery.

**Exceptions:** Missing/unreadable NIC images, invalid NIC warning, duplicate NIC flag, needs more information, HR interview failed, rejection, suspension. Suspension requires existing paid learners' continuity policy; do not silently remove live obligations.

**Implementation note:** Backend services and contracts are implemented (`URGuru.Api`). Frontend 2-page registration wizard and Admin/HR management portals remain pending. Older generic identity document upload endpoints referencing qualification certificates are superseded by the 3-image teaching application flow.

## SJ-04 — Teacher submits optional demo (R1)

**Source:** BRD §6.3 p. 5. **BR-04; candidate AC-31/33.**

1. Approved teacher selects a teacher-owned `ClassOffering` and submits a **free prerecorded preview** (title, medium, duration, media reference, creator and rights attestation).
2. Media is uploaded, validated and processed into controlled distribution form.
3. An **independent authorized reviewer** evaluates rights, quality and safeguarding before approval/publication.
4. Only approved + published + active demos appear on public class/teacher pages.
5. A rejected/withdrawn/processing/rights-invalid demo is not public; teacher can follow an approved correction workflow.

**Never:** Scheduled trial booking, trial seat, demo fee, compulsory watch for enrollment, or teacher self-approval.

## Class offering, batches and delivery — SJ-06 (R1)

**Source:** BRD §§6.4–6.5 pp. 5–6, §12 p. 9. **BR-05/07.**

- An approved teacher publishes valid class offering details, including subject, medium, syllabus, price, schedule, capacity and time zone under admin policies.
- Delivery uses approved live provider; only authorized participants receive short-lived join credentials.
- Attendance is recorded by join/leave and audited on correction; session rescheduling/cancellation notifies enrolled students.
- Teacher uploads class-linked resources with version and visibility; resources remain private and authorized.

**Exceptions:** Teacher suspension, session outage, cancelled classes, full seats, resource processing/scan failure. Refund continuity must follow OD-04, not an invented SLA.

## SJ-12 — XACT paper builder and assignments (R2)

**Source:** BRD §8.3 p. 7 and §12 p. 9. **BR-19; candidate AC-21/23/24/25.**

1. Approved teacher filters **read-only approved** question bank for authorized subjects/medium.
2. Selects eligible questions and prepares draft paper.
3. Previews, versions and publishes a stable paper version; source question/answer keys cannot be silently rewritten.
4. Assigns one versioned paper to individually authorized students/class recipients, each with own attempt and result.
5. Reviews authorized student outcomes; reuse creates a **new assignment**, preserving earlier results.

**Exceptions:** Withdrawn item, invalid subject/recipient, expired assignment, failed authorization, version corrections and controlled regrade.

## SJ-13 — Teacher-created XACT explanation video (R2 staged)

**Source:** BRD §8.4 p. 7 and §12 p. 9. **BR-20; candidate AC-26.**

Submit original/licensed question- and medium-linked video → Uploaded → Processing → SubmittedForReview → ChangesRequested / Rejected / Approved → Published (or Withdrawn). Independent academic/content review is required. Only approved content can be delivered via signed access; approved written explanation remains fallback. Copyright and compensation terms OD-07/09/12 pending.

**Do not confuse** XACT explanation video with a free ClassOffering demo.

## Proposed teacher screen families — NOT approved screen IDs

Teacher registration/evidence; verification status; class management; optional demo submission/status; batch calendar and attendance; resource upload/version; XACT paper draft/preview/assign; assignment results; explanation video submission/review outcome.

## Open approvals

OD-01 teacher evidence; OD-02 demo terms; OD-04 continuity/refunds; OD-06 live/media provider; OD-07/09/12 content rights/QA/pay; OD-10/11 paper/exam policies; OD-20 technical design.
