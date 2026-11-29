# octop-memory · Agent 知识库总路由表（INDEX）

> **Agent 读取规程（必读）**：
> 1. **禁止一次性全量读取 `.wally/docs/`**。先查下方「任务意图路由表」或「源码路径反向索引」，只打开命中的 1–3 篇目标文档（可用 `Read(limit=15)` 先看顶部 YAML 头确认 `source_paths`、`symbols` 与 `status`）。
> 2. **弱命中与草稿核验纪律**：标记 `status: draft` 的文档为源码提取草稿；从文档拿到 `路径:行号`（`符号名`）、上下游字典结构与「共变耦合清单」后，执行修改前必须调用 `Read(path, offset, limit)` 复核源码字面实现（近邻词线索不等于原词覆盖）。
> 3. **人工精修保护**：标记 `origin: human` 或 `status: verified` 的页面为人工确认权威结论，后续重跑知识库严禁覆盖。基准提交：`chore/wally-init-20261129-c68318` @ `98518a5362cca1643735cf4b4581da0e06e7490b`；生成模式 `FULL`，语言 `zh-CN`。

`octop-memory` 是 Python 3.12+ 的零核心依赖 Agent 记忆库，运行形态为同进程库 / 独立 HTTP MCP 服务 / stdio JSON-RPC 桥 / Click CLI；核心契约是「L0 RawEvent → L1 Candidate → L2 AtomCard → 脏页 L3 EntityPage」，自动提示召回强制 atom-only，外部 LLM / Embedding / PostgreSQL / 向量库全部通过可选注入接入。

---

## 1. 任务意图最短路由表（Agent Intent Router）

| Agent 当前待办任务类型 | 按序必读文档（1 → 2 → 3） |
|---|---|
| **上游加字段透传/组装给下游**（高频网关/编排需求） | [参数组装与映射矩阵](integrations/topology-and-mapping.md) → [LLM 网关契约](integrations/downstream/llm-gateway.md) → [入向接口参考](contracts/api-reference.md) |
| **新增/修改本仓对外接口或命令** | [入向接口参考](contracts/api-reference.md) → [CLI 命令契约](contracts/api/cli-commands.md) 或 [MCP 与 RPC 契约](contracts/api/mcp-and-rpc.md) → [错误码字典](contracts/error-codes.md) |
| **对接新下游接口 / 修改下游返回解析** | [上下游集成总览](integrations/index.md) → 对应 `integrations/downstream/` 契约页 → [错误码字典](contracts/error-codes.md) |
| **修改业务校验规则 / 状态流转逻辑** | [业务能力总表](business/index.md) → 对应 `business/wf-*.md` 流程页 → [领域与数据模型总览](business/domain-models/index.md) |
| **新增/修改定时任务或后台异步队列** | [异步与生命周期组件](architecture/async-job-worker.md) → [配置与开关手册](contracts/configuration.md) → [排障 Runbook](operations/runbook-and-observability.md) |
| **定位报错 / 异常码 / 降级原因** | [错误码字典](contracts/error-codes.md) → [主干调用链全景](overview/callchain-panorama.md) → [排障 Runbook](operations/runbook-and-observability.md) |
| **跨模块重构 / 评估联动修改与跑单测** | [模块依赖矩阵](architecture/module-dep-matrix.md) → [高危雷区与历史陷阱](operations/pitfalls-and-adr.md) → [构建与单测映射](operations/dev-and-test.md) |
| **理解术语 / 把需求翻译成代码符号** | [领域术语与符号映射](overview/glossary.md) → [系统技术架构](overview/system-architecture.md) → [组件技术架构总表](architecture/index.md) |
| **部署 / 运行期目录 / 凭据边界** | [部署与运行时](operations/deployment-and-runtime.md) → [配置与开关手册](contracts/configuration.md) → [认知边界声明](operations/boundary.md) |

---

## 2. 源码目录/核心文件 → 文档反向索引（Source-to-Doc Reverse Index）

> 当用户直接指定修改某个源码目录或文件时，由此表 O(1) 反查对应知识文档。

