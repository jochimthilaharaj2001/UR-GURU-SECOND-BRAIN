# XACT Source backend handoff — 2026-11-30

## Status and evidence

MVP-09-001 through MVP-09-004 are implemented in the backend working tree on `jochim` by **DEV_2**.
Endpoints and features:
1. `MVP-09-001`: `GET /api/v1/xact/catalog/papers` (Browse 5-year past papers 2021-2025 across active subjects and mediums).
2. `MVP-09-002`: `GET /api/v1/xact/catalog/topics` (Expose subject/syllabus topic metadata with available question counts).
3. `MVP-09-003`: `GET /api/v1/xact/catalog/questions` (Get eligible question previews without leaking answer keys/explanations pre-submit; topicId validated).
4. `MVP-09-004`: `GET /api/v1/xact/catalog/status` (Admin-only external source health check and content permission metadata verification).

Validation observed:
- **5 XactSourceTests passed (0 failed)** in `URGuru.IntegrationTests`.
- **28 regression tests passed (0 failed)** (Curriculum, OpenApi, ApiHealth).
- Zero compilation errors. No destructive DB migrations needed (`ExternalQuestionSources` entity is already in schema `xact`).

## Implemented contract
- Reference: `src/URGuru.Api/Xact/XactSourceEndpoints.cs`, `src/URGuru.Api/Xact/XactSourceService.cs`, `src/URGuru.Api/Xact/XactSourceContracts.cs`.
- Tests: `tests/URGuru.IntegrationTests/XactSourceTests.cs`.
- Integration: Registered in `Program.cs` with `ExamMunnodiClient` HTTP client and `ExamMunnodiOptions`.

## Next Module
- Module 10: XACT Exams (8 APIs).
