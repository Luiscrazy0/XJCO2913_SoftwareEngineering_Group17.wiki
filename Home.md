# Electric Scooter Hiring System


##  🟢Project Overview（项目概述）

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

##  🟢Problem Domain Analysis（问题域分析 / 可含 SQIRO）

# 电动滑板车租赁管理系统 - 问题域分析

## 1. 现有同类系统对比

| 对比维度 | 商业共享模式 (Lime/Bird) | 传统租赁模式 | **本项目定位** |
|---------|----------------------|------------|---------------|
| **预订机制** | 短期保留（10分钟） | 完整时段预订 | 完整时段预订（1h/4h/1d/1w） |
| **地图功能** | 实时GPS定位 | 无/静态点位 | 静态位置 + 地图API展示 |
| **支付方式** | 真实支付网关 | 线下/人工收款 | 模拟支付流程 |
| **故障管理** | App内反馈 | 人工报修 | Issue Tracker集成 |

## 2. 关键约束

- **城市中心环境**：车辆点位分散，需地图聚合展示
- **并发访问**：同一车辆可能被多人同时预订，需防超订
- **隐私要求**：用户密码加密，权限分级管理
- **设备规模**：初期≤200辆，支持批量导入

## 3. 设计影响

- **地图服务**：选用免费API（Leaflet/高德），实现点位标记与聚合
- **计费模型**：按时长阶梯定价，支持管理员配置
- **并发控制**：数据库乐观锁确保预订一致性
- **故障流程**：用户提交故障自动生成Issue，关闭后同步车辆状态

---

##  🔴Requirements（需求）

## 1. 功能需求 (Functional Requirements)

### 顾客端功能

| 需求ID | 需求描述 | 优先级 |
|--------|---------|--------|
| 1 | 支持用户账户和用户登录 | 1 |
| 2 | 可选：存储用户信用卡信息以便快速预订 | 2 |
| 4 | 查看租赁选项和价格：1小时、4小时、1天、1周 | 1 |
| 5 | 预订滑板车：选择滑板车ID和租赁时段 | 1 |
| 6 | 处理预订的信用卡支付（模拟） | 1 |
| 7 | 通过邮件发送预订确认信息 | 2 |
| 8 | 存储预订确认信息并按需显示 | 1 |
| 11 | 可选：延长当前预订 | 2 |
| 12 | 取消预订 | 1 |
| 13 | 提交简短的问题/故障反馈 | 2 |
| 23 | 支持多客户端同时使用 | 2 |

### 管理员端功能

| 需求ID | 需求描述 | 优先级 |
|--------|---------|--------|
| 9 | （员工）为未注册用户办理预订（需需求7） | 2 |
| 10 | 需求5的补充：将滑板车状态从可用更新为不可用 | 2 |
| 14 | 若需求13：对反馈进行优先级处理 - 高优先级升级处理，低优先级解决 | 3 |
| 15 | 若需求14：查看高优先级问题 | 3 |
| 16 | 配置滑板车详细信息和价格 | 1 |
| 17 | 显示滑板车列表可用性：可用车辆的可用状态/位置 | 2 |
| 18 | 在可视化地图上显示五个滑板车位置（见表2） | 2 |
| 19 | 查看租赁选项的周收入：1小时、4小时、1天、1周（追踪热门租赁时长） | 1 |
| 20 | 查看一周内的每日综合收入（追踪热门租赁天数-在此统计中包含1小时、4小时、1天、1周折扣租赁时段） | 2 |
| 21 | 若需求19、20：以图形方式绘制周收入 | 2 |
| 22 | 对频繁使用用户（每周8+小时）、学生、老年人应用折扣 | 2 |

---

## 2. 非功能需求 (Non-Functional Requirements)

| 需求ID | 需求描述 | 优先级 |
|--------|---------|--------|
| 3 | 若需求2：用户账户需具备良好的安全性 | 2 |
| 24 | 提供响应式用户界面 | 2 |
| 25 | 解决可访问性问题（颜色、字体选择等） | 2 |

