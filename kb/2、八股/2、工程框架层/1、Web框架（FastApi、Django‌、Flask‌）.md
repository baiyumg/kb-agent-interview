---
title: Web框架（FastApi、Django‌、Flask‌）
tags:
  - 技术八股
  - 工程框架层
  - FastAPI
  - Django
  - Flask
---

# Web框架（FastApi、Django‌、Flask‌）

## 1. 概念定义（Definition）
- **本质**：Python Web 框架是用于快速构建后端服务、RESTful API 和 Web 应用程序的基础设施工具。
- **FastAPI**：现代、高性能的微框架，基于 Python 类型提示（Type Hints）构建，专为构建 API 而生。
- **Django**：全功能（Batteries-included）的元老级框架，遵循 MVT（Model-View-Template）架构模式。
- **Flask**：轻量级微框架（Micro-framework），高度灵活，核心仅包含路由（Werkzeug）和模板引擎（Jinja2）。

## 2. 底层原理（Mechanics）
- **并发与网络模型**：
  - **FastAPI (ASGI)**：基于 ASGI（Asynchronous Server Gateway Interface），采用**异步非阻塞**模型。依托 Python 的 `asyncio` 事件循环，遇到 I/O 阻塞时挂起当前任务处理其他请求，极大提高并发吞吐量。底层运行在 Uvicorn 上，依赖 Starlette 处理路由。
  - **Django / Flask (WSGI)**：传统基于 WSGI（Web Server Gateway Interface），采用**同步阻塞**模型。每个请求占用一个线程，遇到 I/O 时线程挂起等待，高并发下容易耗尽线程池（Django 3.0+ 开始逐步支持 ASGI）。
- **数据验证机制**：
  - **FastAPI**：强依赖 **Pydantic** 模型（基于 Rust 编写的 V2 版本极快）。在函数签名中定义类型后，框架在运行时自动解析 JSON、验证字段合法性，失败直接返回 422 错误。
- **依赖注入（Dependency Injection）**：
  - **FastAPI**：提供原生的 `Depends()` 机制，允许将通用逻辑（数据库连接、认证、参数提取）封装成独立函数并实现层级嵌套与缓存，实现控制反转，极大方便单元测试（如 Mock 数据库）。

## 3. 横向对比（Comparative Analysis）
### 3.1 框架对比（FastAPI vs Django vs Flask）
| 维度 | FastAPI | Django | Flask |
| :--- | :--- | :--- | :--- |
| **设计哲学** | 现代、高性能、类型驱动 | 大而全（Batteries-included） | 轻量、自由、微框架 |
| **并发模型** | 原生支持 **Async/Await** (ASGI) | 传统同步 (WSGI)，支持 ASGI | 传统同步 (WSGI) |
| **数据校验** | 基于 **Pydantic** (原生自动) | 基于 Django Forms/Serializer | 需手动或依赖第三方 (Marshmallow) |
| **API文档** | **自动生成** Swagger/OpenAPI | 需第三方插件 (如 DRF-Spectacular) | 需第三方插件 |
| **内置组件** | 无（需搭配 SQLAlchemy 等） | **自带强大 ORM、Admin后台** | 无 |
| **学习曲线** | 中等（需理解协程和类型提示） | 陡峭（内置概念、组件极多） | 平缓（上手快，精通难） |
| **适用场景** | **AI/LLM 接口**、高并发微服务 | 企业级管理后台、复杂单体系统 | 小型服务、简单原型、高度定制 |

## 4. 实战踩坑与调优（Practical Optimization）
- **异步陷阱（Asynchronous Pitfalls）**：
  - *问题*：FastAPI 的异步优势只有在全链路 `async/await` 时才有效。如果在 FastAPI 视图函数中调用了同步阻塞库（如普通的 `requests`、同步数据库驱动或 `time.sleep`）。
  - *调优*：不仅无法发挥异步优势，反而会因为事件循环的调度开销导致性能下降。必须使用异步生态库（如 `httpx`、`asyncpg`），或将同步阻塞任务放入线程池（`BackgroundTasks` 或 `run_in_threadpool`）。
- **AI 场景选型适配（如 RAG 系统）**：
  - *实战*：在金融知识库 RAG 项目中，包含大量 PDF 解析与 LLM API 调用（重度 I/O 密集型）。FastAPI 的异步非阻塞特性使其能以极少资源承载数百并发；Pydantic 严格的数据契约自动验证复杂的 JSON Schema，且自生成文档极大提升了前后端联调效率。

## 5. 经典面试题库（Common Q&A）

> [!question] 面试真题：FastAPI 为什么比 Flask/Django 快？它的底层原理是什么？
> **解答**：
> FastAPI 的高性能主要得益于原生基于 **ASGI** 标准，利用 Python 的 `asyncio` 实现异步非阻塞 I/O。传统 Flask/Django 基于 **WSGI**，是同步阻塞的。处理高并发 I/O 密集型任务（如调用大模型 API）时，FastAPI 可以在单线程内通过上下文切换处理成千上万个连接，而传统框架需要依赖多线程/多进程，受 GIL 限制且上下文切换开销大。

> [!question] 面试真题：FastAPI 的 `Depends` 有什么用？和 Flask 的装饰器有什么区别？
> **解答**：
> 1. `Depends` 实现了依赖注入，将通用逻辑（如获取 DB 会话、鉴权）模块化与解耦，且支持嵌套。
> 2. 区别于 Flask 装饰器模式（耦合度高，测试 mock 困难），`Depends` 实现了控制反转。在单元测试中，可以轻松通过 `app.dependency_overrides` 覆盖某个依赖（例如把真实 DB 替换为内存 Mock），使测试更纯粹。

> [!question] 面试真题：既然 FastAPI 这么好，为什么很多公司还在用 Django/Flask？
> **解答**：
> 技术选型没有银弹。Django 适合“大而全”的场景，其自带的管理后台、复杂权限和成熟 ORM 能极大缩短传统企业应用的开发周期。Flask 适合极简场景或老旧系统的维护。FastAPI 则是 AI 应用、微服务和高并发 API 的首选。如果不具备异步编程生态，盲目迁移到 FastAPI 反而可能导致性能下降。

> [!question] 面试真题：WSGI 和 ASGI 的区别是什么？为什么大模型应用更倾向于 ASGI？
> **解答**：
> WSGI 是同步协议，一个请求占用一个线程，高并发长连接下易耗尽线程池。ASGI 是异步协议，能高效处理 WebSocket、长轮询和海量并发连接。大模型应用（LLM 推理）通常耗时较长，且重度依赖 SSE（Server-Sent Events）流式输出，需要长连接支持，ASGI 架构能提供更高的吞吐量和资源利用率。