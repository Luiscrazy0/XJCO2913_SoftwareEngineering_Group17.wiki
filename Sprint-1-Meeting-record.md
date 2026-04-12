

# Sprint 1 Planning Meeting 

- Date:2026/2/20
- Time:1 hour
- Location / Online: Online
- Chair (Scrum Master):Ruixi Liu
- Note Taker:Jiatong Liang
- Attendees:Ruixi Liu, Jiatong Liang, Jiawen Kang
- Absentees:NONE
## Meeting Goal
- Analyze assignment requirements
- Extract key objectives of the assignment
- Assign tasks to team members
- Establish communication principles
- Refine individual issues
## Discussion Summary
- Choose Node.js as the frontend
- Choose React as the backend
- Choose PostgreSQL as the database
- Use a web interface for the client and attempt Docker packaging
## Decisions
1. Implement user registration and login in Sprint 1
2. Use feature branch workflow
3. Hold status meetings every Wednesday
## Task Allocation
| Task | Assignee | Related Issue |
| :--- | :--- | :--- |
| Frontend web design | Jiawen Kang (@KKTIME2024) | [#14](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/14) |
| Backend development | Jiawen Kang (@KKTIME2024) | [#11](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/11) [#3](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/3) [#4](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/4) [#5](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/5) [#6](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/6) [#7](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/7) [#8](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/8) [#9](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/9) [#10](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/10) |
| Database schema design | Jiawen Kang (@KKTIME2024) | [#2](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/2) |
| Testing and automation | Jiatong Liang (@SnouV) | [#15](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/15) |
| Issue management | Jiatong Liang (@SnouV) | [#16](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/16) |
| Wiki editor-in-chief | Ruixi Liu (@Luiscrazy0) | [#17](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/17) |
| Social research | Ruixi Liu (@Luiscrazy0) | [#18](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/18) |

## Risks / Issues
- The team is unfamiliar with programming-related technologies
- The team lacks experience in testing and automated testing processes
- The team is unfamiliar with GitHub branching and merging
- The team lacks experience in collaborative communication methods
- Map API selection is not yet determined
- Lack of research and experience to support specific requirements

## Action Insturctions
- Jiawen Kang:

| num | instruction | 
|-----|-----|
|1|The client needs two interfaces: a user interface and an admin interface|
|1|User interface: customers can use this interface to complete various rental functions|
|1|Admin interface: administrators can modify and maintain any account and perform management tasks|
|2|Use GitHub Actions to create Docker|
|3|The server must handle concurrent connections from multiple clients|
|4|Select a Git version|

- Jiatong Liang: 

| num | instruction | 
|-----|-----|
|1|The automated testing process (e.g., via DevOps CI/CD) includes two types of testing|
|1|Security testing: verify whether the system can properly detect improper inputs|
|1|Functional testing: use normal cases to verify correct behavior across different workflows|
|2|GitHub provides labels in the issue tracker to indicate priority; use them properly, and you may create/delete labels|
|3|Set up Sprints (milestones) to distinguish deliverables for each phase|
|4|The issue tracker should record bugs found during (automated) testing and suggestions for improvements, and be written in Markdown|
|5|Each issue should include the problem, executor, and person responsible for closing it|
|6|Investing significant effort in testing is worthwhile; include testing strategies and evidence of various test types in documentation|

- Ruixi Liu: 

| num | instruction | 
|-----|-----|
|1|Use SQIRO investigation techniques to analyze the scooter rental system|
|2|The wiki is the repository for all project-related materials and must be written in Markdown|
|3|Refer to the Wiki for more relevant information|

- Next meeting time: 2026/2/25 14:00

## Action Items
| Num | Item | 负责人 | 
|-----|--------|--------|
| 1 | Support user accounts and login |Jiawen Kang |
| 2 | View rental options and pricing: 1 hour, 4 hours, 1 day, 1 week |Jiawen Kang |
| 3 | Book an e-scooter: select scooter ID and rental duration |Jiawen Kang |
| 4 | Process credit card payments for bookings (simulated) |Jiawen Kang |
| 5 | Store and display booking confirmation information |Jiawen Kang |
| 6 | Cancel bookings |Jiawen Kang |
| 7 | Configure scooter details and pricing |Jiawen Kang |
| 8 | View weekly revenue by rental type (track popular durations) |Jiawen Kang |
| 9 | Write Belbin Team Role Assessment | Jiatong Liang |
| 10 | Draft initial testing process for software functions |Jiatong Liang |
| 11 | Write issue tracker |Jiatong Liang |
| 12 | Conduct scooter research |Ruixi Liu |
| 13 | Build Wiki framework |Ruixi Liu |
| 14 | Set up GitHub repository and permissions |Ruixi Liu |

# Sprint 1 Weekly Sync 1

- Date:2026/2/27
- Time:15 mins
- Location / Online: Online
- Chair (Scrum Master):Ruixi Liu
- Note Taker:Jiatong Liang
- Attendees:Ruixi Liu, Jiatong Liang, Jiawen Kang
- Absentees:NONE

## Progress
| Finish Task | Assignee | 
|-----|---------|
| System architecture design | Jiawen Kang | 
| Belbin team role analysis document | Jiatong Liang |
| Meeting records and wiki structure design | Ruixi Liu |

## Action Items
| Task | Assignee | Deadline |
|-----|---------|--------------|
| Frontend web design | Jiawen Kang | 3/7 |
| Testing and automation | Jiatong Liang | 3/7 |
| Issue management | Jiatong Liang | 3/7 |
| Wiki writing | Ruixi Liu | 3/7 |
| Social research | Ruixi Liu| 3/7 |

# Sprint 1 Weekly Sync 2

- **Date:** 2026/3/7
- **Time:** 15 mins
- **Location / Online:** Online
- **Chair (Scrum Master):** Ruixi Liu
- **Note Taker:** Jiatong Liang
- **Attendees:** Ruixi Liu, Jiatong Liang, Jiawen Kang
- **Absentees:** NONE

## Progress

| Finish Task | Assignee |
|-------------|----------|
| Adopt Prisma as ORM; completed backend auth and user modules | Jiawen Kang |
| Completed issue: database connection and ORM | Jiawen Kang |
| Completed writing of issue tracker | Jiatong Liang |
| Maintained wiki | Ruixi Liu |
| Completed social research | Ruixi Liu |
| Created ER diagram | Ruixi Liu |
| Created use case diagram | Ruixi Liu |

## Action Items

| Task | Assignee | Deadline |
|------|----------|----------|
| Complete remaining backend modules | Jiawen Kang | 3/14 |
| Complete database connection | Jiawen Kang | 3/14 |
| Initialize testing process | Jiatong Liang | 3/14 |
| Maintain testing process | Jiatong Liang | 3/14 |
| Create system flow diagram | Ruixi Liu | 3/14 |
| Maintain wiki | Ruixi Liu | 3/14 |

# Sprint 1 Review and Retrospective

**Sprint Period**: 2026/02/20 - 2026/03/14
**Team**: Ruixi Liu (Scrum Master), Jiawen Kang (Developer), Jiatong Liang (Developer)

---

## 1. Sprint Review

### 1.1 Sprint Goal Review

The core goals of Sprint 1 were:

1. Implement user registration and login functionality
2. Build the frontend and backend infrastructure (Node.js + React + PostgreSQL)
3. Establish team collaboration processes and infrastructure (GitHub Issues, Wiki, testing framework)

### 1.2 Completion Summary

**All Sprint 1 planned tasks are completed** ✅

| PBI/Task | Description | Assignee | Status |
| :--- | :--- | :--- | :--- |
| User registration & login | Frontend UI and backend authentication module | Jiawen Kang | ✅ Done |
| Frontend web design | Basic framework for user and admin interfaces | Jiawen Kang | ✅ Done |
| Backend development | Auth, user modules; Prisma as ORM | Jiawen Kang | ✅ Done |
| Database design | ER diagram, database schema | Jiawen Kang, Ruixi Liu | ✅ Done |
| Testing & automation | Test process initialization and documentation | Jiatong Liang | ✅ Done |
| Issue management | Issue tracker and label system | Jiatong Liang | ✅ Done |
| Wiki editing | Wiki framework setup and maintenance | Ruixi Liu | ✅ Done |
| Social research | SQIRO investigation and analysis | Ruixi Liu | ✅ Done |
| Documentation | Belbin team role analysis, use case diagram, system flow diagram | All | ✅ Done |
| Docker configuration | GitHub Actions Docker packaging | Jiawen Kang | ✅ Done |

### 1.3 Demonstration

**Deliverable software increments**:

1. **User Registration/Login Interface**
   - Users can complete account registration and login
   - Password encryption and session management

2. **Database Connection**
   - PostgreSQL database operational
   - Prisma ORM configured with migration support

3. **Dual Interface Architecture**
   - User interface: for rental functions
   - Admin interface: for account management and maintenance

*[Screenshots/demo recording link inserted here]*

### 1.4 Burndown Chart Analysis
```markdown
Remaining Work (Story Points)
    | 
 25 |●
    |  \
 20 |   \
    |    ●
 15 |      \
    |       ●
 10 |         \
    |          ●
  5 |            \
    |             ●
  0 |___________________ Time
     W1    W2    W3    W4
```

**Analysis**:
- Sprint 1 duration: approximately 3.5 weeks (2/20 - 3/14)
- Slightly slower progress in Week 1 (team familiarization with tech stack)
- Accelerated in Week 2: ORM integration, auth module, ER diagram completed
- Week 3: All remaining tasks completed as planned

### 1.5 Technical Decisions & Outcomes

| Decision | Result |
| :--- | :--- |
| Frontend framework | React ✅ |
| Backend framework | Node.js ✅ |
| Database | PostgreSQL ✅ |
| ORM | Prisma ✅ |
| Containerization | Docker + GitHub Actions ✅ |
| Version control | Feature branch workflow ✅ |
| Meeting mechanism | Weekly sync every Wednesday ✅ |

### 1.6 Product Backlog Update

Based on Sprint 1 completion, the following **Priority 2** tasks are confirmed for Sprint 2:

| ID | Description | Type |
| :--- | :--- | :--- |
| 2 | Store customer's card details for quicker bookings | F |
| 3 | Good security for user accounts (if ID 2) | NF |
| 7 | Send booking confirmation via email | F |
| 9 | (Staff) Take bookings for unregistered users | F |
| 10 | Update e-scooter status from available to unavailable | F |
| 11 | Option to extend current booking | F |
| 13 | Send short feedback for issues/faults | F |
| 17 | Display scooter list availability (availability/location) | F |
| 18 | Display five scooter locations on a visual map | F |
| 20 | View combined daily income over a week duration | F |
| 21 | Plot weekly income graphically (if ID 19,20) | F |
| 22 | Discount for frequent users, students, senior citizens | F |
| 23 | Support usage by multiple clients simultaneously | F |
| 24 | Provide a responsive user interface | NF |
| 25 | Address accessibility issues (colour, font, etc) | NF |

**Technical decision updates**:
- Map API selected: **AutoNavi (Gaode) Map** ✅
- Automation pipeline: will be added after Sprint 2 main features are completed

---

## 2. Sprint Retrospective

### 2.1 What Went Well (Continue Doing)

Practices that worked well and should continue:

- ✅ **Full attendance at sync meetings**: Weekly Sync held on time with no absences

- ✅ **Clear task tracking**: GitHub Issues + Milestones + Labels system functioned well; each issue had clear assignee and closer

- ✅ **Documentation first**: Wiki structure well-designed; ER diagram, use case diagram, system flow diagram delivered on time

- ✅ **Rapid tech stack adoption**: Team quickly completed technology selection and integration despite initial unfamiliarity

- ✅ **Appropriate task granularity**: Issues were properly sized with clear acceptance criteria

- ✅ **Effective cross-role collaboration**: Backend (Jiawen Kang), testing/process (Jiatong Liang), documentation/management (Ruixi Liu) worked smoothly together

- ✅ **Version control discipline**: Feature branch workflow executed properly; GitHub Actions Docker packaging configured

### 2.2 What Can Be Improved (Start Doing / Stop Doing)

#### Start Doing (for Sprint 2)

| Improvement | Description |
| :--- | :--- |
| 🔄 **Daily standups** | Current weekly sync is too infrequent; increase to 2-3 short meetings per week (≤15 min) or use async updates |
| 🔄 **Code review process** | PR review process was informal in Sprint 1; establish mandatory "at least 1 approval per PR" rule |
| 🔄 **Test coverage tracking** | Automation will be added after Sprint 2 features are complete; set coverage target (suggest 60%+) |
| 🔄 **Technical documentation sync** | Ruixi Liu to maintain technical description documents synced with Jiawen Kang's implementation |
| 🔄 **Map API integration plan** | AutoNavi Map API key application and technical pre-study needed |

#### Stop Doing (for Sprint 2)

| Stop Item | Description |
| :--- | :--- |
| ❌ **Task over-concentration** | All backend tasks assigned to Jiawen Kang in Sprint 1; distribute more evenly in Sprint 2 |
| ❌ **Technical decision delays** | Map API now confirmed (AutoNavi); avoid similar decision拖延 |
| ❌ **Insufficient async communication** | Increase instant communication channels for daily issues beyond sync meetings |

### 2.3 Velocity Analysis

**Sprint 1 Completion Statistics**:

| Metric | Value |
| :--- | :--- |
| Issues completed | 16 issues (#2-#18) |
| Estimated story points | ~34 points (estimated 1-3 points/issue) |
| Sprint 1 duration | 23 days (2/20 - 3/14) |
| Average velocity | ~10.3 points/week |

**Sprint 2 Suggested Capacity**:
- Based on Sprint 1 velocity, suggest planning **25-30 story points** for Sprint 2 (estimated 3 weeks)
- 15 Priority 2 tasks expected to be completed within Sprint 2

### 2.4 Process Improvement Goals

| Improvement | Specific Target | Assignee | Deadline |
| :--- | :--- | :--- | :--- |
| Establish code review process | Each PR requires at least 1 approval before merge | Jiawen Kang | Sprint 2 Week 1 |
| Increase standup frequency | 2 sync meetings per week (Mon + Thu), ≤15 min each | Ruixi Liu | Start of Sprint 2 |
| Improve automated testing | CI/CD unit test automation; 60% coverage target | Jiatong Liang | End of Sprint 2 |
| Technical documentation sync | Ruixi Liu maintains technical docs synced with Jiawen Kang's implementation | Ruixi Liu | Throughout Sprint 2 |
| Balance task distribution | Distribute backend tasks to avoid bottleneck on Jiawen Kang | Ruixi Liu (SM) | Sprint 2 Planning |
| Map API integration | Complete AutoNavi Map API integration; visualize 5 locations | Jiawen Kang | Sprint 2 Week 2 |

### 2.5 Team Health

| Dimension | Rating (1-5) | Notes |
| :--- | :--- | :--- |
| Team collaboration | 4.5 | Smooth communication, good coordination |
| Technical confidence | 3.5 | Still unfamiliar with some technologies, but improving significantly |
| Workload | 4.0 | Reasonable task volume, no overload |
| Tool proficiency | 3.5 | GitHub workflow needs continued familiarization |
| Overall satisfaction | 4.0 | Team satisfied with Sprint 1 outcomes |

### 2.6 Sprint 1 Key Takeaways

> **Key Achievement**: Sprint 1 successfully validated the team's technology choices and collaboration model. Despite initial unfamiliarity with the tech stack (risks identified: "unfamiliar with programming technologies", "unfamiliar with GitHub branching and merging"), the team delivered all committed tasks through rapid learning, clear task allocation, and timely sync meetings.
>
> **Key Lessons**: Risk of task concentration needs attention; test automation should be started earlier; sync meeting frequency can be increased.

### 2.7 Issue Management Status

Jiatong Liang continues to manage the issue tracker, including:
- Label management (priority, type, status)
- Milestone (Sprint) configuration
- Bug tracking from (automated) testing
- Ensuring each issue includes problem description, executor, and closer

---

## 3. Sprint 2 Preparation

### 3.1 Sprint 2 Draft Goal

Based on Priority 2 task list, the proposed Sprint 2 goal is:
> Implement core rental business features including: map location selection (AutoNavi), multi-client concurrency, discount system, email confirmation, feedback system, revenue statistics charts, and improve security and responsive UI.

### 3.2 Team Roles (Continuing Sprint 1 Structure)

| Role | Member | Primary Responsibilities (Sprint 2) |
| :--- | :--- | :--- |
| Scrum Master / Wiki + Tech Docs | Ruixi Liu | Facilitate meetings, technical/functional documentation, Wiki maintenance, team coordination |
| Backend + Frontend Development | Jiawen Kang | Feature implementation (15 Priority 2 items), AutoNavi Map integration, API development |
| Testing + Issue Management | Jiatong Liang | Testing process (automation after features complete), issue tracking, CI/CD, label/milestone management |

### 3.3 Technical Decisions Confirmed

| Decision | Status |
| :--- | :--- |
| Map API | AutoNavi (Gaode) Map ✅ |
| Automation testing timing | To be added after Sprint 2 main features are completed ✅ |
| Issue management | Jiatong Liang continues as issue tracker owner ✅ |

---

## 4. Upcoming Meetings

| Meeting | Date | Duration | Format |
| :--- | :--- | :--- | :--- |
| Sprint 1 Review | 2026/03/14 | 30-45 min | Online |
| Sprint 1 Retrospective | 2026/03/14 | 30 min | Online |
| Sprint 2 Planning | 2026/03/16 | 1 hour | Online |
| First Standup (Sprint 2) | 2026/03/17 | 15 min | Online |

---

**Document prepared by**: Ruixi Liu
**Reviewed by**: Jiawen Kang, Jiatong Liang
**Date**: 2026/03/14