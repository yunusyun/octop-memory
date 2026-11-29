# octop-memory · Agent 知识库总路由表（INDEX）

> **Agent 读取规程（必读）**：
> 1. **禁止一次性全量读取 `.wally/docs/`**。先查下方「任务意图路由表」或「源码路径反向索引」，只打开命中的 1–3 篇目标文档（可用 `Read(limit=15)` 先看顶部 YAML 头确认 `source_paths`、`symbols` 与 `status`）。
> 2. **弱命中与草稿核验纪律**：标记 `status: draft` 的文档为源码提取草稿；从文档拿到 `路径:行号`（`符号名`）、上下游字典结构与「共变耦合清单」后，执行修改前必须调用 `Read(path, offset, limit)` 复核源码字面实现（近邻词线索不等于原词覆盖）。
> 3. **人工精修保护**：人工编写或人工确认后的页面为权威结论，后续重跑知识库严禁覆盖（此类页在 YAML 头中带人工标记）。基准提交：`chore/wally-init-20261129-c90221` @ `beeef99a05c4d317dbb890d73bafeef57343f417`；本套文档当前无此类页面。

`octop-memory` 是可嵌入的长期记忆库（Python 3.12+、核心零依赖），以 `Memory` / `MemoryService` 为公开 API，向 Python 宿主、HTTP MCP 客户端、stdio JSON-RPC Bridge、CLI 与宿主插件提供「捕获 → 抽取 → 晋升 → 召回 → 治理 → 迁移」能力；核心输入是会话事件与用户文档，核心输出是规范化 `AtomCard` 事实与受预算约束的提示词片段。全仓分层单向向内（adapters → application → pipeline/core/storage → ports/domain），自动注入只用规范化事实。

---

## 1. 任务意图最短路由表（Agent Intent Router）

| Agent 当前待办任务类型 | 按序必读文档（1 → 2 → 3） |
|---|---|
| **上游加字段透传/组装给下游**（高频网关/编排需求） | [参数组装与字段映射](integrations/topology-and-mapping.md) → [上下游集成总览](integrations/index.md) 中对应下游的契约页 → [入向接口参考](contracts/api-reference.md) |
| **新增/修改本仓对外接口或命令** | [入向接口参考](contracts/api-reference.md) → [接入与协议层](architecture/api-and-mcp-service.md) → [错误码字典](contracts/error-codes.md) |
| **对接新下游接口 / 修改下游返回解析** | [上下游集成总览](integrations/index.md) → [LLM 网关](integrations/downstream/openai-compat-llm.md) / [嵌入服务](integrations/downstream/embedding-providers.md) / [向量库](integrations/downstream/vector-index-backends.md) → [错误码字典](contracts/error-codes.md) |
| **修改业务校验规则 / 状态流转逻辑** | [业务能力总表](business/index.md) → [WF-01 写入](business/wf-capture-extract-promote.md) / [WF-02 召回](business/wf-recall.md) → [核心数据模型](business/domain-models/index.md) |
| **新增/修改定时任务或后台异步队列** | [后台维护与定时任务](architecture/async-job-worker.md) → [配置与开关手册](contracts/configuration.md) → [排障 Runbook](operations/runbook-and-observability.md) |
| **定位报错 / 异常码 / 降级原因** | [错误码字典](contracts/error-codes.md) → [主干调用链全景](overview/callchain-panorama.md) → [排障 Runbook](operations/runbook-and-observability.md) |
| **跨模块重构 / 评估联动修改与跑单测** | [模块依赖矩阵](architecture/module-dep-matrix.md) → [高危雷区与历史陷阱](operations/pitfalls-and-adr.md) → [构建与单测映射](operations/dev-and-test.md) |
| **环境搭建 / 部署目录 / 打包发布** | [部署与运行时](operations/deployment-and-runtime.md) → [配置手册](contracts/configuration.md) → [构建与单测映射](operations/dev-and-test.md) |
| **核对概念命名 / 易混术语** | [领域术语与符号映射](overview/glossary.md) → [记忆层关键实体](business/domain-models/memory-layer-entities.md) → [业务架构全景](overview/business-architecture.md) |

---

## 2. 源码目录/核心文件 → 文档反向索引（Source-to-Doc Reverse Index）

> 当用户直接指定修改某个源码目录或文件时，由此表 O(1) 反查对应知识文档：

