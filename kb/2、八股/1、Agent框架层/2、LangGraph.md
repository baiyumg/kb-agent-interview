---
title: LangGraph（原理+对比+场景）
tags:
  - 技术八股
  - Agent框架
  - LangGraph
  - 状态机
aliases:
  - 智能体编排
  - 多智能体协作
---

# LangGraph（原理+对比+场景）

## 1. 概念定义（Definition）
- **LangGraph**：基于图论（**有环图**）构建的新一代 Agent 编排引擎。它将大模型“不确定的推理过程”放入“确定的状态机（State Machine）”中，完美解决了复杂控制流、全局状态管理和多 Agent 协作等工业级痛点。

## 2. 底层原理（Mechanics）
- **状态管理（State Schema）**：
  - 维护一个全局唯一的 `State` 对象（通常基于 `TypedDict` 或 `Pydantic` 定义），所有图节点共同读写该状态。
  - **更新机制（Reducer）**：节点返回数据时，系统不会直接覆盖原状态，而是通过 `Reducer`（合并函数）将新数据合并（如追加到消息列表）。
- **控制流抽象（Nodes & Edges）**：
  - **Nodes（节点）**：执行具体任务（如调用 LLM 或执行 Python 函数）。
  - **Edges（边）**：定义流转规则，特别是 **Conditional Edges（条件边）** 支持根据当前状态判断下一步走向，从而实现复杂的循环重试和递归逻辑。
- **并发执行（Concurrency）**：
  - 如果条件边返回多个目标节点，LangGraph 会自动使用 `asyncio.gather` 实现并发执行，极大提升多路任务的效率。
- **持久化与回溯（Checkpointer）**：
  - 原生内置了 Checkpoint 机制，自动持久化（如存入 PostgreSQL/SQLite）每一次状态转换。这使得 Agent 支持宕机恢复、长时对话以及 **“时间旅行”（Time Travel/回溯）**。

## 3. 横向对比（Comparative Analysis）
### 3.1 框架对比
- **LangGraph vs LangChain (Chains)**：
  - *控制流*：LangChain 本质是流水线（DAG），数据单向流动；LangGraph 支持循环、分支和并行（有环图）。
  - *状态管理*：LangChain 状态通常作为输入输出隐式传递；LangGraph 拥有全局显式状态对象。
  - *适用场景*：LangChain 适合简单流水线；LangGraph 是构建复杂业务逻辑和多 Agent 系统（Multi-Agent）的标准范式。
- **LangGraph vs 手写代码 (Hardcoding)**：
  - *复杂性*：手写 `while/if` 处理多路重试和并发极易沦为“面条代码”；LangGraph 提供标准的**图语义**，代码结构清晰。
  - *可观测性*：手写代码调试困难；LangGraph 天然适配可视化工具（如 LangSmith），可以清晰回放 Agent 每轮思考的 Trace（执行轨迹）。

## 4. 实战踩坑与调优（Practical Optimization）
- **人机协作（HITL - Human in the Loop）**：
  - *调优*：在敏感操作（如金融交易执行前）使用 `interrupt_before` 参数设置断点，Agent 会挂起并保存当前状态，等待人类审核/修改后，再无缝恢复执行。
- **多智能体嵌套（Multi-Agent Sub-graphs）**：
  - *调优*：当单个图变得庞大时，使用子图（Sub-graphs）机制。将特定领域（如代码生成、数据分析）封装为独立的子图，作为节点嵌入到主图（如总管 Agent）中，实现模块化复用。

## 5. 经典面试题库（Common Q&A）

> [!question] 面试真题：LangGraph 相比于传统的 LangChain 提升了什么？
> **解答**：
> 核心解决了两大痛点：**复杂控制流** 和 **状态管理**。
> 1. **从 DAG 到有环图**：传统 Chain 是流水线，而 Agent 的核心是“观察-思考-行动”的循环。LangGraph 允许节点循环往复直到满足退出条件。
> 2. **全局状态与 Reducer**：引入了显式的全局 State 对象，各个节点通过 Reducer 安全地追加/合并状态。
> 3. **工业级特性**：原生支持持久化（Checkpointer），轻松实现“人机协作（断点确认）”和“长对话记忆恢复”，同时其图结构让 LangSmith 等可视化调试工具发挥了最大价值。

> [!question] 面试真题：你们在项目中为什么选型 LangGraph 而不是直接用手写代码或者 Dify？
> **解答**：
> - **对比手写代码**：当涉及多路条件分支、循环重试、异步并行以及“每一步都需要持久化防宕机”时，手写代码会变成不可维护的灾难，而 LangGraph 提供了标准的图语义和内置的 Checkpointer，极大降低了维护成本。
> - **对比 Dify**：Dify 非常适合快速原型验证和标准化的工作流（Workflow），但在处理**极其复杂的递归决策**和**底层编程级控制**（如自定义状态 Reducer、细粒度多 Agent 协作调度）时，LangGraph 这种代码优先（Code-first）的框架能提供更高的灵活性和上限。

---

参考资料：
- 原始数据集合：[[5、原始数据]]
- 相关内容示例：
  - [[面试复盘.md]]
  - [[概念集合.md]]
  - [[框架、组件.md]]