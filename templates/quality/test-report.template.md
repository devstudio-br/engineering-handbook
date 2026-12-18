
# {{PRODUCT_NAME}} — Test Report

### `{Software Quality Assurance — Dev Studio}`

<!--
Replace all placeholders with actual execution data.

This report consolidates test execution results,
coverage, defects, evidence and release readiness.

Do not invent test results or coverage metrics.

Use N/A when a metric cannot be calculated.
Use Not Executed when execution did not occur.

Reference the exact application version,
commit SHA and execution environment.
-->

## 1. Document Information

| Field | Information |
|-------|-------------|
| Product | {{PRODUCT_NAME}} |
| Report ID | TR-{{NUMBER}} |
| Document Version | {{DOCUMENT_VERSION}} |
| Application Version | {{RELEASE_VERSION}} |
| Sprint | {{SPRINT_OR_NA}} |
| Commit SHA | {{COMMIT_SHA}} |
| Test Plan | {{TEST_PLAN_REFERENCE}} |
| Execution Period | {{START_DATE}} — {{END_DATE}} |
| Author | {{AUTHOR}} |
| Reviewer | {{REVIEWER_OR_NA}} |
| Created At | {{YYYY-MM-DD}} |
| Status | Draft |

## 2. Revision History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 0.1.0 | {{YYYY-MM-DD}} | {{AUTHOR}} | Initial test report |

## 3. Executive Summary

{{EXECUTIVE_SUMMARY}}

### 3.1 Overall Assessment

| Field | Result |
|-------|--------|
| Test Execution Status | {{STATUS}} |
| Quality Gate Status | {{STATUS}} |
| Critical Defects | {{COUNT}} |
| Requirement Coverage | {{PERCENTAGE_OR_NA}} |
| Code Coverage | {{PERCENTAGE_OR_NA}} |
| Release Recommendation | Pending |

### 3.2 Release Recommendation Definitions

| Recommendation | Meaning |
|----------------|---------|
| Go | Required release criteria are satisfied |
| Conditional Go | Explicitly accepted exceptions remain |
| No-Go | Blocking criteria are not satisfied |
| Pending | Evidence is insufficient for a decision |

## 4. Test Scope

### 4.1 Tested Features

| Feature | Module | Requirement | Status |
|---------|--------|-------------|--------|
| {{FEATURE}} | {{MODULE}} | FR-{{NUMBER}} | {{STATUS}} |

### 4.2 Features Not Tested

| Feature | Reason | Residual Risk |
|---------|--------|---------------|
| {{FEATURE}} | {{REASON}} | {{RISK}} |

### 4.3 Scope Deviations

{{DEVIATIONS_FROM_TEST_PLAN_OR_NA}}

## 5. Execution Environment

| Field | Configuration |
|-------|---------------|
| Environment | {{ENVIRONMENT}} |
| Application Version | {{VERSION}} |
| Commit SHA | {{COMMIT_SHA}} |
| CI Run | {{RUN_URL_OR_NA}} |
| Operating System | {{OS}} |
| Runtime | {{RUNTIME_VERSION}} |
| Database | {{DATABASE_VERSION}} |
| Browser | {{BROWSER_OR_NA}} |
| Container Image | {{IMAGE_TAG_OR_DIGEST}} |
| Test Framework | {{FRAMEWORK_VERSION}} |

### 5.1 Environment Limitations

{{ENVIRONMENT_LIMITATIONS_OR_NA}}

## 6. Test Execution Summary

<!--
Count each planned test case once using
its final status for this reporting cycle.

Track retries and previous attempts separately.

Total Planned = Passed + Failed + Blocked
              + Skipped + Not Executed

Executed = Passed + Failed

If a different counting policy is adopted,
document it explicitly and apply it consistently.
-->

