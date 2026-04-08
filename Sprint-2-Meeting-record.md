```markdown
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
```