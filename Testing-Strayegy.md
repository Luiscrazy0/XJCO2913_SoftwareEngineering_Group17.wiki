# 🛵 电动滑板车租赁系统测试策略 (Testing Strategy)

## 1. 概述与目标 (Overview & Objectives)
本测试策略定义了系统的质量保障标准与自动化执行路径。针对采用 NestJS 模块化架构（Modular Architecture）的后端，我们的核心目标是：
* **模块隔离验证：** 确保 `auth`、`users`、`scooters`、`bookings`、`payments` 各模块的内部逻辑正确且相互独立。
* **持续集成与反馈：** 借助自动化测试跑通核心用户旅程，降低回归成本。
* **规范团队协作：** 统一前后端测试工具和缺陷（Bug）追踪流程，保障代码合并质量。

## 2. 测试范围 (Scope)
* **包含 (In Scope):** 各模块的业务逻辑层（`service.ts`）、API 路由层（`controller.ts`）、Prisma 数据库交互逻辑，以及端到端核心链路（如预订与支付闭环）。
* **排除 (Out of Scope):** 第三方支付网关的真实扣款（使用 Mock 数据代替）、真实硬件状态交互（使用虚拟车辆状态数据代替）。

## 3. 测试层级与职责 (Testing Levels)

### 3.1 单元测试 (Unit Testing)
* **目标：** 验证单一模块内的业务逻辑。
* **重点验证：** `service.ts` 中的具体业务规则。例如：
  * `bookings` 模块中延长预订时间（Extend booking）的逻辑。
  * `payments` 模块中“频繁用户（每周超 6 小时）折扣”的计费引擎算法。
* **执行要求：** 核心服务层代码覆盖率需达到 80%。必须对 Prisma Client 进行 Mock，断开真实数据库连接以保证执行速度。

### 3.2 集成测试/API 测试 (Integration / API Testing)
* **目标：** 验证 `controller.ts` 的路由处理、HTTP 状态码响应以及 NestJS 依赖注入是否正确。
* **重点验证：** 跨模块交互与端点契约。例如：管理员处理 `issues` 后，系统是否能正确调用其他模块向用户提供反馈。
* **执行要求：** 在隔离的测试数据库（Test DB）上运行，每次运行前后需清理数据，避免污染开发环境。

### 3.3 端到端测试 (E2E Testing)
* **目标：** 模拟真实用户的完整应用交互链路。
* **重点验证（核心用户旅程）：** 注册登录 -> 查看地图找车 -> 选择车辆并发起预订 -> 结束预订 -> 生成带折扣的账单并扣费。

## 4. 技术栈与工具选择 (Tech Stack & Tooling)
结合当前的 NestJS 与 Prisma 架构，我们选定以下测试工具链：

| 测试类型 | 工具/框架 | 说明与职责 |
| :--- | :--- | :--- |
| **单元测试** | **Jest** (NestJS 内置) | 负责运行 `*.spec.ts` 文件，提供断言和测试运行环境。 |
| **依赖模拟** | **jest-mock-extended** | 专用于深度 Mock Prisma Client，实现 Service 层的隔离测试。 |
| **API/集成测试** | **SuperTest** | 配合 Jest 模拟 HTTP 请求，测试 Controllers 的接口响应和状态码。 |
| **E2E UI 测试** | **Cypress** 或 **Playwright** | 模拟前端用户的点击、滑动等真实操作。 |
| **接口调试** | **Postman** | 维护团队共享的 API 集合，方便手动验证接口逻辑。 |

## 5. 缺陷管理与 CI/CD 流水线 (Workflow & Pipeline)
为确保代码库质量，团队将严格遵守以下 GitHub 工作流：

1. **缺陷追踪：** 发现的所有 Bug 必须记录在 GitHub **Issues** 中，并附带复现步骤、期望结果与相关报错日志。
2. **代码合并标准 (PR Review)：**
   * 开发者提交 Pull Request (PR) 时，必须附带对应功能模块的测试代码。
   * PR 提交将自动触发 GitHub Actions 流水线，执行 `npm run test` 和 `npm run test:e2e`。
   * **阻断机制：只有当所有 CI 测试全部 Pass，且经过 Code Review 后，PR 才允许被 Merge 到主干分支。**
3. **闭环管理：** 在 PR 描述中强制使用 `Fixes #Issue编号` 或 `Closes #Issue编号` 语法，合并时由 GitHub 自动关闭关联的 Bug 记录。