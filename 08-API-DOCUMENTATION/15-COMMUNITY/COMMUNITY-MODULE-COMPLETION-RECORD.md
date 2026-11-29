# Community Module — Completion Record and Verification Evidence

> **Module Status:** 6/6 Backend APIs Implemented & Verified  
> **Last Verification:** 2026-11-29  
> **Assigned Developer:** DEV_2 (Community Module Owner)  
> **Test Result:** 17 passed, 0 failed, 0 skipped (including real SQL Server tests)

---

## 1. Completion Checklist

| Task / Item | Status | Verification Evidence / Relevant Links |
|---|---|---|
| **Six Backend APIs** | ✅ Completed | [CommunityEndpoints.cs](file:///d:/Unicom/UR_GURU_finalProject/UR-GURU-BACKEND/src/URGuru.Api/Community/CommunityEndpoints.cs), [CommunityService.cs](file:///d:/Unicom/UR_GURU_finalProject/UR-GURU-BACKEND/src/URGuru.Api/Community/CommunityService.cs), [CommunityContracts.cs](file:///d:/Unicom/UR_GURU_finalProject/UR-GURU-BACKEND/src/URGuru.Api/Community/CommunityContracts.cs)<br>• [MVP-15-001 — List subject posts](file:///d:/Unicom/UR_GURU_finalProject/UR-GURU-SECOND-BRAIN/08-API-DOCUMENTATION/15-COMMUNITY/MVP-15-001.md)<br>• [MVP-15-002 — Create post / question](file:///d:/Unicom/UR_GURU_finalProject/UR-GURU-SECOND-BRAIN/08-API-DOCUMENTATION/15-COMMUNITY/MVP-15-002.md)<br>• [MVP-15-003 — List comments](file:///d:/Unicom/UR_GURU_finalProject/UR-GURU-SECOND-BRAIN/08-API-DOCUMENTATION/15-COMMUNITY/MVP-15-003.md)<br>• [MVP-15-004 — Add comment / answer](file:///d:/Unicom/UR_GURU_finalProject/UR-GURU-SECOND-BRAIN/08-API-DOCUMENTATION/15-COMMUNITY/MVP-15-004.md)<br>• [MVP-15-005 — Report content](file:///d:/Unicom/UR_GURU_finalProject/UR-GURU-SECOND-BRAIN/08-API-DOCUMENTATION/15-COMMUNITY/MVP-15-005.md)<br>• [MVP-15-006 — Hide/remove content](file:///d:/Unicom/UR_GURU_finalProject/UR-GURU-SECOND-BRAIN/08-API-DOCUMENTATION/15-COMMUNITY/MVP-15-006.md) |
| **Safe Author Attribution** | ✅ Completed | [CommunityService.cs](file:///d:/Unicom/UR_GURU_finalProject/UR-GURU-BACKEND/src/URGuru.Api/Community/CommunityService.cs#L750-L770): Formats student names into safe uppercase initials with period separators (e.g. `"John Doe"` $\to$ `"J. D."`, fallback `"Student"`). Approved teachers retain verified attribution (`IsTeacherVerified: true`).<br>• Verified in [CommunityTests.cs](file:///d:/Unicom/UR_GURU_finalProject/UR-GURU-BACKEND/tests/URGuru.IntegrationTests/CommunityTests.cs#L368-L418) proving raw JSON contains no full student names, emails, phones, NICs, or user IDs. |
| **Bounded Comments & Reply Depth** | ✅ Completed | [CommunityService.cs](file:///d:/Unicom/UR_GURU_finalProject/UR-GURU-BACKEND/src/URGuru.Api/Community/CommunityService.cs#L201-L415): Root comments paginated database-side; nested replies bounded to 50/comment and 250/page; `MaxReplyDepth = 2` enforced in `CreateCommentAsync`; active orphan replies promoted to top-level with `ParentCommentId: null` without exposing moderated content.<br>• Verified in [CommunityTests.cs](file:///d:/Unicom/UR_GURU_finalProject/UR-GURU-BACKEND/tests/URGuru.IntegrationTests/CommunityTests.cs#L715-L815). |
| **Duplicate Report Protection & Specific SQL Handling** | ✅ Completed | [CommunityService.cs](file:///d:/Unicom/UR_GURU_finalProject/UR-GURU-BACKEND/src/URGuru.Api/Community/CommunityService.cs#L470-L500) & [CommunityService.cs](file:///d:/Unicom/UR_GURU_finalProject/UR-GURU-BACKEND/src/URGuru.Api/Community/CommunityService.cs#L770-L796): Catches `SqlException` error numbers `2601` or `2627` specifically referencing `IX_ForumReports_ReportedByUserId_ForumPostId` or `IX_ForumReports_ReportedByUserId_ForumCommentId` to return `409 Conflict`. Unrelated database errors propagate to standard error pipeline. |
| **SQL Migration & Concurrency Test** | ✅ Completed | [SqlServerCommunityTests.cs](file:///d:/Unicom/UR_GURU_finalProject/UR-GURU-BACKEND/tests/URGuru.IntegrationTests/SqlServerCommunityTests.cs#L128-L196): `Migrations_and_filtered_unique_indexes_enforced_concurrently_on_sql_server` applies migration M017 cleanly, verifies model snapshot alignment, and verifies concurrent duplicate reports. |
| **SQL Moderation Failure / Atomicity Test** | ✅ Completed | [SqlServerCommunityTests.cs](file:///d:/Unicom/UR_GURU_finalProject/UR-GURU-BACKEND/tests/URGuru.IntegrationTests/SqlServerCommunityTests.cs#L198-L290): `Moderation_atomicity_with_induced_persistence_failure_rolls_back_all_changes` verifies transaction rollback across content status, pending report status, and audit logs. |
| **SQL Test-Fixture Corrections** | ✅ Completed | [SqlServerCommunityTests.cs](file:///d:/Unicom/UR_GURU_finalProject/UR-GURU-BACKEND/tests/URGuru.IntegrationTests/SqlServerCommunityTests.cs#L97-L126): Reused migration-seeded active BIO subject; populated `StudentProfile.StreamId` using seeded active BIO stream. |
| **Community Test Suite Execution** | ✅ Completed | Command: `dotnet test tests/URGuru.IntegrationTests --no-restore --filter "FullyQualifiedName~CommunityTests"`<br>Result: **17 passed, 0 failed, 0 skipped** (15 standard integration tests + 2 SQL Server tests). |

---

## 2. Precise Test Coverage & Limitations Analysis

In accordance with repository engineering standards, the following boundary conditions and coverage limitations are documented:

1. **Concurrent Duplicate Reports Test:**
   - The test fires two simultaneous HTTP requests via `Task.WhenAll`.
   - In production and under test conditions, duplicate protection is layered:
     1. An application-level pre-check query (`db.ForumReports.AnyAsync(...)`) returns `409 Conflict`.
     2. A database-level unique filtered index (`IX_ForumReports_...`) catches race conditions where both requests pass the pre-check concurrently.
   - *Limitation:* Depending on thread scheduling and database latency during test execution, one request may be caught at the LINQ pre-check before hitting the unique index on `SaveChangesAsync`. While this guarantees that the client always receives a 409 Conflict and no duplicate report is persisted, it does not guarantee that the catch block was isolated in every individual test run without explicitly mocking or bypassing the pre-check.

2. **Moderation Rollback Test:**
   - The test attaches a `SaveChangesInterceptor` that throws an `InvalidOperationException` in `SavingChangesAsync` when an `AuditLog` entry is detected.
   - *Limitation:* The interceptor throws before SQL commands are dispatched to the SQL Server engine. This validates EF Core's transaction cancellation and ensures that the DbContext commits zero entities to the database (content status remains `Active`, report status remains `Pending`, and `AuditLogs` remains empty). However, it does not simulate a mid-flight database engine failure (such as a network disconnection or deadlock during execution of the second SQL statement in a multi-statement batch).

---

## 3. Historical Suite Results

- **Integration Suite (Prior Full Run):** 352 passed, 4 skipped, 0 failed (full solution suite was not rerun after the final test-fixture fixes).
- **Unit Suite (Prior Full Run):** 11 passed, 0 failed.

---

## 4. Remaining Delivery Tasks (Separate Scope)

The following deliverables remain pending and are not marked complete:
- ⚪ Student/Teacher forum frontend components.
- ⚪ Admin moderation frontend UI queue and action dialogues.
- ⚪ Frontend-to-backend API client integration and Playwright/browser end-to-end testing.
- ⚪ Target staging/production database migration execution.
- ⚪ Production deployment smoke testing and verification.
