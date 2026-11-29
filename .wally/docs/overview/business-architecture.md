---
kind: panorama
scope: business-architecture
status: draft
origin: generated
source_paths: [src/octop_memory/core.py, src/octop_memory/service.py, src/octop_memory/application/runtime.py, src/octop_memory/types.py, src/octop_memory/pipeline/recall/__init__.py, src/octop_memory/server/control.py, src/octop_memory/storage/backends/namespace.py, docs/agent/PROJECT_MAP.md]
symbols: [Memory.store, MemoryService.save, MemoryService.recall, MemoryRuntime.extract, MemoryRuntime.capture, AtomCard, EntityPage, check_storage_namespace, recall_for_prompt]
upstream: [INDEX.md]
downstream: [business/index.md, business/domain-models/index.md]
---

# 业务架构全景

本仓面向三类调用角色：Python 宿主（Octop / octop-harness / Hermes）直接用 `MemoryService`，MCP 客户端与 Codex 通过独立 HTTP MCP 或 stdio 桥访问，终端运维走 Click CLI；业务闭环是「原始事件 → 抽取候选 → 晋升事实 → 脏页再生成 → 召回注入」，跨三个外部仓（octop-memory / octop-harness / Octop）按 `docs/agent/PROJECT_MAP.md:150-219` 的职责表协作，但本仓不依赖另两仓。术语口径见 [领域术语与符号映射](glossary.md)，流程逐页拆解见 [业务能力总表](../business/index.md)。

## 1. 角色触发源与业务域拓扑

```mermaid
graph LR
    subgraph triggers ["触发源"]
        HOST["Python 宿主 / Agent"]
        MCP["MCP 客户端 / Codex"]
        CLI["终端 CLI / 定时运维"]
    end
    subgraph domains ["业务能力域"]
        D1["捕获与事实蒸馏"]
        D2["提示召回与检索"]
        D3["实体页与生命周期"]
        D4["迁移与便携包"]
        D5["空间与凭据管理"]
    end
    subgraph comps ["支撑组件与下游"]
        C1["MemoryRuntime 编排"]
        C2["pipeline 管线"]
        C3["SQLite / PostgreSQL"]
        C4["LLM / Embedding 网关"]
    end
    HOST --> D1
    HOST --> D2
    MCP --> D1
    MCP --> D2
    CLI --> D3
    CLI --> D4
    CLI --> D5
    D1 --> C1 & C2 & C4
    D2 --> C1 & C3
    D3 --> C2 & C3
    D4 --> C3
    D5 --> C3
```

## 2. 业务域边界与能力矩阵

| 业务域标识 | 业务域名称 | 核心业务职责 | 核心状态实体 | 归属代码模块 | 核心准入/配额约束 | 关联清单 |
|---|---|---|---|---|---|---|
| `DOM-01` | 捕获、抽取与事实晋升 | L0 写入、模型抽取、五检查自动晋升或人工复核 | `RawEvent` / `Candidate` / `AtomCard` | `application/runtime.py`、`pipeline/extractor/`、`pipeline/promotion/` | 无 LLM 时抽取返回 `failure_reason`；抽取批次上限 100 事件 / 20000 字符 | [业务总表](../business/index.md) |
| `DOM-02` | 召回与工具检索 | 提示上下文注入、多源检索、虚拟路径读取 | `RecallResult` / `MemoryNode` / `RawEvent` | `pipeline/recall/`、`application/path_projection.py` | 自动召回强制 atom-only；`min_token_coverage` 默认 `0.0` | [入向接口参考](../contracts/api-reference.md) |
| `DOM-03` | 实体页与生命周期治理 | 脏页再生成、GC、合并、dreaming、digest | `EntityPage` / `Episode` / `DigestRecord` / `JournalEntry` | `pipeline/page/`、`pipeline/lifecycle/`、`pipeline/episode/` | 再生成写回必须比对 `mutation_version`；失败不回退无条件 upsert | [异步与生命周期组件](../architecture/async-job-worker.md) |
| `DOM-04` | 迁移、导出与便携包 | JSONL 导入导出、命名空间迁移、历史回填、`.hmpkg` 跨宿主搬运 | `MemoryNode` / 全层记录 | `operations/migration/`、`operations/migration/portable/` | 目标库需显式确认；`portable` 只发现不自动搬移 | [部署与运行时](../operations/deployment-and-runtime.md) |
| `DOM-05` | 独立服务空间与凭据 | space/token/session 管理、Bearer 鉴权、请求计数与吊销 | `Space` / `Token` / `Session` | `server/control.py`、`server/admin.py`、`server/registry.py` | 一个 token 绑定一个 space；管理员 move 需两端权限 | [入向接口参考](../contracts/api-reference.md) |

## 3. 全量业务流程主索引（`WF-*`）

