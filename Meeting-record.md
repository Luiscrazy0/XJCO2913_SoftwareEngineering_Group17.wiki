
```md
# Sprint 1 Planning Meeting 

- Date:2026/2/20
- Time:1 hour
- Location / Online: Online
- Chair (Scrum Master):刘睿希
- Note Taker:梁加桐
- Attendees:刘睿希，梁加桐，康嘉文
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
| Frontend web design | 康嘉文 (@KKTIME2024) | [#14](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/14) |
| Backend development | 康嘉文 (@KKTIME2024) | [#11](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/11) [#3](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/3) [#4](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/4) [#5](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/5) [#6](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/6) [#7](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/7) [#8](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/8) [#9](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/9) [#10](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/10) |
| Database schema design | 康嘉文 (@KKTIME2024) | [#2](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/2) |
| Testing and automation | 梁加桐 (@SnouV) | [#15](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/15) |
| Issue management | 梁加桐 (@SnouV) | [#16](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/16) |
| Wiki editor-in-chief | 刘睿希 (@Luiscrazy0) | [#17](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/17) |
| Social research | 刘睿希 (@Luiscrazy0) | [#18](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/18) |

## Risks / Issues
- The team is unfamiliar with programming-related technologies
- The team lacks experience in testing and automated testing processes
- The team is unfamiliar with GitHub branching and merging
- The team lacks experience in collaborative communication methods
- Map API selection is not yet determined
- Lack of research and experience to support specific requirements

## Action Insturctions
- 康嘉文：

| num | instruction | 
|-----|-----|
|1|The client needs two interfaces: a user interface and an admin interface|
|1|User interface: customers can use this interface to complete various rental functions|
|1|Admin interface: administrators can modify and maintain any account and perform management tasks|
|2|Use GitHub Actions to create Docker|
|3|The server must handle concurrent connections from multiple clients|
|4|Select a Git version|

- 梁加桐: 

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

- 刘睿希: 

| num | instruction | 
|-----|-----|
|1|Use SQIRO investigation techniques to analyze the scooter rental system|
|2|The wiki is the repository for all project-related materials and must be written in Markdown|
|3|Refer to the Wiki for more relevant information|

- Next meeting time: 2026/2/25 14:00

## Action Items
| Num | Item | 负责人 | 
|-----|--------|--------|
| 1 | Support user accounts and login |康嘉文 |
| 2 | View rental options and pricing: 1 hour, 4 hours, 1 day, 1 week |康嘉文 |
| 3 | Book an e-scooter: select scooter ID and rental duration |康嘉文 |
| 4 | Process credit card payments for bookings (simulated) |康嘉文 |
| 5 | Store and display booking confirmation information |康嘉文 |
| 6 | Cancel bookings |康嘉文 |
| 7 | Configure scooter details and pricing |康嘉文 |
| 8 | View weekly revenue by rental type (track popular durations) |康嘉文 |
| 9 | Write Belbin Team Role Assessment | 梁加桐 |
| 10 | Draft initial testing process for software functions |梁加桐 |
| 11 | Write issue tracker |梁加桐 |
| 12 | Conduct scooter research |刘睿希 |
| 13 | Build Wiki framework |刘睿希 |
| 14 | Set up GitHub repository and permissions |刘睿希 |

# Sprint 1 Weekly Sync 1

- Date:2026/2/27
- Time:15 mins
- Location / Online: Online
- Chair (Scrum Master):刘睿希
- Note Taker:梁加桐
- Attendees:刘睿希，梁加桐，康嘉文
- Absentees:NONE

## Progress
| Finish Task | Assignee | 
|-----|---------|
| System architecture design | 康嘉文 | 
| Belbin team role analysis document | 梁加桐 |
| Meeting records and wiki structure design | 刘睿希 |

## Action Items
| Task | Assignee | Deadline |
|-----|---------|--------------|
| Frontend web design | 康嘉文 | 3/7 |
| Testing and automation | 梁加桐 | 3/7 |
| Issue management | 梁加桐 | 3/7 |
| Wiki writing | 刘睿希 | 3/7 |
| Social research | 刘睿希| 3/7 |

# Sprint 1 Weekly Sync 2

- **Date:** 2026/3/7
- **Time:** 15 mins
- **Location / Online:** Online
- **Chair (Scrum Master):** 刘睿希
- **Note Taker:** 梁加桐
- **Attendees:** 刘睿希，梁加桐，康嘉文
- **Absentees:** NONE

## Progress

| Finish Task | Assignee |
|-------------|----------|
| Adopt Prisma as ORM; completed backend auth and user modules | 康嘉文 |
| Completed issue: database connection and ORM | 康嘉文 |
| Completed writing of issue tracker | 梁加桐 |
| Maintained wiki | 刘睿希 |
| Completed social research | 刘睿希 |
| Created ER diagram | 刘睿希 |
| Created use case diagram | 刘睿希 |

## Action Items

| Task | Assignee | Deadline |
|------|----------|----------|
| Complete remaining backend modules | 康嘉文 | 3/14 |
| Complete database connection | 康嘉文 | 3/14 |
| Initialize testing process | 梁加桐 | 3/14 |
| Maintain testing process | 梁加桐 | 3/14 |
| Create system flow diagram | 刘睿希 | 3/14 |
| Maintain wiki | 刘睿希 | 3/14 |
```
