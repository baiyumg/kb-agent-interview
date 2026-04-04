---
title: OpenClaw 架构深度剖析
date: 2026-04-04
tags:
  - AI
  - Agent
  - OpenClaw
  - Local-First
type: 前沿研究
---

> [!info] 概览
> [[OpenClaw]] 是一款开源的 AI 助手框架（原名 Clawdbot/Moltbot），定位为“==本地优先的 AI 执行网关==”。它打破了传统对话式 AI 的局限，将 AI 从被动对话升级为能主动操作计算机、执行复杂任务的“数字员工”。

## 1. 技术本质（Essence）
- **范式转移说明**：从“云端对话”向“==本地优先、模型无关、沙箱执行==”的执行型网关演进，将分散的 AI 能力收拢到完全可控的统一框架中。
- **闭环能力**：通过“接入-路由-决策-执行-反馈”的完整闭环，实现 AI 任务的自主迭代与自我修复（基于 Lobster 智能体循环模式）。


## 2. 核心架构特性（Core Features）
> [!info] 架构总览
> 
> OpenClaw 采用“==微内核 + 插件化 + 分布式==”的 **Gateway-First** 设计理念。上接多渠道入口，下连会话路由、插件扩展、记忆系统和运行时，中间是一条统一的执行主链路。

### 2.1 整体架构与 Harness 设计

Openclaw整体分层架构：
- 用户交互层
- 网管控制层
- 能力层与扩展层
- 状态存储层
![[001、openclaw整体框架图.png]]


Harness 是 OpenClaw 面向 LLM 的**结构化运行壳**，确保其真正具备可扩展、可控制、可落地的 Agent 运行能力，而不是“直接把文本丢给模型”。[[Harness设计]]
- **输入与上下文**：囊括用户消息、命令、会话历史、工作区文件及 bootstrap 上下文，结合插件提供的 tools/skills。
- **Prompt 装配器**：将 system prompt、skills prompt、docs 等动态拼装成最终提示词。
- **模型解析与策略**：决定调用的模型、thinking 档位及认证身份，并处理模型 fallback 与 hooks 干预。
- **工具与安全壳**：限制模型能力边界，防止直接非法操作系统，增强底层安全性。
- **Agent 会话与执行循环**：Agent Loop 的执行层，负责创建 Session、接收流式输出、处理 Tool Call 并回灌结果。
- **传输与认证**：负责连上模型服务，包括HTTP、SSE、WebSocket等传输方式与认证机制。
- **厂商适配器与 API**：统一封装不同厂商 API，通过 HTTP/SSE/WebSocket 等方式连接服务，完成交互。
- **会话持久化与回传**：结果落地层，把transcript、stream delta、最终回复写回会话，并将结果继续投递到飞书、WebChat、CLI等上层入口。
![[002、openclaw-harness结构图.png]]
### 2.2 核心运行链路
消息跨渠道共享上下文的核心在于**统一的执行主线**：先找 Session，再跑 Agent，最后决定回传。
- **渠道接入**：Telegram/Slack/飞书等渠道负责接收消息。
- **路由分配**：Routing 模块定位到正确的 Agent 和 Session。
- **任务编排**：将消息组织成一次可执行任务（含上下文整理、状态反馈）。
- **推理与回传**：Agent 结合 prompt、memory 和 skills 完成推理，outbound 插件将结果按原渠道返回。

![[003、openclaw核心运行链路.png]]


### 2.3 消息传递时序
展示了从“收进来”到“发回去”的全过程组件交互：
1. **预处理**：收到消息后完成去重、顺序控制与基础校验，结合话题线程定位 Session。
2. **上下文装配**：统一整理正文、媒体、回复引用等信息。
3. **运行时执行**：交给 Agent Runtime，期间策略判断、hooks、typing 状态、skills、工具调用及记忆检索共同参与。
4. **结果投递**：根据 replyTo 和线程关系选择投递目标，发回对应渠道。
![[004、openclaw消息时序图.png]]

### 2.4 多维记忆系统
OpenClaw 的记忆由三部分共同组成，实现灵活的上下文管控：
- **工作区记忆文件**：`MEMORY.md` 和 `memory/*.md` 作为长期记忆本体。
- **Agent Runtime 注入**：`MEMORY.md` 直接覆盖会话启动时的上下文，而 `memory/*.md` 通过 `memory_search` / `memory_get` 工具按需读取。
- **后台索引与检索层**：为每个 Agent 建立 SQLite 索引，负责 chunk、embedding 与检索。
- **个性设定**：persona/identity会注入SOUL.md / IDENTITY.md / USER.md等人设文件，不属于memory_search索引体系

![[005、openclaw记忆模块.png]]

### 2.5 插件系统设计
作为 Gateway 的中枢，插件系统是 OpenClaw 无限能力扩展的基础，其遵循“**发现 -> 校验 -> 注册 -> 运行时激活**”的生命周期：
- **能力解耦**：插件能力不会直接散落在系统各处，而是先汇总到“运行时激活注册表”。
- **多类扩展**：
  - **渠道插件**：负责接消息入口。
  - **平台插件**：负责扩展 tools、hooks、providers 和 skills。
  - **Gateway 注入点**：负责将上述能力挂载到 methods、routes 和 services 上。
![[006、openclaw插件模块.png]]

## 3. 生态与协议（Ecosystem/Protocols）
- **通信与接口**：核心采用 [[WebSocket]] 且支持 JSON-RPC 2.0 协议，同时暴露兼容 [[OpenAI]] 的 HTTP API 以便快速集成。
- **插件生态**：完全可扩展的插件体系，社区已沉淀超过 5000 个成熟技能包（Skills），支持渠道、技能、LLM 适配器等动态加载。
- **技术栈**：基于 [[Node.js]] v22+ 与 TypeScript 构建。

## 4. 局限性与挑战（Limitations）
> [!warning] 关键瓶颈
> - **多智能体协同（Multi-Agent）**：当前版本需基于 ACP 协议进一步强化多 Agent 间的通信与协作，以支持更复杂的任务编排。
> - **性能与资源**：本地节点长连接管理与上下文压缩算法仍需优化，以降低本地资源占用。
> - **企业级特性**：在大规模部署时，缺乏精细化权限管控（RBAC）、完善的审计日志以及集群管理等高级特性。

## 5. 商业/业务价值（Business Impact）
> [!success] 企业落地场景与收益
> - **开发降本**：将 AI 智能体开发从“手搓零件拼汽车”简化为“直接开上整车”，无需从零搭建通信与执行体系。
> - **安全与隐私**：==本地优先==与沙箱机制确保数据不出域，满足企业级高安全需求。
> - **灵活适配**：单机最小化部署与“1+N”分布式部署模式，灵活适配从个人桌面到企业服务器的各种场景。


## 6.引用资料
- [OpenClaw 架构分析](https://mp.weixin.qq.com/s/ijy5MOadlZxesr1xu4I2PA)
- [OpenClaw的Harness设计](https://mp.weixin.qq.com/s/JtECR8pMopRSec_FF3S20g)