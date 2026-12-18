
# {{PRODUCT_NAME}} — Software Requirements Specification

### `{Requirements Engineering — Dev Studio}`

<!--
This template is inspired by ISO/IEC/IEEE 29148.

Replace placeholders with validated requirements.
Use unique and stable requirement identifiers.
Requirements must be clear, necessary, feasible,
consistent, traceable and verifiable.

Use "shall" for mandatory requirements.
Avoid ambiguous expressions such as fast,
user-friendly or secure without measurable criteria.
-->

## 1. Document Information

| Field | Information |
|-------|-------------|
| Product | {{PRODUCT_NAME}} |
| Document | Software Requirements Specification |
| Document ID | SRS-{{NUMBER}} |
| Version | {{DOCUMENT_VERSION}} |
| Author | {{AUTHOR}} |
| Reviewer | {{REVIEWER_OR_NA}} |
| Created At | {{YYYY-MM-DD}} |
| Last Updated | {{YYYY-MM-DD}} |
| Status | Draft |

## 2. Revision History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 0.1.0 | {{YYYY-MM-DD}} | {{AUTHOR}} | Initial draft |

## 3. Introduction

### 3.1 Purpose

{{DOCUMENT_PURPOSE}}

### 3.2 Scope

{{SYSTEM_SCOPE}}

### 3.3 Intended Audience

- Product Owner
- Requirements Analysts
- Software Developers
- Quality Assurance
- Stakeholders

### 3.4 Definitions and Acronyms

| Term | Definition |
|------|------------|
| SRS | Software Requirements Specification |
| FR | Functional Requirement |
| NFR | Non-functional Requirement |
| BR | Business Rule |
| BREQ | Business Requirement |
| MVP | Minimum Viable Product |
| {{TERM}} | {{DEFINITION}} |

### 3.5 References

- Product Vision: {{PRODUCT_VISION_PATH}}
- Engineering Handbook: {{HANDBOOK_URL}}
- Related Documents: {{DOCUMENT_REFERENCES}}

## 4. Overall Description

### 4.1 Product Perspective

{{PRODUCT_PERSPECTIVE}}

### 4.2 Product Functions

- {{PRODUCT_FUNCTION_01}}
- {{PRODUCT_FUNCTION_02}}
- {{PRODUCT_FUNCTION_03}}

### 4.3 User Classes

| User Class | Description | Responsibilities |
|------------|-------------|------------------|
| {{USER_CLASS}} | {{DESCRIPTION}} | {{RESPONSIBILITIES}} |

### 4.4 Operating Environment

| Component | Environment |
|-----------|-------------|
| Client | {{CLIENT_ENVIRONMENT}} |
| Server | {{SERVER_ENVIRONMENT}} |
| Database | {{DATABASE_ENVIRONMENT}} |
| Browser | {{SUPPORTED_BROWSERS}} |
| Mobile | {{SUPPORTED_PLATFORMS_OR_NA}} |

### 4.5 Assumptions

| ID | Assumption | Validation Status |
|----|------------|-------------------|
| ASM-001 | {{ASSUMPTION}} | Pending |

### 4.6 Constraints

| ID | Category | Description |
|----|----------|-------------|
| CON-001 | Technical | {{CONSTRAINT}} |
| CON-002 | Business | {{CONSTRAINT}} |
| CON-003 | Regulatory | {{CONSTRAINT}} |

### 4.7 Dependencies

| Dependency | Purpose | Impact |
|------------|---------|--------|
| {{DEPENDENCY}} | {{PURPOSE}} | {{IMPACT}} |

## 5. Stakeholders

| Stakeholder | Role | Needs | Responsibility |
|-------------|------|-------|----------------|
| {{STAKEHOLDER}} | {{ROLE}} | {{NEEDS}} | {{RESPONSIBILITY}} |

## 6. Requirements Elicitation

### 6.1 Elicitation Techniques

- {{INTERVIEWS_OR_RESEARCH}}
- {{PROCESS_ANALYSIS}}
- {{PROTOTYPING}}
- {{DOCUMENT_ANALYSIS}}

### 6.2 Information Sources

| Source | Date | Findings | Evidence |
|--------|------|----------|----------|
| {{SOURCE}} | {{DATE}} | {{FINDINGS}} | {{EVIDENCE}} |

### 6.3 Identified Needs

| ID | Stakeholder | Need | Priority |
|----|-------------|------|----------|
| NEED-001 | {{STAKEHOLDER}} | {{NEED}} | {{PRIORITY}} |

## 7. Business Requirements

### 7.1 Business Requirements Catalog

| ID | Title | Priority | Status |
|----|-------|----------|--------|
| BREQ-001 | {{TITLE}} | Must Have | Draft |

### BREQ-001 — {{BUSINESS_REQUIREMENT_TITLE}}

