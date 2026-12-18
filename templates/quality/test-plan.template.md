
# {{PRODUCT_NAME}} — Test Plan

### `{Software Quality Assurance — Dev Studio}`

<!--
Replace all placeholders with actual project information.

This template defines the quality assurance strategy
for a product, release, sprint or significant feature.

It is inspired by software testing practices
described by ISTQB and ISO/IEC/IEEE 29119.

This template does not imply formal certification
or compliance with those standards.

Adapt the scope to project complexity and risk.
-->

## 1. Document Information

| Field | Information |
|-------|-------------|
| Product | {{PRODUCT_NAME}} |
| Document ID | TP-{{NUMBER}} |
| Document Version | {{DOCUMENT_VERSION}} |
| Target Release | {{RELEASE_VERSION}} |
| Author | {{AUTHOR}} |
| Reviewer | {{REVIEWER_OR_NA}} |
| Created At | {{YYYY-MM-DD}} |
| Last Updated | {{YYYY-MM-DD}} |
| Status | Draft |
| Requirements Baseline | {{TAG_OR_COMMIT_SHA}} |

## 2. Revision History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 0.1.0 | {{YYYY-MM-DD}} | {{AUTHOR}} | Initial test plan |

## 3. Introduction

### 3.1 Purpose

{{TEST_PLAN_PURPOSE}}

### 3.2 Product Overview

{{PRODUCT_DESCRIPTION}}

### 3.3 Quality Objectives

- Verify functional requirements.
- Validate business rules.
- Identify defects before production.
- Prevent regressions.
- Evaluate non-functional requirements.
- Validate integration contracts.
- Verify environment configuration.
- Produce reproducible quality evidence.

### 3.4 Related Documents

| Document | Reference |
|----------|-----------|
| Product Vision | {{PRODUCT_VISION_PATH}} |
| Requirements Specification | {{REQUIREMENTS_PATH}} |
| Software Architecture | {{ARCHITECTURE_PATH}} |
| Database Design | {{DATABASE_DESIGN_PATH}} |
| OpenAPI Specification | {{OPENAPI_PATH}} |
| Traceability Matrix | {{TRACEABILITY_MATRIX_PATH}} |
| Product Backlog | {{BACKLOG_URL}} |

## 4. Test Scope

### 4.1 Features Under Test

| Feature | Module | Requirement | Priority |
|---------|--------|-------------|----------|
| {{FEATURE}} | {{MODULE}} | FR-{{NUMBER}} | {{PRIORITY}} |

### 4.2 Features Not Under Test

| Feature | Reason | Related Risk |
|---------|--------|--------------|
| {{FEATURE}} | {{REASON}} | {{RISK}} |

### 4.3 Non-functional Scope

| Quality Attribute | Requirement | Verification |
|-------------------|-------------|--------------|
| Performance | NFR-{{NUMBER}} | {{METHOD}} |
| Security | NFR-{{NUMBER}} | {{METHOD}} |
| Accessibility | NFR-{{NUMBER}} | {{METHOD}} |
| Reliability | NFR-{{NUMBER}} | {{METHOD}} |
| Compatibility | NFR-{{NUMBER}} | {{METHOD}} |
| Recoverability | NFR-{{NUMBER}} | {{METHOD}} |

### 4.4 Assumptions

- {{ASSUMPTION}}

### 4.5 Constraints

- {{CONSTRAINT}}

## 5. Quality Assurance Process

### 5.1 Software Testing Life Cycle

```mermaid
flowchart TD
    Requirements["Requirements Analysis"]
    Planning["Test Planning"]
    Design["Test Case Design"]
    Environment["Environment Setup"]
    Execution["Test Execution"]
    Defects["Defect Management"]
    Retest["Retest and Regression"]
    Closure["Test Closure"]

    Requirements --> Planning
    Planning --> Design
    Design --> Environment
    Environment --> Execution
    Execution --> Defects
    Defects --> Retest
    Retest --> Execution
    Execution --> Closure
    Closure -. Lessons Learned .-> Planning
```

### 5.2 Shift-Left Testing

Testing activities should begin during
requirements analysis and software design.

- Review acceptance criteria.
- Identify ambiguous requirements.
- Evaluate testability.
- Review architectural decisions.
- Define test cases before implementation when useful.
- Automate regression checks.
- Provide early feedback through CI.

### 5.3 Development Integration

{{SCRUM_AND_TESTING_INTEGRATION}}

## 6. Test Strategy

