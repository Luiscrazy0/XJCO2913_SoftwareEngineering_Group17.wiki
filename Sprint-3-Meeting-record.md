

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
- Extract Priority 3 requirements for Sprint 3 (IDs 13, 14, 15)
- Assign tasks to team members
- Complete feedback management system before final delivery
- Ensure testing and documentation are finalized

## Discussion Summary

- Sprint 2 delivered all Priority 1 and 2 features (Scooter CRUD, Booking, Payment Card, Employee Booking, Map integration)
- Priority 3 requirements confirmed as Sprint 3 targets (3 items: IDs 13, 14, 15)
- Team decided to add insurance acknowledgment feature as complementary module
- Return-to-damage workflow partially postponed to Sprint 4 due to Booking state dependencies
- All remaining features depend on Priority 1 and 2 completion

## Decisions

1. Complete all Priority 3 features in Sprint 3 (IDs 13, 14, 15)
2. Add insurance disclaimer acknowledgment to registration flow
3. Implement feedback priority auto-escalation (DAMAGE → HIGH priority)
4. Distinguish NATURAL vs INTENTIONAL damage for billing logic
5. Postpone full return-to-damage integration to Sprint 4
6. Prepare for final demo and handover

---

## Priority 3 Requirements (from original table)

| ID | Description | Type |
|----|-------------|------|
| 13 | Submit fault/damage report | F |
| 14 | If ID13: Prioritise feedback - escalate to high priority, resolve for low priority | F |
| 15 | If ID14: View high priority issues | F |

---

## Task Allocation

