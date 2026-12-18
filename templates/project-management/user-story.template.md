
# {{STORY_ID}} — {{STORY_TITLE}}

### `{Product Management — Dev Studio}`

## 1. Story Information

| Field | Information |
|-------|-------------|
| Story ID | US-{{NUMBER}} |
| Product | {{PRODUCT_NAME}} |
| Epic | EPIC-{{NUMBER}} |
| Priority | {{P0_P1_P2_P3}} |
| MoSCoW | {{MOSCOW_CATEGORY}} |
| Story Points | TBD |
| Sprint | {{SPRINT_ID}} |
| Status | Backlog |
| Assignee | {{ASSIGNEE}} |
| GitHub Issue | {{ISSUE_URL}} |
| Target Release | {{VERSION}} |

## 2. User Story

As a **{{USER_ROLE}}**,

I want **{{DESIRED_FUNCTIONALITY}}**,

so that **{{EXPECTED_BENEFIT}}**.

## 3. Context

{{STORY_CONTEXT}}

## 4. Business Value

{{BUSINESS_VALUE}}

## 5. Related Requirements

| ID | Type | Description |
|----|------|-------------|
| FR-{{NUMBER}} | Functional | {{DESCRIPTION}} |
| NFR-{{NUMBER}} | Non-functional | {{DESCRIPTION}} |

## 6. Business Rules

| ID | Rule |
|----|------|
| BR-{{NUMBER}} | {{BUSINESS_RULE}} |

## 7. Preconditions

- {{PRECONDITION_01}}
- {{PRECONDITION_02}}

## 8. Acceptance Criteria

- [ ] AC-01 — {{ACCEPTANCE_CRITERION}}
- [ ] AC-02 — {{ACCEPTANCE_CRITERION}}
- [ ] AC-03 — {{ACCEPTANCE_CRITERION}}

## 9. Acceptance Scenarios

```gherkin
Feature: {{FEATURE_NAME}}

  Scenario: Successful operation

    Given {{INITIAL_CONTEXT}}
    When {{USER_ACTION}}
    Then {{EXPECTED_RESULT}}

  Scenario: Invalid input

    Given {{INITIAL_CONTEXT}}
    When {{INVALID_ACTION}}
    Then {{EXPECTED_ERROR_BEHAVIOR}}

  Scenario: Alternative behavior

    Given {{ALTERNATIVE_CONTEXT}}
    When {{USER_ACTION}}
    Then {{ALTERNATIVE_RESULT}}
```

## 10. UI/UX Requirements

### Interface Behavior

{{INTERFACE_BEHAVIOR}}

### Loading State

{{LOADING_BEHAVIOR}}

### Empty State

{{EMPTY_STATE_BEHAVIOR}}

### Error State

{{ERROR_BEHAVIOR}}

### Accessibility

- {{ACCESSIBILITY_REQUIREMENT}}

### Design References

- Prototype: {{PROTOTYPE_URL}}
- Screenshots: {{SCREENSHOT_PATH}}

## 11. Technical Notes

### Frontend

{{FRONTEND_NOTES}}

### Backend

{{BACKEND_NOTES}}

### Database

{{DATABASE_NOTES}}

### API Contracts

| Method | Endpoint | Purpose |
|--------|----------|---------|
| {{METHOD}} | {{ENDPOINT}} | {{PURPOSE}} |

<!--
Technical notes are optional during discovery.
Avoid imposing unnecessary implementation details.
-->

## 12. Implementation Tasks

- [ ] Analyze requirements.
- [ ] Define implementation approach.
- [ ] {{IMPLEMENTATION_TASK}}
- [ ] Implement required validations.
- [ ] Implement applicable automated tests.
- [ ] Update documentation.
- [ ] Review implementation.

## 13. Test Scenarios

| Test ID | Acceptance Criterion | Type | Expected Result |
|---------|----------------------|------|-----------------|
| UNIT-{{NUMBER}} | AC-01 | Unit | {{EXPECTED_RESULT}} |
| INT-{{NUMBER}} | AC-02 | Integration | {{EXPECTED_RESULT}} |
| E2E-{{NUMBER}} | AC-03 | End-to-End | {{EXPECTED_RESULT}} |

<!--
Select test levels according to risk and behavior.
Not every story requires every test category.
-->

## 14. Dependencies

- {{DEPENDENCY_01}}
- {{DEPENDENCY_02}}

## 15. Out of Scope

- {{OUT_OF_SCOPE_ITEM}}

## 16. INVEST Checklist

- [ ] Independent.
- [ ] Negotiable.
- [ ] Valuable.
- [ ] Estimable.
- [ ] Small.
- [ ] Testable.

## 17. Definition of Ready

- [ ] User need clearly defined.
- [ ] Business value identified.
- [ ] Acceptance criteria defined.
- [ ] Business rules identified.
- [ ] Dependencies evaluated.
- [ ] Story estimated.
- [ ] Story appropriately sized.

## 18. Definition of Done

- [ ] Acceptance criteria satisfied.
- [ ] Implementation completed.
- [ ] Code reviewed.
- [ ] Applicable automated tests passed.
- [ ] CI checks passed.
- [ ] Documentation updated.
- [ ] Pull Request linked.
- [ ] Requirement traceability updated.

## 19. Related Resources

- Epic: {{EPIC_URL}}
- Pull Request: {{PULL_REQUEST_URL}}
- Requirements: {{REQUIREMENTS_PATH}}
- Test Evidence: {{TEST_EVIDENCE_URL}}
- Related ADRs: {{ADR_REFERENCES}}

## 20. Engineering Standards

- [User Stories](https://github.com/devstudio-br/engineering-handbook/blob/main/docs/project-management/user-stories.md)
- [Requirements Engineering](https://github.com/devstudio-br/engineering-handbook/blob/main/docs/documentation/requirements.md)
- [Definition of Ready](https://github.com/devstudio-br/engineering-handbook/blob/main/docs/project-management/definition-of-ready.md)
- [Definition of Done](https://github.com/devstudio-br/engineering-handbook/blob/main/docs/project-management/definition-of-done.md)

---

**Dev Studio — Software Development & Engineering**

Founded by André Ventura · Since 2026