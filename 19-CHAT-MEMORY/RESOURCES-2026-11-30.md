# Resources backend handoff — 2026-11-30

## Status and evidence

MVP-08-001 through MVP-08-004 are implemented in the backend working tree on `jochim`. They are not committed or pushed. Endpoint ownership remains unassigned in the tracker; this update does not approve the draft DTOs or BRD mappings.

Validation observed in this chat: 32 tests passed, zero failed/skipped: 14 ResourceTests and 18 DemoVideoTests, OpenApiEndpointTests and StudentEnrollmentListTests. API compiled successfully. No DB schema/migration changes.

## Implemented contract

- POST `/api/v1/teacher/classes/{classId}/materials`: approved owning teacher; raw application/pdf body; required title/fileName query parameters, optional description/batchId; PDF header and metadata checks, 20 MiB maximum including chunked uploads; private storage.
- GET `/api/v1/classes/{classId}/materials`: owner or active entitled student; class/batch access and access windows enforced; active materials only; skip/take paging (default 50, maximum 100).
- GET `/api/v1/materials/{materialId}/download`: returns url and expiresAtUtc; five-minute user-bound protected link. The internal file endpoint requires the same Bearer token and revalidates enrollment, class/material status and batch scope. Attachment delivery, no-store and nosniff.
- PATCH `/api/v1/teacher/materials/{materialId}/status`: owner only; Archived or Withdrawn, same-state retries idempotent; metadata preserved; existing links lose access.

Backend reference: `UR-GURU-BACKEND/docs/Resources/RESOURCES-API.md`; implementation: `src/URGuru.Api/Resources/ResourceEndpoints.cs`; tests: `tests/URGuru.IntegrationTests/ResourceTests.cs`.

## Remaining work

- Frontend integration and contract/DTO review; BRD/acceptance mapping and sign-off.
- Production private storage provider and malware scanning. Current provider is local Development storage; non-Development fails closed.
- Relational SQL Server behavior and deployed end-to-end/UAT validation were not covered by the in-memory integration run.
- Commit/push backend and Second Brain changes when requested; no PR or commit evidence exists for this implementation yet.
- XLSX tracker export has not been regenerated; Markdown/CSV implementation notes are updated.

Payment integration is deferred until later at the user's request. PayHere sandbox account was created; it is not connected to this Resources module.
