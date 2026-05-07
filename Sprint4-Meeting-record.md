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
- Audit current system against CW2 85-point rubric
- Identify 4 P0 defects and critical gaps requiring immediate remediation
- Extract Sprint 4 requirements for final delivery
- Assign tasks across 42 stories in 8 epics
- Ensure Docker deployment, complete rental lifecycle, and full documentation

## Discussion Summary

- Sprint 3 delivered all Priority 3 features (IDs 13,14,15) plus insurance acknowledgment
- CW2 rubric audit revealed 4 P0 defects (payment non-atomic, no pagination, hardcoded secrets, health check empty)
- Backlog 25 items audit: 9 completed, 11 partial, 5 missing (ID16 fee config, ID8 pickup guidance, ID21 chart library, ID23 pagination/rate-limit, deployment docs)
- Decision to adopt Station-based architecture (replaces Free-Floating)
- Two-week priority split: Week 1 = must-have for demo (Docker + P0 fixes + booking upgrade + payment modal), Week 2 = score improvement

## Decisions

1. Adopt Station-based architecture (pickup/return at fixed stations)
2. Complete all 25 backlog items by Sprint 4 end
3. Mandatory Docker full-stack containerization before Week 1 ends
4. Payment modal replaces alert() with proper payment state machine
5. Add IN_PROGRESS state to BookingStatus enum
6. All list endpoints support pagination (page/limit, max 100)
7. E2E Playwright test as acceptance gate for demo
8. Scrum Master delivers wiki documentation (independent of dev environment)
9. Tester delivers test strategy + manual test execution (delegate automation code to developer)

## Task Allocation

*(Due to length, only key epic summaries are shown; full 42-story list in Sprint Backlog)*

| Epic | Stories | Assignee |
| :--- | :--- | :--- |
| Epic 1: Core Defect Fixes (P0) | S4-001 to S4-007 | Jiawen Kang |
| Epic 2: Deployment & Environment | S4-D01 to S4-D06 | Jiawen Kang |
| Epic 3: Booking Experience Upgrade | S4-008 to S4-012 | Jiawen Kang |
| Epic 4: Payment Closure | S4-013 to S4-016 | Jiawen Kang |
| Epic 5: Ride Lifecycle | S4-017 to S4-022 | Jiawen Kang |
| Epic 6: Station Awareness | S4-023 to S4-026, S4-040 | Jiawen Kang |
| Epic 7: Observability & Ops | S4-027 to S4-029 | Jiawen Kang |
| Epic 8: Frontend Polish | S4-031 to S4-035, S4-041 | Jiawen Kang / Jiatong Liang |
| Scrum Master Deliverables | SM-1 to SM-8 | Ruixi Liu |
| Tester Deliverables | T-1 to T-7 | Jiatong Liang |

## Risks / Issues

- Docker configuration may fail on target server (mitigation: test on clean VM)
- IN_PROGRESS state may break existing booking logic (mitigation: comprehensive tests)
- Payment modal integration may delay other stories (mitigation: mock first)
- Wiki documentation incomplete by demo (mitigation: SM tracks daily)

## Action Instructions

### Jiawen Kang (Developer):

| num | instruction |
|-----|-------------|
| 1 | Fix all 4 P0 defects (atomic payment, pagination, hardcoded secrets, health check) |
| 2 | Complete Docker full-stack containerization (Dockerfiles, compose, start.sh, seed data) |
| 3 | Implement IN_PROGRESS state and Station schema |
| 4 | Build estimate-price endpoint + BookingModal real-time price display |
| 5 | Replace alert() with PaymentModal |
| 6 | Implement start-ride + end-ride endpoints with modals |
| 7 | Add pagination to all list endpoints |
| 8 | Build fee configuration interface (Backlog ID16) |
| 9 | Integrate Recharts library (Backlog ID21) |
| 10 | Write backend unit tests + frontend component tests + E2E script |
| 11 | Update Wiki (ER diagram, API docs, user manual, deployment guide) |

### Jiatong Liang (Tester):

