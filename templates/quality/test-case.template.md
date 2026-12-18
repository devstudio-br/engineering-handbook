
# {{TEST_ID}} — {{TEST_CASE_TITLE}}

### `{Software Quality Assurance — Dev Studio}`

<!--
Replace all placeholders with actual project information.

Use this template for manual and automated test cases.

Supported test categories:
- Unit Testing
- Integration Testing
- End-to-End Testing
- Environment Testing
- Component Testing
- Accessibility Testing
- Performance Testing
- Security Testing
- User Acceptance Testing

Keep each test case focused on a clearly defined behavior.

Separate test specification from execution results.
Never fabricate execution evidence or test results.
Never include production credentials or personal data.
-->

## 1. Test Case Information

| Field | Information |
|-------|-------------|
| Product | {{PRODUCT_NAME}} |
| Test Case ID | {{TEST_ID}} |
| Title | {{TEST_CASE_TITLE}} |
| Version | {{DOCUMENT_VERSION}} |
| Module | {{MODULE_NAME}} |
| Feature | {{FEATURE_NAME}} |
| Test Level | {{TEST_LEVEL}} |
| Test Category | {{TEST_CATEGORY}} |
| Execution Type | Manual / Automated |
| Priority | {{PRIORITY}} |
| Risk Level | {{RISK_LEVEL}} |
| Author | {{AUTHOR}} |
| Reviewer | {{REVIEWER_OR_NA}} |
| Created At | {{YYYY-MM-DD}} |
| Last Updated | {{YYYY-MM-DD}} |
| Specification Status | Draft |

## 2. Revision History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 0.1.0 | {{YYYY-MM-DD}} | {{AUTHOR}} | Initial test case specification |

## 3. Test Objective

{{TEST_OBJECTIVE}}

### 3.1 Behavior Under Test

{{EXPECTED_SYSTEM_BEHAVIOR}}

### 3.2 Test Scope

#### In Scope

- {{IN_SCOPE_BEHAVIOR}}

#### Out of Scope

- {{OUT_OF_SCOPE_BEHAVIOR}}

## 4. Requirements Traceability

| Artifact | ID | Description | Reference |
|----------|----|-------------|-----------|
| Functional Requirement | FR-{{NUMBER}} | {{DESCRIPTION}} | {{PATH}} |
| Non-functional Requirement | NFR-{{NUMBER}} | {{DESCRIPTION}} | {{PATH}} |
| Business Rule | BR-{{NUMBER}} | {{DESCRIPTION}} | {{PATH}} |
| User Story | US-{{NUMBER}} | {{DESCRIPTION}} | {{PATH}} |
| Acceptance Criterion | AC-{{NUMBER}} | {{DESCRIPTION}} | {{PATH}} |
| GitHub Issue | #{{NUMBER}} | {{DESCRIPTION}} | {{URL}} |

<!--
Retain only applicable references.
Each test case should verify at least one
requirement, business rule or technical behavior.
-->

## 5. Test Classification

### 5.1 Test Level

{{UNIT_INTEGRATION_SYSTEM_OR_ACCEPTANCE}}

### 5.2 Test Category

{{FUNCTIONAL_OR_NON_FUNCTIONAL}}

### 5.3 Test Technique

- {{TEST_DESIGN_TECHNIQUE}}

<!--
Examples:
- Equivalence Partitioning
- Boundary Value Analysis
- Decision Table Testing
- State Transition Testing
- Error Guessing
- Statement Coverage
- Branch Coverage
-->

### 5.4 Test Priority

| Priority | Description |
|----------|-------------|
| Critical | Essential behavior or high business risk |
| High | Important functionality |
| Medium | Standard functionality |
| Low | Minor or low-risk behavior |

Selected priority: {{PRIORITY}}

## 6. Test Environment

| Field | Configuration |
|-------|---------------|
| Environment | {{ENVIRONMENT}} |
| Application Version | {{VERSION}} |
| Commit SHA | {{COMMIT_SHA}} |
| Operating System | {{OS_OR_NA}} |
| Browser | {{BROWSER_OR_NA}} |
| Runtime | {{RUNTIME_OR_NA}} |
| Database | {{DATABASE_OR_NA}} |
| Test Framework | {{FRAMEWORK_OR_NA}} |
| External Dependencies | {{DEPENDENCIES_OR_NA}} |
| Configuration Reference | {{REFERENCE}} |

## 7. Preconditions

- {{PRECONDITION_1}}
- {{PRECONDITION_2}}
- {{PRECONDITION_3}}

### 7.1 Required Permissions

{{REQUIRED_PERMISSIONS_OR_NA}}

