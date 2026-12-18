
# ADR-{{NUMBER}} — {{DECISION_TITLE}}

### `{Architecture Decision Record — Dev Studio}`

<!--
Use one ADR for each significant architectural decision.

Suggested filename:
ADR-001-select-database-technology.md

Keep accepted ADRs as historical records.
When a decision changes, create a new ADR and
mark the previous one as Superseded.
-->

## 1. Decision Information

| Field | Information |
|-------|-------------|
| ADR ID | ADR-{{NUMBER}} |
| Product | {{PRODUCT_NAME}} |
| Title | {{DECISION_TITLE}} |
| Status | Proposed |
| Date | {{YYYY-MM-DD}} |
| Author | {{AUTHOR}} |
| Decision Makers | {{DECISION_MAKERS}} |
| Reviewers | {{REVIEWERS_OR_NA}} |
| Related Issue | {{ISSUE_URL}} |
| Supersedes | {{ADR_ID_OR_NA}} |
| Superseded By | N/A |

## 2. Context

{{DECISION_CONTEXT}}

### Current Scenario

{{CURRENT_SCENARIO}}

### Identified Problem

{{PROBLEM_DESCRIPTION}}

### Why a Decision Is Required

{{DECISION_MOTIVATION}}

## 3. Decision Drivers

- {{BUSINESS_DRIVER}}
- {{TECHNICAL_DRIVER}}
- {{QUALITY_ATTRIBUTE}}
- {{SECURITY_DRIVER}}
- {{COST_CONSTRAINT}}
- {{MAINTAINABILITY_DRIVER}}

## 4. Related Requirements

| Requirement | Description | Impact |
|-------------|-------------|--------|
| FR-{{NUMBER}} | {{DESCRIPTION}} | {{IMPACT}} |
| NFR-{{NUMBER}} | {{DESCRIPTION}} | {{IMPACT}} |

## 5. Constraints

| Constraint | Description |
|------------|-------------|
| {{CONSTRAINT}} | {{DESCRIPTION}} |

## 6. Assumptions

- {{ASSUMPTION_01}}
- {{ASSUMPTION_02}}

## 7. Considered Alternatives

### Option A — {{OPTION_A}}

#### Description

{{OPTION_DESCRIPTION}}

#### Advantages

- {{ADVANTAGE_01}}
- {{ADVANTAGE_02}}

#### Disadvantages

- {{DISADVANTAGE_01}}
- {{DISADVANTAGE_02}}

#### Risks

- {{RISK}}

#### Estimated Cost

{{COST_OR_EFFORT}}

### Option B — {{OPTION_B}}

#### Description

{{OPTION_DESCRIPTION}}

#### Advantages

- {{ADVANTAGE_01}}
- {{ADVANTAGE_02}}

#### Disadvantages

- {{DISADVANTAGE_01}}
- {{DISADVANTAGE_02}}

#### Risks

- {{RISK}}

#### Estimated Cost

{{COST_OR_EFFORT}}

### Option C — {{OPTION_C}}

{{OPTION_DESCRIPTION}}

<!--
Remove unused options.
Include maintaining the current approach
when it is a reasonable alternative.
-->

## 8. Decision Matrix

<!--
Suggested scoring:
1 = Very Poor
2 = Poor
3 = Acceptable
4 = Good
5 = Excellent

Assign weights before evaluating alternatives.
Weights must total 100%.

Weighted score =
Sum of (criterion weight / 100 * option score).

Use evidence to support the scores.
The matrix supports judgment but does not replace it.
-->

| Criterion | Weight | Option A | Option B | Option C |
|-----------|--------|----------|----------|----------|
| Maintainability | 25% | TBD | TBD | TBD |
| Performance | 20% | TBD | TBD | TBD |
| Security | 20% | TBD | TBD | TBD |
| Implementation Effort | 15% | TBD | TBD | TBD |
| Scalability | 10% | TBD | TBD | TBD |
| Operational Cost | 10% | TBD | TBD | TBD |
| Total Weighted Score | 100% | TBD | TBD | TBD |

### Mandatory Constraints

| Constraint | Option A | Option B | Option C |
|------------|----------|----------|----------|
| {{CONSTRAINT}} | {{PASS_FAIL}} | {{PASS_FAIL}} | {{PASS_FAIL}} |