### 6.1 Testing Pyramid

```mermaid
flowchart BT
    Unit["Unit Tests"]
    Integration["Integration Tests"]
    E2E["End-to-End Tests"]
    Environment["Environment Validation"]

    Unit --> Integration
    Integration --> E2E

    Environment -. Supports .-> Unit
    Environment -. Supports .-> Integration
    Environment -. Supports .-> E2E
```

The testing pyramid is a qualitative guide.

Test distribution must reflect system risk,
architecture and execution cost.

### 6.2 Unit Testing

| Field | Strategy |
|-------|----------|
| Scope | Domain entities, value objects, use cases |
| Framework | {{FRAMEWORK}} |
| Test Doubles | {{STRATEGY}} |
| Execution | Local and CI |
| Coverage Target | {{TARGET}} |

Objectives:

- Verify business invariants.
- Validate calculations.
- Verify application behavior.
- Evaluate boundary conditions.
- Validate error handling.
- Keep tests isolated and deterministic.

### 6.3 Integration Testing

| Field | Strategy |
|-------|----------|
| Scope | API, repositories, database, adapters |
| Framework | {{FRAMEWORK}} |
| Database | {{DATABASE}} |
| Isolation | {{ISOLATION_STRATEGY}} |
| Execution | Local and CI |

Objectives:

- Verify persistence behavior.
- Validate HTTP contracts.
- Verify database constraints.
- Validate authentication and authorization.
- Verify transactions.
- Evaluate external integration boundaries.

### 6.4 End-to-End Testing

| Field | Strategy |
|-------|----------|
| Scope | Critical user journeys |
| Framework | {{FRAMEWORK}} |
| Browsers | {{BROWSERS}} |
| Execution | CI and staging |
| Evidence | {{EVIDENCE_STRATEGY}} |

Objectives:

- Validate complete user workflows.
- Verify frontend and backend integration.
- Evaluate navigation.
- Validate form submission.
- Verify user-visible error handling.
- Prevent critical workflow regressions.

### 6.5 Environment Testing

| Field | Strategy |
|-------|----------|
| Scope | Infrastructure and configuration |
| Tools | {{TOOLS}} |
| Execution | CI, staging and approved production checks |
| Evidence | {{EVIDENCE_STRATEGY}} |

Objectives:

- Validate required environment variables.
- Verify container startup.
- Verify service connectivity.
- Validate database migrations.
- Verify health endpoints.
- Validate environment isolation.
- Verify deployment readiness.

### 6.6 Component Testing

{{COMPONENT_TESTING_STRATEGY_OR_NA}}

### 6.7 Regression Testing

{{REGRESSION_TESTING_STRATEGY}}

### 6.8 Smoke Testing

{{SMOKE_TESTING_STRATEGY}}

### 6.9 Exploratory Testing

{{EXPLORATORY_TESTING_STRATEGY}}

### 6.10 User Acceptance Testing

{{UAT_STRATEGY_OR_NA}}

<!--
If no independent users are available,
record this limitation explicitly.

Developer validation must not be represented
as independent user acceptance.
-->

## 7. Non-functional Testing

### 7.1 Performance Testing

| Scenario | Metric | Target | Tool |
|----------|--------|--------|------|
| {{SCENARIO}} | Response latency | {{TARGET}} | {{TOOL}} |
| {{SCENARIO}} | Throughput | {{TARGET}} | {{TOOL}} |
| {{SCENARIO}} | Error rate | {{TARGET}} | {{TOOL}} |

Document the workload, duration,
environment and data volume.

### 7.2 Security Testing

| Control | Verification | Tool |
|---------|--------------|------|
| Authentication | {{METHOD}} | {{TOOL}} |
| Authorization | {{METHOD}} | {{TOOL}} |
| Input Validation | {{METHOD}} | {{TOOL}} |
| Dependency Security | {{METHOD}} | {{TOOL}} |
| Secret Exposure | {{METHOD}} | {{TOOL}} |
| Session Management | {{METHOD}} | {{TOOL}} |

<!--
Perform active security testing only against
systems and environments explicitly authorized
for the activity.
-->

### 7.3 Accessibility Testing

| Criterion | Target | Verification |
|-----------|--------|--------------|
| Keyboard Navigation | {{TARGET}} | Manual |
| Color Contrast | {{TARGET}} | Automated and manual |
| Screen Reader Support | {{TARGET}} | Manual |
| Form Accessibility | {{TARGET}} | Automated and manual |
| Semantic HTML | {{TARGET}} | Automated and manual |