| 流程 ID | 流程名称 | 触发入口（路由 / 命令 / 定时器） | 串联组件与下游（按执行序） | 关键状态迁移 | 流程专页 |
|---|---|---|---|---|---|
| `WF-01` | 捕获 → 抽取 → 晋升事实闭环 | `memory_capture` (`src/octop_memory/server/mcp.py:270`) / `MemoryService.capture_turn` (`src/octop_memory/service.py:223`) | `Runtime.capture` → `CandidateExtractor` → 5-check `PromotionWorker` → `AtomCard` → 脏页标记 | `RawEvent → Candidate(pending) → AtomCard` | [`business/wf-capture-extract-promote.md`](../business/wf-capture-extract-promote.md) |
| `WF-02` | 提示召回与多源工具检索 | `MemoryService.recall` (`src/octop_memory/service.py:90`) / `memory_search` (`src/octop_memory/server/mcp.py:77`) | cache → parse → route → atom-only 源限制 → gather → rerank → diversify → suppress → budget → render | 无状态读；`RecallCache` 命中直接返回 | [`business/wf-recall.md`](../business/wf-recall.md) |
| `WF-03` | 实体页脏标记与版本化再生成 | `page regen --dirty` (`src/octop_memory/adapters/cli/page_cmd.py:129`) / 抽取后自动触发 (`src/octop_memory/pipeline/page/trigger.py:26`) | `mark_entity_dirty_after_promote` → `should_regenerate` → LLM 生成 → 条件 UPDATE 比对 revision | `dirty=True → dirty=False` 且 `summary_version+1` | [`business/wf-page-regeneration.md`](../business/wf-page-regeneration.md) |
| `WF-04` | 导出导入、命名空间迁移与便携包 | `export` / `import` / `migrate` / `portable` (`src/octop_memory/adapters/cli/__init__.py:129-139`) | `operations/migration/*` → `portable/packer|adopter|doctor` → 目标 `Memory` 后端 | 全层记录跨库复制，meta 游标不随包迁移 | [`business/wf-migration-portable.md`](../business/wf-migration-portable.md) |

此外，人工文档语义治理（`MemoryService.reconcile_manual_documents`，`src/octop_memory/service.py:141-157`）、运行时错误隔离审计（`src/octop_memory/operations/retention.py:445`）与后台生命周期巡检由宿主后台 worker 触发，不单独占 `WF-*` 编号，统一归入 [核心引擎组件页](../architecture/core-engine.md) 与 [异步与生命周期组件页](../architecture/async-job-worker.md)。

## 4. 全局业务不变量（不可破坏的业务红线）

1. **事实唯一性不变量**：`AtomCard` 是唯一权威事实，`root → branch → leaf` 仅是组织视图，叶子通过 `atom_id` 投影断言而非复制第二份 —— 定义锚点 `src/octop_memory/types.py:15-36`，写入锚点 `src/octop_memory/core.py:133-217`。
2. **自动召回 atom-only 不变量**：无匹配 atom 即空结果，raw 对话与页摘要不得作为提示兜底；显式 `search()` 才允许多源 —— `src/octop_memory/service.py:100-105`、`src/octop_memory/pipeline/recall/__init__.py:324-398`。
3. **抽取游标事务不变量**：候选与持久游标在同一后端事务提交，模型批次失败不推进游标，晋升/页面/Episode 阶段在该事务之外 —— `src/octop_memory/application/runtime.py:614-751`、`src/octop_memory/application/runtime.py:821-839`。
4. **页面写回版本不变量**：成功/失败写回都要在后端条件 UPDATE 中比对快照 `mutation_version`，陈旧结果返回 `stale_snapshot` 且不推进版本 —— `src/octop_memory/types.py:319-324`、`src/octop_memory/core.py:1159-1207`。
5. **敏感凭据安全不变量**：PG DSN 只从 `--dsn-env` 指向的环境变量读取、LLM 密钥优先 `api_key_env`、外部编辑器命令先解析为可执行路径，任何凭据都不进 argv / 日志 / 文档 —— `src/octop_memory/adapters/bridge/server.py:85-93`、`src/octop_memory/ports/llm/openai_compat.py:39-46`、`src/octop_memory/adapters/cli/page_cmd.py:209-210`。
6. **命名空间隔离不变量**：SQLite 按规范化表前缀隔离，PostgreSQL 在控制库中对规范化 namespace 预留，注册时冲突直接拒绝 —— `src/octop_memory/server/control.py:247-267`、`src/octop_memory/storage/backends/namespace.py:7`。

## 5. 共变耦合与修改清单（Co-Change Playbook）

1. 调整任一业务域的准入规则：先定位 [配置与环境变量全集](../contracts/configuration.md) 中对应键，再改 `src/octop_memory/application/config.py:22-68` 默认值与 `src/octop_memory/application/runtime.py:841-855` 读取分支，最后同步 [参数组装与映射矩阵](../integrations/topology-and-mapping.md)。
2. 新增 `WF-*` 流程：必须在 [业务能力总表](../business/index.md) 与本页第 3 节同时登记，并创建带符号调用树的 `business/wf-*.md` 专页，链接到 [主干调用链全景](callchain-panorama.md) 的对应 `CC-*` 链路。
3. 变更核心数据实体字段：联动 [领域与数据模型总览](../business/domain-models/index.md) 的三张字段字典、`storage/backends/sqlite.py:194-454` 的建表与 `postgres.py` 的对应列，并跑 `pytest tests/test_backend_parity.py`。
4. 修改不变量相关的写路径：按 `docs/agent/PROJECT_MAP.md:180-218` 的职责表核对上游宿主仓消费者，标注「召回/写入路径变更」并复跑 [构建与单测映射](../operations/dev-and-test.md) 列出的精准用例。
