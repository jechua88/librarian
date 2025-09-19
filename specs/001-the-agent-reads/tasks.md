# Tasks: File Organization Agent

**Input**: Design documents from `/specs/001-the-agent-reads/`
**Prerequisites**: plan.md (required), research.md, data-model.md, contracts/

## Execution Flow (main)
```
1. Load plan.md from feature directory
   → If not found: ERROR "No implementation plan found"
   → Extract: tech stack, libraries, structure
2. Load optional design documents:
   → data-model.md: Extract entities → model tasks
   → contracts/: Each file → contract test task
   → research.md: Extract decisions → setup tasks
3. Generate tasks by category:
   → Setup: project init, dependencies, linting
   → Tests: contract tests, integration tests
   → Core: models, services, CLI commands
   → Integration: DB, middleware, logging
   → Polish: unit tests, performance, docs
4. Apply task rules:
   → Different files = mark [P] for parallel
   → Same file = sequential (no [P])
   → Tests before implementation (TDD)
5. Number tasks sequentially (T001, T002...)
6. Generate dependency graph
7. Create parallel execution examples
8. Validate task completeness:
   → All contracts have tests?
   → All entities have models?
   → All endpoints implemented?
9. Return: SUCCESS (tasks ready for execution)
```

## Format: `[ID] [P?] Description`
- **[P]**: Can run in parallel (different files, no dependencies)
- Include exact file paths in descriptions

## Path Conventions
- **Single project**: `src/`, `tests/` at repository root
- Paths shown below follow single project structure per plan.md

## Phase 3.1: Setup
- [ ] T001 Create project structure with src/, tests/, docs/ directories
- [ ] T002 Initialize Python 3.11 project with pyproject.toml and dependencies (click, rich, fastapi, sqlalchemy, scikit-learn, python-docx, PyPDF2, openpyxl, pytesseract, pytest, ruff)
- [ ] T003 [P] Configure ruff linting and formatting in pyproject.toml
- [ ] T004 [P] Create .gitignore for Python project with SQLite databases, logs, cache directories
- [ ] T005 [P] Setup logging configuration in src/librarian/config/logging.yaml

## Phase 3.2: Tests First (TDD) ⚠️ MUST COMPLETE BEFORE 3.3
**CRITICAL: These tests MUST be written and MUST FAIL before ANY implementation**

### Contract Tests (CLI API)
- [ ] T006 [P] Contract test POST /scan endpoint in tests/contract/test_cli_scan.py
- [ ] T007 [P] Contract test POST /analyze endpoint in tests/contract/test_cli_analyze.py
- [ ] T008 [P] Contract test POST /plan endpoint in tests/contract/test_cli_plan.py
- [ ] T009 [P] Contract test GET /review endpoint in tests/contract/test_cli_review.py
- [ ] T010 [P] Contract test POST /execute endpoint in tests/contract/test_cli_execute.py
- [ ] T011 [P] Contract test POST /undo endpoint in tests/contract/test_cli_undo.py
- [ ] T012 [P] Contract test GET /status endpoint in tests/contract/test_cli_status.py

### Contract Tests (Web API)
- [ ] T013 [P] Contract test GET /api/sessions in tests/contract/test_web_sessions.py
- [ ] T014 [P] Contract test POST /api/sessions in tests/contract/test_web_sessions_create.py
- [ ] T015 [P] Contract test GET /api/sessions/{id}/files in tests/contract/test_web_session_files.py
- [ ] T016 [P] Contract test GET /api/sessions/{id}/preview in tests/contract/test_web_session_preview.py

### Integration Tests
- [ ] T017 [P] Integration test: Complete file organization workflow in tests/integration/test_full_workflow.py
- [ ] T018 [P] Integration test: File scanning and metadata extraction in tests/integration/test_file_scanning.py
- [ ] T019 [P] Integration test: ML classification and confidence scoring in tests/integration/test_classification.py
- [ ] T020 [P] Integration test: Duplicate detection and resolution in tests/integration/test_duplicates.py
- [ ] T021 [P] Integration test: Atomic operations and rollback in tests/integration/test_rollback.py
- [ ] T022 [P] Integration test: Review queue workflow in tests/integration/test_review_queue.py

## Phase 3.3: Core Implementation (ONLY after tests are failing)