---

## 3. 用例图 (Mermaid)

```mermaid
graph TD
    subgraph 顾客端
        C1[用户] --> UC1[注册/登录]
        C1 --> UC2[查看租赁价格]
        C1 --> UC3[预订滑板车]
        C1 --> UC4[模拟支付]
        C1 --> UC5[查看预订记录]
        C1 --> UC6[取消预订]
        C1 --> UC7[延长预订]
        C1 --> UC8[提交故障反馈]
        C1 --> UC9[存储信用卡信息]
    end

    subgraph 管理员端
        M1[管理员] --> UM1[配置车辆与价格]
        M1 --> UM2[查看收入统计]
        M1 --> UM3[图形化收入展示]
        M1 --> UM4[管理故障反馈]
        M1 --> UM5[为未注册用户预订]
        M1 --> UM6[更新车辆状态]
        M1 --> UM7[配置折扣规则]
        M1 --> UM8[查看车辆可用性]
    end

    subgraph 系统功能
        S1[邮件服务] --> UC5
        S2[地图服务] --> UM8
        S3[并发支持] --> UC3
        S4[响应式界面] --> C1
        S5[可访问性设计] --> C1
    end
```

---

## 4. 优先级分布统计

| 优先级 | 功能需求数量 | 非功能需求数量 | 总计 |
|--------|-------------|---------------|------|
| P1（高） | 6 | 0 | 6 |
| P2（中） | 12 | 3 | 15 |
| P3（低） | 2 | 0 | 2 |
| **总计** | **20** | **3** | **23** |

---


##  🔴System Modelling（系统建模 / UML）

**目的**：展示设计思路与系统结构。

建议最小集合：

* 用例图：Customer / Manager 与系统交互
* 架构图：Client–Server 组件关系
* 数据模型或类图：User、Scooter、Booking、Payment、Issue 等
* 关键流程顺序图：如“创建预订”“结束预订”

产出形式：

* 图 + 每图 3–5 行说明

---


## 🟢Architecture & Technology Decisions（架构与技术决策）

### 1. Overall Architecture

本系统采用 **单体（Monolithic）Web 应用架构**。所有核心功能（认证、用户管理、滑板车管理、预订系统和支付记录）在同一后端服务中实现，通过模块化结构进行组织。

系统采用分层结构：
Controller → Service → PrismaService → PostgreSQL
(API层) (业务逻辑层) (ORM层) (数据库层)

各层职责：

- **Controller**  
  负责 HTTP API 的入口，接收请求并返回响应，同时调用 Service 层处理业务逻辑。

- **Service**  
  实现核心业务逻辑，例如数据校验、权限判断、订单计算以及跨模块调用。

- **PrismaService**  
  提供统一的数据库访问接口，封装 ORM 操作。

- **PostgreSQL**  
  负责数据持久化存储。

这种结构能够实现良好的职责分离，提高系统的可维护性和扩展性。

---

### 2. Module-based Backend Design

后端采用 **模块化设计（Modular Architecture）**，基于 NestJS 的依赖注入系统组织代码。

项目结构如下： 
src  
├─ app.module.ts  
├─ prisma  
│ ├─ prisma.module.ts  
│ └─ prisma.service.ts  
│  
├─ modules  
│ ├─ auth  
│ ├─ users  
│ ├─ scooters  
│ ├─ bookings  
│ └─ payments  
 
每个模块通常包含： 

module/  
├─ controller.ts  
├─ service.ts  
└─ module.ts  

职责： 

- **controller.ts**  
  定义 API 路由并处理 HTTP 请求。

- **service.ts**  
  实现具体业务逻辑并调用数据库。

- **module.ts**  
  将 Controller 和 Service 注册到 NestJS 的依赖注入系统。

这种结构有利于团队协作开发，使不同功能模块相互独立。

---

### 3. Technology Stack

系统采用以下技术栈：

