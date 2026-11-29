---
kind: panorama
scope: business-architecture
status: draft
origin: generated
source_paths: [README.md, docs/agent/PROJECT_MAP.md, src/octop_memory/service.py, src/octop_memory/server/mcp.py, src/octop_memory/adapters/bridge/handlers.py, src/octop_memory/adapters/cli/__init__.py, src/octop_memory/pipeline/extractor/__init__.py, src/octop_memory/pipeline/promotion/__init__.py, src/octop_memory/pipeline/recall/__init__.py, src/octop_memory/operations/retention.py, src/octop_memory/server/control.py, src/octop_memory/core.py]
symbols: [MemoryService, memory_capture, memory_search, Bridge, main, CandidateExtractor, PromotionWorker, recall_for_prompt, reconcile_manual_documents, ControlStore, Memory]
upstream: [INDEX.md]
downstream: [business/index.md, business/domain-models/index.md, overview/callchain-panorama.md]
---

# 业务架构全景

`octop-memory` 面向的调用角色是「需要跨会话长期记忆的 LLM Agent 宿主」：Python 应用、MCP 客户端、OpenClaw/Hermes 插件与终端 CLI。业务能力划分为「记忆写入、记忆读取、事实治理、数据迁移、服务治理」五域，端到端闭环为 `RawEvent → Candidate → AtomCard → EntityPage` 加一条并行的 Episode 旁路（`README.md:202-213`）。本仓是可独立发布的基础库，上层 Octop / octop-harness 各自拥有产品界面与调度，三仓独立发版（`docs/agent/PROJECT_MAP.md:150-157`）。

## 1. 角色触发源与业务域拓扑

```mermaid
graph LR
    subgraph triggers ["触发源 (Actors and Triggers)"]
        U1["Python host: src/octop_memory/service.py:41"]
        U2["MCP clients: src/octop_memory/server/mcp.py:65"]
        U3["stdio Bridge: src/octop_memory/adapters/bridge/handlers.py:38"]
        U4["CLI: src/octop_memory/adapters/cli/__init__.py:52"]
        U5["Host background worker: src/octop_memory/service.py:123"]
    end
    subgraph domains ["业务能力域"]
        D1["记忆写入: src/octop_memory/pipeline/extractor/__init__.py:158"]
        D2["记忆读取: src/octop_memory/pipeline/recall/__init__.py:324"]
        D3["事实治理: src/octop_memory/operations/retention.py:91"]
        D4["数据迁移与服务治理"]
    end
    subgraph comps ["支撑组件与下游"]
        C1["Memory: src/octop_memory/core.py:72"]
        C2["LLM gateway: src/octop_memory/ports/llm/openai_compat.py:51"]
        C3["ControlStore: src/octop_memory/server/control.py:120"]
    end
    U1 & U2 & U3 & U4 --> D1
    U1 & U2 & U3 & U4 --> D2
    U5 --> D3
    U4 --> D4
    D1 --> C1
    D2 --> C1
    D3 --> C1
    D4 --> C3
    D1 --> C2
```

## 2. 业务域边界与能力矩阵

| 业务域标识 | 业务域名称 | 核心业务职责 | 核心状态实体 | 归属代码模块 | 核心准入/配额约束 | 关联业务清单 |
|---|---|---|---|---|---|---|
| `DOM-01` | 记忆写入 | 会话捕获、候选抽取、五检晋升、事实更正与脏页触发 | `RawEvent` / `Candidate` / `AtomCard` / `EntityPage` | `pipeline/extractor/` `pipeline/promotion/` `pipeline/page/` `core.py` | `events ≤ 200`、`max_candidates=20`、分批 100 事件/20000 字符 | [业务总表](../business/index.md) · [WF-01](../business/wf-capture-extract-promote.md) |
| `DOM-02` | 记忆读取 | 自动提示词召回、显式工具检索、虚拟路径读取 | `RecallResult` / `AtomCard` | `pipeline/recall/` `service.py` `application/runtime.py` | `atom_only=True` 自动注入、`min_token_coverage`、`total_budget_tokens=1500` | [WF-02](../business/wf-recall.md) |
| `DOM-03` | 事实治理 | 用户文档优先复核、运行错误证据隔离、实体梦境审计 | `manual_documents/v1` / `ConflictCandidate` / journal | `operations/retention.py` `domain/retention.py` `pipeline/lifecycle/dreaming.py` | 100 atom / 100000 字符上限、三次失败置不确定 | [WF-03](../business/wf-manual-document-governance.md) |
| `DOM-04` | 数据迁移 | JSONL 导出导入、命名空间改名、`.hmpkg` 便携包、历史回填 | `EXPORT_TABLES` / `SourceInfo` / `AdoptSummary` | `operations/migration/` | `EXPORT_VERSION=1`、`db slim` 需 `--apply --offline` | [WF-04](../business/wf-migration-portable.md) |
| `DOM-05` | 服务治理 | space/token/session 管理、Bearer 鉴权、请求计数 | `Space` / `Token` / `Session` | `server/` | 一次性码 600 秒、会话 7 天、每 token 单空间单安装 | [WF-05](../business/wf-space-token-admin.md) |

Domain 归属由仓库自身拥有：抽取结果、晋升/冲突规则、召回源与排序、证据与数据契约都在本仓；上层宿主拥有 capture/extraction 时机、提示注入、后台调度与产品界面（`docs/agent/PROJECT_MAP.md:185-201`）。