### 7.2 Required System State

{{INITIAL_SYSTEM_STATE}}

### 7.3 Required Dependencies

{{DEPENDENCIES_OR_NA}}

## 8. Test Data

### 8.1 Input Data

| Field | Value | Data Type | Description |
|-------|-------|-----------|-------------|
| {{FIELD}} | {{VALUE}} | {{TYPE}} | {{DESCRIPTION}} |

### 8.2 Test Data Source

{{FIXTURE_FACTORY_SEED_OR_MANUAL_DATA}}

### 8.3 Data Isolation

{{DATA_ISOLATION_STRATEGY}}

### 8.4 Data Cleanup

{{CLEANUP_STRATEGY}}

<!--
Use synthetic or explicitly approved sanitized data.

Automated tests must not depend on production data.

Cleanup operations must be restricted to
authorized test environments.
-->

## 9. Test Scenario

### 9.1 Given / When / Then

```gherkin
Feature: {{FEATURE_NAME}}

  Scenario: {{SCENARIO_NAME}}
    Given {{INITIAL_CONTEXT}}
    And {{ADDITIONAL_PRECONDITION}}
    When {{ACTION}}
    Then {{EXPECTED_RESULT}}
    And {{ADDITIONAL_EXPECTATION}}
```

<!--
Gherkin is used to describe behavior.
It does not require adopting Cucumber.
-->

### 9.2 Test Procedure

| Step | Action | Input | Expected Result |
|------|--------|-------|-----------------|
| 1 | {{ACTION}} | {{INPUT}} | {{EXPECTED_RESULT}} |
| 2 | {{ACTION}} | {{INPUT}} | {{EXPECTED_RESULT}} |
| 3 | {{ACTION}} | {{INPUT}} | {{EXPECTED_RESULT}} |

### 9.3 Expected Final State

{{EXPECTED_FINAL_SYSTEM_STATE}}

### 9.4 Postconditions

- {{POSTCONDITION}}

## 10. Expected Results

| ID | Expected Behavior | Verification Method |
|----|-------------------|---------------------|
| EXP-001 | {{EXPECTED_BEHAVIOR}} | {{METHOD}} |
| EXP-002 | {{EXPECTED_BEHAVIOR}} | {{METHOD}} |

### 10.1 Success Criteria

- {{SUCCESS_CRITERION}}

### 10.2 Failure Criteria

- {{FAILURE_CRITERION}}

### 10.3 Expected Error Response

| Field | Expected Value |
|-------|----------------|
| HTTP Status | {{STATUS_OR_NA}} |
| Error Type | {{ERROR_TYPE_OR_NA}} |
| Error Message | {{MESSAGE_OR_NA}} |
| System State | {{EXPECTED_STATE}} |

## 11. Test Variations

<!--
Use separate test case IDs when variations
represent independently traceable scenarios.
-->

| Variation | Input Condition | Expected Behavior |
|-----------|-----------------|-------------------|
| Positive | Valid input | Operation succeeds |
| Negative | Invalid input | Operation is rejected |
| Boundary | Minimum allowed value | Expected boundary behavior |
| Boundary | Maximum allowed value | Expected boundary behavior |
| Exceptional | Dependency failure | Controlled error handling |

## 12. Automated Test Specification

### 12.1 Automation Information

| Field | Information |
|-------|-------------|
| Automation Status | Planned |
| Framework | {{FRAMEWORK}} |
| Test File | {{TEST_FILE_PATH}} |
| Test Suite | {{SUITE_NAME}} |
| Execution Command | {{COMMAND}} |
| CI Workflow | {{WORKFLOW_PATH}} |

### 12.2 Arrange / Act / Assert

| Phase | Responsibility |
|-------|----------------|
| Arrange | Prepare dependencies and test data |
| Act | Execute the behavior under test |
| Assert | Verify observable results |

### 12.3 Unit Test Example

<!--
Illustrative TypeScript example using Vitest.

Replace the sample behavior with the actual
domain entity, value object or use case.
-->

```typescript
import { describe, expect, it } from "vitest";

function validateName(name: string): string {
  const normalizedName = name.trim();

  if (normalizedName.length === 0) {
    throw new Error("Name is required");
  }

  return normalizedName;
}

describe("validateName", () => {
  it("should return a normalized valid name", () => {
    // Arrange
    const input = "  Example  ";

    // Act
    const result = validateName(input);

    // Assert
    expect(result).toBe("Example");
  });

  it("should reject an empty name", () => {
    // Arrange
    const input = "   ";

    // Act and Assert
    expect(() => validateName(input))
      .toThrow("Name is required");
  });
});
```