| 仓库源码路径（前缀或关键文件） | 架构模型 / 角色 | 首选关联文档 | 关联上下游/业务文档 |
|---|---|---|---|
| `src/octop_memory/core.py` / `types.py` | `Core API` / 数据契约 | [数据与适配层](architecture/data-and-adapter.md) | [领域模型总览](business/domain-models/index.md) |
| `src/octop_memory/service.py` / `application/runtime.py` / `application/config.py` | `Service Facade` / 宿主编排 | [系统技术架构](overview/system-architecture.md) | [业务总表](business/index.md) / [配置手册](contracts/configuration.md) |
| `src/octop_memory/pipeline/recall/` / `promotion/` / `extractor/` | `Core Engine` | [召回与晋升引擎](architecture/core-engine.md) | [WF-01](business/wf-capture-extract-promote.md) / [WF-02](business/wf-recall.md) |
| `src/octop_memory/pipeline/page/` / `lifecycle/` / `episode/` | `Async Worker` | [后台维护与定时任务](architecture/async-job-worker.md) | [WF-03](business/wf-manual-document-governance.md) |
| `src/octop_memory/storage/backends/` / `storage/vector/` | `DAO & Transport Base` | [数据与适配层](architecture/data-and-adapter.md) | [向量库契约](integrations/downstream/vector-index-backends.md) |
| `src/octop_memory/ports/llm/` | `Downstream Wrapper` | [LLM 网关契约](integrations/downstream/openai-compat-llm.md) | [上下游集成总览](integrations/index.md) |
| `src/octop_memory/server/` | `API Service (MCP/Admin)` | [接入与协议层](architecture/api-and-mcp-service.md) | [MCP 工具契约](contracts/api/mcp-tools.md) / [Admin HTTP](contracts/api/admin-http.md) |
| `src/octop_memory/adapters/bridge/` | `stdio JSON-RPC` | [接入与协议层](architecture/api-and-mcp-service.md) | [Bridge 方法契约](contracts/api/bridge-jsonrpc.md) |
| `src/octop_memory/adapters/cli/` / `adapters/dashboard/` | `UI & CLI` | [CLI 与宿主插件](architecture/ui-and-cli.md) | [CLI 命令契约](contracts/api/cli-commands.md) / [Dashboard HTTP](contracts/api/dashboard-http.md) |
| `src/octop_memory/operations/` | `Migration & Governance` | [业务总表](business/index.md) | [WF-03](business/wf-manual-document-governance.md) / [WF-04](business/wf-migration-portable.md) |
| `plugins/harness/` / `plugins/hermes/` / `plugins/openclaw/` | `Host Adapters` | [CLI 与宿主插件](architecture/ui-and-cli.md) | [配置手册](contracts/configuration.md) |
| `tests/` / `Makefile` / `pyproject.toml` / `.github/` | `Build & Test` | [构建与单测映射](operations/dev-and-test.md) | [部署与运行时](operations/deployment-and-runtime.md) |
| `docs/agent/` / `README.md` / `AGENTS.md` / `SERVER.md` | `Engineering Source` | [认知边界](operations/boundary.md) | [高危雷区与 ADR](operations/pitfalls-and-adr.md) |
| `.wally/docs/apis|sqls|unittest|integration_test|devops/` | `SOP 外部权威页` | 见第 5 节 | [认知边界](operations/boundary.md) |

全仓顶层与二级源码目录的零遗漏对账表见 [组件技术架构总表](architecture/index.md) 第 3 节。

---

## 3. 模块技术能力清单（Component Registry）

| 组件标识 | 框架模型（Archetype） | 核心源码路径 | 核心入口符号（`路径:行号`） | 上游调用方 | 下游依赖 | 文档 |
|---|---|---|---|---|---|---|
| `inbound-protocol` | `API` | `server/` `adapters/bridge/` `adapters/dashboard/` | `build_app` (`src/octop_memory/server/app.py:88`) | 外部客户端 / 宿主 | `MemoryRuntime` | [查看](architecture/api-and-mcp-service.md) |
| `background-maintenance` | `Worker` | `application/host_files.py` `pipeline/lifecycle/` `pipeline/page/` | `start_polling` (`src/octop_memory/application/host_files.py:401`) | 宿主后台 tick / CLI | `Memory` / LLM | [查看](architecture/async-job-worker.md) |
| `recall-extraction-engine` | `Engine` | `pipeline/recall/` `promotion/` `extractor/` `episode/` | `recall_for_prompt` (`src/octop_memory/pipeline/recall/__init__.py:324`) | 编排层 | `Memory` / `LLMClient` | [查看](architecture/core-engine.md) |
| `storage-and-transport` | `DAO` | `core.py` `storage/` `ports/llm/` | `Memory` (`src/octop_memory/core.py:72`) | 引擎层 | SQLite / PG / 外部下游 | [查看](architecture/data-and-adapter.md) |
| `cli-and-host-plugins` | `UI-CLI` | `adapters/cli/` `adapters/dashboard/static/` `plugins/` | `main` (`src/octop_memory/adapters/cli/__init__.py:52`) | 终端用户 | `Memory` / MCP | [查看](architecture/ui-and-cli.md) |