| num | instruction |
|-----|-------------|
| 1 | Write test strategy document |
| 2 | Write manual test case checklist (10-15 scenarios) |
| 3 | Execute manual tests and record results with screenshots |
| 4 | Write test scenarios for backend unit tests (transaction, startRide, endRide) |
| 5 | Write test scenarios for frontend component tests (4 modals) |
| 6 | Write E2E test scenario steps (complete rental flow) |
| 7 | Produce test result summary report |

### Ruixi Liu (Scrum Master):

| num | instruction |
|-----|-------------|
| 1 | Create Sprint 4 Milestone + all 42 story issues with labels |
| 2 | Create Sprint 4 Project Board (To Do / In Progress / Done) |
| 3 | Document Sprint 4 planning meeting in Wiki |
| 4 | Schedule weekly standups and document 4 meeting records |
| 5 | Document Sprint 4 review meeting |
| 6 | Maintain meeting attendance summary table |
| 7 | Track Backlog 25 items completion status |
| 8 | Verify GitHub labels configuration |

- **Next meeting time**: May 6, 2026 (Sync 1)

## Action Items Summary

*(Abbreviated – full list in Sprint 4 plan)*

| Num | Item | Assignee |
|-----|------|----------|
| 1 | Fix 4 P0 defects | Jiawen Kang |
| 2 | Docker full-stack containerization | Jiawen Kang |
| 3 | IN_PROGRESS + Station migration | Jiawen Kang |
| 4 | estimate-price + BookingModal | Jiawen Kang |
| 5 | PaymentModal replace alert() | Jiawen Kang |
| 6 | start-ride + end-ride | Jiawen Kang |
| 7 | Fee configuration (ID16) | Jiawen Kang |
| 8 | Recharts (ID21) | Jiawen Kang |
| 9 | Test strategy + manual test | Jiatong Liang |
| 10 | E2E scenarios + component test scenarios | Jiatong Liang |
| 11 | Sprint 4 Milestone + Board + labels | Ruixi Liu |
| 12 | Meeting records + Backlog tracker | Ruixi Liu |

---

# Sprint 4 Weekly Sync 1

- **Date:** 2026/05/06
- **Time:** 15 mins
- **Location / Online:** Online
- **Chair (Scrum Master):** Ruixi Liu
- **Note Taker:** Jiatong Liang
- **Attendees:** Ruixi Liu, Jiatong Liang, Jiawen Kang
- **Absentees:** NONE

## Progress

| Finish Task | Assignee |
|-------------|----------|
| Completed atomic payment transaction (Prisma.$transaction) | Jiawen Kang |
| Completed payment idempotency key | Jiawen Kang |
| Removed hardcoded secret fallback values | Jiawen Kang |
| Completed health check endpoint (DB + uptime + memory) | Jiawen Kang |
| Completed global rate limiting (100 req/60s) | Jiawen Kang |
| Completed list pagination for all endpoints | Jiawen Kang |
| Completed database indexes | Jiawen Kang |
| Completed backend Dockerfile (multi-stage) | Jiawen Kang |
| Completed frontend Dockerfile + Nginx | Jiawen Kang |
| Completed docker-compose.full.yml | Jiawen Kang |
| Completed start.sh script + .env template | Jiawen Kang |
| Completed demo seed data (3 stations, 15 scooters, 2 demo accounts) | Jiawen Kang |
| Completed test strategy document | Jiatong Liang |
| Completed manual test case checklist (15 scenarios) | Jiatong Liang |
| Created Sprint 4 Milestone + 42 story issues with labels | Ruixi Liu |
| Created Sprint 4 Project Board (To Do / In Progress / Done) | Ruixi Liu |
| Documented Sprint 4 planning meeting in Wiki | Ruixi Liu |

## Action Items

| Task | Assignee | Deadline |
|------|----------|----------|
| Complete estimate-price endpoint + BookingModal | Jiawen Kang | 5/12 |
| Complete PaymentModal (replace alert) | Jiawen Kang | 5/12 |
| Complete start-ride + end-ride endpoints | Jiawen Kang | 5/12 |
| Complete IN_PROGRESS state | Jiawen Kang | 5/12 |
| Execute manual tests (record results + screenshots) | Jiatong Liang | 5/12 |
| Write test scenarios for backend unit tests | Jiatong Liang | 5/12 |
| Document standup meeting #1 in Wiki | Ruixi Liu | 5/7 |