| Layer | Technology |
|-----|-----|
| Backend Framework | NestJS |
| ORM | Prisma |
| Database | PostgreSQL |
| Authentication | JWT |
| API Documentation | Swagger |

技术选择原因：

- **NestJS**  
  提供结构化的模块体系和依赖注入机制，适合构建可维护的大型 Node.js 应用。

- **Prisma**  
  类型安全的 ORM，能够提高数据库操作的开发效率，并减少 SQL 错误。

- **PostgreSQL**  
  稳定可靠的关系型数据库，支持事务和复杂查询，适合订单与支付数据管理。

- **Swagger**  
  自动生成 API 文档，方便团队测试和接口协作。

---

### 4. Design Trade-offs

在系统设计过程中考虑了以下权衡：

**复杂度 vs 开发效率**

- 选择 **单体架构** 而不是微服务，以减少部署复杂度并提高开发效率。
- 对于课程项目规模，单体架构更易维护。

**可维护性**

- 使用 **模块化结构** 和 **分层架构**，便于未来扩展新功能。

**开发时间**

- 使用 **Prisma ORM** 代替手写 SQL，提高开发速度。
- 使用 **Swagger 自动生成 API 文档**，减少额外文档维护成本。

---

## 🟢Data Model（数据模型）

### 1. Core Entities

系统主要包含以下实体：

| Entity | Description |
|------|------|
| User | 系统用户，包括 Customer 和 Manager |
| Scooter | 电动滑板车信息 |
| Booking | 用户租赁订单 |
| Payment | 支付记录 |

---