| 仓库源码路径（前缀或关键文件） | 架构模型 / 角色 | 首选关联文档 | 关联上下游/业务文档 |
|---|---|---|---|
| `src/octop_memory/core.py`、`types.py`、`service.py` | `Core Engine` | [核心引擎组件](architecture/core-engine.md) | [模型总览](business/domain-models/index.md)、[入向接口参考](contracts/api-reference.md) |
| `src/octop_memory/application/runtime.py`、`config.py`、`dashboard_data.py`、`host_files.py`、`path_projection.py` | `Orchestration` | [核心引擎组件](architecture/core-engine.md) | [参数组装与映射矩阵](integrations/topology-and-mapping.md) |
| `src/octop_memory/pipeline/recall/`、`promotion/`、`extractor/`、`page/`、`episode/` | `Core Engine 管线` | [业务流程总表](business/index.md) | [WF-01](business/wf-capture-extract-promote.md)、[WF-02](business/wf-recall.md)、[WF-03](business/wf-page-regeneration.md) |
| `src/octop_memory/pipeline/lifecycle/` | `Async/Cron Worker` | [异步与生命周期组件](architecture/async-job-worker.md) | [CLI 命令契约](contracts/api/cli-commands.md) |
| `src/octop_memory/storage/backends/` | `Data & Adapter` | [数据与传输底座](architecture/data-and-adapter.md) | [PostgreSQL 契约](integrations/downstream/postgresql.md) |
| `src/octop_memory/storage/vector/` | `Vector Index` | [数据与传输底座](architecture/data-and-adapter.md) | [Chroma](integrations/downstream/chroma.md)、[Qdrant](integrations/downstream/qdrant.md)、[Embedding](integrations/downstream/embedding-provider.md) |
| `src/octop_memory/ports/llm/` | `LLM Port` | [数据与传输底座](architecture/data-and-adapter.md) | [LLM 网关契约](integrations/downstream/llm-gateway.md) |
| `src/octop_memory/server/` | `API Service` | [API 服务组件](architecture/api-service.md) | [MCP 与 RPC 契约](contracts/api/mcp-and-rpc.md)、[配置手册](contracts/configuration.md) |
| `src/octop_memory/adapters/cli/`、`adapters/bridge/`、`adapters/dashboard/` | `UI / CLI` | [UI 与 CLI 组件](architecture/ui-and-cli.md) | [CLI 命令契约](contracts/api/cli-commands.md)、[宿主进程契约](integrations/downstream/host-processes.md) |
| `src/octop_memory/operations/`、`domain/` | `Migration / Shared Rules` | [数据与传输底座](architecture/data-and-adapter.md) | [WF-04](business/wf-migration-portable.md)、[术语表](overview/glossary.md) |
| `plugins/openclaw/`、`plugins/hermes/`、`plugins/harness/` | `Host Adapters` | [UI 与 CLI 组件](architecture/ui-and-cli.md) | [认知边界声明](operations/boundary.md) |
| `tests/`、`evals/`、`examples/` | `Verification` | [构建与单测映射](operations/dev-and-test.md) | [业务能力总表](business/index.md) |
| `scripts/`、`.github/`、`pyproject.toml`、`Makefile` | `Build / CI` | [构建与单测映射](operations/dev-and-test.md) | [部署与运行时](operations/deployment-and-runtime.md) |
| `docs/agent/`、`AGENTS.md`、`CONTRIBUTING.md` | `Engineering Authority` | [认知边界声明](operations/boundary.md) | [高危雷区与 ADR](operations/pitfalls-and-adr.md) |

---

## 3. 模块技术能力清单（Component Registry）

