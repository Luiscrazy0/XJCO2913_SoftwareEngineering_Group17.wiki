
# Sprint 2 Planning Meeting

- **Date**: [To be filled]
- **Time**: 1 hour
- **Location / Online**: Online
- **Chair (Scrum Master)**: Liu Ruixi
- **Note Taker**: Liang Jiatong
- **Attendees**: Liu Ruixi, Liang Jiatong, Kang Jiawen
- **Absentees**: NONE

## Meeting Goal

- Review Sprint 1 achievements and lessons learned
- Extract Priority 2 requirements for Sprint 2
- Assign tasks to team members
- Confirm technical decisions (AutoNavi Map API)
- Define automation and testing improvements

## Discussion Summary

- Sprint 1 successfully delivered user registration/login, database schema, Docker packaging, and team infrastructure
- Priority 2 requirements confirmed as Sprint 2 targets (15 items: IDs 2,3,7,9,10,11,13,17,18,20,21,22,23,24,25)
- AutoNavi (Gaode) Map selected as the map API
- Automation pipeline to be added after Sprint 2 main features are completed
- Testing improvements required: E2E testing, key branch testing, coverage gate, Guard testing
- Technical documentation to be synced with implementation (Liu Ruixi)

## Decisions

1. Complete all Priority 2 features in Sprint 2
2. Integrate AutoNavi Map API for scooter location visualization
3. Implement responsive UI and accessibility improvements
4. Add automation testing enhancements (E2E, branch tests, coverage gate, Guard tests)
5. Increase standup frequency to twice per week (Monday + Thursday)
6. Establish mandatory code review process (at least 1 approval per PR)

## Task Allocation

