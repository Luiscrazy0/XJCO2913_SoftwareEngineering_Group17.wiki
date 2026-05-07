# Sprint 4 Planning Meeting

- **Date**: April 29, 2026
- **Time**: 2 hours
- **Location / Online**: Online
- **Chair (Scrum Master)**: Ruixi Liu
- **Note Taker**: Jiatong Liang
- **Attendees**: Ruixi Liu, Jiatong Liang, Jiawen Kang
- **Absentees**: NONE

## Meeting Goal

- Review Sprint 3 achievements and lessons learned
- Audit current system against CW2 85-point rubric (2026-04-29)
- Identify 4 P0 defects and 5 critical gaps requiring immediate remediation
- Extract Sprint 4 requirements for final delivery
- Assign tasks across 42 stories in 8 epics
- Ensure Docker deployment, complete rental lifecycle, and full documentation

## Discussion Summary

### Sprint 3 Retrospective

- **Achievements**: All Priority 3 features (IDs 14, 15) completed; feedback prioritization and high-priority view operational; CI pipeline stabilized with 70% coverage gate
- **Lessons Learned**: 
  - Testing gaps remain (frontend component tests missing)
  - Payment modal uses alert() — not demo-ready
  - No Docker containerization → deployment friction
  - Wiki documentation incomplete for final assessment

### CW2 Rubric Audit Findings (2026-04-29)

**4 P0 Defects Identified:**

| # | Defect | Impact |
|---|--------|--------|
| 1 | Payment-Booking non-atomic | Phantom payments: money deducted, order not confirmed |
| 2 | No pagination on lists | OOM crash at 1000+ records |
| 3 | Hardcoded secret fallback | System runs silently in insecure state |
| 4 | Health check endpoint empty shell | Orchestration can't determine service liveness |

**Backlog 25 Items Audit:**
- ✅ Completed: 9 items (user auth, payment card CRUD, password hashing, employee booking, scooter status, extend/cancel, feedback submit/priority/high-priority view)
- ⚠️ Partial: 11 items (price visibility, booking-station association, payment modal, email service mock, revenue charts mock, discount integration, concurrency limits, responsive UI, accessibility)
- ❌ Missing: 5 items (**ID16: vehicle fee configuration**, ID8: pickup guidance, ID21: chart library, ID23: pagination/rate-limit, deployment docs)

**CW2 Score Projection:**

| Category | Status | Gap |
|----------|--------|-----|
| GitHub (20/50) | ⚠️ | Missing milestone binding, labels, project board |
| Code Quality (15/50) | ⚠️ | No frontend tests, CI missing frontend, no Docker |
| Wiki (15/50) | ❌ | Missing meeting records, ER diagram, test report, user manual, backlog tracker, deployment guide |
| Demo (10/85) | ⚠️ | Missing IN_PROGRESS state, cost estimate, pickup/return, payment not alert |

### Sprint 4 Strategy

**Decision: Adopt Station-based Architecture**

Free-floating approach abandoned → Station-based model adopted:
- Physical anchor points (libraries, gyms, canteens) as pickup/return locations
- No hardware dependency (GPS/IoT/Bluetooth not required)
- System-verified state transitions (not relying on device signals)
- Maps show stations with vehicle counts, not individual scooters

**Two-Week Priority Split:**

| Week | Focus | Stories |
|------|-------|---------|
| Week 1 (P0-P1) | Must-have for demo | Docker deployment (6), P0 defects (7), booking experience (5), payment modal (4) |
| Week 2 (P2) | Score improvement | Fee configuration (ID16), chart library (ID21), E2E tests, component tests, wiki documentation |

## Decisions

1. **Adopt Station-based architecture** (replaces Free-Floating from v1.0)
2. **Complete all 25 backlog items** by Sprint 4 end (IDs 16 and 21 finally covered)
3. **Mandatory Docker full-stack containerization** before Week 1 ends
4. **Payment modal replaces alert()** with proper payment state machine
5. **IN_PROGRESS state added** to BookingStatus enum
6. **All list endpoints support pagination** (page/limit with 100 max)
7. **E2E Playwright test** as acceptance gate for demo
8. **Scrum Master delivers wiki documentation** (independent of dev environment)
9. **Tester delivers test strategy + manual test execution** (can delegate automation code to developer)

---

## Sprint 4 Backlog (42 Stories, 8 Epics)