| Test Type | Planned | Passed | Failed | Blocked | Skipped | Not Executed |
|-----------|---------|--------|--------|---------|---------|--------------|
| Unit | {{N}} | {{N}} | {{N}} | {{N}} | {{N}} | {{N}} |
| Integration | {{N}} | {{N}} | {{N}} | {{N}} | {{N}} | {{N}} |
| End-to-End | {{N}} | {{N}} | {{N}} | {{N}} | {{N}} | {{N}} |
| Environment | {{N}} | {{N}} | {{N}} | {{N}} | {{N}} | {{N}} |
| Component | {{N}} | {{N}} | {{N}} | {{N}} | {{N}} | {{N}} |
| Accessibility | {{N}} | {{N}} | {{N}} | {{N}} | {{N}} | {{N}} |
| Performance | {{N}} | {{N}} | {{N}} | {{N}} | {{N}} | {{N}} |
| Security | {{N}} | {{N}} | {{N}} | {{N}} | {{N}} | {{N}} |
| Acceptance | {{N}} | {{N}} | {{N}} | {{N}} | {{N}} | {{N}} |
| Total | {{N}} | {{N}} | {{N}} | {{N}} | {{N}} | {{N}} |

## 7. Test Metrics

### 7.1 Execution Metrics

| Metric | Target | Actual | Status |
|--------|--------|--------|--------|
| Test Execution Rate | {{TARGET}} | {{ACTUAL}} | {{STATUS}} |
| Test Pass Rate | {{TARGET}} | {{ACTUAL}} | {{STATUS}} |
| Requirement Coverage | {{TARGET}} | {{ACTUAL}} | {{STATUS}} |
| Automation Coverage | {{TARGET}} | {{ACTUAL}} | {{STATUS}} |
| Flaky Test Rate | {{TARGET}} | {{ACTUAL}} | {{STATUS}} |

### 7.2 Metric Definitions

#### Test Execution Rate

```text
Execution Rate =
    (Passed + Failed) / Planned * 100
```

#### Test Pass Rate

```text
Pass Rate =
    Passed / (Passed + Failed) * 100
```

#### Test Failure Rate

```text
Failure Rate =
    Failed / (Passed + Failed) * 100
```

#### Requirement Coverage

```text
Requirement Coverage =
    Requirements with linked test cases
    / In-scope requirements * 100
```

#### Requirement Verification Rate

```text
Verification Rate =
    Requirements with satisfied verification criteria
    / In-scope requirements * 100
```

#### Automation Coverage

```text
Automation Coverage =
    Automated eligible test cases
    / Total automation-eligible test cases * 100
```

#### Flaky Test Rate

```text
Flaky Test Rate =
    Tests with inconsistent outcomes under
    equivalent conditions
    / Tests observed for flakiness * 100
```

<!--
Report N/A when a denominator is zero.

Requirement coverage does not imply
that requirements have been verified.

A retry that passes must not erase
evidence of a potentially flaky test.
-->

## 8. Unit Testing Results

| Field | Result |
|-------|--------|
| Framework | {{FRAMEWORK}} |
| Test Suites | {{COUNT}} |
| Planned Tests | {{COUNT}} |
| Passed | {{COUNT}} |
| Failed | {{COUNT}} |
| Duration | {{DURATION}} |
| Report | {{REFERENCE}} |

### 8.1 Results by Module

| Module | Passed | Failed | Status |
|--------|--------|--------|--------|
| {{MODULE}} | {{N}} | {{N}} | {{STATUS}} |

### 8.2 Failed Unit Tests

| Test ID | Description | Failure | Related Issue |
|---------|-------------|---------|---------------|
| UNIT-{{NUMBER}} | {{DESCRIPTION}} | {{FAILURE}} | {{ISSUE}} |

## 9. Integration Testing Results

| Field | Result |
|-------|--------|
| Framework | {{FRAMEWORK}} |
| Database | {{DATABASE}} |
| Planned Tests | {{COUNT}} |
| Passed | {{COUNT}} |
| Failed | {{COUNT}} |
| Duration | {{DURATION}} |
| Report | {{REFERENCE}} |

### 9.1 Integration Coverage