| 组件标识 | 框架模型（Archetype） | 核心源码路径 | 核心入口符号（`路径:行号`） | 上游调用方 | 下游依赖 | 文档 |
|---|---|---|---|---|---|---|
| `core-engine` | `Core Engine` | `src/octop_memory/core.py`、`service.py` | `Memory.__init__` (`src/octop_memory/core.py:91`) | 宿主 / CLI / 桥 / MCP | `storage/`、`ports/llm/` | [查看](architecture/core-engine.md) |
| `api-service` | `API Service` | `src/octop_memory/server/` | `build_app` (`src/octop_memory/server/app.py:88`) | MCP 客户端 / 管理面板 | `SpaceRegistry` → `Memory` | [查看](architecture/api-service.md) |
| `async-job-worker` | `Async/Cron Worker` | `src/octop_memory/pipeline/lifecycle/` | `run_gc` (`src/octop_memory/pipeline/lifecycle/gc.py:98`) | CLI / 宿主 tick | `core.py`、`storage/backends/` | [查看](architecture/async-job-worker.md) |
| `data-and-adapter` | `Data & Adapter` | `src/octop_memory/storage/`、`ports/llm/` | `MemoryBackend` (`src/octop_memory/storage/backends/__init__.py:99`) | 引擎与管线 | 磁盘 / PG / LLM | [查看](architecture/data-and-adapter.md) |
| `ui-and-cli` | `UI / CLI` | `src/octop_memory/adapters/`、`plugins/` | `main` (`src/octop_memory/adapters/cli/__init__.py:75`) | 终端 / 宿主插件 | `MemoryRuntime` | [查看](architecture/ui-and-cli.md) |

---

## 4. 业务流程与下游依赖速查

- **全景认知**：[系统技术架构](overview/system-architecture.md) · [业务架构全景](overview/business-architecture.md) · [主干调用链全景](overview/callchain-panorama.md) · [领域术语与符号映射](overview/glossary.md)
- **组件与依赖**：[组件技术架构总表](architecture/index.md) · [模块依赖矩阵](architecture/module-dep-matrix.md)
- **上下游与契约**：[上下游集成总览](integrations/index.md) · [参数组装与映射矩阵](integrations/topology-and-mapping.md) · [入向接口参考](contracts/api-reference.md) · [错误码字典](contracts/error-codes.md) · [配置手册](contracts/configuration.md)
- **下游契约专页**：[LLM 网关](integrations/downstream/llm-gateway.md) · [Embedding 服务](integrations/downstream/embedding-provider.md) · [PostgreSQL](integrations/downstream/postgresql.md) · [Chroma](integrations/downstream/chroma.md) · [Qdrant](integrations/downstream/qdrant.md) · [宿主进程](integrations/downstream/host-processes.md)
- **业务与数据**：[业务流程总表](business/index.md) · [领域与数据模型总览](business/domain-models/index.md)
- **验证、雷区与边界**：[构建与单测映射](operations/dev-and-test.md) · [部署与运行时](operations/deployment-and-runtime.md) · [排障 Runbook](operations/runbook-and-observability.md) · [高危雷区与历史陷阱](operations/pitfalls-and-adr.md) · [认知边界声明](operations/boundary.md)

## 5. 外部引用页（SOP / Profile 权威文档，仅链接不改写）

以下页面属于 `wally-init` SOP 与 Profile 指定的现有权威文档，按 Mode B 增量规范**不计入 codewiki 管理页集合、不强加 YAML 头、不复制正文**；排除理由与清单见 [认知边界声明](operations/boundary.md) 第 4 节。

| 外部引用页 | 用途 |
|---|---|
| [API 契约索引](apis/index.md) / [API 模板](apis/_template.md) | SOP API 契约占位与模板 |
| [数据库与 SQL 文档](sqls/README.md) | SOP schema/迁移说明 |
| [单测规范](unittest/unittest.md) | SOP 单测分层与用例设计 |
| [集成测试规范](integration_test/integration_test.md) | SOP IT 六阶段规范 |
| [开发环境](devops/env.md) / [测试环境部署](devops/test-env-deploy.md) | SOP 环境与部署指引 |

---

本路由表覆盖 39 篇 codewiki 管理页与 7 篇 SOP 外部引用页；所有生成页为 `status: draft` / `origin: generated`，未发现 `origin: human` 或 `status: verified` 页面，基准快照与门禁结果见 [认知边界声明](operations/boundary.md) 与 `.wally/docs/.wiki-meta.json`。