---

## 4. 业务流程与下游依赖速查

- **全景认知**：[系统技术架构](overview/system-architecture.md) · [业务架构全景](overview/business-architecture.md) · [主干调用链全景](overview/callchain-panorama.md) · [领域术语与符号映射](overview/glossary.md)
- **上下游与契约**：[上下游集成总览](integrations/index.md) · [参数组装映射](integrations/topology-and-mapping.md) · [LLM 网关](integrations/downstream/openai-compat-llm.md) · [嵌入服务](integrations/downstream/embedding-providers.md) · [向量库](integrations/downstream/vector-index-backends.md) · [入向接口参考](contracts/api-reference.md) · [MCP 工具](contracts/api/mcp-tools.md) · [Admin HTTP](contracts/api/admin-http.md) · [Bridge JSON-RPC](contracts/api/bridge-jsonrpc.md) · [CLI 命令](contracts/api/cli-commands.md) · [Dashboard HTTP](contracts/api/dashboard-http.md) · [错误码字典](contracts/error-codes.md) · [配置手册](contracts/configuration.md)
- **业务与数据**：[业务流程总表](business/index.md) · [WF-01 写入](business/wf-capture-extract-promote.md) · [WF-02 召回](business/wf-recall.md) · [WF-03 治理](business/wf-manual-document-governance.md) · [WF-04 迁移](business/wf-migration-portable.md) · [WF-05 服务治理](business/wf-space-token-admin.md) · [核心领域与数据模型](business/domain-models/index.md) · [记忆层关键实体](business/domain-models/memory-layer-entities.md)
- **验证、雷区与边界**：[构建与单测映射](operations/dev-and-test.md) · [部署与运行时](operations/deployment-and-runtime.md) · [排障 Runbook](operations/runbook-and-observability.md) · [高危雷区与历史陷阱](operations/pitfalls-and-adr.md) · [认知边界声明](operations/boundary.md)

---

## 5. SOP 外部引用页清单（不纳入 codewiki 管理页）

下列文件与 SOP 任务共用 `.wally/docs/` 目录，属既有外部权威页：**仅在 INDEX 链接，不复制正文、不自动改写为 codewiki 模板、不计入 `pageOrder` / `pageCount`**。排除理由为「两个 skill 共用目录，避免 `wally-init` 与 `wally-codewiki` 互相漂写；其内容由各自 Profile 与任务流程维护」。

| 外部引用页 | 用途 | 排除理由 |
|---|---|---|
| [apis/index.md](apis/index.md) · [apis/_template.md](apis/_template.md) | SOP 接口索引与逐接口模板 | SOP 专用，非 codewiki 管理页 |
| [devops/env.md](devops/env.md) · [devops/test-env-deploy.md](devops/test-env-deploy.md) | 环境与测试部署记录 | SOP 任务产物 |
| [unittest/unittest.md](unittest/unittest.md) · [integration_test/integration_test.md](integration_test/integration_test.md) | 单测/集成测试记录 | SOP 任务产物 |
| [sqls/README.md](sqls/README.md) | SQL 变更记录 | SOP 任务产物 |

`overview/system-architecture.md` 与 `integrations/index.md` 原为 `wally-init` 生成的 `thin` 占位页（`status: draft` / `origin: generated` / `source_paths: []`），非人工精修页，本次按 Mode B 增量补齐为正式正文页并计入 `pageOrder`。

---

## 6. 知识库状态与门禁

- **生成模式**：`FULL`（无 `.wiki-meta.json` 基线、工作树干净）· **语言**：`zh-CN` · **第一跳入口**：本文件。
- **页面规模**：38 篇 codewiki 管理页（含根 INDEX），另有 7 篇 SOP 外部引用页；无人工精修受保护页，无漂移提醒。
- **门禁状态**：G1–G5 全绿（详见 `.wiki-meta.json` 的 `verification`）；所有子页具备 8 键 YAML 头，目录嵌套 ≤ 2 层。
- **诚实声明**：全部自动生成页为 `status: draft`；仓外黑盒（LLM 网关服务端、Octop/octop-harness、宿主机 env 文件）不在核验范围，见 [认知边界](operations/boundary.md)。
