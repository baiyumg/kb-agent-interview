---
title: LangChain（原理+对比+场景）
tags:
  - 技术八股
  - Agent框架
  - LangChain
  - LCEL
aliases:
  - 大模型编排框架
---

# LangChain（原理+对比+场景）

## 1. 概念定义（Definition）
- **LangChain**：大模型应用开发的先驱编排框架。其核心哲学是“组合（Composition）”，旨在提供构建 LLM 应用程序所需的原子组件，解决“组件标准化 + 链式调用”的问题，大幅降低大模型落地的工程化成本。

## 2. 底层原理（Mechanics）
- **LCEL (LangChain Expression Language)**：
  - 核心创新在于**声明式编程**。通过类似 Unix 管道的 `|` 符号，将 Prompt、LLM、Output Parser 优雅地串联起来。
- **核心组件抽象**：
  - **Model I/O**：统一各大模型 API 接口，标准化输入（Prompt 管理）与输出（Output Parser 结构化解析）。
  - **Chains (链)**：将多个组件线性串联，实现数据的单向流动（如 `Input -> Prompt -> LLM -> Parser`）。
  - **Agents (代理)**：内置基于 ReAct 范式的 `AgentExecutor`，自动解析 LLM 输出（如 `Action: ...`），调用工具并将结果插回上下文循环。
  - **Memory (记忆)**：管理对话历史，支持 Window Buffer、Summary 等不同策略。

## 3. 横向对比（Comparative Analysis）
### 3.1 框架对比
- **LangChain vs 自研/原生代码**：
  - *LangChain*：生态丰富（集成海量 Vector DB、Tools、LLM），上手快，能快速跑通 Demo。
  - *自研代码*：LangChain 内部封装较深（黑盒化），在金融等高合规场景中，对**权限控制**和**细粒度审计日志**支持不够灵活，工业界常参考其源码思想重写执行器。
- **LangChain vs LangGraph**：
  - *LangChain*：本质是 **DAG（有向无环图）** 和流水线，数据单向流动，状态管理为隐式/局部。
  - *LangGraph*：支持 **有环图（Cycles）**，引入全局状态机，适合复杂逻辑与多Agent协作。新的最佳实践是：“用 LangChain 加载原子组件，用 LangGraph 编排逻辑”。

## 4. 实战踩坑与调优（Practical Optimization）
- **过度封装导致排错困难**：
  - *调优*：在复杂业务中剥离笨重的 `AgentExecutor`，仅保留其底层的 Model I/O 和 OutputParser 解析思想，用原生代码或 LangGraph 接管核心控制流。
- **领域数据适配不足**：
  - *调优*：LangChain 内置的 Document Loader 和 Text Splitter 过于通用。在金融场景下，需自行重写解析类，引入 MinerU/TextIn 等专用多模态工具来解决表格和图表丢失问题。

## 5. 经典面试题库（Common Q&A）

> [!question] 面试真题：介绍一下 LangChain，以及你们项目用到了它的哪些部分？
> **解答**：
> LangChain 是一个模块化的 LLM 编排框架。我们主要使用了它的 **原子组件**：
> 1. **Model I/O**：统一对接各类开源/闭源模型，使用 LCEL 快速构建基础的数据流。
> 2. **Output Parser**：封装通用的解析函数，将模型输出强约束为业务所需的 JSON/Pydantic 格式。
> 对于核心的 Agent 调度模块，因为我们需要金融级的强权限干预和精细化日志，所以没有直接用其黑盒的 `AgentExecutor`，而是参考其 ReAct 思想自研了控制流（或切换到 LangGraph）。

> [!question] 面试真题：LangChain 的核心原理是什么？它改变了模型本身吗？
> **解答**：
> 它**并没有**改变大模型本身的能力，而是做**工程化层面的集成与标准化**。它整合了各类底层大模型、向量库和工具链，提供了一套标准接口（如 Chains、Memory）。它把 LLM 应用开发中常见的脏活累活（如 Prompt 拼接、历史会话截断、API 格式转换）封装好了，极大降低了工程化成本。
