# Meeting record
## Sprint 1 Planning Meeting

Date:2026/2/20
Time:1 hour
Location / Online: Online
Chair (Scrum Master):刘睿希
Note Taker:梁加桐
Attendees:刘睿希，梁加桐，康嘉文
Absentees:NONE
### Meeting Goal
- 分析作业要求
- 提炼作业要义
- 分配成员任务
- 拟定沟通原则
- 细化成员issue
### Discussion Summary
- 选择Node.js作为前端
- 选择React作为后端
- 选择 PostgreSQL 作为数据库
- 客户端采用 Web 界面，尝试进行Docker封装
### Decisions
1. Sprint 1 实现用户注册与登录
2. 使用 feature branch 工作流
3. 每周三进行状态会议
### Task Allocation
| Task | Assignee | Related Issue |
|-----|---------|--------------|
| 前端网页设计 | 康嘉文 | ？ |
| 后端程序设计 | 康嘉文 | ？ |
| 数据库结构设计 | 康嘉文 | ？ |
| 测试与自动化 | 梁加桐 | ？ |
| issues 管理 | 梁加桐 | ？ |
| wiki总编 | 刘睿希 | ？ |
| 社会调研 | 刘睿希| ？ |

### Risks / Issues
- 团队对程序相关技术不熟悉
- 团队对程序测试及自动化测试流程陌生
- 团队对github 分支合并技术陌生
- 团队对协作沟通方法陌生
- 地图 API 选择未确定
- 对具体需求缺乏调研和经验支撑
## Action Items
- 康嘉文：

1.客户端需要两个界面，一个客户界面和一个管理员界面，客户界面：客户可以使用该界面完成各种租车功能。管理员界面:管理员可以使用该界面对任一账户进行修改和维护,还能执行一系列管理职责。

2.使用Github Actions 创建Docker。

3.服务器要能够处理来自多个客户端的并发链接

4. 选择git版本(最新就好)康嘉文：1.客户端需要两个界面，一个客户界面和一个管理员界面，

客户界面：客户可以使用该界面完成各种租车功能。

管理员界面:管理员可以使用该界面对任一账户进行修改和维护,还能执行一系列管理职责

2.使用Github Actions 创建Docker

3.服务器要能够处理来自多个客户端的并发链接

4. 选择git版本(最新就好)
- 梁加桐: 

1.自动化测试流程（例如通过 DevOps CI/CD 流程）包含两种测试,一种是安全性测试,检测程序是否能真正检测不恰当的输入,第二种是通过性测试,给出正常用例检测程序是否能正常反应,需要测试各种不同流程.

2.Github为issue tracker(问题跟踪器)提供了一些标签来区分issue(问题)的轻重缓急,要合理的使用它们.你也可以自己创建/删除一些标签.


3.你需要设置Sprint(里程碑),区分不同Sprint需要完成的内容.


4.issue tracker 也需要记录(自动化)测试过程中发现的错以及成员对功能提出的改进建议.同时它需要用Markdown编写.

5.issue 包括问题本身,执行成员和负责关闭该issue的负责人(个人理解举例:issue 发现滑板车定位错位 执行成员:梁加桐,负责人:康嘉文)

6.投入大量精力进行测试是值得的，我们希望在您的文档中看到测试策略以及各种不同类型测试的证据。(原话)
-刘睿希: 1.使用SQIRO调查技巧对滑板车租赁系统调查.

2.维基是所有项目相关资料的存放地.需要使用Markdown编写

在 Wiki 文档中查询更多相关信息。

- 下次会议时间：2026/2/25 14：00


# Attendance Record

## Sprint 1

| Date | Meeting | Present | Absent |
|-----|--------|--------|-------|
| 2/20 | Planning | 刘睿希，梁加桐，康嘉文 |  |