<!--
An option that fails a mandatory constraint
must not be selected solely because of its score.
-->

### Evaluation Evidence

- {{BENCHMARK_OR_REFERENCE}}
- {{PROOF_OF_CONCEPT}}
- {{TECHNICAL_DOCUMENTATION}}

## 9. Decision

### Selected Alternative

**{{SELECTED_OPTION}}**

### Decision Statement

We decided to adopt {{SELECTED_OPTION}}
because {{DECISION_RATIONALE}}.

### Justification

{{DETAILED_JUSTIFICATION}}

### Rejected Alternatives

| Alternative | Reason for Rejection |
|-------------|----------------------|
| {{OPTION}} | {{REASON}} |

## 10. Architectural Impact

### Frontend

{{FRONTEND_IMPACT_OR_NA}}

### Backend

{{BACKEND_IMPACT_OR_NA}}

### Database

{{DATABASE_IMPACT_OR_NA}}

### Infrastructure

{{INFRASTRUCTURE_IMPACT_OR_NA}}

### Security and Privacy

{{SECURITY_IMPACT_OR_NA}}

### Testing

{{TESTING_IMPACT_OR_NA}}

## 11. Consequences

### Positive Consequences

- {{POSITIVE_CONSEQUENCE_01}}
- {{POSITIVE_CONSEQUENCE_02}}

### Negative Consequences

- {{NEGATIVE_CONSEQUENCE_01}}
- {{NEGATIVE_CONSEQUENCE_02}}

### Trade-offs

{{TRADE_OFFS}}

### Technical Debt

{{TECHNICAL_DEBT_OR_NA}}

## 12. Risks and Mitigation

| Risk | Probability | Impact | Mitigation |
|------|-------------|--------|------------|
| {{RISK}} | {{PROBABILITY}} | {{IMPACT}} | {{MITIGATION}} |

## 13. Implementation Plan

- [ ] {{IMPLEMENTATION_STEP_01}}
- [ ] {{IMPLEMENTATION_STEP_02}}
- [ ] Update architectural documentation.
- [ ] Implement applicable automated tests.
- [ ] Validate the decision in the target environment.

## 14. Validation Criteria

| Criterion | Target | Verification Method |
|-----------|--------|---------------------|
| {{CRITERION}} | {{TARGET}} | {{METHOD}} |

## 15. Rollback or Migration Strategy

{{ROLLBACK_OR_MIGRATION_STRATEGY}}

<!--
Describe how the decision could be reversed
or replaced when technically feasible.
-->

## 16. Review Conditions

Reevaluate this decision when:

- {{REVIEW_TRIGGER_01}}
- {{REVIEW_TRIGGER_02}}
- Related requirements change significantly.
- Security or maintenance constraints change.
- Operational evidence invalidates key assumptions.

## 17. Related Resources

- Requirements: {{REQUIREMENTS_PATH}}
- Architecture: {{ARCHITECTURE_PATH}}
- Related ADRs: {{ADR_REFERENCES}}
- GitHub Issue: {{ISSUE_URL}}
- Pull Request: {{PR_URL}}
- Proof of Concept: {{POC_URL}}

## 18. References

- {{REFERENCE_01}}
- {{REFERENCE_02}}

## 19. Decision History

| Date | Status | Description |
|------|--------|-------------|
| {{YYYY-MM-DD}} | Proposed | Initial proposal |

### ADR Status Definitions

| Status | Description |
|--------|-------------|
| Proposed | Decision under evaluation |
| Accepted | Decision approved |
| Rejected | Proposed decision not accepted |
| Deprecated | Decision no longer recommended |
| Superseded | Decision replaced by another ADR |

## 20. Engineering Standards

- [Architecture Decision Records](https://github.com/devstudio-br/engineering-handbook/blob/main/docs/documentation/architecture-decision-records.md)
- [Clean Architecture](https://github.com/devstudio-br/engineering-handbook/blob/main/docs/architecture/clean-architecture.md)
- [SOLID Principles](https://github.com/devstudio-br/engineering-handbook/blob/main/docs/coding-standards/solid.md)

---

**Dev Studio — Software Development & Engineering**

Founded by André Ventura · Since 2026