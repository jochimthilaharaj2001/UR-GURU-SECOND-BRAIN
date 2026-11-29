# Admin, Academic, Finance & Operations Journeys — UR GURU

> **Document status:** Documentation draft based on UR GURU BRD v6.2.2 (19 November 2026); stakeholder sign-off pending.  
> **Controlled source:** [`UR_GURU_Full_Corrected_BRD_v6.2.2.pdf`](../02-BRD-AND-REQUIREMENTS/UR_GURU_Full_Corrected_BRD_v6.2.2.pdf).  
> **Important:** Proposed UI labels and screen splits are *design suggestions*, not verified screen inventory or approved routes. Backend/API/database details require their own approved contracts.

## Role boundaries

BRD §4 p. 4 distinguishes **Admin/Operations**, **Academic Reviewer**, **Finance Reviewer**, and protected safeguarding responsibilities. These are not interchangeable superuser permissions. No hidden button equals authorization: backend checks role **and** object ownership/membership; privileged accounts should use MFA.

## SJ-14 — Moderation and operational decisions (R0–R2)

**Source:** BRD §§4, 6.2, 6.3, 8.1, 8.4, 9 and §12. **BR-14/24; candidate AC-05/25/27/31.**

1. Receive a scoped task: teacher verification; demo/video review; catalogue/question translation approval; rights or safety concern; support exception.
2. Check authorized reviewer scope, supporting evidence and rights/consent status.
3. Record decision with actor, timestamp, reason and version.
4. Update permitted publication/access status and trigger retriable notification.
5. Preserve auditable outcome and allow authorized investigation/rollback procedure.

**Exceptions:** Unauthorized operator, approval conflict, pending content rights, failed media process, escalation breach, invalid rollback; reject without leaking private content.

## Teacher verification moderation (R1)

Teacher verification follows a strict multi-tier vetting pipeline divided across Administrative Precheck, HR Interview, and Final Administrative Review:

1. **Admin Precheck Queue:**
   - Authorized administrator inspects submitted teaching application: occupation, experience, intended A/L subjects, medium, and 3 private identity images (Front NIC, Back NIC, facial photograph). Qualification certificates are omitted from this flow.
   - Administrator reviews automated NIC consistency check status (`Valid` vs `Warning` for DOB/structure mismatches) and potential duplicate NIC flags (including equivalences between 9-digit+V/X and 12-digit formats).
   - Administrator records decision reason, reviewer ID, and UTC timestamp, deciding `Prechecked` (advancing application to HR interview queue) or `MoreInformation` (requesting teacher corrections).
   - Teachers holding admin roles are strictly prohibited from reviewing their own applications.

2. **HR Interview Queue & Physical Verification:**
   - Staff with the `HR` role schedule a video interview via Google Meet (`scheduledAtUtc`, manual `meetLink`; stored UTC, presented in `Asia/Colombo`).
   - During the live call, HR conducts human identity verification, comparing the live applicant against their physical NIC document.
   - HR records outcome: `Passed`, `Failed`, or `MoreInformation` with a mandatory reason, staff ID, and UTC timestamp. Rescheduling and full appointment history are preserved.
   - Note: The video interview is a manual screening step and must **never** be claimed or recorded as official "DRP verified".

3. **Final Administrative Review Queue:**
   - Authorized administrator evaluates the complete candidate history, including precheck findings, NIC warnings, duplicate flags, and HR interview notes.
   - Administrator records decision (`Approve`, `MoreInformation`, `Reject`, or `Reopen` for previously rejected applications) with rationale, staff ID, and UTC timestamp.
   - **Approval Prerequisites (Strictly Enforced):**
     1. Email is verified and account is active.
     2. Teaching application is complete and submitted.
     3. Admin Precheck was successful after the latest submission.
     4. HR Interview status is `Passed` after that precheck.
     - A recorded `Failed` HR interview strictly blocks approval (admin may only Reject or Request More Information).
     - An application with an NIC warning or duplicate flag may be approved only with an explicitly recorded review rationale.
     - Decision triggers a retriable email notification.

4. **Post-Decision Access & Enforcement:**
   - Unapproved, inactive, or suspended teachers are restricted to onboarding status and cannot publish public classes, batches, or demos, nor appear in discovery.
   - Upon approval, the teacher re-authenticates to obtain an active session and access class management. Prior paid-student continuity action upon teacher suspension remains a separate policy decision.

## Demo moderation (R1)

An independent authorized reviewer checks video, rights, medium, safeguarding and processing. Publish only **Approved + Published + Active** demos; immediately disallow withdrawn, rights-invalid, rejected or still-processing videos. Teacher cannot approve own demo. Public playback may not expose moderation notes or storage keys. Detailed public-view analytics/consent under OD-02/15.

## Finance review / refund authorization — SJ-08

Finance reviewer reviews original order/line items, gateway status, policy and dispute holds; approves/rejects refund according to OD-04; payment processor state and append-only correction ledger must reconcile; prevent duplicate refund/reversal and unaudited manual ledger edits. Payment provider capability OD-05 is pending. See [Payment-and-Refund-Journey.md](Payment-and-Refund-Journey.md).

## Academic content review / XACT

Academic reviewer independently approves applicable source rights, translated options, answer key version, written and video explanations before question is eligible for XACT. Question correction/withdrawal is versioned and historical attempts preserved; any regrade follows OD-09 policy.

## SJ-15 — Help/safeguarding escalation

Report → secure triage → restricted access where necessary and authorized → assigned safeguarding owner → controlled outcome and private audit. Do not expose confidential evidence in generic notifications. Emergency escalation policy OD-15 remains pending.

## Proposed admin screen families — NOT approved IDs

Review queues; teacher verification case; demo review case; subject/question moderation; finance/refund case; notification and audit status; safeguarding report/case; incident exception dashboard. Actual screen inventory must be validated in Section 06.

## Admin UAT evidence

At minimum verify role separation, audit trail, moderation state, content visibility, protected evidence, payment callback idempotency, refund reconciliation, notification retries and least-privilege access.