| Field | Description |
|-------|-------------|
| Description | {{BUSINESS_REQUIREMENT}} |
| Business Objective | {{OBJECTIVE}} |
| Source | {{STAKEHOLDER_OR_SOURCE}} |
| Rationale | {{RATIONALE}} |
| Priority | {{PRIORITY}} |
| Success Indicator | {{INDICATOR}} |
| Related Features | {{FEATURE_IDS}} |
| Status | Draft |

## 8. Functional Requirements

### 8.1 Functional Requirements Catalog

| ID | Module | Title | Priority | Status |
|----|--------|-------|----------|--------|
| FR-001 | {{MODULE}} | {{TITLE}} | Must Have | Draft |
| FR-002 | {{MODULE}} | {{TITLE}} | Should Have | Draft |

### FR-001 — {{FUNCTIONAL_REQUIREMENT_TITLE}}

| Field | Description |
|-------|-------------|
| Module | {{MODULE}} |
| Description | The system shall {{SYSTEM_BEHAVIOR}}. |
| Rationale | {{RATIONALE}} |
| Actor | {{ACTOR}} |
| Source | {{SOURCE}} |
| Priority | {{PRIORITY}} |
| Related Business Requirement | BREQ-{{NUMBER}} |
| Related Business Rules | BR-{{NUMBER}} |
| Related User Story | US-{{NUMBER}} |
| Status | Draft |

#### Preconditions

- {{PRECONDITION}}

#### Inputs

| Input | Type | Required | Validation |
|-------|------|----------|------------|
| {{INPUT}} | {{TYPE}} | Yes | {{VALIDATION}} |

#### Main Flow

1. {{ACTOR_ACTION}}
2. {{SYSTEM_PROCESS}}
3. {{SYSTEM_RESPONSE}}

#### Alternative Flow

1. {{ALTERNATIVE_CONDITION}}
2. {{EXPECTED_BEHAVIOR}}

#### Exception Flow

1. {{ERROR_CONDITION}}
2. {{ERROR_RESPONSE}}

#### Outputs

- {{EXPECTED_OUTPUT}}

#### Postconditions

- {{POSTCONDITION}}

#### Acceptance Criteria

- [ ] FR-001-AC-01 — {{ACCEPTANCE_CRITERION}}
- [ ] FR-001-AC-02 — {{ACCEPTANCE_CRITERION}}

#### Verification

| Method | Test ID | Expected Result |
|--------|---------|-----------------|
| Test | {{TEST_ID}} | {{EXPECTED_RESULT}} |

<!--
Duplicate this specification for each functional requirement.
Keep identifiers unique and stable.
-->

## 9. Non-functional Requirements

### 9.1 Non-functional Requirements Catalog

| ID | Category | Title | Priority | Status |
|----|----------|-------|----------|--------|
| NFR-001 | Performance | {{TITLE}} | Must Have | Draft |
| NFR-002 | Security | {{TITLE}} | Must Have | Draft |
| NFR-003 | Accessibility | {{TITLE}} | Must Have | Draft |

### NFR-001 — {{NON_FUNCTIONAL_REQUIREMENT_TITLE}}

| Field | Description |
|-------|-------------|
| Category | {{QUALITY_ATTRIBUTE}} |
| Description | The system shall {{MEASURABLE_BEHAVIOR}}. |
| Rationale | {{RATIONALE}} |
| Metric | {{METRIC}} |
| Target | {{TARGET}} |
| Measurement Conditions | {{CONDITIONS}} |
| Verification Method | {{METHOD}} |
| Related Requirements | {{REQUIREMENT_IDS}} |
| Priority | {{PRIORITY}} |
| Status | Draft |

### 9.2 Performance

| ID | Metric | Target | Measurement Conditions |
|----|--------|--------|------------------------|
| NFR-{{NUMBER}} | Response time | {{P95_TARGET}} | {{LOAD_PROFILE}} |
| NFR-{{NUMBER}} | Throughput | {{REQUESTS_PER_SECOND}} | {{CONDITIONS}} |

### 9.3 Security

| ID | Requirement | Verification |
|----|-------------|--------------|
| NFR-{{NUMBER}} | {{AUTHENTICATION_REQUIREMENT}} | {{METHOD}} |
| NFR-{{NUMBER}} | {{AUTHORIZATION_REQUIREMENT}} | {{METHOD}} |
| NFR-{{NUMBER}} | {{DATA_PROTECTION_REQUIREMENT}} | {{METHOD}} |

### 9.4 Usability

| ID | Requirement | Success Criteria |
|----|-------------|------------------|
| NFR-{{NUMBER}} | {{USABILITY_REQUIREMENT}} | {{CRITERIA}} |

### 9.5 Accessibility