Accessibility baseline: {{WCAG_TARGET_OR_NA}}

Automated checks do not establish complete
WCAG conformance.

### 7.4 Compatibility Testing

| Platform | Browser | Version | Priority |
|----------|---------|---------|----------|
| Desktop | Chromium | {{VERSION}} | {{PRIORITY}} |
| Desktop | Firefox | {{VERSION}} | {{PRIORITY}} |
| Desktop | WebKit | {{VERSION}} | {{PRIORITY}} |
| Mobile | {{BROWSER}} | {{VERSION}} | {{PRIORITY}} |

### 7.5 Reliability and Recovery Testing

{{RELIABILITY_AND_RECOVERY_STRATEGY_OR_NA}}

## 8. Test Design Techniques

| Technique | Application |
|-----------|-------------|
| Equivalence Partitioning | Representative input classes |
| Boundary Value Analysis | Minimum and maximum limits |
| Decision Table Testing | Combinations of business rules |
| State Transition Testing | Status and lifecycle changes |
| Error Guessing | Common failure conditions |
| Statement Coverage | Executed code statements |
| Branch Coverage | Executed decision branches |

### 8.1 Selected Techniques

{{SELECTED_TECHNIQUES_AND_RATIONALE}}

## 9. Risk-Based Testing

### 9.1 Risk Assessment

| Risk ID | Description | Probability | Impact | Priority |
|---------|-------------|-------------|--------|----------|
| RISK-001 | {{RISK}} | {{LEVEL}} | {{LEVEL}} | {{PRIORITY}} |

### 9.2 Risk Mitigation

| Risk | Test Strategy | Related Test Cases |
|------|---------------|--------------------|
| RISK-001 | {{STRATEGY}} | {{TEST_IDS}} |

### 9.3 Critical User Journeys

| Journey | Business Impact | Test Priority |
|---------|-----------------|---------------|
| {{JOURNEY}} | {{IMPACT}} | Critical |

## 10. Test Case Catalog

| Test ID | Title | Type | Requirement | Priority | Automation |
|---------|-------|------|-------------|----------|------------|
| UNIT-001 | {{TITLE}} | Unit | BR-{{NUMBER}} | High | Planned |
| INT-001 | {{TITLE}} | Integration | FR-{{NUMBER}} | High | Planned |
| E2E-001 | {{TITLE}} | End-to-End | FR-{{NUMBER}} | Critical | Planned |
| ENV-001 | {{TITLE}} | Environment | NFR-{{NUMBER}} | High | Planned |

## 11. Test Environment

### 11.1 Environment Matrix

| Environment | Purpose | Database | Test Scope |
|-------------|---------|----------|------------|
| Development | Local verification | Development DB | Unit and integration |
| Testing | Automated validation | Isolated test DB | Automated suites |
| Staging | Release validation | Isolated staging DB | E2E and smoke |
| Production | Operational verification | Production DB | Approved non-destructive checks |

### 11.2 Environment Architecture

```mermaid
flowchart LR
    Developer["Developer"]
    CI["GitHub Actions"]

    subgraph Testing["Isolated Test Environment"]
        Runner["Test Runner"]
        API["Backend API"]
        Frontend["Frontend"]
        DB[("Test Database")]
    end

    Developer --> CI
    CI --> Runner
    Runner --> API
    Runner --> Frontend
    Frontend --> API
    API --> DB
```

### 11.3 Environment Requirements

| Component | Version | Configuration |
|-----------|---------|---------------|
| Node.js | {{VERSION}} | {{CONFIGURATION}} |
| Database | {{VERSION}} | {{CONFIGURATION}} |
| Docker | {{VERSION}} | {{CONFIGURATION}} |
| Browser | {{VERSION}} | {{CONFIGURATION}} |

### 11.4 Environment Readiness

- [ ] Required services are running.
- [ ] Environment variables are configured.
- [ ] Test database is isolated.
- [ ] Required migrations are applied.
- [ ] Test fixtures are available.
- [ ] External dependencies are controlled.
- [ ] Test runner is configured.

## 12. Test Data Management

### 12.1 Data Sources

- Synthetic fixtures.
- Data factories.
- Controlled seed scripts.
- Approved sanitized datasets.

### 12.2 Data Generation

{{DATA_GENERATION_STRATEGY}}

### 12.3 Data Isolation

{{DATA_ISOLATION_STRATEGY}}

