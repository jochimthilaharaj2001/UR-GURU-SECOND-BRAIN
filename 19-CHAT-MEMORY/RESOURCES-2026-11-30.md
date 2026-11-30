# Resources backend handoff — 2026-11-30

## Status and evidence

MVP-08-001 through MVP-08-004 are implemented in the backend working tree on `jochim`. They are not committed or pushed. Owner: DEV_2; this update does not approve the draft DTOs or BRD mappings.

Validation observed: 38 tests passed, 0 failed, 1 skipped (SQL Server Fact test skipped when URGURU_TEST_SQLSERVER connection string is unset):
- 20 ResourceTests passed (14 original + 6 new for streaming, signature, truncated body, storage cancellation cleanup, concurrent identical status and concurrent conflicting status).
- 1 SqlServerResourceTests skipped (config-gated for real SQL Server concurrency verification).
- 18 related regression tests passed (DemoVideoTests, OpenApiEndpointTests, StudentEnrollmentListTests).
API compiled successfully with zero errors. No DB schema/migration changes.

SQL follow-up on 2026-11-30: the previously skipped SqlServerResourceTests test was run separately against local SQL Server using Windows authentication and passed (1 passed, 0 failed, 0 skipped). The generated disposable database received all migrations, concurrent Archived/Withdrawn requests returned one 204 and one 409, and the winning state was verified in SQL. Fixture cleanup completed successfully. The connection variable was scoped to this test process. The earlier 38-test result was not rerun in this follow-up.

## Implemented contract

- POST `/api/v1/teacher/classes/{classId}/materials`: approved owning teacher; raw application/pdf body; required title/fileName query parameters, optional description/batchId; PDF header and metadata checks, 20 MiB maximum including chunked uploads; bounded streaming into private storage using CountingPassThroughStream (no full-file MemoryStream buffering); cleanup on cancellation, oversized payload or storage failure.
- GET `/api/v1/classes/{classId}/materials`: owner or active entitled student; class/batch access and access windows enforced; active materials only; skip/take paging (default 50, maximum 100).
- GET `/api/v1/materials/{materialId}/download`: returns url and expiresAtUtc; five-minute user-bound protected link. The internal file endpoint requires the same Bearer token and revalidates enrollment, class/material status and batch scope. Attachment delivery, no-store and nosniff.
- PATCH `/api/v1/teacher/materials/{materialId}/status`: owner only; Archived or Withdrawn; concurrency-safe atomic update (ExecuteUpdateAsync on relational DB, synchronization lock in-memory); same-state retries idempotent (204); conflicting terminal state transition returns 409; metadata preserved; existing links lose access.

Backend reference: `UR-GURU-BACKEND/docs/Resources/RESOURCES-API.md`; implementation: `src/URGuru.Api/Resources/ResourceEndpoints.cs`; tests: `tests/URGuru.IntegrationTests/ResourceTests.cs`.

## Remaining work

- Frontend integration and contract/DTO review; BRD/acceptance mapping and sign-off.
- Production private storage provider and malware scanning. Current provider is local Development storage; non-Development fails closed.
- SQL Server concurrency verification now passed in the separate follow-up above. Deployed end-to-end/UAT validation remains pending.
- Commit/push backend and Second Brain changes when requested; no PR or commit evidence exists for this implementation yet.
- Markdown summary, active backlog CSV, all repeated Resources rows in the implementation CSV, four API-document implementation notes, and the Resources rows in ALL 104 APIs / RESOURCES / DAY BY DAY Excel sheets are synchronized with the latest test evidence. Backend verification is recorded separately from pending DTO/BRD review; assigned to DEV_2.

Payment integration is deferred until later at the user's request. PayHere sandbox account was created; it is not connected to this Resources module.
