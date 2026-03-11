
# Sprint 1 Planning Meeting

- Date:2026/2/20
- Time:1 hour
- Location / Online: Online
- Chair (Scrum Master):刘睿希
- Note Taker:梁加桐
- Attendees:刘睿希，梁加桐，康嘉文
- Absentees:NONE
## Meeting Goal
- 分析作业要求
- 提炼作业要义
- 分配成员任务
- 拟定沟通原则
- 细化成员issue
## Discussion Summary
- 选择Node.js作为前端
- 选择React作为后端
- 选择 PostgreSQL 作为数据库
- 客户端采用 Web 界面，尝试进行Docker封装
## Decisions
1. Sprint 1 实现用户注册与登录
2. 使用 feature branch 工作流
3. 每周三进行状态会议
## Task Allocation
| Task | Assignee | Related Issue |
| :--- | :--- | :--- |
| 前端网页设计 | 康嘉文 (@KKTIME2024) | [#14](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/14) |
| 后端程序设计 | 康嘉文 (@KKTIME2024) | [#11](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/11) [#3](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/3) [#4](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/4) [#5](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/5) [#6](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/6) [#7](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/7) [#8](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/8) [#9](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/9) [#10](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/10) |
| 数据库结构设计 | 康嘉文 (@KKTIME2024) | [#1](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/1) |
| 测试与自动化 | 梁加桐 (@SnouV) | [#12](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/12) |
| issues 管理 | 梁加桐 (@SnouV) | [#13](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/13) |
| wiki总编 | 刘睿希 (@Luiscrazy0) | [#14](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/14) |
| 社会调研 | 刘睿希 (@Luiscrazy0) | [#15](https://github.com/Luiscrazy0/XJCO2913_SoftwareEngineering_Group17/issues/15) |

## Risks / Issues
- 团队对程序相关技术不熟悉
- 团队对程序测试及自动化测试流程陌生
- 团队对github 分支合并技术陌生
- 团队对协作沟通方法陌生
- 地图 API 选择未确定
- 对具体需求缺乏调研和经验支撑
## Action Insturctions
- 康嘉文：

| num | instruction | 
|-----|-----|
|1|客户端需要两个界面，一个客户界面和一个管理员界面|
|1|客户界面：客户可以使用该界面完成各种租车功能|
|1|管理员界面:管理员可以使用该界面对任一账户进行修改和维护,还能执行一系列管理职责|
|2|使用Github Actions 创建Docker|
|3|服务器要能够处理来自多个客户端的并发链接|
|4| 选择git版本|

- 梁加桐: 

| num | instruction | 
|-----|-----|
|1|自动化测试流程（例如通过 DevOps CI/CD 流程）包含两种测试|
|1|安全性测试,检测程序是否能真正检测不恰当的输入|
|1|通过性测试,给出正常用例检测程序是否能正常反应,需要测试各种不同流程|
|2|Github为issue tracker(问题跟踪器)提供了一些标签来区分issue(问题)的轻重缓急,要合理的使用它们.你也可以自己创建/删除一些标签|
|3|你需要设置Sprint(里程碑),区分不同Sprint需要完成的内容|
|4|issue tracker 也需要记录(自动化)测试过程中发现的错以及成员对功能提出的改进建议.同时它需要用Markdown编写|
|5|issue 包括问题本身,执行成员和负责关闭该issue的负责人(个人理解举例:issue 发现滑板车定位错位 执行成员:梁加桐,负责人:康嘉文)|
|6|投入大量精力进行测试是值得的，我们希望在您的文档中看到测试策略以及各种不同类型测试的证据。|

- 刘睿希: 

| num | instruction | 
|-----|-----|
|1|使用SQIRO调查技巧对滑板车租赁系统调查|
|2|维基是所有项目相关资料的存放地.需要使用Markdown编写|
|3|在 Wiki 文档中查询更多相关信息。|

- 下次会议时间：2026/2/25 14：00

## Action Items
| Num | Item | 负责人 | 
|-----|--------|--------|
| 1 | 支持用户帐户和用户登录 |康嘉文 |
| 2 | 查看租赁选项和费用：1小时、4小时、1天、1周 |康嘉文 |
| 3 | 预订电动滑板车；选择电动滑板车 ID 和租赁期限。 |康嘉文 |
| 4 | 处理预订的信用卡支付（模拟） |康嘉文 |
| 5 | 按需存储预订确认信息并显示 |康嘉文 |
| 6 | 取消预订 |康嘉文 |
| 7 | 配置电动滑板车的详细信息和费用。 |康嘉文 |
| 8 | 查看不同租赁选项的每周收入：1小时、4小时、天、周（追踪热门租赁时长） |康嘉文 |
| 9 | 编写Belbin Team Role Asssessment | 梁加桐 |
| 10 | 为软件功能初步拟定测试流程 |梁加桐 |
| 11 | 编写isssue tracker |梁加桐 |
| 12 | 调研滑板车 |刘睿希 |
| 13 | 建立Wiki框架 |刘睿希 |
| 14 | 建立Github仓库以及权限分配 |刘睿希 |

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
| 程序架构设计 | 康嘉文 | 
| Belbin成员能力分析文件 | 梁加桐 |
| 会议记录与wiki架构设计 | 刘睿希 |


## Action Items
| Task | Assignee | Deadline |
|-----|---------|--------------|
| 前端网页设计 | 康嘉文 | 3/7 |
| 测试与自动化 | 梁加桐 | 3/7 |
| issues 管理 | 梁加桐 | 3/7 |
| wiki编写 | 刘睿希 | 3/7 |
| 社会调研 | 刘睿希| 3/7 |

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
| 采用Prisma作为ORM，完成后端auth和user模块 | 康嘉文 |
| 完成issue: database connection and ORM | 康嘉文 |
| 完成issue tracker的撰写 | 梁加桐 |
| 维护wiki | 刘睿希 |
| 完成社会调研 | 刘睿希 |
| 绘制ER图 | 刘睿希 |
| 绘制用例图 | 刘睿希 |

## Action Items

| Task | Assignee | Deadline |
|------|----------|----------|
| 完成后端剩余模块 | 康嘉文 | 3/14 |
| 完成数据库连接 | 康嘉文 | 3/14 |
| 完成测试流程的初始化 | 梁加桐 | 3/14 |
| 维护测试流程 | 梁加桐 | 3/14 |
| 绘制系统流程图 | 刘睿希 | 3/14 |
| 维护wiki | 刘睿希 | 3/14 |