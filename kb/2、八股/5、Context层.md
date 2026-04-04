---
title: Context层（原理+对比+场景）
tags:
  - 技术八股
  - Context
  - RAG
  - 上下文管理
aliases:
  - 上下文注入与优化
---

# Context 层（原理+对比+场景）

## 1. 概念定义（Definition）
- Context 层用于管理与注入“模型可见的上下文”，包括 System/Role 设定、任务背景信息、约束、少样本示例、RAG 检索片段、长期记忆、工具协议（Function Calling/JSON Schema）等
- 目标：提升准确性与忠实度，降低幻觉与答非所问，控制 Token 成本与时延，并确保格式遵循度与安全合规

## 2. 底层原理（Mechanics）
- 上下文组成（CO-STAR 框架思路）：
  - Role：角色与专业语气
  - Context：业务背景与前置条件
  - Task：原子化可执行指令
  - Constraints：格式/长度/安全约束（仅基于上下文回答、拒绝不合规内容）
  - Examples：Few-shot 样例提升确定性
- 上下文来源：
  - RAG 检索：关键词+向量混合召回；必要时对 Top-50/100 做 Cross-Encoder（如 BGE-Reranker）精排，截断至 Top-3/5
  - 记忆注入：短期窗口+长期摘要/实体事件索引；Sentence Window/父子分片保障语义完整
  - 工具规范：以 JSON Schema/Pydantic 定义 Tool 的参数结构与取值域；Tool Description 提升选择与填参准确率
- 注入策略与预算管理：
  - 预过滤：按会话/用户/类型/时间对候选片段做预过滤，减少噪声
  - 语义拼接：标题/元数据与正文拼接增强检索语义；表格转 Markdown 结构向量化
  - Token 预算控制：基于窗口上限与重要度优先级裁剪上下文
  - Prefix/KV Caching：复用公共前缀与历史 KV Cache，降低 TTFT
  - 流式输出：SSE 等机制优化交互体验与端到端耗时观感
- 安全与合规：
  - Prompt 注入防御：System 约束与输出过滤；必要时用护栏模型（如 Llama Guard）做输出侧检查
  - 引用与拒答：强制标注来源，关联不充分触发拒答或澄清

## 3. 横向对比（Comparative Analysis）
### 3.1 框架对比
- Prompt 工程：手写结构化 Prompt vs DSPy 自动迭代
  - 手写：可控性强，适合定制化；维护成本高
  - DSPy：自动化探索与优化；需评估稳定性与成本
- 评测框架：RAGAS vs LangSmith/DeepEval
  - RAGAS：检索侧 Context Precision/Recall、生成侧 Faithfulness/Answer Relevance；LLM-as-a-Judge 适合无参考评估
  - LangSmith/DeepEval：链路追踪+自定义指标更丰富；集成度与生态强
### 3.2 中间件对比
- 语义与检索支撑：ES8 vs Milvus
  - ES8：倒排+向量+标量过滤+RRF，一体化混合检索，适合金融场景的预过滤与语义融合
  - Milvus：向量检索与超大规模扩展更强，但混合检索需自实现；数据一致性与运维复杂度更高
- 语义缓存：Redis Semantic Cache vs 背后向量库
  - Redis：命中相似 Query 直接返回，显著降低时延与成本；适合高并发热点
  - 仅向量库：召回准确但成本高；需加缓存体系

## 4. 实战踩坑与调优（Practical Optimization）
- 噪声与排序：
  - 预过滤缩小集合；Top-K 后用 Cross-Encoder 精排，截断至 Top-3/5
  - 低分阈值触发拒答或 Query Rewrite/HyDE，降低幻觉
- 长文档与结构化数据：
  - 父子分片与 Sentence Window 保证语义完整
  - 表格转 Markdown 统一结构化后向量化，跨页表格在解析侧做语义合并
- 工具注入准确性：
  - Tool Description 优化；JSON Schema 强约束；Few-shot 加典型调用样例
  - 参数枚举与类型规范前置到注册平台，参数准确率提升 3-5%
- 性能与成本：
  - Prefix/KV Caching 降低 TTFT；批量推理与批量入库降低资源开销
  - 流量削峰：MQ+背压控制，消费端满载停拉取，保护下游资源
- 安全与合规：
  - 输出引用与来源时间标注；护栏模型拦截敏感与幻觉内容
- 评估闭环：
  - 指标：Faithfulness、Answer Relevance、Context Precision/Recall、TTFT/端到端时延、Token 成本
  - 方法：RAGAS/LLM-as-a-Judge 离线回归 + 线上反馈（点赞/点踩、Bad Case 归档）

## 5. 经典面试题库（Common Q&A）

> [!question] 面试真题：在生产环境中，如何降低 LLM 的首字延迟（TTFT）和提升整体吞吐量？
> **解答**：降低延迟和提升吞吐量是推理优化的核心，主要从显存管理和调度策略入手：
> 1. **高性能推理框架**：使用 vLLM 等框架，核心是 **PagedAttention（分页注意力机制）**，将 KV Cache 分页存储减少内存碎片，允许更大 Batch Size。结合 **Continuous Batching（连续批处理）** 显著提升 GPU 利用率和吞吐量。
> 2. **量化 (Quantization)**：采用 AWQ 或 FP8 将模型权重压缩至 INT8/INT4，减少显存占用和数据传输带宽。
> 3. **KV Cache 优化**：针对长 Context（如 RAG 场景），利用 **Prefix Caching（前缀缓存）** 复用公共前缀（System Prompt 或检索文档）的 KV Cache，避免重复计算，大幅降低 TTFT。

