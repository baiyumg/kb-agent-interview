---
title: ClaudeCode 源码解析
date: 2026-04-04
tags:
  - Agent
  - 源码解析
  - ClaudeCode
type: 前沿研究
---

# Claude Code 源码解析

## 1. 技术本质（Essence）
- **定位**：一份含金量极高的 AI Agent 架构参考实现。
- **核心模式**：一个带权限系统的流式工具执行循环，运行在 Node.js 上，终端 UI 使用 React + Ink。
- **架构价值**：展示了工业级 Agent 如何处理并发工具调用、多层权限管控、上下文动态管理以及多 Agent 协作等复杂工程问题。

## 2. 核心架构特性（Core Features）

> [!info] 架构总览
> Claude Code 的整体骨架由多个核心模块组成，包括启动初始化、核心 Agent 循环引擎 (`query/`)、工具实现、命令、业务逻辑服务、UI 层以及多 Agent 协作核心 (`utils/swarm/`)。

![[001、ClaudeCode_工具系统架构.png]]

### 2.1 渐进式启动流程
启动分六个阶段，以“信任边界”为核心安全分界点，遵循 ==能延迟的就延迟，能并行的就并行== 的原则：
- **信任边界前**：只执行并行预取、配置验证和安全环境变量加载。
- **信任边界后**：用户确认接受风险后，才执行完整的初始化（如 OAuth、Git 检测）和延迟预取。
![[002、ClaudeCode_启动流程.png]]

### 2.2 Agent 循环与流式工具执行
核心引擎实现于 `query.ts` 和 `QueryEngine.ts`。
- **执行主线**：准备上下文 -> 请求大模型流式返回 -> **工具流式执行** -> 循环判断（基于 stop reason）。
- **流式并发**：`StreamingToolExecutor` 将工具分为 **并发安全**（如读文件）和 **串行**（如写文件/bash），极大优化了执行效率并避免文件冲突。
![[003、ClaudeCode_Agent 循环核心流程.png]]

### 2.3 四层权限决策管道
权限系统设计了五种模式（重点为 `auto` 模式的四层管道）：
1. **规则匹配**：纯字符串匹配 allow/deny 规则（亚毫秒级）。
2. **Bash 分类器**：正则匹配危险操作（如 `rm -rf`）。
3. **Transcript 分类器**：基于上下文的 YOLO 模式判断。
4. **大模型决策**：独立的 Claude Sonnet API 调用（温度为 0）。
> [!note] 管道设计理念
> 由快到慢，由简单到复杂递进，既保证了安全性，又控制了延迟。
![[004、ClaudeCode_四层权限决策管道.png]]

### 2.4 上下文管理与消息压缩
动态构建 System Prompt 并在接近 token 上限时触发压缩：
- **拼装来源**：`CLAUDE.md`、索引化 Memory、Git 状态、MCP 指令、延迟工具列表。
- **消息压缩 (Message Compaction)**：到达 95% 窗口限制时，将早期的工具调用压缩为摘要消息，甚至支持嵌套压缩。
![[005、ClaudeCode_上下文管理.png]]

### 2.5 渐进式工具披露与 Skill 系统
工具不是一次性全部加载，而是按需加载：
- **渐进式披露**：内置工具部分加载；MCP 工具和 Skill 工具仅将名称和描述通过 `<system-reminder>` 发送给模型，调用时再通过 ToolSearch 获取完整 schema。
![[006、ClaudeCode_渐进式工具披露流程.png]]
- **Skill 系统**：支持五级优先级加载，使用 markdown 的 frontmatter 定义触发条件（如 `paths` 匹配文件时激活）。
![[007、ClaudeCode_Skill 加载架构.png]]

### 2.6 MCP 集成与多 Agent 协作 (Swarm)
- **MCP 一等公民**：支持 Stdio/SSE/WebSocket/HTTP 四种协议，增量通知模型服务器状态变化。
![[008、ClaudeCode_MCP 集成生命周期.png]]
- **Swarm 协作**：InProcess 模式下，使用 Node.js 的 `AsyncLocalStorage` 实现 ==上下文隔离而非物理隔离==。Agent 在同一进程内共享内存，通过 mailbox 机制同步权限审批。
![[009、ClaudeCode_多 Agent 协作架构.png]]

### 2.7 Loop 与定时任务
支持灵活的定时任务体系，支持会话级（内存）和持久级（写入文件）存储。
![[010、ClaudeCode_定时任务体系.png]]


## 3. 生态与协议（Ecosystem/Protocols）
- **底层依赖**：运行在 Node.js 上，使用 React + Ink 渲染终端 UI。
- **协议支持**：深度集成 [[MCP]] (Model Context Protocol)，支持多种传输和认证机制。
- **扩展机制**：基于 Hook 系统的事件驱动设计（如 `PreToolUse`、`FileChanged`），允许通过 shell 脚本或 SDK 进行深度定制。

## 4. 局限性与挑战（Limitations）
> [!warning] 工程复杂度
> - 多层权限管道和上下文管理（如消息压缩）引入了较高的系统状态维护成本。
> - 在同一终端内的多 Agent 协作虽然节省资源，但也对错误隔离和日志追踪提出了更高要求。

## 5. 商业/业务价值（Business Impact）
> [!success] 工业级参考价值
> - 提供了目前业界最成熟的终端 AI Agent 架构范式。
> - 其渐进式资源加载、按需分配工具、以及精细的权限漏斗机制，极大提升了执行安全性和 token 使用效率。
> - 对于企业内部构建可控的 Agent 研发工具链具有直接的指导意义。

## 6. 引用资料
- [Claude Code 源码泄露，全面剖析](https://mp.weixin.qq.com/s/NDQ7SfenmdBSHaefCyP6ZA)