| Integration | Test Cases | Result |
|-------------|------------|--------|
| REST API | {{TEST_IDS}} | {{STATUS}} |
| Database | {{TEST_IDS}} | {{STATUS}} |
| Authentication | {{TEST_IDS}} | {{STATUS}} |
| External Services | {{TEST_IDS}} | {{STATUS}} |

### 9.2 Failed Integration Tests

| Test ID | Description | Failure | Related Issue |
|---------|-------------|---------|---------------|
| INT-{{NUMBER}} | {{DESCRIPTION}} | {{FAILURE}} | {{ISSUE}} |

## 10. End-to-End Testing Results

| Field | Result |
|-------|--------|
| Framework | {{FRAMEWORK}} |
| Browser | {{BROWSER}} |
| Planned Tests | {{COUNT}} |
| Passed | {{COUNT}} |
| Failed | {{COUNT}} |
| Duration | {{DURATION}} |
| Report | {{REFERENCE}} |

### 10.1 User Journey Results

| Journey | Test ID | Result | Evidence |
|---------|---------|--------|----------|
| {{JOURNEY}} | E2E-{{NUMBER}} | {{STATUS}} | {{REFERENCE}} |

### 10.2 Browser Compatibility

| Browser | Version | Passed | Failed | Status |
|---------|---------|--------|--------|--------|
| Chromium | {{VERSION}} | {{N}} | {{N}} | {{STATUS}} |
| Firefox | {{VERSION}} | {{N}} | {{N}} | {{STATUS}} |
| WebKit | {{VERSION}} | {{N}} | {{N}} | {{STATUS}} |

### 10.3 Failed End-to-End Tests

| Test ID | Description | Failure | Related Issue |
|---------|-------------|---------|---------------|
| E2E-{{NUMBER}} | {{DESCRIPTION}} | {{FAILURE}} | {{ISSUE}} |

## 11. Environment Testing Results

| Check | Expected Result | Actual Result | Status |
|-------|-----------------|---------------|--------|
| Environment Variables | Required variables available | {{RESULT}} | {{STATUS}} |
| Container Startup | Services start successfully | {{RESULT}} | {{STATUS}} |
| Database Connectivity | Connection established | {{RESULT}} | {{STATUS}} |
| Database Migrations | Expected migrations applied | {{RESULT}} | {{STATUS}} |
| Liveness Endpoint | Expected successful response | {{RESULT}} | {{STATUS}} |
| Readiness Endpoint | Required dependencies ready | {{RESULT}} | {{STATUS}} |
| Network Configuration | Expected connectivity | {{RESULT}} | {{STATUS}} |
| Environment Isolation | No unauthorized data access | {{RESULT}} | {{STATUS}} |

### 11.1 Environment Evidence

{{EVIDENCE_REFERENCE}}

## 12. Non-functional Testing Results

### 12.1 Performance

| Scenario | Metric | Target | Actual | Status |
|----------|--------|--------|--------|--------|
| {{SCENARIO}} | p95 latency | {{TARGET}} | {{ACTUAL}} | {{STATUS}} |
| {{SCENARIO}} | Throughput | {{TARGET}} | {{ACTUAL}} | {{STATUS}} |
| {{SCENARIO}} | Error rate | {{TARGET}} | {{ACTUAL}} | {{STATUS}} |

Workload and environment:

{{PERFORMANCE_TEST_CONFIGURATION}}

### 12.2 Security

| Control | Tool or Method | Result | Evidence |
|---------|----------------|--------|----------|
| Authentication | {{METHOD}} | {{STATUS}} | {{REFERENCE}} |
| Authorization | {{METHOD}} | {{STATUS}} | {{REFERENCE}} |
| Dependency Scanning | {{METHOD}} | {{STATUS}} | {{REFERENCE}} |
| Input Validation | {{METHOD}} | {{STATUS}} | {{REFERENCE}} |

### 12.3 Accessibility

