---
title: Prompt层（原理+对比+场景）
tags:
  - 技术八股
  - Prompt工程
aliases:
  - 提示词工程
  - 结构化Prompt
---

# 1. 概念定义（Definition）
- **一句话说明本质**：Prompt（提示词工程）是大模型应用中**最低成本、高回报**的优化手段，它是将自然语言转化为结构化、可迭代、可评估的代码工程，旨在精准连接用户意图与大模型能力。
> [!note] 核心目标（来自[[面试汇总.md#Prompt提示词工程]]）
> - 提高指令遵循度，规范输出格式（如强约束JSON）。
> - 减少Token消耗（通过结构化和缓存）。
> - 防范幻觉与注入攻击（Prompt Injection）。
> - 提升复杂逻辑推理的准确性。

# 2. 底层原理（Mechanics）
- **核心框架：CO-STAR / 结构化提示词**
  - 将Prompt当作代码来写，模块化管理：角色（Role）、背景（Context）、任务（Objective/Task）、约束（Constraints）、语气（Tone）、输出格式（Response/Format）。
- **关键机制**：
  - **Few-Shot（少量样本学习）**：在Prompt中动态或静态提供正确的输入输出示例（如JSON调用样例），大幅降低模型的理解门槛。
  - **CoT（思维链引导）**：要求模型“Let's think step by step”或“先列出解题思路，再给出答案”，强化复杂推理准确率。
  - **Self-Correction（自我修正）**：在指令中加入检测与反思逻辑，让模型意识到错误并重新生成（如“你已经尝试了3次失败，请换一种思路”）。
  - **防注入与隔离**：使用XML标签（如 `<user_input>`）对用户输入进行物理隔离，防止恶意越狱。
- **调优工作流**：
  编写基础Prompt → 跑Benchmark评测集打分（如LLM-as-a-Judge） → 分析Bad Case → 迭代引入Few-Shot/负向约束 → 再次评测。**没有评估的调优就是“玄学”。**

# 3. 横向对比（Comparative Analysis）
## 3.1 框架对比：手写结构化Prompt vs DSPy
- **手写结构化Prompt**：
  - 精确可控，适合核心业务逻辑（如金融API参数提取、特定业务黑话）。依赖开发者人工经验和反复试错。
- **DSPy（自动优化框架）**：
  - 用代码定义逻辑（Declaration, Signature, Predictions），编译器自动尝试成千上万种Prompt组合与Few-Shot示例，找到在数据集上得分最高的Prompt。适合大规模评测驱动的场景，代表了从“手写”到“自动优化”的未来趋势。

## 3.2 模式对比：指令驱动 vs 目标驱动（自主智能体）
- **指令驱动（Instruction-driven）**：
  - 传统RAG/Chatbot模式，明确给出具体步骤（先做A，再做B），模型像提线木偶一样照做。
- **目标驱动（Goal-driven）**：
  - 2025年Autonomous Agent新范式。给出最终目标，Prompt要求模型先**拆解目标（Planning）**，生成逐步执行计划，执行后自我**反思（Reflection）**，如果失败则触发**重试/修正**机制。

# 4. 实战踩坑与调优（Practical Optimization）
- **踩坑1：Lost in the Middle（中间遗忘效应）**
  - **问题**：大模型对长Prompt开头和结尾敏感，中间的上下文（如历史记录）容易被忽略。
  - **优化**：使用**重排序（Re-ranking）**，将最相关的历史记录或检索文档强制放在Prompt的开头或结尾；同时加入显式引导：“请特别注意以下关键事实...”。（来自[[面试汇总.md#怎么做一个高质量的Prompt？]]）
- **踩坑2：工具参数提取错误与格式不稳定**
  - **问题**：模型经常漏填API参数或不输出标准JSON。
  - **优化**：在Prompt中明确要求“输出必须为JSON格式，包含字段：result, reason, data”，并提供1-2个正确的动态Few-Shot示例；外层配合JSON Schema做代码级强校验。
- **踩坑3：长任务理解偏差与幻觉**
  - **问题**：将所有要求塞进一个超级长的Prompt，导致模型“看漏”约束，产生幻觉。
  - **优化**：**模块化提示词（Modular Prompting）**，将大任务拆解为子任务串联（Chain模式，如：提取实体Prompt → 搜索Prompt → 撰写报告Prompt）。同时引入**Grounding（接地）**约束：“严禁使用外部知识，如果文档中没有请回答不知道”。

# 5. 经典面试题库（Common Q&A）
- **Q: 2025年自主智能体（Autonomous Agent）的提示词设计有什么新变化？**
  - **A**: 核心是从“指令执行”转向“目标驱动”。Prompt不再只是规定具体动作，而是要求模型先拆解目标（Planning），并在执行过程中加入自我反思（Reflection）与修正的指令，让Agent具备真正的自主闭环能力。（来自[[面试复盘.md#自主智能体Prompt新变化]]）
- **Q: 如何通过Prompt工程防止模型产生幻觉或越狱攻击？**
  - **A**: 采用防御性提示词（Defensive Prompting）：① 使用XML或Markdown标签严格隔离系统指令与用户输入；② 设置强负向约束（“严禁编造”）；③ 强制引用来源标注（输出要求带上 `[Doc 1]`）；④ 后置加入护栏模型或LLM-as-a-Judge做二次校验。
- **Q: 在实际业务中，你是先微调模型还是先优化Prompt？**
  - **A**: 始终遵循“**Prompt -> RAG -> Tool/Agent -> 微调**”的正确路径。微调成本高、维护难且易产生灾难性遗忘。能靠结构化Prompt、Few-shot和RAG解决的绝不微调；只有在特定格式输出极其不稳定、私有黑话极多、或需要降低推理延迟时，才考虑微调。