### 12.4 Data Cleanup

{{DATA_CLEANUP_STRATEGY}}

### 12.5 External Dependencies

| Dependency | Strategy | Justification |
|------------|----------|---------------|
| {{DEPENDENCY}} | {{REAL_FAKE_OR_MOCK}} | {{RATIONALE}} |

## 13. Test Automation

### 13.1 Automation Tools

| Tool | Purpose | Version |
|------|---------|---------|
| Vitest | Unit and integration tests | {{VERSION}} |
| Supertest | HTTP API testing | {{VERSION}} |
| Playwright | End-to-end testing | {{VERSION}} |
| React Testing Library | Component testing | {{VERSION}} |
| Testcontainers | Isolated dependencies | {{VERSION}} |
| GitHub Actions | Continuous integration | {{REFERENCE}} |

<!--
Retain only tools actually adopted.
-->

### 13.2 Automation Directory Structure

```text
project/
├── frontend/
│   └── src/
│       └── features/
│           └── example/
│               ├── example.ts
│               └── example.test.ts
├── backend/
│   ├── src/
│   │   └── modules/
│   │       └── example/
│   │           └── domain/
│   │               ├── example.ts
│   │               └── example.test.ts
│   └── tests/
│       ├── integration/
│       ├── fixtures/
│       └── helpers/
├── tests/
│   ├── e2e/
│   ├── environment/
│   ├── performance/
│   └── accessibility/
├── docs/
│   └── quality/
└── .github/
    └── workflows/
```

### 13.3 Automation Standards

- Use descriptive test names.
- Follow Arrange, Act and Assert.
- Avoid dependencies between test cases.
- Avoid uncontrolled network requests.
- Avoid arbitrary waiting periods.
- Use deterministic test data.
- Control time-dependent behavior.
- Restore mocks after execution.
- Avoid assertions against implementation details.
- Keep test code maintainable.

### 13.4 Execution Commands

| Command | Purpose |
|---------|---------|
| npm run test:unit | Execute unit tests |
| npm run test:integration | Execute integration tests |
| npm run test:e2e | Execute end-to-end tests |
| npm run test:environment | Execute environment tests |
| npm run test:coverage | Generate coverage report |
| npm run test:all | Execute configured test suites |

<!--
These commands are proposed npm script names.
Implement the scripts in package.json before use.
-->

## 14. Code Coverage Strategy

### 14.1 Coverage Targets

| Metric | Minimum Target | Actual |
|--------|----------------|--------|
| Statements | {{TARGET}} | Not Measured |
| Branches | {{TARGET}} | Not Measured |
| Functions | {{TARGET}} | Not Measured |
| Lines | {{TARGET}} | Not Measured |

### 14.2 Critical Module Coverage

| Module | Coverage Target | Justification |
|--------|-----------------|---------------|
| Domain | {{TARGET}} | Business rules |
| Application | {{TARGET}} | Use case behavior |
| Infrastructure | {{TARGET}} | Integration reliability |
| Presentation | {{TARGET}} | API contracts |

### 14.3 Coverage Exclusions

| File or Pattern | Justification |
|-----------------|---------------|
| {{PATTERN}} | {{RATIONALE}} |

### 14.4 Coverage Limitations

High code coverage does not guarantee
correctness or absence of defects.

Coverage must be evaluated alongside:

- Assertion quality.
- Business rule verification.
- Requirement coverage.
- Boundary condition coverage.
- Regression effectiveness.

## 15. CI/CD Integration

### 15.1 Quality Pipeline

```mermaid
flowchart TD
    PR["Pull Request"]
    Lint["Lint"]
    Types["Type Check"]
    Unit["Unit Tests"]
    Integration["Integration Tests"]
    Coverage["Coverage Validation"]
    Build["Build"]
    E2E["End-to-End Tests"]
    Environment["Environment Checks"]
    Gate{"Quality Gates Passed?"}
    Merge["Merge Eligible"]
    Fix["Investigate and Fix"]

    PR --> Lint
    Lint --> Types
    Types --> Unit
    Unit --> Integration
    Integration --> Coverage
    Coverage --> Build
    Build --> E2E
    E2E --> Environment
    Environment --> Gate
    Gate -->|Yes| Merge
    Gate -->|No| Fix
    Fix --> PR
```

<!--
This diagram is illustrative.
Independent CI jobs may execute in parallel.
-->

### 15.2 Pipeline Quality Gates

