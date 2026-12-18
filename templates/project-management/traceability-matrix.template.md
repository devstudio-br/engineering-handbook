
# {{PRODUCT_NAME}} — Requirements Traceability Matrix

### `{Product Management — Dev Studio}`

## 1. Document Information

| Field | Information |
|-------|-------------|
| Product | {{PRODUCT_NAME}} |
| Version | {{DOCUMENT_VERSION}} |
| Requirements Baseline | {{BASELINE_VERSION}} |
| Author | {{AUTHOR}} |
| Last Updated | {{YYYY-MM-DD}} |
| Status | Draft |

## 2. Objective

This document establishes traceability between
business objectives, requirements, user stories,
implementation artifacts and verification evidence.

## 3. Identifier Conventions

| Prefix | Description |
|--------|-------------|
| BREQ | Business Requirement |
| FR | Functional Requirement |
| NFR | Non-functional Requirement |
| BR | Business Rule |
| EPIC | Epic |
| US | User Story |
| UC | Use Case |
| ADR | Architecture Decision Record |
| UNIT | Unit Test |
| INT | Integration Test |
| E2E | End-to-End Test |
| ENV | Environment Test |

## 4. Business Requirements Traceability

| Business Requirement | Objective | Functional Requirements | Epic |
|----------------------|-----------|-------------------------|------|
| BREQ-{{NUMBER}} | {{OBJECTIVE}} | FR-{{NUMBER}} | EPIC-{{NUMBER}} |

## 5. Functional Requirements Traceability

| Requirement | Description | Business Rules | User Story | Issue | Status |
|-------------|-------------|----------------|------------|-------|--------|
| FR-{{NUMBER}} | {{DESCRIPTION}} | BR-{{NUMBER}} | US-{{NUMBER}} | {{ISSUE}} | Draft |

## 6. Non-functional Requirements Traceability

| Requirement | Category | Acceptance Criteria | Validation Method | Status |
|-------------|----------|---------------------|-------------------|--------|
| NFR-{{NUMBER}} | {{CATEGORY}} | {{CRITERIA}} | {{METHOD}} | Draft |

## 7. Business Rules Traceability

| Business Rule | Description | Related Requirement | Test Case |
|---------------|-------------|---------------------|-----------|
| BR-{{NUMBER}} | {{DESCRIPTION}} | FR-{{NUMBER}} | UNIT-{{NUMBER}} |

## 8. Implementation Traceability

| Requirement | User Story | GitHub Issue | Pull Request | Release |
|-------------|------------|--------------|--------------|---------|
| FR-{{NUMBER}} | US-{{NUMBER}} | {{ISSUE_URL}} | {{PR_URL}} | {{VERSION}} |

## 9. Test Traceability

| Requirement | Acceptance Criterion | Test ID | Test Type | Result | Evidence |
|-------------|----------------------|---------|-----------|--------|----------|
| FR-{{NUMBER}} | AC-01 | UNIT-{{NUMBER}} | Unit | Not Run | {{EVIDENCE}} |
| FR-{{NUMBER}} | AC-02 | INT-{{NUMBER}} | Integration | Not Run | {{EVIDENCE}} |
| NFR-{{NUMBER}} | {{CRITERION}} | ENV-{{NUMBER}} | Environment | Not Run | {{EVIDENCE}} |

## 10. Architecture Traceability

| Requirement | Component | ADR | Diagram |
|-------------|-----------|-----|---------|
| FR-{{NUMBER}} | {{COMPONENT}} | ADR-{{NUMBER}} | {{DIAGRAM_PATH}} |

## 11. Requirements Status

| Status | Description |
|--------|-------------|
| Draft | Requirement under preparation. |
| Under Review | Requirement being evaluated. |
| Approved | Requirement accepted into scope. |
| Implemented | Implementation completed. |
| Verified | Required verification completed successfully. |
| Deferred | Requirement postponed. |
| Rejected | Requirement rejected. |
| Deprecated | Requirement no longer recommended or active. |

## 12. Test Execution Status

| Status | Description |
|--------|-------------|
| Not Run | Test has not been executed. |
| Passed | Expected result achieved. |
| Failed | Expected result not achieved. |
| Blocked | Execution prevented by a dependency. |
| Skipped | Execution intentionally omitted. |

## 13. Traceability Summary

| Indicator | Value |
|-----------|-------|
| Requirements in Scope | {{TOTAL_REQUIREMENTS}} |
| Approved Requirements | {{APPROVED_REQUIREMENTS}} |
| Implemented Requirements | {{IMPLEMENTED_REQUIREMENTS}} |
| Verified Requirements | {{VERIFIED_REQUIREMENTS}} |
| Requirements with Test Cases | {{REQUIREMENTS_WITH_TESTS}} |
| Requirements without Test Cases | {{REQUIREMENTS_WITHOUT_TESTS}} |

## 14. Traceability Metrics

### Requirements Test Coverage

```text
Requirements with linked test cases
----------------------------------- x 100
Total requirements in scope
```

### Requirements Verification Rate

```text
Verified requirements
---------------------------- x 100
Total requirements in scope
```

<!--
Count unique requirement identifiers.
Use the same requirements baseline for both metrics.
Exclude out-of-scope requirements.
Use N/A when the denominator is zero.

Requirements coverage is not source code coverage.
A linked test does not mean a requirement is verified.
-->

## 15. Traceability Gaps

| Requirement | Identified Gap | Impact | Action | Owner |
|-------------|----------------|--------|--------|-------|
| {{REQUIREMENT_ID}} | {{GAP}} | {{IMPACT}} | {{ACTION}} | {{OWNER}} |

## 16. Requirements Change History

| Requirement | Date | Change | Reason | Impact | Issue |
|-------------|------|--------|--------|--------|-------|
| {{REQUIREMENT_ID}} | {{YYYY-MM-DD}} | {{CHANGE}} | {{REASON}} | {{IMPACT}} | {{ISSUE}} |

## 17. Validation Checklist

- [ ] Requirements have unique identifiers.
- [ ] Requirements are linked to business objectives.
- [ ] Related user stories identified.
- [ ] Implementation artifacts linked.
- [ ] Verification methods defined.
- [ ] Test results recorded accurately.
- [ ] Verification evidence available.
- [ ] Traceability gaps identified.
- [ ] Requirements baseline updated.
- [ ] Matrix reviewed.

## 18. Engineering Standards

- [Requirements Engineering](https://github.com/devstudio-br/engineering-handbook/blob/main/docs/documentation/requirements.md)
- [User Stories](https://github.com/devstudio-br/engineering-handbook/blob/main/docs/project-management/user-stories.md)
- [Metrics](https://github.com/devstudio-br/engineering-handbook/blob/main/docs/project-management/metrics.md)
- [Code Coverage](https://github.com/devstudio-br/engineering-handbook/blob/main/docs/quality/code-coverage.md)

---

**Dev Studio — Software Development & Engineering**

Founded by André Ventura · Since 2026