> [!question] 面试真题：RAG 系统中，如何优化长文档检索导致的上下文窗口（Context Window）过大问题？
> **解答**：长文档会导致 Prompt 超出限制或引入大量噪声。优化策略包括：
> 1. **重排序 (Re-ranking)**：向量粗排后，引入 Cross-Encoder（如 BGE-Reranker）对 Top-K（如 50）结果进行精细打分，只取最相关的 Top-3 到 Top-5 注入上下文，大幅去噪。
> 2. **滑动窗口与句子扩展 (Sentence Window Retrieval)**：检索时匹配小片段，但在注入上下文时自动扩展其前后文（如前后各2句话），既保证语义完整又避免全篇注入。
> 3. **Map-Reduce 策略**：将超长文档切分为多块，并行生成摘要或答案，最后再进行汇总。

> [!question] 面试真题：面对突发的高并发流量，RAG 系统如何保证稳定性并控制 P99 延迟？
> **解答**：核心策略是“削峰填谷”和“多级缓存”：
> 1. **全链路缓存体系**：使用 Redis 建立**语义缓存 (Semantic Cache)**。若 Query 语义相似度超过阈值，直接返回缓存答案，延迟可降 90%。
> 2. **异步处理与消息队列**：非实时任务通过 Kafka/RabbitMQ 排队，后端根据 GPU 能力匀速消费，防止过载。
> 3. **限流与降级**：使用令牌桶算法限流；高负载时触发**优雅降级**（如关闭复杂的 Re-rank、切换至小参数模型、或直接返回检索片段不生成）。

> [!question] 面试真题：BGE-Reranker 模型 token 限制是多少，取出 Top-100 后怎么做精排？
> **解答**：
> - **Token 限制**：主流 `bge-reranker-v2-m3` 支持最大 **8192 Tokens**，非常适合处理长文档。旧版 Base/Large 通常限制在 512 Tokens。
> - **精排流程**：
>   1. **构建输入对**：将 Query 与召回的每个文档拼接为 `[Query, Document]` 格式。
>   2. **批量推理打分**：使用 Batch 处理（如 Batch Size 16/32 避免 OOM）输入 Cross-Encoder 模型计算深层语义相关性得分。
>   3. **排序截断**：根据分数从高到低排序，通常截断取 **Top-3 到 Top-5** 注入 LLM。如果最高分仍低于设定阈值，则触发拒答或查询重写。
>   4. **优化**：为了低延迟，通常只对 Top-50 做精排，效果与 Top-100 差异不大但省时。

> [!question] 面试真题：如何设计一个支持多源知识库（PDF、SQL、API）的混合 RAG 系统？
> **解答**：需要构建路由与融合架构：
> 1. **智能路由 (Router)**：利用 LLM 意图识别，将请求路由至对应模块（API 工具、Text-to-SQL、或向量检索）。
> 2. **混合检索 (Hybrid Search)**：结合关键词检索（BM25，擅长精确匹配）与向量检索（Dense Vector，擅长语义匹配），使用 **RRF（倒数排名融合）** 算法合并排序。
> 3. **多模态解析**：对 PDF 等非结构化文档，使用 OCR 与布局分析提取表格和图片，转为 Markdown 等结构化文本后再向量化。

> [!question] 面试真题：商汤科技一面 - 介绍 RAG 项目的完整链路及文档解析中跨页表格处理？
> **解答**：
> - **完整链路**：文档解析（OCR/布局分析） -> 文本分块（Chunking/Sentence Window） -> 向量化入库（Embedding） -> 混合检索召回（BM25 + Vector） -> 重排序精排（Reranker） -> 注入 Prompt（构建 Context） -> LLM 生成 -> 护栏输出过滤。
> - **跨页表格处理**：解析阶段识别表格的表头与表尾特征，跨页时若检测到连续的表格结构（如相似的列数/表头），在数据清洗环节将其在内存中进行**语义合并**，转化为统一的 Markdown 表格后再进行 Chunking，确保表格语义不被截断。

> [!question] 面试真题：如何在 Context 层降低幻觉并量化效果？
> **解答**：
> - **降低幻觉**：Prompt 中严格约束“仅基于上下文回答”；要求 LLM 输出时标注引用来源（如 `[Doc 1]`）；检索分数过低时触发拒答；输出端部署护栏模型（如 Llama Guard）拦截幻觉内容。
> - **量化效果 (RAGAS 框架)**：
>   - 检索侧指标：**Context Precision（上下文精确度）**、**Context Recall（上下文召回率）**。
>   - 生成侧指标：**Faithfulness（忠实度/幻觉检测）**、**Answer Relevance（答案相关性）**。
>   - 工程闭环：建立 Golden Dataset，引入 LLM-as-a-Judge 进行自动化回归测试，结合线上点赞/点踩数据形成 Data Flywheel 闭环。

---

参考资料：
- 原始数据集合：[[5、原始数据]]
- 相关内容示例：
  - [[面试汇总.md]]
  - [[面试复盘.md]]
  - [[二面准备.md]]
  - [[大模型项目集.md]]
  - [[框架、组件.md]]
  - [[概念集合.md]]
