

# Sprint 3 Planning Meeting

- **Date**: April 13, 2026
- **Time**: 1 hour
- **Location / Online**: Online
- **Chair (Scrum Master)**: Ruixi Liu
- **Note Taker**: Jiatong Liang
- **Attendees**: Ruixi Liu, Jiatong Liang, Jiawen Kang
- **Absentees**: NONE

## Meeting Goal

- Review Sprint 2 achievements and lessons learned
- Extract Priority 3 requirements for Sprint 3
- Assign tasks to team members
- Complete remaining backlog items before final delivery
- Ensure testing and documentation are finalized

## Discussion Summary

- Sprint 2 delivered all Priority 2 features (15 items), AutoNavi Map integration, responsive UI, and initial automation testing
- Priority 3 requirements confirmed as Sprint 3 targets (2 items: IDs 14, 15)
- Automation pipeline to be completed and stabilized in Sprint 3
- All remaining features are dependent on Priority 1 and 2 completion
- Final system integration and end-to-end validation to be performed

## Decisions

1. Complete all Priority 3 features in Sprint 3 (IDs 14, 15)
2. Finalize automation testing pipeline with full coverage
3. Complete all technical documentation and Wiki updates
4. Perform final system integration testing
5. Prepare for final demo and handover

---

## Priority 3 Requirements (from original table)

| ID | Description | Type |
|----|-------------|------|
| 14 | If ID13: Prioritise feedback - escalate to high priority, resolve for low priority | F |
| 15 | If ID14: View high priority issues | F

---

## Task Allocation

| Task | Assignee | Related Issue |
| :--- | :--- | :--- |
| Prioritise feedback - escalate high priority, resolve low priority (ID 14) | Jiawen Kang | [#43](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/43) |
| View high priority issues (ID 15) | Jiawen Kang | [#44](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/44) |
| Complete E2E testing for all critical workflows | Jiatong Liang | [#45](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/45) |
| Complete key branch tests (all services) | Jiatong Liang | [#46](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/46) |
| Stabilise CI coverage gate (minimum 70% coverage target) | Jiatong Liang | [#47](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/47) |
| Complete Guard tests for all input validations | Jiatong Liang | [#48](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/48) |
| Perform final integration testing across all features | Jiatong Liang | [#49](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/49) |
| Document all bugs and resolutions in issue tracker | Jiatong Liang | [#50](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/50) |
| Finalise Wiki with Sprint 3 documentation | Ruixi Liu | [#51](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/51) |
| Complete technical/feature description documentation | Ruixi Liu | [#52](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/52) |
| Update final system architecture diagrams | Ruixi Liu | [#53](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/53) |
| Prepare final demo materials and presentation | Ruixi Liu | [#54](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/54) |
| Conduct final code review and merge all PRs | Ruixi Liu | [#55](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/55) |
| Ensure all Sprint 3 milestones are closed | Ruixi Liu | [#56](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/56) |

---

## Risks / Issues

- Priority 3 features depend on Priority 1 & 2 feedback system (ID 13) being complete
- Test automation may require fixes if backend endpoints change
- Coverage gate may need threshold adjustment if legacy code lacks tests
- Final integration may reveal cross-feature conflicts
- Documentation must sync with final implementation state

---

## Action Instructions

### Jiawen Kang:

| num | instruction |
|-----|-------------|
| 1 | Implement feedback prioritisation: escalate high priority issues, resolve low priority (ID 14) |
| 2 | Implement view for high priority issues (ID 15) |
| 3 | Ensure Priority 3 features integrate smoothly with existing feedback system (ID 13) |
| 4 | Participate in final integration testing and code reviews |

### Jiatong Liang:

| num | instruction |
|-----|-------------|
| 1 | Complete E2E testing for all critical user workflows (login, booking, cancellation, feedback, payment) |
| 2 | Complete key branch tests for all remaining services (feedback.service, payment.service, user.service) |
| 3 | Stabilise CI coverage gate - adjust to minimum 70% coverage target |
| 4 | Complete Guard tests for all input validations across the system |
| 5 | Perform final integration testing across all Priority 1, 2, and 3 features |
| 6 | Document all bugs found during testing in issue tracker with Markdown format |
| 7 | Ensure each issue includes problem description, executor, and closer |
| 8 | Verify all Sprint 3 testing tasks are completed before final demo |
| 9 | Coordinate with Jiawen Kang to ensure testing can proceed as features become available |

### Ruixi Liu:

| num | instruction |
|-----|-------------|
| 1 | Finalise Wiki with Sprint 3 documentation and technical specifications |
| 2 | Complete technical/feature description documents synced with final implementation |
| 3 | Update final system architecture diagrams (flow diagram, component diagram, deployment diagram) |
| 4 | Prepare final demo materials and presentation (including demonstration of all Priority 1, 2, 3 features) |
| 5 | Conduct final code review process (ensure each PR has at least 1 approval before merge) |
| 6 | Schedule and lead final standup meetings (twice per week, ≤15 min) |
| 7 | Track team progress and remove blockers for Sprint 3 completion |
| 8 | Ensure all Sprint 3 milestones are closed in issue tracker |
| 9 | Update meeting records and action items after each sync |

- **Next meeting time**: April 21, 2026 

---

## Action Items Summary

| Num | Item | Assignee |
|-----|------|----------|
| 1 | Prioritise feedback - escalate high priority, resolve low priority (ID 14) | Jiawen Kang |
| 2 | View high priority issues (ID 15) | Jiawen Kang |
| 3 | Complete E2E testing for all critical workflows | Jiatong Liang |
| 4 | Complete key branch tests (all services) | Jiatong Liang |
| 5 | Stabilise CI coverage gate (70% target) | Jiatong Liang |
| 6 | Complete Guard tests for all input validations | Jiatong Liang |
| 7 | Perform final integration testing | Jiatong Liang |
| 8 | Document all bugs and resolutions | Jiatong Liang |
| 9 | Finalise Wiki with Sprint 3 documentation | Ruixi Liu |
| 10 | Complete technical/feature description documentation | Ruixi Liu |
| 11 | Update final system architecture diagrams | Ruixi Liu |
| 12 | Prepare final demo materials and presentation | Ruixi Liu |
| 13 | Conduct final code review and merge all PRs | Ruixi Liu |
| 14 | Ensure all Sprint 3 milestones are closed | Ruixi Liu |

---

## Original Priority 3 Items (Completed in Sprint 3)

| ID | Description |
|----|-------------|
| 14 | If ID13: Prioritise feedback - escalate to high priority, resolve for low priority |
| 15 | If ID14: View high priority issues |