### Database Models
- [ ] T023 [P] FileRecord model in src/librarian/models/file_record.py
- [ ] T024 [P] FileAnalysis model in src/librarian/models/file_analysis.py
- [ ] T025 [P] OrganizationPlan model in src/librarian/models/organization_plan.py
- [ ] T026 [P] PlannedOperation model in src/librarian/models/planned_operation.py
- [ ] T027 [P] OrganizationSession model in src/librarian/models/organization_session.py
- [ ] T028 [P] AuditLog model in src/librarian/models/audit_log.py
- [ ] T029 [P] ReviewQueue model in src/librarian/models/review_queue.py
- [ ] T030 [P] DuplicateGroup model in src/librarian/models/duplicate_group.py

### Core Services
- [ ] T031 [P] File scanning service in src/librarian/services/file_scanner.py
- [ ] T032 [P] Content extraction service in src/librarian/services/content_extractor.py
- [ ] T033 [P] Classification service with ML and rules in src/librarian/services/classifier.py
- [ ] T034 [P] Duplicate detection service in src/librarian/services/duplicate_detector.py
- [ ] T035 [P] Organization planning service in src/librarian/services/organization_planner.py
- [ ] T036 [P] File operations service (atomic moves/renames) in src/librarian/services/file_operations.py
- [ ] T037 [P] Rollback service for undoing operations in src/librarian/services/rollback_service.py

### CLI Commands
- [ ] T038 [P] CLI scan command implementation in src/librarian/cli/scan.py
- [ ] T039 [P] CLI analyze command implementation in src/librarian/cli/analyze.py
- [ ] T040 [P] CLI plan command implementation in src/librarian/cli/plan.py
- [ ] T041 [P] CLI review command implementation in src/librarian/cli/review.py
- [ ] T042 [P] CLI execute command implementation in src/librarian/cli/execute.py
- [ ] T043 [P] CLI undo command implementation in src/librarian/cli/undo.py
- [ ] T044 [P] CLI status command implementation in src/librarian/cli/status.py

### Database and Configuration
- [ ] T045 Database schema creation and migrations in src/librarian/database/schema.py
- [ ] T046 Database connection and session management in src/librarian/database/connection.py
- [ ] T047 Configuration management (YAML, environment variables) in src/librarian/config/settings.py

## Phase 3.4: Integration

### CLI Integration
- [ ] T048 Main CLI application with Click framework in src/librarian/cli/main.py
- [ ] T049 CLI error handling and user feedback in src/librarian/cli/handlers.py
- [ ] T050 CLI progress display with Rich library in src/librarian/cli/progress.py

### Web API Implementation (Optional)
- [ ] T051 FastAPI application setup in src/librarian/web/main.py
- [ ] T052 Sessions API endpoints implementation in src/librarian/web/api/sessions.py
- [ ] T053 Files API endpoints implementation in src/librarian/web/api/files.py
- [ ] T054 Web API error handling middleware in src/librarian/web/middleware/error_handler.py

### Logging and Monitoring
- [ ] T055 Audit logging implementation across all operations in src/librarian/services/audit_logger.py
- [ ] T056 Performance monitoring and metrics collection in src/librarian/services/metrics.py
- [ ] T057 Health checks and system status reporting in src/librarian/services/health_check.py

## Phase 3.5: Polish

### Unit Tests
- [ ] T058 [P] Unit tests for file scanning service in tests/unit/test_file_scanner.py
- [ ] T059 [P] Unit tests for content extraction in tests/unit/test_content_extractor.py
- [ ] T060 [P] Unit tests for classification algorithms in tests/unit/test_classifier.py
- [ ] T061 [P] Unit tests for duplicate detection in tests/unit/test_duplicate_detector.py
- [ ] T062 [P] Unit tests for file operations in tests/unit/test_file_operations.py
- [ ] T063 [P] Unit tests for rollback functionality in tests/unit/test_rollback_service.py

### Performance and Quality
- [ ] T064 Performance tests for processing 1000 files/minute requirement in tests/performance/test_throughput.py
- [ ] T065 Memory usage optimization and testing in tests/performance/test_memory_usage.py
- [ ] T066 Cross-platform compatibility testing in tests/compatibility/test_platforms.py

### Documentation and Packaging
- [ ] T067 [P] API documentation generation from OpenAPI specs in docs/api/
- [ ] T068 [P] User documentation and examples in docs/user-guide/
- [ ] T069 [P] Installation and deployment guide in docs/installation.md
- [ ] T070 Packaging with PyInstaller for standalone distribution in scripts/build.py

### Validation and Cleanup
- [ ] T071 Run quickstart.md scenarios as acceptance tests
- [ ] T072 Code quality review and refactoring
- [ ] T073 Security audit for file path validation and permissions
- [ ] T074 Final integration testing across all platforms

## Dependencies

