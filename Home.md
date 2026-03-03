# Electric Scooter Hiring System


##  Project Overview（项目概述）

**目的**：让读者在 1 分钟内理解系统范围。

应写：

* 系统目标（电动滑板车租赁）
* 用户角色：Customer / Manager
* 核心能力列表（预订、地图、统计、故障反馈、价格配置等）
* 系统边界（不做真实支付、不上云等如适用）

产出形式：

* 1–2 段说明 + 功能要点列表

---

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

erDiagram

    USER {
        UUID id PK
        string email
        string passwordHash
        string role
    }

    SCOOTER {
        UUID id PK
        string location
        string status
    }

    BOOKING {
        UUID id PK
        UUID userId FK
        UUID scooterId FK
        string hireType
        datetime startTime
        datetime endTime
        string status
        decimal totalCost
    }

    PAYMENT {
        UUID id PK
        UUID bookingId FK
        decimal amount
        string status
    }

    USER ||--o{ BOOKING : makes
    SCOOTER ||--o{ BOOKING : reserved_for
    BOOKING ||--|| PAYMENT : has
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