| Task | Assignee | Related Issue |
| :--- | :--- | :--- |
| Design Feedback schema (FeedbackCategory, FeedbackPriority, FeedbackStatus, DamageType) | Jiawen Kang | [#40](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/40) |
| Implement POST /feedbacks (create feedback with auto-priority) | Jiawen Kang | [#41](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/41) |
| Implement GET /feedbacks/my (user's own feedbacks) | Jiawen Kang | [#42](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/42) |
| Implement GET /feedbacks/high-priority (admin view for ID15) | Jiawen Kang | [#43](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/43) |
| Implement PATCH /feedbacks/:id (admin status/priority update) | Jiawen Kang | [#44](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/44) |
| Implement GET /feedbacks (admin list all) | Jiawen Kang | [#45](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/45) |
| Add insuranceAcknowledged field to User model + registration validation | Jiawen Kang | [#46](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/46) |
| Create Feedback submission form (frontend - /feedback/new) | Jiawen Kang | [#47](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/47) |
| Create My Feedbacks page (frontend - /my-feedbacks) | Jiawen Kang | [#48](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/48) |
| Create Admin Feedback Dashboard (frontend - /admin/feedbacks) | Jiawen Kang | [#49](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/49) |
| Create High Priority Dashboard (frontend - /admin/high-priority) | Jiawen Kang | [#50](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/50) |
| Write backend unit tests for FeedbackService | Jiatong Liang | [#51](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/51) |
| Write E2E tests for feedback workflow | Jiatong Liang | [#52](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/52) |
| Perform manual testing for all feedback scenarios | Jiatong Liang | [#53](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/53) |
| Document all bugs and resolutions in issue tracker | Jiatong Liang | [#54](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/54) |
| Finalise Wiki with Sprint 3 documentation | Ruixi Liu | [#55](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/55) |
| Complete technical/feature description documentation | Ruixi Liu | [#56](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/56) |
| Update system architecture diagrams | Ruixi Liu | [#57](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/57) |
| Prepare Sprint 3 review presentation | Ruixi Liu | [#58](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/58) |
| Conduct final code review and merge all PRs | Ruixi Liu | [#59](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/59) |
| Ensure all Sprint 3 milestones are closed | Ruixi Liu | [#60](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/60) |

---

## Risks / Issues

- Priority 3 features depend on Priority 1 & 2 feedback foundation being stable
- Insurance disclaimer legal text requires review (simplified acknowledgment implemented)
- Damage billing logic (NATURAL vs INTENTIONAL) must align with business rules
- Return-to-damage workflow requires Booking state machine changes → postponed to Sprint 4
- Documentation must sync with final implementation state

---

## Action Instructions

### Jiawen Kang:

| num | instruction |
|-----|-------------|
| 1 | Design complete Feedback schema with enums (Category, Priority, Status, DamageType) |
| 2 | Implement POST /feedbacks endpoint with auto-priority (DAMAGE → HIGH) |
| 3 | Implement GET /feedbacks/my endpoint for user feedback list |
| 4 | Implement GET /feedbacks/high-priority endpoint (admin only, for ID15) |
| 5 | Implement PATCH /feedbacks/:id endpoint for admin status/priority updates |
| 6 | Implement GET /feedbacks endpoint for admin full list |
| 7 | Add insuranceAcknowledged boolean to User model, enforce during registration |
| 8 | Build /feedback/new page with scooter selector, category, description, image URL |
| 9 | Build /my-feedbacks page with status/priority visualization |
| 10 | Build /admin/feedbacks dashboard with filtering (status, priority, category) |
| 11 | Build /admin/high-priority dashboard with URGENT/HIGH priority issues |
| 12 | Ensure permission guards: only MANAGER can access admin endpoints |
| 13 | Participate in final integration testing and code reviews |

### Jiatong Liang:

| num | instruction |
|-----|-------------|
| 1 | Write backend unit tests for FeedbackService (create, update, priority escalation) |
| 2 | Write E2E tests for complete feedback workflow (submit → admin view → update status) |
| 3 | Perform manual testing for all user scenarios (submit feedback, view my feedbacks) |
| 4 | Perform manual testing for all admin scenarios (view high priority, update status/priority) |
| 5 | Test insurance acknowledgment enforcement during registration |
| 6 | Test permission boundaries (customer cannot access admin endpoints) |
| 7 | Document all bugs found during testing in issue tracker with Markdown format |
| 8 | Ensure each issue includes problem description, executor, and closer |
| 9 | Coordinate with Jiawen Kang to ensure testing can proceed as features become available |

### Ruixi Liu:

| num | instruction |
|-----|-------------|
| 1 | Finalise Wiki with Sprint 3 documentation and technical specifications |
| 2 | Complete technical/feature description documents synced with final implementation |
| 3 | Update system architecture diagrams (flow diagram, component diagram, deployment diagram) |
| 4 | Prepare Sprint 3 review presentation (demonstration of IDs 13, 14, 15) |
| 5 | Conduct final code review process (ensure each PR has at least 1 approval before merge) |
| 6 | Schedule and lead final standup meetings (twice per week, ≤15 min) |
| 7 | Track team progress and remove blockers for Sprint 3 completion |
| 8 | Ensure all Sprint 3 milestones are closed in issue tracker |
| 9 | Update meeting records and action items after each sync |
| 10 | Coordinate with team for Sprint 4 planning meeting (April 29, 2026) |

- **Next meeting time**: April 21, 2026 (Standup) / April 29, 2026 (Sprint 4 Planning)

---

## Action Items Summary

| Num | Item | Assignee |
|-----|------|----------|
| 1 | Design Feedback schema with enums | Jiawen Kang |
| 2 | Implement POST /feedbacks (auto-priority escalation) | Jiawen Kang |
| 3 | Implement GET /feedbacks/my | Jiawen Kang |
| 4 | Implement GET /feedbacks/high-priority (ID15) | Jiawen Kang |
| 5 | Implement PATCH /feedbacks/:id (admin update) | Jiawen Kang |
| 6 | Implement GET /feedbacks (admin list all) | Jiawen Kang |
| 7 | Add insuranceAcknowledged to registration flow | Jiawen Kang |
| 8 | Build /feedback/new submission page | Jiawen Kang |
| 9 | Build /my-feedbacks page | Jiawen Kang |
| 10 | Build /admin/feedbacks dashboard | Jiawen Kang |
| 11 | Build /admin/high-priority dashboard | Jiawen Kang |
| 12 | Write backend unit tests for FeedbackService | Jiatong Liang |
| 13 | Write E2E tests for feedback workflow | Jiatong Liang |
| 14 | Perform manual testing (user + admin scenarios) | Jiatong Liang |
| 15 | Document all bugs and resolutions | Jiatong Liang |
| 16 | Finalise Wiki with Sprint 3 documentation | Ruixi Liu |
| 17 | Complete technical/feature description documentation | Ruixi Liu |
| 18 | Update system architecture diagrams | Ruixi Liu |
| 19 | Prepare Sprint 3 review presentation | Ruixi Liu |
| 20 | Conduct final code review and merge all PRs | Ruixi Liu |
| 21 | Ensure all Sprint 3 milestones are closed | Ruixi Liu |

---

## Original Priority 3 Items (Completed in Sprint 3)

| ID | Description |
|----|-------------|
| 13 | Submit fault/damage report |
| 14 | If ID13: Prioritise feedback - escalate to high priority, resolve for low priority |
| 15 | If ID14: View high priority issues |

## Additional Items Completed

| Item | Description |
|------|-------------|
| Insurance | Insurance disclaimer acknowledgment added to registration flow |
| Admin Dashboard | Complete feedback management interface with filtering |
| Damage Typing | NATURAL vs INTENTIONAL distinction with different billing outcomes |

---

## Sprint 3 Completion Status

| Category | Planned | Completed | Completion Rate |
|----------|---------|-----------|-----------------|
| Backlog Features (IDs 13,14,15) | 3 | 3 | 100% |
| Additional Features (Insurance, Admin Dashboard) | 0 | 2 | N/A |
| Backend Unit Tests | 1 suite | 1 suite | 100% |
| E2E Tests | 1 workflow | 1 workflow | 100% |
| Wiki Documentation | 5 documents | 5 documents | 100% |