## 3. 全量业务流程主索引（`WF-*`）

| 流程 ID | 流程名称 | 触发入口（路由 / 定时器 / 命令） | 串联组件与下游（按执行序） | 关键状态迁移 | 流程专页 |
|---|---|---|---|---|---|
| `WF-01` | 捕获 → 抽取 → 晋升为事实 | MCP `memory_capture`（`src/octop_memory/server/mcp.py:270`）、Bridge `capture`（`adapters/bridge/handlers.py:57`）、`MemoryService.save`（`service.py:196`） | `Runtime.capture` → `Memory.add_raw_batch`（`core.py:341`）→ `CandidateExtractor`（`pipeline/extractor/__init__.py:158`）→ `PromotionWorker`（`src/octop_memory/pipeline/promotion/__init__.py:115`）→ 脏页链 → LLM 网关 | `RawEvent → Candidate → AtomCard → EntityPage.dirty` | [`wf-capture-extract-promote.md`](../business/wf-capture-extract-promote.md) |
| `WF-02` | 提示词召回与显式工具检索 | `MemoryService.recall`（`service.py:90`）、MCP `memory_search`（`mcp.py:77`）、`Memory.recall`（`core.py:295`） | `recall_for_prompt`（`pipeline/recall/__init__.py:324`）→ cache/parse/route/gather/rerank/diversify/suppress/budget/render | `RecallResult.{snippets,rendered}`（只读） | [`wf-recall.md`](../business/wf-recall.md) |
| `WF-03` | 用户文档优先治理 | `reconcile_manual_documents`（`service.py:141`）、`review_new_memory`（`:131`）、Bridge dispatch | `operations.retention.reconcile_manual_documents`（`retention.py:91`）→ 语义模型 → 软停用/替换候选/journal | `manual_documents/v1`、旧 atom 软停用 | [`wf-manual-document-governance.md`](../business/wf-manual-document-governance.md) |
| `WF-04` | 迁移与便携包 | CLI `export/import/migrate/backfill/portable`（`adapters/cli/__init__.py:129-139`） | `export_namespace` → `import_` → `rename` → `portable/*` | `EXPORT_TABLES`、迁移 journal | [`wf-migration-portable.md`](../business/wf-migration-portable.md) |
| `WF-05` | 空间/令牌/会话治理 | CLI `space/token/auth/serve`、`/api/admin/*` | `ControlStore`（`server/control.py:120`）→ `resolve_space` → `SpaceRegistry` → `TokenAuthMiddleware` | `Space` / `Token` / `Session` | [`wf-space-token-admin.md`](../business/wf-space-token-admin.md) |

后台维护任务（页重生成、GC、VACUUM、checkpoint 剪枝、宿主文件轮询、摘要、实体梦境）不单列 `WF-*`，归档在 [后台维护与定时任务](../architecture/async-job-worker.md)，避免与在线业务流程复写同料。

## 4. 全局业务不变量（不可破坏的业务红线）

每条附源码强制校验位置：

1. **权限与资源归属不变量**：一个 token 只标识一个 space 中的一个客户端安装，请求计数与吊销归属 token ID（`docs/agent/PROJECT_MAP.md:39`）；MCP 工具须先过 `_require`（`src/octop_memory/server/mcp.py:60`），Admin 须过 `require_session` / `require_space`（`server/admin.py:50-58`）。
2. **读写一致性 / 发布门禁不变量**：候选与 `extracted_ids/v1/<session>` 游标必须在一个后端事务内提交（`src/octop_memory/application/runtime.py:821`）；页写回须比对 `mutation_version`，陈旧结果返回 `stale_snapshot`（`pipeline/page/regenerator.py:150`）。
3. **幂等与防重入不变量**：capture 用 `octop_event_key` 去重（`server/mcp.py:361-392`）；更正事实只能追加后继并停用旧 atom（`core.py:715`）；`RawEvent` 追加不可变（`types.py:58`）。
4. **敏感凭据安全不变量**：LLM/DSN/token 凭据只走环境变量或配置项，不落库、不回显、不写日志（`src/octop_memory/ports/llm/openai_compat.py:39-46`）；token 明文仅创建/轮换时展示一次（`SERVER.md:63`）。
5. **自动注入边界不变量**：提示词召回只用规范化 atom 与可选向量 atom 命中，raw/page/Episode 不得兜底（`src/octop_memory/pipeline/recall/__init__.py:340-348`）。

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

1. 新增业务域或 `WF-*`：先更新 [业务总表](../business/index.md) → 在 `business/` 下新建对应流程专页 → 同步本页第 2/3 节、[INDEX.md](../INDEX.md) 意图路由与 `.wiki-meta.json` 的 `pageOrder`。
2. 改业务不变量：核对对应源码守卫（第 4 节各锚点）→ 同步 `docs/agent/PROJECT_MAP.md` / `DECISIONS.md` 与 `tests/test_architecture_boundaries.py`、`tests/test_backend_parity.py`。
3. 改跨仓职责边界：`docs/agent/PROJECT_MAP.md:180-219` 是权威；本仓不得实现宿主 UI/调度，跨仓边须附真实 `repo/path:行号` 证据，单仓模式不填 `repo_deps`。
4. 改角色触发源：同步 [入向接口全集](../contracts/api-reference.md) 与 [接入层](../architecture/api-and-mcp-service.md)。
5. 交付前跑 `make all` 并确认 PG 用例未 skip，见 [构建与单测映射](../operations/dev-and-test.md)。