| Task | Assignee | Related Issue |
| :--- | :--- | :--- |
| Store customer's card details for quicker bookings | Kang Jiawen | [#19](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/19) |
| Good security for user accounts (if ID 2) | Kang Jiawen | [#20](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/20) |
| Send booking confirmation via email | Kang Jiawen | [#21](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/21) |
| (Staff) Take bookings for unregistered users | Kang Jiawen | [#22](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/22) |
| Update e-scooter status from available to unavailable | Kang Jiawen | [#23](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/23) |
| Option to extend current booking | Kang Jiawen | [#24](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/24) |
| Send short feedback for issues/faults | Kang Jiawen | [#25](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/25) |
| Display scooter list availability (availability/location) | Kang Jiawen | [#26](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/26) |
| Display five scooter locations on a visual map (AutoNavi) | Kang Jiawen | [#27](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/27) |
| View combined daily income over a week duration | Kang Jiawen | [#28](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/28) |
| Plot weekly income graphically (if ID 19,20) | Kang Jiawen | [#29](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/29) |
| Discount for frequent users, students, senior citizens | Kang Jiawen | [#30](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/30) |
| Support usage by multiple clients simultaneously | Kang Jiawen | [#31](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/31) |
| Provide a responsive user interface | Kang Jiawen | [#32](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/32) |
| Address accessibility issues (colour, font, etc) | Kang Jiawen | [#33](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/33) |
| Add E2E testing | Liang Jiatong | [#34](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/34) |
| Add key branch tests (booking.service, scooter.service) | Liang Jiatong | [#35](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/35) |
| CI add coverage gate | Liang Jiatong | [#36](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/36) |
| Add Guard tests | Liang Jiatong | [#37](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/37) |
| Issue management (labels, milestones, bug tracking) | Liang Jiatong | [#38](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/38) |
| Wiki maintenance and technical documentation | Liu Ruixi | [#39](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/39) |
| Technical/feature description documentation | Liu Ruixi | [#40](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/40) |
| System architecture updates and diagrams | Liu Ruixi | [#41](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/41) |
| Code review facilitation and team coordination | Liu Ruixi | [#42](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/42) |

## Risks / Issues

- Map API (AutoNavi) integration requires API key application and technical pre-study
- Automation testing may be delayed if main features are not completed on time
- E2E and branch tests require stable backend endpoints
- Coverage gate may initially fail and require iterative adjustment
- Task distribution still backend-heavy on Kang Jiawen
- Team unfamiliar with E2E testing frameworks

## Action Instructions

### Kang Jiawen:

| num | instruction |
|-----|-------------|
| 1 | Integrate AutoNavi Map API to display five scooter locations on a visual map |
| 2 | Implement card details storage with proper encryption (ID 2) |
| 3 | Add security measures for user account protection (ID 3) |
| 4 | Implement email confirmation for bookings (ID 7) |
| 5 | Allow staff to take bookings for unregistered users (ID 9) |
| 6 | Implement scooter status toggle (available/unavailable) when booked (ID 10) |
| 7 | Add booking extension option (ID 11) |
| 8 | Implement feedback submission for issues/faults (ID 13) |
| 9 | Display scooter availability with location information (ID 17) |
| 10 | Implement weekly income statistics for rental options (ID 19) - prerequisite for ID 20,21 |
| 11 | Implement combined daily income view over a week (ID 20) |
| 12 | Add graphical plotting for weekly income (ID 21) |
| 13 | Implement discount logic for frequent users (8+hrs/week), students, senior citizens (ID 22) |
| 14 | Ensure system supports concurrent connections from multiple clients (ID 23) |
| 15 | Make user interface responsive across devices (ID 24) |
| 16 | Address accessibility issues (colour contrast, font choices, etc) (ID 25) |
| 17 | Participate in code reviews (approve at least 1 PR before merge) |

### Liang Jiatong:

| num | instruction |
|-----|-------------|
| 1 | Add E2E testing for critical user workflows (login, booking, cancellation) |
| 2 | Add key branch tests for booking.service (create, cancel, extend, payment) |
| 3 | Add key branch tests for scooter.service (status updates, availability checks) |
| 4 | Configure CI pipeline with coverage gate (minimum 60% coverage target) |
| 5 | Add Guard tests for input validation and security edge cases |
| 6 | Maintain issue tracker: labels, milestones (Sprint 2), bug tracking |
| 7 | Record bugs found during testing in issue tracker with Markdown format |
| 8 | Ensure each issue includes problem description, executor, and closer |
| 9 | Set up Sprint 2 milestone and associate all related issues |
| 10 | Coordinate with Kang Jiawen to ensure testing can proceed as features become available |

### Liu Ruixi:

| num | instruction |
|-----|-------------|
| 1 | Maintain Wiki with Sprint 2 documentation and technical specifications |
| 2 | Write technical/feature description documents synced with Kang Jiawen's implementation |
| 3 | Update system architecture diagrams (flow diagram, component diagram) |
| 4 | Facilitate code review process (ensure each PR has at least 1 approval) |
| 5 | Schedule and lead standup meetings twice per week (Monday + Thursday, ≤15 min) |
| 6 | Track team progress and remove blockers |
| 7 | Update meeting records and action items after each sync |
| 8 | Ensure responsive UI and accessibility requirements are properly documented in Wiki |

- **Next meeting time**: [To be filled]

## Action Items Summary

| Num | Item | Assignee |
|-----|------|----------|
| 1 | Store customer card details with security | Kang Jiawen |
| 2 | Send booking confirmation via email | Kang Jiawen |
| 3 | Staff bookings for unregistered users | Kang Jiawen |
| 4 | Update scooter status (available/unavailable) | Kang Jiawen |
| 5 | Extend current booking option | Kang Jiawen |
| 6 | Send feedback for issues/faults | Kang Jiawen |
| 7 | Display scooter availability with location | Kang Jiawen |
| 8 | Display 5 scooter locations on AutoNavi Map | Kang Jiawen |
| 9 | View combined daily income over a week | Kang Jiawen |
| 10 | Plot weekly income graphically | Kang Jiawen |
| 11 | Discount for frequent users, students, seniors | Kang Jiawen |
| 12 | Support multiple clients simultaneously | Kang Jiawen |
| 13 | Responsive user interface | Kang Jiawen |
| 14 | Accessibility improvements | Kang Jiawen |
| 15 | Add E2E testing | Liang Jiatong |
| 16 | Add key branch tests (booking.service, scooter.service) | Liang Jiatong |
| 17 | CI add coverage gate | Liang Jiatong |
| 18 | Add Guard tests | Liang Jiatong |
| 19 | Issue management (labels, milestones, bug tracking) | Liang Jiatong |
| 20 | Wiki maintenance and technical documentation | Liu Ruixi |
| 21 | Technical/feature description documentation | Liu Ruixi |
| 22 | System architecture updates and diagrams | Liu Ruixi |
| 23 | Code review facilitation and team coordination | Liu Ruixi |

# Sprint 2 Weekly Sync 1

- **Date:** 2026/3/20
- **Time:** 15 mins
- **Location / Online:** Online
- **Chair (Scrum Master):** 刘睿希
- **Note Taker:** 梁加桐
- **Attendees:** 刘睿希，梁加桐，康嘉文
- **Absentees:** NONE

## Progress

| Finish Task | Assignee |
|-------------|----------|
| Completed AutoNavi Map API integration; scooter locations displayed on visual map | 康嘉文 |
| Completed scooter availability display with location info | 康嘉文 |
| Completed scooter status toggle (available ↔ unavailable) when booked | 康嘉文 |
| Completed backend for booking confirmation email (SMTP setup) | 康嘉文 |
| Completed card details storage with encryption | 康嘉文 |
| Completed responsive UI framework (mobile/tablet/desktop) | 康嘉文 |
| Initialized E2E testing framework (Playwright) | 梁加桐 |
| Completed key branch tests for `booking.service` | 梁加桐 |
| Completed Sprint 2 milestone setup and issue labels | 梁加桐 |
| Updated Wiki with Sprint 2 technical specifications | 刘睿希 |
| Updated system flow diagram (added map & booking flow) | 刘睿希 |
| Facilitated code review process; 2 PRs approved | 刘睿希 |

## Action Items

| Task | Assignee | Deadline |
|------|----------|----------|
| Complete staff booking for unregistered users | 康嘉文 | 3/28 |
| Complete booking extension option | 康嘉文 | 3/28 |
| Complete feedback submission for issues/faults | 康嘉文 | 3/28 |
| Complete weekly income statistics & graphical plot | 康嘉文 | 3/28 |
| Complete discount logic (frequent users, students, seniors) | 康嘉文 | 3/28 |
| Complete multi-client concurrency support | 康嘉文 | 3/28 |
| Complete accessibility improvements (colour, font) | 康嘉文 | 3/28 |
| Complete E2E tests for booking/cancellation flows | 梁加桐 | 3/28 |
| Complete key branch tests for `scooter.service` | 梁加桐 | 3/28 |
| Add CI coverage gate (60% target) | 梁加桐 | 3/28 |
| Add Guard tests (input validation, security) | 梁加桐 | 3/28 |
| Update technical/feature description documents | 刘睿希 | 3/28 |
| Maintain Wiki with Sprint 2 progress | 刘睿希 | 3/28 |
| Continue code review facilitation | 刘睿希 | 3/28 |

---

# Sprint 2 Weekly Sync 2

- **Date:** 2026/4/1
- **Time:** 15 mins
- **Location / Online:** Online
- **Chair (Scrum Master):** 刘睿希
- **Note Taker:** 梁加桐
- **Attendees:** 刘睿希，梁加桐，康嘉文
- **Absentees:** NONE

## Progress

| Finish Task | Assignee |
|-------------|----------|
| Completed staff booking for unregistered users | 康嘉文 |
| Completed booking extension option | 康嘉文 |
| Completed feedback submission for issues/faults | 康嘉文 |
| Completed weekly income statistics + graphical plot (Chart.js) | 康嘉文 |
| Completed discount logic (frequent users, students, seniors) | 康嘉文 |
| Completed multi-client concurrency support (connection pooling) | 康嘉文 |
| Completed accessibility improvements (WCAG AA compliance) | 康嘉文 |
| Completed E2E tests (login, booking, cancellation, extension) | 梁加桐 |
| Completed key branch tests for `scooter.service` | 梁加桐 |
| Completed CI coverage gate (achieved 62% coverage) | 梁加桐 |
| Completed Guard tests (email validation, SQL injection prevention) | 梁加桐 |
| Completed technical/feature description documents | 刘睿希 |
| Completed Wiki maintenance for Sprint 2 | 刘睿希 |
| All PRs reviewed and merged (≥1 approval each) | 刘睿希 |

## Action Items

| Task | Assignee | Deadline |
|------|----------|----------|
| Bug fixes from E2E testing (if any) | 康嘉文 | 4/5 |
| Final integration testing | 梁加桐 | 4/5 |
| Prepare Sprint 2 demo | 刘睿希 | 4/9 |
| Update burndown chart for Sprint 2 | 刘睿希 | 4/9 |
| Prepare review and retrospective slides | 刘睿希 | 4/9 |

---

# Sprint 2 Review and Retrospective (Draft Framework)

**Sprint Period**: 2026/03/14 - 2026/04/10
**Team**: Liu Ruixi (Scrum Master), Kang Jiawen (Developer), Liang Jiatong (Developer)

---

## 1. Sprint Review

### 1.1 Sprint Goal Review

The core goals of Sprint 2 were:
1. Implement all Priority 2 features (15 items: card storage, security, email confirmation, staff booking, scooter status, extension, feedback, availability display, map, income stats, discount, concurrency, responsive UI, accessibility)
2. Integrate AutoNavi Map API for location visualization
3. Add comprehensive testing (E2E, branch tests, coverage gate, Guard tests)
4. Improve team process (code review, increased standup frequency)

### 1.2 Completion Summary

**All Sprint 2 planned tasks are completed** ✅

| PBI/Task | Description | Assignee | Status |
| :--- | :--- | :--- | :--- |
| Store customer card details | Encrypted storage for quick bookings | 康嘉文 | ✅ Done |
| Security for user accounts | Additional protection measures | 康嘉文 | ✅ Done |
| Booking confirmation email | SMTP integration | 康嘉文 | ✅ Done |
| Staff booking for unregistered users | Admin interface extension | 康嘉文 | ✅ Done |
| Update scooter status | Available ↔ unavailable toggle | 康嘉文 | ✅ Done |
| Option to extend booking | Extension endpoint + UI | 康嘉文 | ✅ Done |
| Send feedback for issues/faults | User feedback form | 康嘉文 | ✅ Done |
| Display scooter list availability | Location + availability | 康嘉文 | ✅ Done |
| Display 5 locations on visual map | AutoNavi Map API | 康嘉文 | ✅ Done |
| View combined daily income (week) | Statistics endpoint | 康嘉文 | ✅ Done |
| Plot weekly income graphically | Chart.js integration | 康嘉文 | ✅ Done |
| Discount logic | Frequent users, students, seniors | 康嘉文 | ✅ Done |
| Multi-client concurrency | Connection pooling | 康嘉文 | ✅ Done |
| Responsive UI | Mobile/tablet/desktop | 康嘉文 | ✅ Done |
| Accessibility improvements | WCAG AA compliance | 康嘉文 | ✅ Done |
| E2E testing | Playwright tests | 梁加桐 | ✅ Done |
| Key branch tests (booking/scooter service) | Unit tests | 梁加桐 | ✅ Done |
| CI coverage gate | 60% target achieved | 梁加桐 | ✅ Done |
| Guard tests | Input validation, security | 梁加桐 | ✅ Done |
| Issue management | Labels, milestones, bug tracking | 梁加桐 | ✅ Done |
| Wiki & technical documentation | Sprint 2 docs | 刘睿希 | ✅ Done |
| System architecture updates | Diagrams | 刘睿希 | ✅ Done |
| Code review facilitation | 1+ approval per PR | 刘睿希 | ✅ Done |

### 1.3 Demonstration

**Deliverable software increments**:
1. **Map Integration** – AutoNavi Map showing 5 scooter locations
2. **Booking Workflow** – Email confirmation, extension, status updates
3. **Admin Features** – Staff booking for unregistered users
4. **Statistics Dashboard** – Weekly income with Chart.js graph
5. **Discount System** – Automatic discounts based on user type
6. **Responsive UI** – Works on mobile, tablet, desktop
7. **Accessibility** – Colour contrast, font sizing, keyboard navigation

*[Screenshots/demo recording link inserted here]*

### 1.4 Burndown Chart Analysis
```markdown
Remaining Work (Story Points)
    |
 30 |●
    |  \
 25 |   \
    |    ●
 20 |     \
    |      ●
 15 |       \
    |        ●
 10 |         \
    |          ●
  5 |           \
    |            ●
  0 |_______________ Time
    W1   W2   W3   W4
    (3/14-3/20-3/27-4/3-4/10)
```
**Analysis**:
- Sprint 2 duration: 4 weeks (3/14 - 4/10)
- Week 1: Map API integration and initial backend work completed
- Week 2: Most Priority 2 features completed as planned
- Week 3: Remaining features + testing infrastructure
- Week 4: Bug fixes, integration testing, and demo preparation

### 1.5 Technical Decisions & Outcomes

| Decision | Result |
| :--- | :--- |
| Map API | AutoNavi (Gaode) Map ✅ |
| Charting library | Chart.js ✅ |
| E2E testing | Playwright ✅ |
| Coverage target | 60% (achieved 62%) ✅ |
| Standup frequency | Twice weekly (Mon + Thu) ✅ |
| Code review | Mandatory 1 approval per PR ✅ |

### 1.6 Product Backlog Update

Sprint 2 completed all Priority 2 features. Remaining priorities (Priority 3+) will be evaluated for Sprint 3.

---

## 2. Sprint Retrospective

### 2.1 What Went Well

- ✅ **Increased standup frequency** improved coordination
- ✅ **Code review process** caught 3 potential bugs before merge
- ✅ **Testing infrastructure** (E2E, coverage gate) built quality confidence
- ✅ **Map API integration** completed without major issues
- ✅ **All 15 Priority 2 features** delivered on time

### 2.2 What Can Be Improved

| Improvement | Description |
| :--- | :--- |
| 🔄 **Early testing integration** | Tests started after features; start testing in parallel next sprint |
| 🔄 **Documentation during coding** | Technical docs updated after implementation; write as code is written |
| 🔄 **Performance testing** | Not covered; consider load testing for concurrency feature |
| 🔄 **Deployment automation** | Still manual Docker build; add CD pipeline |

### 2.3 Velocity Analysis

| Metric | Sprint 1 | Sprint 2 |
| :--- | :--- | :--- |
| Issues completed | 16 | 15 (Priority 2) + 7 (testing/process) = 22 |
| Story points | ~34 | ~45 |
| Duration | 23 days | 28 days |
| Velocity (pts/week) | ~10.3 | ~11.25 |

**Sprint 3 Suggested Capacity**: 35-40 story points

### 2.4 Team Health

| Dimension | Sprint 1 | Sprint 2 |
| :--- | :--- | :--- |
| Team collaboration | 4.5 | 4.5 |
| Technical confidence | 3.5 → 4.0 | 4.0 |
| Workload | 4.0 | 3.8 (slightly higher due to 15 features) |
| Tool proficiency | 3.5 → 4.0 | 4.0 |
| Overall satisfaction | 4.0 | 4.2 |

---

## 3. Upcoming Meetings

| Meeting | Date | Duration |
| :--- | :--- | :--- |
| Sprint 2 Review | 2026/04/10 | 30-45 min |
| Sprint 2 Retrospective | 2026/04/10 | 30 min |
| Sprint 3 Planning | 2026/04/11 | 1 hour |

---

**Document prepared by**: 刘睿希
**Reviewed by**: 康嘉文, 梁加桐
**Date**: 2026/04/10