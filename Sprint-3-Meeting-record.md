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

- Sprint 2 delivered all Priority 2 features (15 items), AutoNavi Map integration, responsive UI, and initial automation testing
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

## Risks / Issues

- Priority 3 features depend on Priority 1 & 2 feedback foundation being stable
- Insurance disclaimer legal text requires review (simplified acknowledgment implemented)
- Damage billing logic (NATURAL vs INTENTIONAL) must align with business rules
- Return-to-damage workflow requires Booking state machine changes → postponed to Sprint 4
- Documentation must sync with final implementation state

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

- **Next meeting time**: April 17, 2026 (Sync 1) / April 29, 2026 (Sprint 4 Planning)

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

# Sprint 3 Weekly Sync 1

- **Date:** 2026/04/17
- **Time:** 15 mins
- **Location / Online:** Online
- **Chair (Scrum Master):** Ruixi Liu
- **Note Taker:** Jiatong Liang
- **Attendees:** Ruixi Liu, Jiatong Liang, Jiawen Kang
- **Absentees:** NONE

## Progress

| Finish Task | Assignee |
|-------------|----------|
| Completed Feedback schema design (enums: Category, Priority, Status, DamageType) | Jiawen Kang |
| Completed POST /feedbacks endpoint with auto-priority (DAMAGE → HIGH) | Jiawen Kang |
| Completed GET /feedbacks/my endpoint | Jiawen Kang |
| Completed GET /feedbacks/high-priority endpoint (admin view) | Jiawen Kang |
| Completed PATCH /feedbacks/:id endpoint (admin status/priority update) | Jiawen Kang |
| Added insuranceAcknowledged field to User model + registration validation | Jiawen Kang |
| Built /feedback/new submission page (basic) | Jiawen Kang |
| Initialized backend unit tests for FeedbackService | Jiatong Liang |
| Updated Wiki with Sprint 3 planning meeting record | Ruixi Liu |
| Updated system architecture diagrams (added Feedback module) | Ruixi Liu |

## Action Items

| Task | Assignee | Deadline |
|------|----------|----------|
| Complete GET /feedbacks (admin list all) | Jiawen Kang | 4/24 |
| Complete /my-feedbacks page (frontend) | Jiawen Kang | 4/24 |
| Complete /admin/feedbacks dashboard | Jiawen Kang | 4/24 |
| Complete /admin/high-priority dashboard | Jiawen Kang | 4/24 |
| Complete E2E tests for feedback workflow | Jiatong Liang | 4/24 |
| Complete manual testing for all feedback scenarios | Jiatong Liang | 4/24 |
| Finalise Wiki with Sprint 3 documentation | Ruixi Liu | 4/24 |
| Prepare Sprint 3 review presentation | Ruixi Liu | 4/24 |

---

# Sprint 3 Weekly Sync 2

- **Date:** 2026/04/24
- **Time:** 15 mins
- **Location / Online:** Online
- **Chair (Scrum Master):** Ruixi Liu
- **Note Taker:** Jiatong Liang
- **Attendees:** Ruixi Liu, Jiatong Liang, Jiawen Kang
- **Absentees:** NONE

## Progress

| Finish Task | Assignee |
|-------------|----------|
| Completed GET /feedbacks (admin list all) | Jiawen Kang |
| Completed /my-feedbacks page with status/priority visualization | Jiawen Kang |
| Completed /admin/feedbacks dashboard with filtering | Jiawen Kang |
| Completed /admin/high-priority dashboard with URGENT/HIGH priority issues | Jiawen Kang |
| Completed permission guards (only MANAGER can access admin endpoints) | Jiawen Kang |
| Completed E2E tests for feedback workflow (submit → admin view → update) | Jiatong Liang |
| Completed manual testing for user scenarios (submit, view my feedbacks) | Jiatong Liang |
| Completed manual testing for admin scenarios (view high priority, update) | Jiatong Liang |
| Completed insurance acknowledgment test during registration | Jiatong Liang |
| Completed bug documentation in issue tracker (3 bugs found, all fixed) | Jiatong Liang |
| Finalised Wiki with Sprint 3 documentation | Ruixi Liu |
| Completed technical/feature description documents | Ruixi Liu |
| Updated system architecture diagrams (final) | Ruixi Liu |
| Prepared Sprint 3 review presentation | Ruixi Liu |
| Conducted final code review; all PRs merged | Ruixi Liu |
| Ensured all Sprint 3 milestones closed | Ruixi Liu |

## Action Items

| Task | Assignee | Deadline |
|------|----------|----------|
| Prepare for Sprint 3 review & retrospective | Ruixi Liu | 4/27 |
| Coordinate Sprint 4 planning meeting | Ruixi Liu | 4/29 |

---

# Sprint 3 Review and Retrospective

**Sprint Period**: 2026/04/13 - 2026/04/26
**Team**: Ruixi Liu (Scrum Master), Jiawen Kang (Developer), Jiatong Liang (Developer)

---

## 1. Sprint Review

### 1.1 Sprint Goal Review

The core goals of Sprint 3 were:
1. Implement all Priority 3 features (IDs 13: submit fault/damage report, 14: prioritise feedback, 15: view high priority issues)
2. Add insurance disclaimer acknowledgment to registration flow
3. Complete feedback management system with admin dashboard
4. Prepare for final Sprint 4 integration

### 1.2 Completion Summary

**All Sprint 3 planned tasks are completed** ✅