| Criterion | Method | Result | Evidence |
|-----------|--------|--------|----------|
| Keyboard Navigation | Manual | {{STATUS}} | {{REFERENCE}} |
| Color Contrast | {{METHOD}} | {{STATUS}} | {{REFERENCE}} |
| Screen Reader Support | Manual | {{STATUS}} | {{REFERENCE}} |
| Automated Accessibility Checks | {{TOOL}} | {{STATUS}} | {{REFERENCE}} |

### 12.4 Other Quality Attributes

{{OTHER_RESULTS_OR_NA}}

## 13. Code Coverage Report

### 13.1 Overall Coverage

| Metric | Target | Actual | Status |
|--------|--------|--------|--------|
| Statements | {{TARGET}} | {{ACTUAL}} | {{STATUS}} |
| Branches | {{TARGET}} | {{ACTUAL}} | {{STATUS}} |
| Functions | {{TARGET}} | {{ACTUAL}} | {{STATUS}} |
| Lines | {{TARGET}} | {{ACTUAL}} | {{STATUS}} |

### 13.2 Coverage by Module

| Module | Statements | Branches | Functions | Lines |
|--------|------------|----------|-----------|-------|
| {{MODULE}} | {{PERCENTAGE}} | {{PERCENTAGE}} | {{PERCENTAGE}} | {{PERCENTAGE}} |

### 13.3 Coverage Trend

| Version | Statements | Branches | Functions | Lines |
|---------|------------|----------|-----------|-------|
| {{PREVIOUS_VERSION}} | {{N}} | {{N}} | {{N}} | {{N}} |
| {{CURRENT_VERSION}} | {{N}} | {{N}} | {{N}} | {{N}} |

### 13.4 Coverage Exclusions

| Exclusion | Justification |
|-----------|---------------|
| {{PATTERN}} | {{RATIONALE}} |

### 13.5 Coverage Artifacts

| Artifact | Reference |
|----------|-----------|
| HTML Report | {{URL_OR_PATH}} |
| LCOV Report | {{URL_OR_PATH}} |
| JSON Summary | {{URL_OR_PATH}} |

<!--
Calculate aggregate coverage from covered
and total code items, not a simple average
of module percentages.
-->

## 14. Defect Summary

### 14.1 Defects by Severity

| Severity | Identified | Resolved | Open |
|----------|------------|----------|------|
| Critical | {{N}} | {{N}} | {{N}} |
| High | {{N}} | {{N}} | {{N}} |
| Medium | {{N}} | {{N}} | {{N}} |
| Low | {{N}} | {{N}} | {{N}} |
| Total | {{N}} | {{N}} | {{N}} |

<!--
Define the reporting cohort.

Include existing defects affecting the release
in the residual risk assessment.
-->

### 14.2 Defect Catalog

| Defect ID | Description | Severity | Status | Issue |
|-----------|-------------|----------|--------|-------|
| BUG-{{NUMBER}} | {{DESCRIPTION}} | {{SEVERITY}} | {{STATUS}} | {{URL}} |

### 14.3 Blocking Defects

{{BLOCKING_DEFECTS_OR_NONE}}

### 14.4 Deferred Defects

| Defect | Reason | Accepted By | Target Resolution |
|--------|--------|-------------|-------------------|
| {{DEFECT_ID}} | {{REASON}} | {{OWNER}} | {{MILESTONE}} |

## 15. Retest and Regression Results

| Defect | Test ID | Retest Result | Regression Result |
|--------|---------|---------------|-------------------|
| BUG-{{NUMBER}} | {{TEST_ID}} | {{STATUS}} | {{STATUS}} |

### 15.1 Regression Assessment

{{REGRESSION_ASSESSMENT}}

## 16. Flaky Tests

| Test ID | Observed Behavior | Attempts | Related Issue |
|---------|-------------------|----------|---------------|
| {{TEST_ID}} | {{DESCRIPTION}} | {{COUNT}} | {{URL}} |

### 16.1 Flakiness Assessment

{{FLAKINESS_ASSESSMENT}}

### 16.2 Quarantined Tests

| Test | Reason | Owner | Resolution Target |
|------|--------|-------|-------------------|
| {{TEST_ID}} | {{REASON}} | {{OWNER}} | {{DATE}} |

