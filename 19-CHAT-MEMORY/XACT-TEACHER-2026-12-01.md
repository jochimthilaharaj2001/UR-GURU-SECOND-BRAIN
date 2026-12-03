# XACT Teacher backend handoff — 2026-12-01

## Status and evidence

MVP-11-001 through MVP-11-006 are implemented in the backend working tree on `jochim` by **DEV_2**. They are not committed or pushed.

Endpoints implemented:
1. `MVP-11-001`: `POST /api/v1/xact/teacher/papers` — Create teacher MCQ paper (`ExamType = TeacherPaper`) from permitted external question references (`ApprovedTeacher`).
2. `MVP-11-002`: `GET /api/v1/xact/teacher/papers` — Paginated owner-only paper list with `subjectId` and `status` filters (`ApprovedTeacher`).
3. `MVP-11-003`: `GET /api/v1/xact/teacher/papers/{paperId}` — Owner-only paper detail with ordered external question references, never exposing answer keys or explanations (`ApprovedTeacher`).
4. `MVP-11-004`: `POST /api/v1/xact/teacher/papers/{paperId}/assign` — Assign a published paper to eligible actively enrolled students by `batchId` and/or `studentIds`, rejecting invalid/duplicate recipients and preventing duplicate active assignments (`ApprovedTeacher`).
5. `MVP-11-005`: `GET /api/v1/xact/me/assignments` — Paginated student-only assigned papers list linking `paperId` (`ExamId`) for the common exam attempt flow without exposing answer keys or pre-submit scores (`StudentOnly`).
6. `MVP-11-006`: `GET /api/v1/xact/teacher/assignments/{assignmentId}/results` — Teacher-only assignment results scoped strictly to assigned students, reading existing `XactAttempts` scoring data without duplicating scoring logic (`ApprovedTeacher`).

## Test and build verification

- `dotnet test tests/URGuru.IntegrationTests/URGuru.IntegrationTests.csproj --no-restore --filter "FullyQualifiedName~XactTeacher|FullyQualifiedName~XactSource|FullyQualifiedName~OpenApiEndpointTests"`
  - **14 passed, 0 failed, 0 skipped** (5 `XactTeacherTests`, 5 `XactSourceTests`, 4 `OpenApiEndpointTests`).
  - Zero compilation errors. No DB schema migration needed (reuses existing `xact.XactExams`, `xact.XactExamQuestions`, `xact.XactAssignments`, `xact.XactAssignmentStudents`, `xact.XactAttempts`, `xact.ExternalQuestionSources`).

## Implementation files
- `src/URGuru.Api/Xact/XactTeacherContracts.cs`
- `src/URGuru.Api/Xact/XactTeacherService.cs`
- `src/URGuru.Api/Xact/XactTeacherEndpoints.cs`
- `src/URGuru.Api/Xact/XactSourceService.cs` (added reusable `ResolveActiveSourceAsync` and `TryResolveSafeQuestionPreviewAsync` helpers)
- `src/URGuru.Api/Program.cs` (registered `XactTeacherService` and mapped `MapXactTeacherEndpoints`)
- `tests/URGuru.IntegrationTests/XactTeacherTests.cs`
- `docs/XACT-Teacher.md`

## Remaining work / blockers
- Module 10 (`XACT Exams` — 8 APIs) is still pending; once implemented, student attempts created against assigned `paperId` (`ExamId`) automatically appear in `/api/v1/xact/me/assignments` and `/api/v1/xact/teacher/assignments/{assignmentId}/results` (and linking `XactAssignmentStudent.AttemptId` / `CompletedAtUtc` on submission will further bind explicit attempt records).
- Real SQL Server verification (`URGURU_TEST_SQLSERVER`) was not run for Module 11 in this session (verified via EF InMemory `WebApplicationFactory`).
- Live Exam Munnodi `BaseUrl` / API credentials and formal content rights approval remain pending (`ReferenceOnly` policy enforced).
- Formal DTO/BRD sign-off and frontend integration remain pending.