| Gate | Criterion | Required |
|------|-----------|----------|
| Lint | No blocking violations | Yes |
| Type Check | No type errors | Yes |
| Unit Tests | Required tests pass | Yes |
| Integration Tests | Required tests pass | Yes |
| Code Coverage | Configured thresholds met | Yes |
| Build | Successful build | Yes |
| E2E Tests | Critical journeys pass | Yes |
| Environment | Required checks pass | Yes |
| Security | Approved risk policy satisfied | {{YES_NO}} |

### 15.3 Test Artifacts

| Artifact | Format | Retention |
|----------|--------|-----------|
| Test Results | JUnit XML / JSON | {{PERIOD}} |
| Coverage Report | HTML / LCOV | {{PERIOD}} |
| Playwright Report | HTML | {{PERIOD}} |
| Screenshots | PNG | {{PERIOD}} |
| Traces | ZIP | {{PERIOD}} |
| CI Logs | Workflow Logs | {{PERIOD}} |

## 16. Entry and Exit Criteria

### 16.1 Entry Criteria

- [ ] Requirements are sufficiently defined.
- [ ] Acceptance criteria are available.
- [ ] Testable implementation is available.
- [ ] Test environment is ready.
- [ ] Required test data is available.
- [ ] Dependencies are configured.

### 16.2 Exit Criteria

- [ ] Required test cases have been executed.
- [ ] Critical test cases have passed.
- [ ] Coverage thresholds have been evaluated.
- [ ] Required regression tests have passed.
- [ ] No unaccepted critical or high-severity defects remain.
- [ ] Required environment checks have passed.
- [ ] Test evidence is available.
- [ ] Residual risks are documented.
- [ ] Release recommendation is recorded.

### 16.3 Suspension Criteria

Testing may be suspended when:

- Required infrastructure is unavailable.
- The application cannot be executed.
- Test data integrity is compromised.
- A blocking defect prevents meaningful testing.
- Continuing would create unacceptable risk.

### 16.4 Resumption Criteria

{{TEST_RESUMPTION_CRITERIA}}

## 17. Defect Management

### 17.1 Defect Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Open
    Open --> Triaged
    Triaged --> InProgress
    Triaged --> Deferred
    Triaged --> Rejected
    InProgress --> ReadyForRetest
    ReadyForRetest --> Verified
    ReadyForRetest --> Reopened
    Reopened --> InProgress
    Verified --> Closed
    Deferred --> Triaged
    Rejected --> Closed
    Closed --> [*]