## 17. Requirements Traceability

| Requirement | Related Tests | Coverage Status | Verification Status |
|-------------|---------------|-----------------|---------------------|
| FR-{{NUMBER}} | {{TEST_IDS}} | {{STATUS}} | {{STATUS}} |
| BR-{{NUMBER}} | {{TEST_IDS}} | {{STATUS}} | {{STATUS}} |
| NFR-{{NUMBER}} | {{TEST_IDS}} | {{STATUS}} | {{STATUS}} |

### 17.1 Unverified Requirements

| Requirement | Reason | Risk | Action |
|-------------|--------|------|--------|
| {{REQUIREMENT_ID}} | {{REASON}} | {{RISK}} | {{ACTION}} |

## 18. CI/CD Execution

### 18.1 Pipeline Results

| Job | Status | Duration | Reference |
|-----|--------|----------|-----------|
| Lint | {{STATUS}} | {{DURATION}} | {{URL}} |
| Type Check | {{STATUS}} | {{DURATION}} | {{URL}} |
| Unit Tests | {{STATUS}} | {{DURATION}} | {{URL}} |
| Integration Tests | {{STATUS}} | {{DURATION}} | {{URL}} |
| Coverage | {{STATUS}} | {{DURATION}} | {{URL}} |
| Build | {{STATUS}} | {{DURATION}} | {{URL}} |
| E2E Tests | {{STATUS}} | {{DURATION}} | {{URL}} |
| Environment Tests | {{STATUS}} | {{DURATION}} | {{URL}} |

### 18.2 Quality Gate Evaluation

| Quality Gate | Required Criterion | Actual Result | Status |
|--------------|--------------------|---------------|--------|
| Unit Tests | {{CRITERION}} | {{RESULT}} | {{STATUS}} |
| Integration Tests | {{CRITERION}} | {{RESULT}} | {{STATUS}} |
| E2E Tests | {{CRITERION}} | {{RESULT}} | {{STATUS}} |
| Code Coverage | {{CRITERION}} | {{RESULT}} | {{STATUS}} |
| Build | {{CRITERION}} | {{RESULT}} | {{STATUS}} |
| Security | {{CRITERION}} | {{RESULT}} | {{STATUS}} |
| Environment | {{CRITERION}} | {{RESULT}} | {{STATUS}} |

## 19. Test Evidence

| Evidence ID | Type | Description | Reference |
|-------------|------|-------------|-----------|
| EVD-001 | Test Report | {{DESCRIPTION}} | {{URL_OR_PATH}} |
| EVD-002 | Coverage | {{DESCRIPTION}} | {{URL_OR_PATH}} |
| EVD-003 | Screenshot | {{DESCRIPTION}} | {{URL_OR_PATH}} |
| EVD-004 | CI Logs | {{DESCRIPTION}} | {{URL_OR_PATH}} |

### 19.1 Evidence Retention

{{RETENTION_POLICY}}

<!--
CI artifact links may expire.

Retain essential release evidence according
to the project retention policy.

Sanitize logs, screenshots and traces
before publishing them.
-->

## 20. Exit Criteria Evaluation

| Criterion | Required | Result | Evidence |
|-----------|----------|--------|----------|
| Required tests executed | Yes | {{STATUS}} | {{REFERENCE}} |
| Critical tests passed | Yes | {{STATUS}} | {{REFERENCE}} |
| Coverage thresholds met | {{YES_NO}} | {{STATUS}} | {{REFERENCE}} |
| Regression tests passed | Yes | {{STATUS}} | {{REFERENCE}} |
| No unaccepted blocking defects | Yes | {{STATUS}} | {{REFERENCE}} |
| Environment validated | Yes | {{STATUS}} | {{REFERENCE}} |
| Evidence available | Yes | {{STATUS}} | {{REFERENCE}} |

## 21. Residual Risks

| Risk | Probability | Impact | Mitigation | Accepted By |
|------|-------------|--------|------------|-------------|
| {{RISK}} | {{LEVEL}} | {{LEVEL}} | {{ACTION}} | {{OWNER}} |