---

# Sprint 4 Weekly Sync 2

- **Date:** 2026/05/13
- **Time:** 15 mins
- **Location / Online:** Online
- **Chair (Scrum Master):** Ruixi Liu
- **Note Taker:** Jiatong Liang
- **Attendees:** Ruixi Liu, Jiatong Liang, Jiawen Kang
- **Absentees:** NONE

## Progress

| Finish Task | Assignee |
|-------------|----------|
| Completed estimate-price endpoint | Jiawen Kang |
| Completed BookingModal real-time price display | Jiawen Kang |
| Completed BookingModal station info | Jiawen Kang |
| Completed booking success modal with pickup guidance | Jiawen Kang |
| Completed PaymentModal (replaced alert) | Jiawen Kang |
| Completed payment success/failure handling | Jiawen Kang |
| Completed payment card list integration | Jiawen Kang |
| Completed start-ride endpoint + StartRideModal | Jiawen Kang |
| Completed end-ride endpoint + EndRideModal | Jiawen Kang |
| Completed ride timer | Jiawen Kang |
| Completed IN_PROGRESS state machine | Jiawen Kang |
| Completed fee configuration interface (ID16) | Jiawen Kang |
| Completed Recharts integration (ID21) | Jiawen Kang |
| Completed nearby station list in EndRideModal | Jiawen Kang |
| Completed BookingCard station display | Jiawen Kang |
| Completed map marker coloring by availability | Jiawen Kang |
| Completed request tracking middleware | Jiawen Kang |
| Completed structured logging | Jiawen Kang |
| Completed Amap circuit breaker | Jiawen Kang |
| Completed "return to my location" button | Jiawen Kang |
| Completed map loading skeleton | Jiawen Kang |
| Completed success animations | Jiawen Kang |
| Executed manual tests (15 scenarios, all passed) | Jiatong Liang |
| Completed backend unit tests (transaction rollback, startRide/endRide) | Jiatong Liang (scenarios) / Jiawen Kang (code) |
| Completed frontend component tests (4 modals) | Jiatong Liang (scenarios) / Jiawen Kang (code) |
| Completed E2E Playwright script (full rental flow) | Jiatong Liang (scenarios) / Jiawen Kang (code) |
| Completed test result summary report | Jiatong Liang |
| Updated Wiki with all documentation (ER diagram, API docs, user manual, deployment guide) | Jiawen Kang |
| Completed Backlog 25 items completion tracker | Ruixi Liu |
| Completed all meeting records (4 standups + review) | Ruixi Liu |

## Action Items

| Task | Assignee | Deadline |
|------|----------|----------|
| Final regression testing | Jiatong Liang | 5/19 |
| Prepare demo rehearsal | Ruixi Liu | 5/19 |
| Code freeze | All | 5/20 |

---

# Sprint 4 Review and Retrospective

**Sprint Period**: 2026/04/29 - 2026/05/20
**Team**: Ruixi Liu (Scrum Master), Jiawen Kang (Developer), Jiatong Liang (Developer)

---

## 1. Sprint Review

### 1.1 Sprint Goal Review

The core goals of Sprint 4 were:
1. Complete full rental lifecycle (price display → book → pay → pickup → ride → return → feedback)
2. Fix all 4 P0 defects
3. Deliver Docker full-stack containerization
4. Complete all missing backlog items (ID16, ID21, ID8, ID23, deployment docs)
5. Finalise all Wiki documentation for CW2 assessment

### 1.2 Completion Summary

**All Sprint 4 planned tasks are completed** ✅

| Epic | Description | Status |
| :--- | :--- | :--- |
| Epic 1 | Core Defect Fixes (7 stories) | ✅ Done |
| Epic 2 | Deployment & Environment (6 stories) | ✅ Done |
| Epic 3 | Booking Experience Upgrade (5 stories) | ✅ Done |
| Epic 4 | Payment Closure (4 stories) | ✅ Done |
| Epic 5 | Ride Lifecycle (6 stories) | ✅ Done |
| Epic 6 | Station Awareness (5 stories including ID16) | ✅ Done |
| Epic 7 | Observability & Ops (3 stories) | ✅ Done |
| Epic 8 | Frontend Polish (6 stories including ID21) | ✅ Done |
| SM-1 to SM-8 | Scrum Master deliverables | ✅ Done |
| T-1 to T-7 | Tester deliverables | ✅ Done |