```

### 17.2 Severity Classification

| Severity | Description |
|----------|-------------|
| Critical | System failure, severe security issue or major data loss |
| High | Essential functionality is unavailable |
| Medium | Functionality is degraded with limited impact |
| Low | Minor behavior or visual issue |

### 17.3 Priority Classification

| Priority | Description |
|----------|-------------|
| P0 | Immediate action |
| P1 | High-priority resolution |
| P2 | Planned resolution |
| P3 | Low-priority improvement |

Severity describes impact.

Priority describes urgency.

### 17.4 Defect Reporting

Defects should include:

- Clear title.
- Environment and application version.
- Preconditions.
- Reproduction steps.
- Expected result.
- Actual result.
- Severity and priority.
- Evidence.
- Related requirements and test cases.

### 17.5 Defect Tracking Tool

GitHub Issues: {{ISSUES_URL}}

## 18. Roles and Responsibilities

| Role | Responsibility | Assigned To |
|------|----------------|-------------|
| Product Owner | Validate business expectations | {{PERSON}} |
| Developer | Implement and maintain tests | {{PERSON}} |
| QA | Design and execute verification | {{PERSON}} |
| DevOps | Maintain test infrastructure | {{PERSON}} |
| Reviewer | Review quality evidence | {{PERSON_OR_NA}} |
| Release Owner | Evaluate release readiness | {{PERSON}} |

<!--
One person may perform multiple roles.

Do not imply independent review when
all responsibilities belong to one person.
-->

## 19. Test Schedule

| Activity | Milestone | Start | End | Status |
|----------|-----------|-------|-----|--------|
| Requirements Analysis | {{MILESTONE}} | {{DATE}} | {{DATE}} | Planned |
| Test Planning | {{MILESTONE}} | {{DATE}} | {{DATE}} | Planned |
| Test Case Design | {{MILESTONE}} | {{DATE}} | {{DATE}} | Planned |
| Automation | {{MILESTONE}} | {{DATE}} | {{DATE}} | Planned |
| Execution | {{MILESTONE}} | {{DATE}} | {{DATE}} | Planned |
| Regression | {{MILESTONE}} | {{DATE}} | {{DATE}} | Planned |
| Test Closure | {{MILESTONE}} | {{DATE}} | {{DATE}} | Planned |

## 20. Test Metrics

| Metric | Target | Measurement |
|--------|--------|-------------|
| Test Execution Rate | {{TARGET}} | Executed / Planned |
| Test Pass Rate | {{TARGET}} | Passed / (Passed + Failed) |
| Requirement Coverage | {{TARGET}} | Covered / In-scope requirements |
| Automation Coverage | {{TARGET}} | Automated / Eligible test cases |
| Code Coverage | {{TARGET}} | Coverage tool |
| Open Critical Defects | {{TARGET}} | Defect tracker |
| Flaky Test Rate | {{TARGET}} | Flaky / Observed tests |

Report blocked and skipped tests separately.

A zero denominator must be reported as N/A.

## 21. Test Deliverables

| Deliverable | Reference |
|-------------|-----------|
| Test Plan | {{PATH}} |
| Test Cases | {{PATH}} |
| Automated Tests | {{PATH}} |
| Test Report | {{PATH}} |
| Coverage Report | {{PATH_OR_URL}} |
| Defect Reports | {{URL}} |
| Traceability Matrix | {{PATH}} |
| Execution Evidence | {{PATH_OR_URL}} |

## 22. Requirements Traceability

| Requirement | Test Cases | Verification Status |
|-------------|------------|---------------------|
| FR-{{NUMBER}} | {{TEST_IDS}} | Planned |
| BR-{{NUMBER}} | {{TEST_IDS}} | Planned |
| NFR-{{NUMBER}} | {{TEST_IDS}} | Planned |

## 23. Risks and Limitations

| Risk | Impact | Mitigation | Owner |
|------|--------|------------|-------|
| {{RISK}} | {{IMPACT}} | {{MITIGATION}} | {{OWNER}} |

### 23.1 Testing Limitations

{{KNOWN_TESTING_LIMITATIONS}}

## 24. Approval

| Role | Name | Decision | Date |
|------|------|----------|------|
| Test Plan Owner | {{NAME}} | Pending | {{DATE}} |
| Reviewer | {{NAME_OR_NA}} | Pending | {{DATE}} |

## 25. Test Plan Review Checklist

- [ ] Test scope is defined.
- [ ] Requirements are traceable.
- [ ] Test levels are documented.
- [ ] Risk-based priorities are defined.
- [ ] Test environments are identified.
- [ ] Test data strategy is defined.
- [ ] Automation tools are selected.
- [ ] Coverage targets are documented.
- [ ] Quality gates are defined.
- [ ] Entry and exit criteria are defined.
- [ ] Defect management is documented.
- [ ] Responsibilities are assigned.
- [ ] Metrics and deliverables are defined.
- [ ] Testing limitations are documented.

## 26. References

- [ISTQB](https://www.istqb.org/)
- [ISO Standards](https://www.iso.org/standards.html)
- [Vitest](https://vitest.dev/)
- [Playwright](https://playwright.dev/)
- [Testcontainers](https://testcontainers.com/)
- [OWASP](https://owasp.org/)
- [WCAG 2.2](https://www.w3.org/TR/WCAG22/)

## 27. Engineering Standards

- [Unit Testing](https://github.com/devstudio-br/engineering-handbook/blob/main/docs/quality/unit-testing.md)
- [Integration Testing](https://github.com/devstudio-br/engineering-handbook/blob/main/docs/quality/integration-testing.md)
- [End-to-End Testing](https://github.com/devstudio-br/engineering-handbook/blob/main/docs/quality/e2e-testing.md)
- [Environment Testing](https://github.com/devstudio-br/engineering-handbook/blob/main/docs/quality/environment-testing.md)
- [Code Coverage](https://github.com/devstudio-br/engineering-handbook/blob/main/docs/quality/code-coverage.md)
- [CI/CD](https://github.com/devstudio-br/engineering-handbook/blob/main/docs/devops/ci-cd.md)
- [Definition of Ready](https://github.com/devstudio-br/engineering-handbook/blob/main/docs/project-management/definition-of-ready.md)
- [Definition of Done](https://github.com/devstudio-br/engineering-handbook/blob/main/docs/project-management/definition-of-done.md)

---

**Dev Studio — Software Development & Engineering**

Founded by André Ventura · Since 2026