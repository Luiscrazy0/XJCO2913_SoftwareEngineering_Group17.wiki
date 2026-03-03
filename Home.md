# Electric Scooter Hiring System


##  Project Overview（项目概述）

### 项目目标

本系统旨在开发一个 **电动滑板车租赁管理系统**，为用户提供在线浏览与预订服务，同时为管理员提供运营管理与配置功能。系统采用 Web 架构，实现完整的基础租赁流程，并强调并发处理能力、版本管理流程与自动化测试规范。

---

### 用户角色

- **Customer（普通用户）**
  - 注册与登录账户
  - 浏览可用滑板车
  - 选择租赁时长并预订
  - 查看与取消订单

- **Manager（管理员）**
  - 管理用户账户
  - 维护滑板车信息
  - 配置租赁价格
  - 查看租赁统计数据

---

### 核心功能

- 用户注册与登录
- 浏览可用滑板车及其位置
- 按租赁时长预订（1小时 / 4小时 / 1天 / 1周）
- 模拟信用卡支付流程
- 取消预订
- 管理员配置滑板车信息与费用
- 查看不同租赁时长的收入统计
- 故障反馈与问题记录（通过 Issue Tracker 管理）

---

### 系统边界

- 不接入真实支付网关（使用模拟支付）
- 不部署至商业云平台（运行于本地或教学服务器环境）
- 地图功能通过 API 集成，不实现地图底层服务
- 不包含滑板车硬件控制系统

---

### 项目定位

该系统作为软件工程实践项目，重点关注：

- 需求分析与建模
- 数据库设计
- 分支管理与协作流程
- 自动化测试与持续集成
- 团队协作与文档规范

##  Problem Domain Analysis（问题域分析 / 可含 SQIRO）

**目的**：说明需求来源与设计依据（简洁版）。

应写：

* 现有同类系统的关键做法（对比要点）
* 关键约束（城市中心、并发、隐私、设备数量等）
* 设计影响（例如选择地图服务、计费模型）

产出形式：

* 要点式结论（不需要文献综述）

---

##  Requirements（需求）

**目的**：定义系统必须实现的内容与质量标准。

应写：

* Functional Requirements（按角色列出）
* Non-Functional Requirements（性能、可靠性、安全、可用性、可扩展性等）
* 假设与范围限制

产出形式：

* 列表或表格；可附**用例图**与简短用例描述

---

##  System Modelling（系统建模 / UML）

**目的**：展示设计思路与系统结构。

建议最小集合：

* 用例图：Customer / Manager 与系统交互
* 架构图：Client–Server 组件关系
* 数据模型或类图：User、Scooter、Booking、Payment、Issue 等
* 关键流程顺序图：如“创建预订”“结束预订”

产出形式：

* 图 + 每图 3–5 行说明

---

```mermaid
erDiagram

    USER {
        uuid id
        string email
        string passwordHash
        string role
    }

    SCOOTER {
        uuid id
        string location
        string status
    }

    BOOKING {
        uuid id
        uuid userId
        uuid scooterId
        string hireType
        datetime startTime
        datetime endTime
        string status
        float totalCost
    }

    PAYMENT {
        uuid id
        uuid bookingId
        float amount
        string status
    }

    USER ||--o{ BOOKING : makes
    SCOOTER ||--o{ BOOKING : reserved
    BOOKING ||--|| PAYMENT : paid_by
```
##  Architecture & Technology Decisions（架构与技术决策）

**目的**：说明“为什么这样实现”。

应写：

* 架构选择（单体/微服务、并发处理思路）
* 技术栈（Web 框架、数据库如 SQLite、前端库）
* 关键设计权衡（复杂度、可维护性、时间成本）

产出形式：

* 结构化小节 + 决策理由要点

---

##  Data Model（数据模型）

**目的**：明确持久化与关系。

应写：

* 实体与字段（User、Scooter、Booking、Payment、Issue）
* 关系说明（1-N、状态字段等）
* 索引或约束（如唯一性、外键）

产出形式：

* ER 图或类图 + 表结构摘要

---

##  Build & Run Guide（构建与运行）

**目的**：评分者可按步骤本地运行。

必须写清：

* 依赖环境
* 构建命令
* 启动 Server 命令
* 启动 Client 命令
* 数据库初始化
* 运行测试命令
* （如有）自动化流程说明

产出形式：

* 分步骤命令块与最少解释

---

##  Testing Strategy（测试策略）

**目的**：证明测试是系统化与自动化的。

应写：

* 测试层级：单元、集成、系统
* 覆盖范围与关键场景
* 自动化与流水线（CI）
* 结果证据（截图或摘要）

产出形式：

* 结构化小节 + 工具与流程

---

##  Development Workflow（开发流程）

**目的**：展示团队如何协作与交付。

应写：

* 分支策略（feature branch → 合并流程）
* 代码评审与合并规则
* Issue 与里程碑使用规范
* 看板或状态流转

产出形式：

* 流程图或步骤列表
* 关联到 GitHub Issues / 项目看板 的使用说明

---



##  User & Manager Guide（使用说明）

**目的**：演示与评估可用性。

应写：

* 客户端操作流程（注册、预订、查看统计）
* 管理端操作流程（价格配置、问题处理）
* 示例场景或界面截图

产出形式：

* 步骤列表 + 界面图

---