### 2. Entity Diagram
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
        enum status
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
        enum status
    }

    USER ||--o{ BOOKING : makes
    SCOOTER ||--o{ BOOKING : reserved
    BOOKING ||--|| PAYMENT : paid_by
```
系统实体之间的关系如下： 

User
└── Booking (1:N)

Scooter
└── Booking (1:N)

Booking
└── Payment (1:1)

说明：

- 一个 **User** 可以创建多个 **Booking**。
- 一个 **Scooter** 可以被多次预订。
- 每个 **Booking** 对应一个 **Payment** 记录。

---

### 3. Entity Structure Summary

#### User

| Field | Type | Description |
|------|------|------|
| id | UUID | 用户唯一标识 |
| email | String | 用户邮箱（唯一） |
| passwordHash | String | 加密后的密码 |
| role | Enum | 用户角色（CUSTOMER / MANAGER） |

---

#### Scooter

| Field | Type | Description |
|------|------|------|
| id | UUID | 滑板车 ID |
| location | String | 当前所在位置 |
| status | Enum | 滑板车状态（AVAILABLE / UNAVAILABLE） |

---

#### Booking

| Field | Type | Description |
|------|------|------|
| id | UUID | 订单 ID |
| userId | UUID | 用户 ID |
| scooterId | UUID | 滑板车 ID |
| hireType | Enum | 租赁时长 |
| startTime | DateTime | 租赁开始时间 |
| endTime | DateTime | 租赁结束时间 |
| status | Enum | 订单状态 |
| totalCost | Float | 租赁费用 |

订单状态：
PENDING_PAYMENT
CONFIRMED
COMPLETED
CANCELLED

---

#### Payment

| Field | Type | Description |
|------|------|------|
| id | UUID | 支付 ID |
| bookingId | UUID | 关联订单 |
| amount | Float | 支付金额 |
| status | Enum | 支付状态 |

---

### 4. Constraints and Data Integrity

数据库使用以下约束保证数据一致性：

- **User.email** 为唯一值（unique constraint）。
- **Payment.bookingId** 为唯一值，确保一个订单只有一条支付记录。
- **Booking.userId** 和 **Booking.scooterId** 为外键。
- 所有主键使用 **UUID** 自动生成。

这些约束能够保证系统数据的完整性，并避免重复或无效记录的产生。


##  🔴Build & Run Guide（构建与运行）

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
要启动这个电动车租赁系统程序，请按照以下步骤操作。该项目包含后端（NestJS + Prisma + PostgreSQL）和前端（React + Vite）两部分。

前置要求
安装 Node.js (推荐 v18+)
安装 PostgreSQL 数据库，并创建一个数据库（例如名为 scooter_db）
确保 PostgreSQL 服务正在运行
启动步骤
设置后端数据库环境：

在 backend/ 目录下创建 [.env](vscode-file://vscode-app/c:/Users/29620/AppData/Local/Programs/Microsoft%20VS%20Code/072586267e/resources/app/out/vs/code/electron-browser/workbench/workbench.html) 文件，添加以下内容（根据你的 PostgreSQL 配置调整）：
将 username、password 和数据库名替换为实际值。
安装后端依赖并设置数据库：

打开终端，进入 backend/ 目录：
启动后端服务：

在 backend/ 目录下运行：
后端将在 http://localhost:3000 运行，API 文档可在 http://localhost:3000/api 查看。
安装前端依赖：

打开新终端，进入 frontend/ 目录：
启动前端应用：

在 frontend/ 目录下运行：
前端将在 http://localhost:5173/ 运行。 验证启动 访问 http://localhost:5173/ 查看前端界面。 后端 API 可通过 http://localhost:3000/ 访问。 如果遇到问题，请检查数据库连接或端口冲突。

---

## 🔴 测试策略

### 1. 测试层级

| 层级 | 范围 | 关键场景 |
|:---|:---|:---|
| **单元测试** | 业务逻辑层（`service.ts`） | - 预订续租逻辑校验<br>- 折扣计算（高频用户、学生、老年人）<br>- 计费引擎算法验证 |
| **集成测试** | API 路由层（`controller.ts`）、数据库交互 | - HTTP 状态码与响应格式校验<br>- 跨模块调用（如反馈模块 → 用户通知）<br>- Prisma 数据库操作（隔离测试库） |
| **系统测试 / E2E 测试** | 完整用户旅程（前端 + 后端） | - 登录 → 地图查看 → 选车 → 发起预订 → 支付 → 取消预订 |

### 2. 覆盖范围

| 模块 | 测试重点 |
|:---|:---|
| `booking.service` | 创建预订、取消预订、续租、支付处理 |
| `scooter.service` | 滑板车状态更新、可用性校验、并发预订防冲突 |
| `auth` / `users` | 注册、登录、权限校验、会话管理 |
| `payments` | 折扣计算、金额汇总、模拟支付 |
| `issues` | 问题反馈提交、优先级标记 |

### 3. 自动化与流水线（CI）

| 组件 | 工具 | 用途 |
|:---|:---|:---|
| 测试运行器 | **Jest** | 执行单元测试与集成测试 |
| API 测试 | **SuperTest** | 模拟 HTTP 请求，验证 Controller 层 |
| E2E 测试 | **Playwright** | 模拟真实用户操作（点击、输入、导航） |
| 依赖模拟 | **jest-mock-extended** | Mock Prisma Client，实现 Service 层隔离 |
| CI 平台 | **GitHub Actions** | 每次 PR 自动触发测试流水线 |

**流水线规则：**
- 每个 PR 提交后自动执行 `npm run test` + `npm run test:e2e`
- **阻断条件：** 所有 CI 测试必须通过，否则 PR 不允许合并
- 测试数据库隔离运行，每次执行前自动清理数据

### 4. 结果证据

| 证据类型 | 存放位置 |
|:---|:---|
| 测试执行截图 | [待补充链接] |
| 覆盖率报告摘要 | [待补充链接] |
| CI 流水线状态徽章 | [待补充链接] |
| GitHub Actions 运行日志 | [待补充链接] |

---

**工具链总结：** Jest + SuperTest + Playwright + GitHub Actions

##  🔴Development Workflow（开发流程）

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



##  🔴User & Manager Guide（使用说明）

**目的**：演示与评估可用性。

应写：

* 客户端操作流程（注册、预订、查看统计）
* 管理端操作流程（价格配置、问题处理）
* 示例场景或界面截图

产出形式：

* 步骤列表 + 界面图

---