| ID | Requirement | Verification |
|----|-------------|--------------|
| NFR-{{NUMBER}} | {{ACCESSIBILITY_REQUIREMENT}} | {{METHOD}} |

### 9.6 Reliability and Availability

| ID | Requirement | Target |
|----|-------------|--------|
| NFR-{{NUMBER}} | Availability | {{AVAILABILITY_TARGET}} |
| NFR-{{NUMBER}} | Recovery Time Objective | {{RTO}} |
| NFR-{{NUMBER}} | Recovery Point Objective | {{RPO}} |

### 9.7 Maintainability

| ID | Requirement | Verification |
|----|-------------|--------------|
| NFR-{{NUMBER}} | {{MAINTAINABILITY_REQUIREMENT}} | {{METHOD}} |

### 9.8 Compatibility and Portability

| ID | Requirement | Supported Environment |
|----|-------------|-----------------------|
| NFR-{{NUMBER}} | {{REQUIREMENT}} | {{ENVIRONMENT}} |

### 9.9 Observability

| ID | Requirement | Verification |
|----|-------------|--------------|
| NFR-{{NUMBER}} | {{LOGGING_REQUIREMENT}} | {{METHOD}} |
| NFR-{{NUMBER}} | {{MONITORING_REQUIREMENT}} | {{METHOD}} |

### 9.10 Privacy and Data Protection

| ID | Requirement | Verification |
|----|-------------|--------------|
| NFR-{{NUMBER}} | {{PRIVACY_REQUIREMENT}} | {{METHOD}} |
| NFR-{{NUMBER}} | {{DATA_RETENTION_REQUIREMENT}} | {{METHOD}} |

<!--
Evaluate applicable privacy legislation,
including LGPD when relevant.

The tables above are category-specific indexes.
Reuse requirement IDs from the main catalog.
Do not create duplicate requirements.
-->

## 10. Business Rules

### 10.1 Business Rules Catalog

| ID | Title | Related Requirement | Status |
|----|-------|---------------------|--------|
| BR-001 | {{TITLE}} | FR-{{NUMBER}} | Draft |

### BR-001 — {{BUSINESS_RULE_TITLE}}

| Field | Description |
|-------|-------------|
| Rule | {{BUSINESS_RULE}} |
| Rationale | {{RATIONALE}} |
| Source | {{SOURCE}} |
| Related Requirements | FR-{{NUMBER}} |
| Exceptions | {{EXCEPTIONS_OR_NA}} |
| Validation Method | {{METHOD}} |
| Status | Draft |

## 11. External Interface Requirements

### 11.1 User Interfaces

| Interface | Purpose | Prototype |
|-----------|---------|-----------|
| {{INTERFACE}} | {{PURPOSE}} | {{PROTOTYPE_URL}} |

### 11.2 Software Interfaces

| System | Integration | Protocol |
|--------|-------------|----------|
| {{EXTERNAL_SYSTEM}} | {{PURPOSE}} | {{PROTOCOL}} |

### 11.3 Hardware Interfaces

{{HARDWARE_REQUIREMENTS_OR_NA}}

### 11.4 Communication Interfaces

{{COMMUNICATION_REQUIREMENTS}}

## 12. Data Requirements

### 12.1 Data Entities

| Entity | Description | Classification |
|--------|-------------|----------------|
| {{ENTITY}} | {{DESCRIPTION}} | {{CLASSIFICATION}} |

### 12.2 Data Validation

| Field | Rule | Expected Behavior |
|-------|------|-------------------|
| {{FIELD}} | {{VALIDATION_RULE}} | {{BEHAVIOR}} |

### 12.3 Data Retention

| Data Category | Retention Period | Disposal Method |
|---------------|------------------|-----------------|
| {{CATEGORY}} | {{PERIOD}} | {{METHOD}} |

### 12.4 Data Integrity

- {{INTEGRITY_REQUIREMENT}}

### 12.5 Database Documentation

[Database Design]({{DATABASE_DESIGN_PATH}})

## 13. Use Cases

### 13.1 Actors

| Actor | Description |
|-------|-------------|
| {{ACTOR}} | {{DESCRIPTION}} |

### 13.2 Use Case Catalog

| ID | Use Case | Actor | Related Requirements |
|----|----------|-------|----------------------|
| UC-001 | {{USE_CASE}} | {{ACTOR}} | FR-{{NUMBER}} |

### UC-001 — {{USE_CASE_TITLE}}

| Field | Description |
|-------|-------------|
| Primary Actor | {{ACTOR}} |
| Objective | {{OBJECTIVE}} |
| Trigger | {{TRIGGER}} |
| Preconditions | {{PRECONDITIONS}} |
| Postconditions | {{POSTCONDITIONS}} |

#### Main Flow

1. {{ACTOR_ACTION}}
2. {{SYSTEM_RESPONSE}}