### Epic 1: Core Defect Fixes (P0 — Week 1)

| ID | Title | Assignee | Issue |
|----|-------|----------|-------|
| S4-001 | Payment order atomic transaction (Prisma.$transaction) | Jiawen Kang | [#57](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/57) |
| S4-002 | Payment idempotency key | Jiawen Kang | [#58](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/58) |
| S4-003 | Remove hardcoded secret fallback values | Jiawen Kang | [#59](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/59) |
| S4-004 | Health check endpoint (DB + uptime + memory) | Jiawen Kang | [#60](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/60) |
| S4-005 | Global rate limiting (100 req/60s, sensitive 5 req/60s) | Jiawen Kang | [#61](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/61) |
| S4-006 | List pagination (all endpoints: page/limit, max 100) | Jiawen Kang | [#62](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/62) |
| S4-007 | Database indexes (Booking/Scooter/Payment) | Jiawen Kang | [#63](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/63) |

### Epic 2: Deployment & Environment (P0 — Week 1)

| ID | Title | Assignee | Issue |
|----|-------|----------|-------|
| S4-D01 | Backend Dockerfile (multi-stage, Node 20 Alpine) | Jiawen Kang | [#64](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/64) |
| S4-D02 | Frontend Dockerfile + Nginx (Vite build, reverse proxy) | Jiawen Kang | [#65](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/65) |
| S4-D03 | docker-compose.full.yml (postgres + backend + frontend) | Jiawen Kang | [#66](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/66) |
| S4-D04 | One-click start script + .env template | Jiawen Kang | [#67](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/67) |
| S4-D05 | Demo seed data (3 stations, 15 scooters, 2 demo accounts) | Jiawen Kang | [#68](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/68) |
| S4-D06 | Server deployment verification checklist | Jiawen Kang | [#69](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/69) |

### Epic 3: Booking Experience Upgrade (P1 — Week 1-2)

| ID | Title | Assignee | Issue |
|----|-------|----------|-------|
| S4-008 | GET /bookings/estimate-price endpoint | Jiawen Kang | [#70](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/70) |
| S4-009 | BookingModal real-time price display | Jiawen Kang | [#71](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/71) |
| S4-010 | BookingModal station info + address | Jiawen Kang | [#72](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/72) |
| S4-011 | Booking success modal with pickup guidance | Jiawen Kang | [#73](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/73) |
| S4-012 | Eliminate map-to-booking full-page reload | Jiawen Kang | [#74](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/74) |

### Epic 4: Payment Closure (P1 — Week 2)

| ID | Title | Assignee | Issue |
|----|-------|----------|-------|
| S4-013 | PaymentModal component (replace alert()) | Jiawen Kang | [#75](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/75) |
| S4-014 | Payment success/failure handling | Jiawen Kang | [#76](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/76) |
| S4-015 | Payment card list integration | Jiawen Kang | [#77](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/77) |
| S4-016 | Payment history display | Jiawen Kang | [#78](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/78) |

### Epic 5: Ride Lifecycle (P1 — Week 2-3)

| ID | Title | Assignee | Issue |
|----|-------|----------|-------|
| S4-017 | POST /bookings/:id/start-ride endpoint | Jiawen Kang | [#79](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/79) |
| S4-018 | POST /bookings/:id/end-ride endpoint | Jiawen Kang | [#80](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/80) |
| S4-019 | StartRideModal component | Jiawen Kang | [#81](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/81) |
| S4-020 | EndRideModal component | Jiawen Kang | [#82](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/82) |
| S4-021 | Ride timer (real-time duration + cost) | Jiawen Kang | [#83](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/83) |
| S4-022 | State machine: add IN_PROGRESS | Jiawen Kang | [#84](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/84) |

### Epic 6: Station Awareness (P2 — Week 3)

| ID | Title | Assignee | Issue |
|----|-------|----------|-------|
| S4-023 | Nearby station list in EndRideModal (sorted by distance) | Jiawen Kang | [#85](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/85) |
| S4-024 | BookingCard show pickup/return stations | Jiawen Kang | [#86](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/86) |
| S4-025 | Map marker coloring by available scooters (green≥3, orange 1-2, red 0) | Jiawen Kang | [#87](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/87) |
| S4-026 | Booking schema: pickupStationId + returnStationId | Jiawen Kang | [#88](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/88) |
| S4-040 | **Fee configuration interface (Backlog ID16)** | Jiawen Kang | [#89](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/89) |

### Epic 7: Observability & Ops (P2 — Week 3-4)

| ID | Title | Assignee | Issue |
|----|-------|----------|-------|
| S4-027 | Request tracking middleware (request ID throughout lifecycle) | Jiawen Kang | [#90](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/90) |
| S4-028 | Structured logging (JSON format with trace ID) | Jiawen Kang | [#91](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/91) |
| S4-029 | Amap circuit breaker (timeout + retry + fallback) | Jiawen Kang | [#92](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/92) |

### Epic 8: Frontend Polish (P2 — Week 4)

| ID | Title | Assignee | Issue |
|----|-------|----------|-------|
| S4-031 | "Return to my location" button on map | Jiawen Kang | [#93](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/93) |
| S4-032 | Map loading skeleton screen | Jiawen Kang | [#94](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/94) |
| S4-033 | Success animation (booking/payment checkmark zoom) | Jiawen Kang | [#95](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/95) |
| S4-034 | E2E Playwright full rental flow | Jiatong Liang (script) / Jiawen Kang (implementation) | [#96](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/96) |
| S4-035 | Frontend component tests (BookingModal, PaymentModal, StartRideModal, EndRideModal) | Jiatong Liang (scenarios) / Jiawen Kang (code) | [#97](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/97) |
| S4-041 | **Chart library integration (Recharts - Backlog ID21)** | Jiawen Kang | [#98](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/98) |

---

## Scrum Master Deliverables (Independent - No Code)

| ID | Deliverable | Assignee | Issue |
|----|-------------|----------|-------|
| SM-1 | Sprint 4 Milestone + Issues (all 42 stories with labels) | Ruixi Liu | [#99](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/99) |
| SM-2 | Sprint 4 Project Board (To Do / In Progress / Done) | Ruixi Liu | [#100](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/100) |
| SM-3 | Sprint 4 planning meeting record (this document) | Ruixi Liu | [#101](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/101) |
| SM-4 | Standup meeting records ×4 (weeks 1-4) | Ruixi Liu | [#102](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/102) |
| SM-5 | Sprint 4 review meeting record | Ruixi Liu | [#103](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/103) |
| SM-6 | Meeting attendance summary table | Ruixi Liu | [#104](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/104) |
| SM-7 | Backlog 25 items completion tracker | Ruixi Liu | [#105](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/105) |
| SM-8 | GitHub labels configuration (bug, feature, testing, deployment, documentation, P0, P1, P2) | Ruixi Liu | [#106](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/106) |

---

## Tester Deliverables

| ID | Deliverable | Assignee | Issue |
|----|-------------|----------|-------|
| T-1 | Test strategy document (Wiki) | Jiatong Liang | [#107](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/107) |
| T-2 | Manual test case checklist (10-15 scenarios) | Jiatong Liang | [#108](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/108) |
| T-3 | Manual test execution record (with screenshots) | Jiatong Liang | [#109](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/109) |
| T-4 | Backend unit tests (transaction rollback, startRide/endRide) | Jiatong Liang (scenarios) / Jiawen Kang (code) | [#110](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/110) |
| T-5 | Frontend component tests (4 modals) | Jiatong Liang (scenarios) / Jiawen Kang (code) | [#111](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/111) |
| T-6 | E2E Playwright script (complete rental flow) | Jiatong Liang (scenarios) / Jiawen Kang (code) | [#112](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/112) |
| T-7 | Test result summary report (pass rate, coverage, bugs) | Jiatong Liang | [#113](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/113) |

---

## Wiki Documentation Requirements (CW2 15/85)

| Document | Deliverable | Assignee | Issue |
|----------|-------------|----------|-------|
| Meeting records | Sprint planning, standups ×4, review (with dates, attendees, decisions) | Ruixi Liu | [#114](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/114) |
| Data model | ER diagram (with new fields: IN_PROGRESS, pickupStationId, returnStationId, actualStartTime) | Jiawen Kang | [#115](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/115) |
| API documentation | Main endpoints request/response specs | Jiawen Kang | [#116](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/116) |
| Test process | Test strategy, coverage, how to run | Jiatong Liang | [#117](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/117) |
| User manual | Complete user journey with screenshots (register→login→book→pay→pickup→ride→return) | Jiawen Kang | [#118](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/118) |
| Backlog tracker | 25 items completion status table | Ruixi Liu | [#119](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/119) |
| Deployment guide | Docker steps, environment variables, demo accounts | Jiawen Kang | [#120](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/120) |

---

## Risks / Issues

| Risk | Severity | Mitigation |
|------|----------|------------|
| Docker configuration fails on target server | High | Test on clean VM before demo; prepare fallback manual start script |
| IN_PROGRESS state breaks existing booking logic | Medium | Search all BookingStatus usage; add comprehensive tests |
| Payment modal integration delays other stories | Medium | Implement mock PaymentModal first; integrate actual API later |
| Chart library integration conflicts with existing CSS | Low | Install Recharts as isolated component; test in isolation |
| E2E flaky due to async timing | Medium | Add retry logic; use data-testid attributes; run with --debug flag |
| Wiki documentation incomplete by demo | Low | SM tracks daily; template-driven approach |

---

## Action Instructions

### Jiawen Kang (Developer):

| # | Instruction |
|---|-------------|
| 1 | **Week 1 Priority**: Fix all 4 P0 defects (atomic payment, pagination, remove hardcoded secrets, health check) |
| 2 | **Week 1 Parallel**: Complete Docker full-stack containerization (backend Dockerfile, frontend Nginx, docker-compose.full.yml, start.sh, seed data) |
| 3 | Implement IN_PROGRESS state and Station schema (pickupStationId, returnStationId, actualStartTime, actualEndTime) |
| 4 | Build estimate-price endpoint + BookingModal real-time price display |
| 5 | Replace alert() with PaymentModal (payment state machine: PENDING → AUTHORIZED → CAPTURED → REFUNDED) |
| 6 | Implement start-ride + end-ride endpoints with StartRideModal + EndRideModal |
| 7 | Add pagination to all list endpoints (scooters, stations, bookings) |
| 8 | Build fee configuration interface (AdminFleetPage - Backlog ID16) |
| 9 | Integrate Recharts library on RevenueStatisticsPage (Backlog ID21) |
| 10 | Write backend unit tests for transaction rollback and ride lifecycle |
| 11 | Write frontend component tests for all 4 modals (specs from Tester) |
| 12 | Write E2E Playwright script (spec from Tester) |
| 13 | Update Wiki: data model ER diagram, API documentation, user manual with screenshots, deployment guide |
| 14 | Participate in daily standups (asynchronous via chat, report progress/blockers) |
| 15 | Ensure all PRs reviewed and merged before code freeze (Week 4 Day 3) |

### Jiatong Liang (Tester):

| # | Instruction |
|---|-------------|
| 1 | Write test strategy document (1 page: test levels, tools, coverage target, honest exclusions) |
| 2 | Write manual test case checklist (10-15 scenarios covering register→login→book→pay→pickup→ride→return→admin) |
| 3 | After Jiawen Kang completes Week 1 features, execute manual tests and record results with screenshots |
| 4 | Write test scenarios for backend unit tests (transaction rollback, startRide validation, endRide re-calculation) — Jiawen Kang implements code |
| 5 | Write test scenarios for frontend component tests (BookingModal, PaymentModal, StartRideModal, EndRideModal) — Jiawen Kang implements code |
| 6 | Write E2E test scenario steps (complete rental flow) — Jiawen Kang implements Playwright script |
| 7 | Produce test result summary report (pass rate, coverage percentage, bug list with status, known unresolved issues) |
| 8 | Document all bugs found in GitHub Issues with label `bug` and screenshot attachments |
| 9 | Participate in final regression testing (Week 4 Day 4-5) |
| 10 | Participate in daily standups (report testing progress and blocking issues) |

### Ruixi Liu (Scrum Master):

| # | Instruction |
|---|-------------|
| 1 | Create Sprint 4 Milestone (deadline = demo day, 2026-05-14) |
| 2 | Create all 42 story issues with IDs, assign to team members, add labels (feature/bug/testing/deployment/documentation/P0/P1/P2) |
| 3 | Create Sprint 4 Project Board (Kanban: To Do / In Progress / Done) and populate with all issues |
| 4 | Document Sprint 4 planning meeting (this document) in Wiki |
| 5 | Schedule and facilitate weekly standup meetings (asynchronous via chat, collect progress each Friday) |
| 6 | Document 4 standup meeting records in Wiki (date, attendees, each member's 2-3 sentences) |
| 7 | Document Sprint 4 review meeting after demo (date, attendees, demo checklist, feedback, team reflections) |
| 8 | Maintain meeting attendance summary table |
| 9 | Track Backlog 25 items completion status — ask Jiawen Kang weekly, update Wiki table |
| 10 | Verify GitHub labels exist and are correctly applied |
| 11 | Ensure all Wiki documentation is complete before code freeze (Week 4 Day 3) |
| 12 | Coordinate with team to resolve blockers (escalate to PO if needed) |
| 13 | Ensure all Sprint 4 milestones are closed before final submission |
| 14 | Participate in daily standups and update action items after each sync |

---

## Action Items Summary

| # | Item | Assignee |
|---|------|----------|
| 1 | Fix 4 P0 defects (atomic payment, pagination, hardcoded secrets, health check) | Jiawen Kang |
| 2 | Docker full-stack containerization (Dockerfiles, compose, start.sh, seed data) | Jiawen Kang |
| 3 | IN_PROGRESS state + Station schema migration | Jiawen Kang |
| 4 | estimate-price endpoint + BookingModal price display | Jiawen Kang |
| 5 | PaymentModal replace alert() | Jiawen Kang |
| 6 | start-ride + end-ride endpoints + modals | Jiawen Kang |
| 7 | Fee configuration interface (Backlog ID16) | Jiawen Kang |
| 8 | Recharts integration (Backlog ID21) | Jiawen Kang |
| 9 | Backend unit tests (transaction, startRide, endRide) | Jiatong Liang (scenarios) / Jiawen Kang (code) |
| 10 | Frontend component tests (4 modals) | Jiatong Liang (scenarios) / Jiawen Kang (code) |
| 11 | E2E Playwright script | Jiatong Liang (scenarios) / Jiawen Kang (code) |
| 12 | Test strategy + manual test cases + execution + report | Jiatong Liang |
| 13 | Sprint 4 Milestone + Issues + Project Board | Ruixi Liu |
| 14 | Meeting records (planning, 4 standups, review) + attendance | Ruixi Liu |
| 15 | Backlog 25 items completion tracker | Ruixi Liu |
| 16 | Wiki documentation (ER diagram, API docs, user manual, deployment guide) | Jiawen Kang |
| 17 | Code review + PR merge coordination | Ruixi Liu |

---

## Demo Preparation Checklist (Week 4)

- [ ] Complete rental flow: register → login → view stations → select scooter → see price → book → pay → pickup → ride → return
- [ ] Price visible BEFORE booking (estimate-price endpoint + BookingModal)
- [ ] Payment uses PaymentModal (no alert())
- [ ] Zero P0 defects open
- [ ] All list endpoints support pagination
- [ ] `bash start.sh` works on clean Ubuntu VM
- [ ] Demo accounts: customer@test.com / demo123, admin@test.com / demo123
- [ ] Wiki fully populated (7 documents)
- [ ] CI pipeline passes (backend + frontend lint/build)
- [ ] E2E test passes on demo environment
- [ ] Chart library displays revenue statistics (Recharts)
- [ ] Fee configuration accessible from admin panel

---

## Timeline

| Phase | Dates | Activities |
|-------|-------|------------|
| Week 1 | Apr 29 – May 5 | Epic 1 (P0 fixes) + Epic 2 (Docker deployment) in parallel |
| Week 2 | May 6 – May 12 | Epic 3 (booking upgrade) + Epic 4 (payment modal) + Epic 5 (ride lifecycle) |
| Week 3 | May 13 – May 19 | Epic 6 (station awareness) + Epic 7 (observability) |
| Week 4 | May 20 – May 26 | Epic 8 (frontend polish) + Wiki finalization + regression testing |
| Code Freeze | May 24 | No changes except bugfixes |
| Deployment Verification | May 24–25 | Full test on target environment |
| Demo Rehearsal | May 25–26 | Dry run of complete presentation |
| Final Demo | May 27 | CW2 assessment presentation |

---

## Next Meeting

- **Date**: May 6, 2026 (Weekly Standup #1)
- **Time**: 10:00 AM (asynchronous via chat)
- **Agenda**: Progress review for Week 1, blockers identification, adjust priorities if needed

---

*Planning Meeting Adjourned: 16:30 UTC+8*