## 22. Release Readiness

### 22.1 Recommendation

**Decision:** {{GO_CONDITIONAL_GO_NO_GO_OR_PENDING}}

### 22.2 Justification

{{DECISION_JUSTIFICATION}}

### 22.3 Release Conditions

- {{CONDITION_OR_NA}}

### 22.4 Release Decision Workflow

```mermaid
flowchart TD
    Results["Review Test Results"]
    Gates{"Required Gates Passed?"}
    Risks{"Unacceptable Risks?"}
    Exceptions{"Approved Exceptions?"}
    Go["Go"]
    Conditional["Conditional Go"]
    NoGo["No-Go"]

    Results --> Gates
    Gates -->|Yes| Risks
    Gates -->|No| Exceptions
    Risks -->|No| Go
    Risks -->|Yes| NoGo
    Exceptions -->|Yes| Conditional
    Exceptions -->|No| NoGo
```

<!--
Only explicitly waivable gates may receive exceptions.

Non-waivable failures and unacceptable risks
must result in No-Go.
-->

## 23. Lessons Learned

### 23.1 What Worked Well

- {{POSITIVE_OBSERVATION}}

### 23.2 Improvement Opportunities

- {{IMPROVEMENT}}

### 23.3 Root Cause Analysis

{{ROOT_CAUSE_ANALYSIS_OR_NA}}

### 23.4 Improvement Actions

| Action | Priority | Owner | Related Issue |
|--------|----------|-------|---------------|
| {{ACTION}} | {{PRIORITY}} | {{OWNER}} | {{URL}} |

## 24. Approval

| Role | Name | Decision | Date |
|------|------|----------|------|
| Test Report Owner | {{NAME}} | Pending | {{DATE}} |
| Reviewer | {{NAME_OR_NA}} | Pending | {{DATE}} |
| Release Owner | {{NAME}} | Pending | {{DATE}} |

## 25. Test Report Review Checklist

- [ ] Application version is identified.
- [ ] Commit SHA is recorded.
- [ ] Execution environment is documented.
- [ ] Test counts are consistent.
- [ ] Metrics use documented formulas.
- [ ] Coverage results are supported by evidence.
- [ ] Failed tests are documented.
- [ ] Blocked and skipped tests are identified.
- [ ] Flaky tests are documented.
- [ ] Defects are traceable.
- [ ] Requirements are traceable.
- [ ] Quality gates are evaluated.
- [ ] Residual risks are documented.
- [ ] Release recommendation is justified.
- [ ] Evidence does not expose sensitive information.

## 26. References

- [ISTQB](https://www.istqb.org/)
- [Vitest Coverage](https://vitest.dev/guide/coverage)
- [Playwright Test Reporters](https://playwright.dev/docs/test-reporters)
- [GitHub Actions](https://docs.github.com/en/actions)

## 27. Engineering Standards

- [Unit Testing](https://github.com/devstudio-br/engineering-handbook/blob/main/docs/quality/unit-testing.md)
- [Integration Testing](https://github.com/devstudio-br/engineering-handbook/blob/main/docs/quality/integration-testing.md)
- [End-to-End Testing](https://github.com/devstudio-br/engineering-handbook/blob/main/docs/quality/e2e-testing.md)
- [Environment Testing](https://github.com/devstudio-br/engineering-handbook/blob/main/docs/quality/environment-testing.md)
- [Code Coverage](https://github.com/devstudio-br/engineering-handbook/blob/main/docs/quality/code-coverage.md)
- [Metrics](https://github.com/devstudio-br/engineering-handbook/blob/main/docs/project-management/metrics.md)
- [Definition of Done](https://github.com/devstudio-br/engineering-handbook/blob/main/docs/project-management/definition-of-done.md)
- [CI/CD](https://github.com/devstudio-br/engineering-handbook/blob/main/docs/devops/ci-cd.md)

---

**Dev Studio — Software Development & Engineering**

Founded by André Ventura · Since 2026