#### Alternative Flows

- {{ALTERNATIVE_FLOW}}

#### Exception Flows

- {{EXCEPTION_FLOW}}

### 13.3 Use Case Diagram

{{USE_CASE_DIAGRAM_PATH}}

## 14. Requirements Prioritization

### MoSCoW

| Priority | Description |
|----------|-------------|
| Must Have | Essential to the agreed scope |
| Should Have | Important but not essential |
| Could Have | Desirable if capacity permits |
| Won't Have | Excluded from the current scope |

### Prioritized Requirements

| Requirement | Business Value | Risk | Priority | Target Release |
|-------------|----------------|------|----------|----------------|
| {{REQUIREMENT_ID}} | {{VALUE}} | {{RISK}} | {{PRIORITY}} | {{VERSION}} |

## 15. Requirements Traceability

| Requirement | Epic | User Story | Issue | Test Case |
|-------------|------|------------|-------|-----------|
| FR-{{NUMBER}} | EPIC-{{NUMBER}} | US-{{NUMBER}} | {{ISSUE}} | {{TEST_ID}} |

Full matrix:

[Requirements Traceability Matrix](
{{TRACEABILITY_MATRIX_PATH}}
)

## 16. Verification and Validation

### Verification Methods

| Method | Description |
|--------|-------------|
| Inspection | Review documentation or implementation |
| Analysis | Evaluate data, models or calculations |
| Demonstration | Observe expected system behavior |
| Test | Execute defined verification scenarios |

### Verification Plan

| Requirement | Method | Acceptance Criteria | Evidence |
|-------------|--------|---------------------|----------|
| {{REQUIREMENT_ID}} | {{METHOD}} | {{CRITERIA}} | {{EVIDENCE}} |

### Validation Activities

- [ ] Product vision reviewed.
- [ ] Stakeholder needs evaluated.
- [ ] Requirements reviewed against product objectives.
- [ ] Acceptance criteria validated.
- [ ] Prototypes evaluated, when applicable.

## 17. Requirements Baseline

| Field | Information |
|-------|-------------|
| Baseline Version | {{VERSION}} |
| Baseline Date | {{YYYY-MM-DD}} |
| Git Reference | {{TAG_OR_COMMIT_SHA}} |
| Approval Status | {{STATUS}} |
| Approved By | {{APPROVER_OR_NA}} |

## 18. Requirements Change Management

| Change ID | Requirement | Proposed Change | Impact | Decision |
|-----------|-------------|-----------------|--------|----------|
| CR-001 | {{REQUIREMENT_ID}} | {{CHANGE}} | {{IMPACT}} | Pending |

### Change Evaluation

- Business impact
- Technical impact
- Architecture impact
- Testing impact
- Security and privacy impact
- Schedule and scope impact

## 19. Open Questions

| ID | Question | Owner | Target Date | Status |
|----|----------|-------|-------------|--------|
| Q-001 | {{QUESTION}} | {{OWNER}} | {{DATE}} | Open |

## 20. Requirements Quality Checklist

- [ ] Requirements have unique identifiers.
- [ ] Requirements are necessary.
- [ ] Requirements are unambiguous.
- [ ] Requirements are feasible.
- [ ] Requirements are consistent.
- [ ] Requirements are verifiable.
- [ ] Acceptance criteria are measurable.
- [ ] Business rules are documented.
- [ ] Dependencies are identified.
- [ ] Security and privacy requirements are evaluated.
- [ ] Requirements are traceable.
- [ ] Requirements are prioritized.
- [ ] Open questions are documented.
- [ ] Requirements baseline is established.

## 21. Approval

| Role | Name | Decision | Date |
|------|------|----------|------|
| Author | {{NAME}} | {{DECISION}} | {{DATE}} |
| Product Owner | {{NAME}} | {{DECISION}} | {{DATE}} |
| Reviewer | {{NAME_OR_NA}} | {{DECISION}} | {{DATE}} |

<!--
For individual projects, record self-review explicitly.
Do not invent stakeholder approvals.
-->

## 22. Engineering Standards

- [Requirements Engineering](https://github.com/devstudio-br/engineering-handbook/blob/main/docs/documentation/requirements.md)
- [UML Diagrams](https://github.com/devstudio-br/engineering-handbook/blob/main/docs/documentation/uml-diagrams.md)
- [User Stories](https://github.com/devstudio-br/engineering-handbook/blob/main/docs/project-management/user-stories.md)
- [Definition of Ready](https://github.com/devstudio-br/engineering-handbook/blob/main/docs/project-management/definition-of-ready.md)
- [Definition of Done](https://github.com/devstudio-br/engineering-handbook/blob/main/docs/project-management/definition-of-done.md)

---

**Dev Studio — Software Development & Engineering**

Founded by André Ventura · Since 2026