| PBI/Task | Description | Assignee | Status |
| :--- | :--- | :--- | :--- |
| Feedback schema | Enums (Category, Priority, Status, DamageType) | Jiawen Kang | ✅ Done |
| POST /feedbacks | Create feedback with auto-priority (DAMAGE → HIGH) | Jiawen Kang | ✅ Done |
| GET /feedbacks/my | User's own feedback list | Jiawen Kang | ✅ Done |
| GET /feedbacks/high-priority | Admin view for high priority issues (ID15) | Jiawen Kang | ✅ Done |
| PATCH /feedbacks/:id | Admin status/priority update | Jiawen Kang | ✅ Done |
| GET /feedbacks | Admin full list with filters | Jiawen Kang | ✅ Done |
| Insurance acknowledgment | User model field + registration validation | Jiawen Kang | ✅ Done |
| /feedback/new | Frontend submission form | Jiawen Kang | ✅ Done |
| /my-feedbacks | Frontend user feedback list | Jiawen Kang | ✅ Done |
| /admin/feedbacks | Admin dashboard with filtering | Jiawen Kang | ✅ Done |
| /admin/high-priority | High priority dashboard | Jiawen Kang | ✅ Done |
| Permission guards | Only MANAGER for admin endpoints | Jiawen Kang | ✅ Done |
| Backend unit tests | FeedbackService coverage | Jiatong Liang | ✅ Done |
| E2E tests | Feedback workflow (submit → admin → update) | Jiatong Liang | ✅ Done |
| Manual testing | User + admin scenarios | Jiatong Liang | ✅ Done |
| Bug tracking | 3 bugs documented and fixed | Jiatong Liang | ✅ Done |
| Wiki documentation | Sprint 3 docs, meeting records | Ruixi Liu | ✅ Done |
| Architecture diagrams | Updated with Feedback module | Ruixi Liu | ✅ Done |
| Code review | All PRs approved and merged | Ruixi Liu | ✅ Done |

### 1.3 Demonstration

**Deliverable software increments**:
1. **Feedback Submission** – Users can report faults/damage with category, description, image URL
2. **Auto-Priority** – DAMAGE category automatically set to HIGH priority
3. **Damage Typing** – NATURAL vs INTENTIONAL with different billing outcomes
4. **User Feedback View** – /my-feedbacks showing personal submissions
5. **Admin Feedback Dashboard** – /admin/feedbacks with filtering by status/priority/category
6. **High Priority Dashboard** – /admin/high-priority showing URGENT/HIGH issues
7. **Insurance Acknowledgment** – Registration requires insurance disclaimer confirmation

*[Screenshots/demo recording link inserted here]*

### 1.4 Burndown Chart Analysis

```markdown
Remaining Work (Story Points)
    |
 20 |●
    |  \
 15 |   \
    |    ●
 10 |     \
    |      ●
  5 |       \
    |        ●
  0 |___________●___ Time
   4/13 4/17 4/24 4/26
```

**Analysis**:
- Sprint 3 duration: 2 weeks (4/13 - 4/26)
- Week 1: Backend endpoints + insurance + basic frontend forms
- Week 2: Admin dashboards + testing + documentation
- No major blockers; all tasks completed on schedule

### 1.5 Technical Decisions & Outcomes

| Decision | Result |
| :--- | :--- |
| Damage type distinction (NATURAL vs INTENTIONAL) | Implemented ✅ |
| Auto-priority escalation for DAMAGE | Implemented ✅ |
| Insurance acknowledgment | Added to registration ✅ |
| Return-to-damage integration | Postponed to Sprint 4 (Booking state machine) |

### 1.6 Product Backlog Update

Sprint 3 completed all Priority 3 features. Remaining items (ID16: fee configuration, ID8: pickup guidance, ID21: chart library, ID23: pagination/rate-limit, deployment docs) scheduled for Sprint 4.

---

## 2. Sprint Retrospective

### 2.1 What Went Well

- ✅ **Feedback system fully implemented** – All planned features delivered
- ✅ **Auto-priority logic** works as expected (DAMAGE → HIGH)
- ✅ **Insurance acknowledgment** added without friction
- ✅ **E2E tests** for feedback workflow passed
- ✅ **Wiki documentation** updated in parallel with development

### 2.2 What Can Be Improved

| Improvement | Description |
| :--- | :--- |
| 🔄 **Return-to-damage integration** | Should have been planned earlier; will complete in Sprint 4 |
| 🔄 **Frontend component tests** | Missing for feedback modals; add in Sprint 4 |
| 🔄 **Image upload** | Currently URL only; real upload deferred to Sprint 4 (low priority) |

### 2.3 Velocity Analysis

| Metric | Sprint 2 | Sprint 3 |
| :--- | :--- | :--- |
| Issues completed | 22 | 11 (feedback focus) + 3 (process) = 14 |
| Story points | ~45 | ~20 |
| Duration | 28 days | 14 days |
| Velocity (pts/week) | ~11.25 | ~10 |

**Sprint 4 Suggested Capacity**: 30-35 story points (final sprint with heavier workload)

### 2.4 Team Health

| Dimension | Sprint 2 | Sprint 3 |
| :--- | :--- | :--- |
| Team collaboration | 4.5 | 4.5 |
| Technical confidence | 4.0 | 4.2 |
| Workload | 3.8 | 3.5 (lighter sprint) |
| Tool proficiency | 4.0 | 4.2 |
| Overall satisfaction | 4.2 | 4.3 |

---

## 3. Upcoming Meetings

| Meeting | Date | Duration |
| :--- | :--- | :--- |
| Sprint 3 Review | 2026/04/27 | 30 min |
| Sprint 3 Retrospective | 2026/04/27 | 30 min |
| Sprint 4 Planning | 2026/04/29 | 2 hours |

---

**Document prepared by**: Ruixi Liu
**Reviewed by**: Jiawen Kang, Jiatong Liang
**Date**: 2026/04/27

---
