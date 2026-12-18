
# {{PRODUCT_NAME}} — Sprint {{SPRINT_NUMBER}} Planning

### `{Agile Project Management — Dev Studio}`

## 1. Sprint Information

| Field | Information |
|-------|-------------|
| Product | {{PRODUCT_NAME}} |
| Sprint ID | SPRINT-{{NUMBER}} |
| Sprint Name | {{SPRINT_NAME}} |
| Start Date | {{YYYY-MM-DD}} |
| End Date | {{YYYY-MM-DD}} |
| Duration | {{WORKING_DAYS}} working days |
| Product Owner | {{PRODUCT_OWNER}} |
| Participants | {{PARTICIPANTS}} |
| Target Release | {{VERSION}} |
| GitHub Project | {{PROJECT_URL}} |
| Status | Planned |

## 2. Sprint Goal

{{SPRINT_GOAL}}

<!--
Define one coherent objective for the Sprint.
Avoid describing the goal only as a list of tasks.
-->

## 3. Sprint Context

{{SPRINT_CONTEXT}}

## 4. Previous Sprint Carryover

| Issue | Description | Reason | Decision |
|-------|-------------|--------|----------|
| {{ISSUE}} | {{DESCRIPTION}} | {{REASON}} | {{DECISION}} |

<!--
Incomplete work returns to the Product Backlog.
Select it again only when appropriate.
-->

## 5. Team Capacity

| Member | Available Days | Hours per Day | Unavailable Hours | Net Capacity |
|--------|----------------|---------------|-------------------|--------------|
| {{MEMBER}} | {{DAYS}} | {{HOURS}} | {{UNAVAILABLE}} | {{CAPACITY}} |

```text
Net capacity =
Available days * Hours per day - Unavailable hours
```

### Capacity Summary

| Indicator | Value |
|-----------|-------|
| Total Available Hours | {{HOURS}} |
| Reserved Buffer Hours | {{BUFFER_HOURS}} |
| Planning Capacity | {{CAPACITY}} |
| Previous Sprint Velocity | {{STORY_POINTS_OR_NA}} |

<!--
Do not convert story points directly into hours.
Use historical velocity only when meaningful.
-->

## 6. Selected Product Backlog Items

| Issue | Story ID | Title | Priority | Story Points | Assignee |
|-------|----------|-------|----------|--------------|----------|
| {{ISSUE}} | US-{{NUMBER}} | {{TITLE}} | {{PRIORITY}} | {{POINTS}} | {{ASSIGNEE}} |

## 7. Sprint Backlog

| Task | Parent Issue | Category | Estimate | Status |
|------|--------------|----------|----------|--------|
| {{TASK}} | {{ISSUE}} | Frontend | {{ESTIMATE}} | Todo |
| {{TASK}} | {{ISSUE}} | Backend | {{ESTIMATE}} | Todo |
| {{TASK}} | {{ISSUE}} | Testing | {{ESTIMATE}} | Todo |

## 8. Estimation Summary

| Indicator | Value |
|-----------|-------|
| Selected User Stories | {{TOTAL_STORIES}} |
| Selected Backlog Items | {{TOTAL_ITEMS}} |
| Estimated Story Points | {{TOTAL_POINTS}} |
| Estimated Task Hours | {{TOTAL_HOURS}} |

## 9. Expected Deliverables

- {{DELIVERABLE_01}}
- {{DELIVERABLE_02}}
- {{DELIVERABLE_03}}

## 10. Technical Activities

### Frontend

- [ ] {{FRONTEND_ACTIVITY}}

### Backend

- [ ] {{BACKEND_ACTIVITY}}

### Database

- [ ] {{DATABASE_ACTIVITY}}

### Quality Assurance

- [ ] {{TESTING_ACTIVITY}}

### DevOps

- [ ] {{DEVOPS_ACTIVITY}}

### Documentation

- [ ] {{DOCUMENTATION_ACTIVITY}}

<!-- Remove categories that do not apply. -->

## 11. Dependencies

| Dependency | Related Issue | Owner | Status |
|------------|---------------|-------|--------|
| {{DEPENDENCY}} | {{ISSUE}} | {{OWNER}} | Pending |

## 12. Risks and Blockers

| Risk or Blocker | Probability | Impact | Mitigation |
|-----------------|-------------|--------|------------|
| {{RISK}} | {{PROBABILITY}} | {{IMPACT}} | {{MITIGATION}} |

## 13. Quality Objectives

- [ ] Acceptance criteria defined.
- [ ] Applicable test scenarios identified.
- [ ] Security considerations evaluated.
- [ ] CI/CD requirements identified.
- [ ] Documentation requirements identified.

## 14. Sprint Events

| Event | Date | Objective |
|-------|------|-----------|
| Sprint Planning | {{DATE}} | Define goal and plan. |
| Daily Scrum | Each working day | Inspect progress and adapt the plan. |
| Sprint Review | {{DATE}} | Inspect the Sprint outcome. |
| Sprint Retrospective | {{DATE}} | Improve the working process. |

<!--
For individual projects, use self-review and
daily progress inspection without simulating a team.
-->

## 15. Sprint Goal Success Criteria

- {{SUCCESS_CRITERION_01}}
- {{SUCCESS_CRITERION_02}}

## 16. Planning Checklist

- [ ] Sprint Goal defined.
- [ ] Capacity evaluated.
- [ ] Backlog prioritized.
- [ ] Selected items meet Definition of Ready.
- [ ] Estimates reviewed.
- [ ] Dependencies evaluated.
- [ ] Risks identified.
- [ ] GitHub Project updated.
- [ ] Sprint plan reviewed.

## 17. Scope Change Log

| Date | Issue | Change | Reason | Impact |
|------|-------|--------|--------|--------|
| {{DATE}} | {{ISSUE}} | {{CHANGE}} | {{REASON}} | {{IMPACT}} |

## 18. Engineering Standards

- [Scrum](https://github.com/devstudio-br/engineering-handbook/blob/main/docs/project-management/scrum.md)
- [GitHub Projects](https://github.com/devstudio-br/engineering-handbook/blob/main/docs/project-management/github-projects.md)
- [Estimation](https://github.com/devstudio-br/engineering-handbook/blob/main/docs/project-management/estimation.md)
- [Definition of Ready](https://github.com/devstudio-br/engineering-handbook/blob/main/docs/project-management/definition-of-ready.md)

---

**Dev Studio — Software Development & Engineering**

Founded by André Ventura · Since 2026