### Phase Dependencies
- Setup (T001-T005) before everything
- Tests (T006-T022) before implementation (T023-T057)
- Models (T023-T030) before services (T031-T037)
- Services before CLI commands (T038-T044)
- Core implementation before integration (T048-T057)
- Everything before polish (T058-T074)

### Specific Dependencies
- T045 (Database schema) blocks T023-T030 (Models)
- T031-T037 (Services) block T038-T044 (CLI commands)
- T048 (Main CLI) depends on T038-T044 (CLI commands)
- T051-T054 (Web API) depends on T031-T037 (Services)
- T071 (Quickstart validation) depends on T048 (Main CLI)

## Parallel Execution Examples

### Setup Phase (can run simultaneously)
```bash
# Launch T003-T005 together:
Task: "Configure ruff linting and formatting in pyproject.toml"
Task: "Create .gitignore for Python project with SQLite databases, logs, cache directories"
Task: "Setup logging configuration in src/librarian/config/logging.yaml"
```

### Contract Tests Phase (can run simultaneously)
```bash
# Launch T006-T016 together:
Task: "Contract test POST /scan endpoint in tests/contract/test_cli_scan.py"
Task: "Contract test POST /analyze endpoint in tests/contract/test_cli_analyze.py"
Task: "Contract test POST /plan endpoint in tests/contract/test_cli_plan.py"
Task: "Contract test GET /review endpoint in tests/contract/test_cli_review.py"
Task: "Contract test POST /execute endpoint in tests/contract/test_cli_execute.py"
Task: "Contract test POST /undo endpoint in tests/contract/test_cli_undo.py"
Task: "Contract test GET /status endpoint in tests/contract/test_cli_status.py"
Task: "Contract test GET /api/sessions in tests/contract/test_web_sessions.py"
Task: "Contract test POST /api/sessions in tests/contract/test_web_sessions_create.py"
Task: "Contract test GET /api/sessions/{id}/files in tests/contract/test_web_session_files.py"
Task: "Contract test GET /api/sessions/{id}/preview in tests/contract/test_web_session_preview.py"
```

### Models Phase (can run simultaneously after database schema)
```bash
# Launch T023-T030 together after T045:
Task: "FileRecord model in src/librarian/models/file_record.py"
Task: "FileAnalysis model in src/librarian/models/file_analysis.py"
Task: "OrganizationPlan model in src/librarian/models/organization_plan.py"
Task: "PlannedOperation model in src/librarian/models/planned_operation.py"
Task: "OrganizationSession model in src/librarian/models/organization_session.py"
Task: "AuditLog model in src/librarian/models/audit_log.py"
Task: "ReviewQueue model in src/librarian/models/review_queue.py"
Task: "DuplicateGroup model in src/librarian/models/duplicate_group.py"
```

### Services Phase (can run simultaneously after models)
```bash
# Launch T031-T037 together after T023-T030:
Task: "File scanning service in src/librarian/services/file_scanner.py"
Task: "Content extraction service in src/librarian/services/content_extractor.py"
Task: "Classification service with ML and rules in src/librarian/services/classifier.py"
Task: "Duplicate detection service in src/librarian/services/duplicate_detector.py"
Task: "Organization planning service in src/librarian/services/organization_planner.py"
Task: "File operations service (atomic moves/renames) in src/librarian/services/file_operations.py"
Task: "Rollback service for undoing operations in src/librarian/services/rollback_service.py"
```

## Notes
- [P] tasks = different files, no dependencies
- Verify tests fail before implementing
- Commit after each task
- Follow constitutional principles: Safety First, Dry-Run by Default, Rule-Based Before AI
- Maintain atomic operations and rollback capability throughout

## Task Generation Rules Applied

1. **From Contracts**:
   - cli-api.yaml → T006-T012 (CLI contract tests)
   - web-api.yaml → T013-T016 (Web contract tests)

2. **From Data Model**:
   - 8 entities → T023-T030 (model creation tasks)
   - Relationships → T031-T037 (service layer tasks)

3. **From User Stories**:
   - Quickstart scenarios → T017-T022 (integration tests)
   - Acceptance criteria → T071 (validation task)

4. **Ordering**:
   - Setup → Tests → Models → Services → CLI → Web → Polish
   - TDD enforced with failing tests before implementation

## Validation Checklist

- [x] All CLI contracts have corresponding tests (T006-T012)
- [x] All Web contracts have corresponding tests (T013-T016)
- [x] All entities have model tasks (T023-T030)
- [x] All tests come before implementation
- [x] Parallel tasks truly independent
- [x] Each task specifies exact file path
- [x] No task modifies same file as another [P] task