### 12.4 Test Doubles

| Dependency | Test Double | Purpose |
|------------|-------------|---------|
| {{DEPENDENCY}} | {{TYPE}} | {{PURPOSE}} |

<!--
Possible test doubles:
- Dummy
- Stub
- Fake
- Spy
- Mock

Use real dependencies when the purpose
is to verify integration behavior.
-->

### 12.5 Automation Assertions

- {{ASSERTION}}

## 13. Execution Record

<!--
Complete only after executing the test.

Keep execution history or link to the
corresponding test report and CI artifacts.
-->

| Field | Result |
|-------|--------|
| Execution ID | RUN-{{NUMBER}} |
| Execution Date | {{YYYY-MM-DD}} |
| Executed By | {{EXECUTOR}} |
| Application Version | {{VERSION}} |
| Commit SHA | {{COMMIT_SHA}} |
| Environment | {{ENVIRONMENT}} |
| Duration | {{DURATION}} |
| Execution Status | Not Executed |

### 13.1 Execution Results

| Step | Expected Result | Actual Result | Status |
|------|-----------------|---------------|--------|
| 1 | {{EXPECTED}} | {{ACTUAL}} | Not Executed |
| 2 | {{EXPECTED}} | {{ACTUAL}} | Not Executed |

### 13.2 Execution Status Definitions

| Status | Meaning |
|--------|---------|
| Passed | All required assertions were satisfied |
| Failed | One or more assertions were not satisfied |
| Blocked | Execution could not be completed |
| Skipped | Execution was intentionally omitted |
| Not Executed | Execution has not occurred |

## 14. Test Evidence

| Evidence ID | Type | Description | Reference |
|-------------|------|-------------|-----------|
| EVD-001 | {{TYPE}} | {{DESCRIPTION}} | {{PATH_OR_URL}} |

<!--
Evidence may include:
- Screenshots
- Test runner output
- CI execution logs
- Playwright traces
- API responses
- Coverage reports
- Database verification results

Remove secrets and personal data from evidence.
-->

## 15. Defect Tracking

| Defect ID | Description | Severity | Status | Issue |
|-----------|-------------|----------|--------|-------|
| BUG-{{NUMBER}} | {{DESCRIPTION}} | {{SEVERITY}} | {{STATUS}} | {{URL}} |

## 16. Retest and Regression

| Execution | Date | Version | Result | Evidence |
|-----------|------|---------|--------|----------|
| {{RUN_ID}} | {{DATE}} | {{VERSION}} | {{RESULT}} | {{REFERENCE}} |

### 16.1 Regression Scope

{{REGRESSION_SCOPE}}

### 16.2 Related Test Cases

| Test ID | Relationship | Reference |
|---------|--------------|-----------|
| {{TEST_ID}} | {{RELATIONSHIP}} | {{PATH}} |

## 17. Test Case Review Checklist

- [ ] Test objective is clearly defined.
- [ ] Requirements are traceable.
- [ ] Test level and category are identified.
- [ ] Preconditions are documented.
- [ ] Test data is reproducible.
- [ ] Expected results are measurable.
- [ ] Positive and negative scenarios are evaluated.
- [ ] Boundary conditions are considered.
- [ ] Test environment is identified.
- [ ] Automated implementation is linked when applicable.
- [ ] Test execution status is accurate.
- [ ] Execution evidence is available when applicable.
- [ ] Related defects are documented.
- [ ] Sensitive information is excluded.

## 18. References

- [ISTQB](https://www.istqb.org/)
- [Vitest](https://vitest.dev/)
- [Playwright](https://playwright.dev/)
- [Gherkin Reference](https://cucumber.io/docs/gherkin/reference/)

## 19. Engineering Standards

- [Unit Testing](https://github.com/devstudio-br/engineering-handbook/blob/main/docs/quality/unit-testing.md)
- [Integration Testing](https://github.com/devstudio-br/engineering-handbook/blob/main/docs/quality/integration-testing.md)
- [End-to-End Testing](https://github.com/devstudio-br/engineering-handbook/blob/main/docs/quality/e2e-testing.md)
- [Environment Testing](https://github.com/devstudio-br/engineering-handbook/blob/main/docs/quality/environment-testing.md)
- [Code Coverage](https://github.com/devstudio-br/engineering-handbook/blob/main/docs/quality/code-coverage.md)
- [Definition of Done](https://github.com/devstudio-br/engineering-handbook/blob/main/docs/project-management/definition-of-done.md)

---

**Dev Studio — Software Development & Engineering**

Founded by André Ventura · Since 2026