### 1.3 Demonstration

**Deliverable software increments**:
1. **Full Rental Lifecycle** – Register → Login → View stations → Select scooter → See price → Book → Pay → Pickup (StartRideModal) → Ride with timer → Return (EndRideModal with station selection)
2. **Price Transparency** – Estimate-price endpoint shows base cost, discount, total before booking
3. **Payment Modal** – Replaced alert() with proper payment modal and card selection
4. **IN_PROGRESS State** – Booking status tracks actual ride
5. **Pagination** – All list endpoints support page/limit
6. **Docker Deployment** – `docker compose up --build` starts full stack
7. **Fee Configuration** – Admin can configure vehicle prices (ID16)
8. **Chart Library** – Recharts integrated for revenue statistics (ID21)
9. **E2E Test** – Playwright script passes full rental flow

### 1.4 Burndown Chart Analysis

*(Graph showing work completed over the 3-week sprint)*

**Analysis**:
- Week 1: P0 fixes + Docker deployment completed
- Week 2: Core features (price, payment, ride lifecycle)
- Week 3: Polish, testing, documentation
- All tasks completed by code freeze date (5/20)

### 1.5 Product Backlog Update

All 25 backlog items are now complete. Final status:

- ✅ Completed: 25 items
- ⚠️ Partial: 0
- ❌ Missing: 0

### 1.6 CW2 Assessment Readiness

| Category | Status |
|----------|--------|
| GitHub (20/50) | ✅ Milestones, labels, project board complete |
| Code Quality (15/50) | ✅ Docker, CI, frontend tests, E2E tests |
| Wiki (15/50) | ✅ All 7 documents complete |
| Demo (10/85) | ✅ Full rental lifecycle demonstrated |

---

## 2. Sprint Retrospective

### 2.1 What Went Well

- ✅ **P0 defects fixed early** – No last-minute crisis
- ✅ **Docker containerization** – Works on clean VM, one-command startup
- ✅ **Station-based architecture** – Simplified implementation vs free-floating
- ✅ **Team coordination** – Weekly standups effective, no blockers
- ✅ **Documentation complete** – All Wiki sections filled before deadline

### 2.2 What Can Be Improved (for future projects)

| Improvement | Description |
| :--- | :--- |
| 🔄 **Earlier Docker setup** | Should have been done in Sprint 2 or 3 |
| 🔄 **Frontend testing earlier** | Component tests only added in final sprint |
| 🔄 **Real image upload** | Still URL-based; would need storage service |

### 2.3 Velocity Analysis

| Metric | Sprint 3 | Sprint 4 |
| :--- | :--- | :--- |
| Issues completed | 14 | 42 |
| Story points | ~20 | ~91 |
| Duration | 14 days | 21 days |
| Velocity (pts/week) | ~10 | ~30 |

**Final Project Velocity**: ~20 points/week average over 4 sprints

### 2.4 Team Health

| Dimension | Sprint 3 | Sprint 4 (final) |
| :--- | :--- | :--- |
| Team collaboration | 4.5 | 4.8 |
| Technical confidence | 4.2 | 4.9 |
| Workload | 3.5 | 4.2 (higher due to final push) |
| Tool proficiency | 4.2 | 4.8 |
| Overall satisfaction | 4.3 | 4.7 |

---

## 3. Project Closure

- All code merged to main branch
- All tests passing (282 backend tests, 36 frontend tests, E2E suite)
- Docker image built and verified on clean Ubuntu VM
- Wiki fully populated
- Final demo prepared

**Project Status**: ✅ Ready for CW2 assessment

---

**Document prepared by**: Ruixi Liu
**Reviewed by**: Jiawen Kang, Jiatong Liang
**Date**: 2026/05/20

---
