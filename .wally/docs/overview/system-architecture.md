---
kind: panorama
scope: system-architecture
status: draft
origin: generated
source_paths: [src/octop_memory/__init__.py, src/octop_memory/core.py, src/octop_memory/service.py, src/octop_memory/application/runtime.py, src/octop_memory/server/app.py, src/octop_memory/adapters/bridge/handlers.py, src/octop_memory/adapters/cli/__init__.py, src/octop_memory/pipeline/recall/__init__.py, src/octop_memory/storage/backends/__init__.py, src/octop_memory/ports/llm/_protocol.py, docs/agent/PROJECT_MAP.md, pyproject.toml]
symbols: [Memory, MemoryService, MemoryRuntime, build_app, Bridge, main, recall_for_prompt, MemoryBackend, LLMClient]
upstream: [INDEX.md]
downstream: [architecture/index.md, integrations/index.md, overview/callchain-panorama.md]
---

# 系统技术架构

`octop-memory` 是可嵌入的长期记忆库（Python `>=3.12`、核心零依赖，`pyproject.toml:9` / `:12`）：四种进程形态（同进程库、stdio 子进程、独立 HTTP MCP 服务、源码 Dashboard）全部向内收敛到 `application.MemoryRuntime` → `pipeline/` → `Memory` → `storage/`，不含第二套记忆算法。在线读写隔离核心原则是「自动注入只用规范化 `AtomCard`，显式工具检索才保留多源兜底」。组件清单见 [组件技术架构总表](../architecture/index.md)，主干执行链见 [主干调用链全景](callchain-panorama.md)。

## 1. 运行时分层与依赖拓扑

```mermaid
graph TB
    subgraph entry ["接入与触发层"]
        H1["Python host: src/octop_memory/service.py:41"]
        H2["MCP / Admin HTTP: src/octop_memory/server/app.py:88"]
        H3["stdio Bridge: src/octop_memory/adapters/bridge/handlers.py:38"]
        H4["CLI: src/octop_memory/adapters/cli/__init__.py:52"]
    end
    subgraph app ["业务编排与转换层"]
        A1["MemoryRuntime: src/octop_memory/application/runtime.py:86"]
        A2["Service facade: src/octop_memory/service.py:41"]
    end
    subgraph core ["核心引擎层"]
        C1["Recall pipeline: src/octop_memory/pipeline/recall/__init__.py:324"]
        C2["Extraction / Promotion / Page pipelines"]
    end
    subgraph infra ["存储与外部下游层"]
        S1["Memory API: src/octop_memory/core.py:72"]
        S2["MemoryBackend: src/octop_memory/storage/backends/__init__.py:99"]
        S3["LLMClient: src/octop_memory/ports/llm/_protocol.py:50"]
    end
    H1 --> A2
    H2 --> A1
    H3 --> A1
    H4 --> A1
    A2 --> A1
    A1 --> C1
    A1 --> C2
    C1 --> S1
    C2 --> S1
    S1 --> S2
    A1 --> S3
```

| 架构层 | 包含目录 / 文件 | 核心职责 | 越界禁令（Agent 修改红线） |
|---|---|---|---|
| 接入与触发层 | `adapters/{bridge,cli,dashboard}/`、`server/` | 协议解析、Bearer/scope 鉴权、参数初验、异步 IO 卸载 | 禁止直接拼装底层 SQL 或下游私有字典；Dashboard 直连 SQLite 是既有例外 |
| 业务编排层 | `application/`、`service.py` | 用例编排、capture/隐私规则、上下游参数转换、手动文档治理 | `service` 不得 import bridge；不得把治理同步塞进聊天热路径 |
| 核心引擎层 | `pipeline/`（extractor / promotion / recall / page / episode / lifecycle） | 状态机、召回排序与预算、五检晋升、条件页写回 | 禁止耦合外层 HTTP/UI 框架对象；抽取器零持久化副作用 |
| 存储与适配层 | `core.py`、`storage/`、`ports/`、`domain/`、`operations/` | 参数化 SQL、FTS 投影、命名空间隔离、LLM/向量接口、迁移 | backend-specific SQL 只在 `storage/backends/`；外部域名与凭据一律走配置项 |

分层依赖单向向内：`pipeline/storage/domain` 不 import `adapters`，`storage` 不 import `pipeline`，`service` 不 import bridge（`docs/agent/PROJECT_MAP.md:22-25`），由 `tests/test_architecture_boundaries.py` 静态 AST 强制。

## 2. 进程启动装配与停机序列（Bootstrap Call Tree）

```text
A. 独立服务 octop-memory serve (src/octop_memory/adapters/cli/server_cmd.py:163)
  ├─ [1. config] load_server_config (src/octop_memory/server/config.py:37) -> ServerConfig/ControlConfig
  ├─ [2. control] ControlStore(sqlite_path, cfg) (src/octop_memory/server/app.py:91)
  ├─ [3. registry] SpaceRegistry(control) (server/app.py:92) -> 每空间懒加载 Memory
  ├─ [4. mcp] build_mcp(registry) (server/mcp.py:65) + streamable_http_app() (app.py:95)
  ├─ [5. admin] build_admin_app(control, lifespan) (server/admin.py:47) -> /api/admin/*
  ├─ [6. mount] app.mount("/mcp", TokenAuthMiddleware(inner, control)) (app.py:110)
  ├─ [7. run] uvicorn.run(build_app(), host, port) (cli/server_cmd.py:173)
  └─ [8. shutdown] lifespan finally: registry.close() + control.close() (app.py:98-107)

B. stdio Bridge octopmemory-bridge (src/octop_memory/adapters/bridge/server.py:233 main)
  ├─ [1. probe] "--probe" 短路 _run_probe (server.py:187) -> 报 FTS5/版本
  ├─ [2. args] _build_parser (server.py:52) -> namespace/db-path/backend/dsn-env/config-json/host-files-*
  ├─ [3. db] _default_db_path (server.py:328) 用 OCTOPMEMORY_HOME 推导
  ├─ [4. memory] Memory(namespace, backend, backend_config) (server.py:258-260 / core.py:91)
  ├─ [5. config] _parse_bridge_config (server.py:297) -> MemoryRuntimeConfig
  ├─ [6. host_files] scan_once 同步首扫 + start_polling 守护线程 (server.py:271-278)
  ├─ [7. serve] serve(bridge) 行帧循环 (server.py:144)
  └─ [8. shutdown] finally: host_files.stop() (server.py:293)

C. 同进程库 from octop_memory import Memory, MemoryService (src/octop_memory/__init__.py:9-10)
  ├─ [1. factory] Memory.__init__ -> _resolve_memory_backend (src/octop_memory/core.py:91 / :2235)
  ├─ [2. optional] vector_index / embedding_provider 注入 (core.py:110-111)
  ├─ [3. checkpointer] _ensure_checkpointer (core.py:2102)（langgraph 可选）
  └─ [4. service] MemoryService(memory) 懒加载（PEP 562 __getattr__，__init__.py:34-41）
```

## 3. 跨切面工程机制速查表

| 机制维度 | 核心符号与源码锚点 | 全局实现规则 |
|---|---|---|
| 认证鉴权与租户隔离 | `TokenAuthMiddleware`（`src/octop_memory/server/app.py:29`）、`normalize_namespace`（`storage/backends/namespace.py:10`） | Bearer → sha256 token → space 绑定；SQLite 表前缀 / PG namespace 列隔离；`_require` 做 read/write/review scope 守门 |
| 并发、锁与线程卸载 | `asyncio.to_thread(registry.call, ...)`（`server/mcp.py:124`）、`SpaceRegistry.call`（`server/registry.py:70`）、`locked_sqlite_operation`（`storage/backends/sqlite.py:63`） | 阻塞 SQLite/磁盘 IO 一律卸载线程；每空间锁串行；SQLite 单连接可重入锁包住完整 SQL/事务 |
| 缓存与指纹失效 | `RecallCache`（`pipeline/recall/cache.py:56`）、`extracted_ids/v1/<session>`（`application/runtime.py:821`）、`mutation_version`（`types.py:343`） | 召回缓存键含结果上限/覆盖度/atom-only/raw 策略/会话/手动文档快照；抽取游标与候选单事务；页条件写回比对 revision |
| 异常到协议状态映射 | `Bridge.handle`（`adapters/bridge/handlers.py:65-96`）、`HTTPException`（`server/admin.py:53`）、`REPORTABLE_ERRORS`（`storage/driver_errors.py:38`） | 窄异常集合内降级为 `failure_reason`/错误码，不含 `Exception`/`AssertionError`；全表见 [错误码字典](../contracts/error-codes.md) |
| 外部边界与默认降级 | `NoopLLMClient`（`ports/llm/_protocol.py:95`）、`_build_llm_client`（`application/runtime.py:938`）、`VECTOR_ERRORS`（`driver_errors.py:53`） | 未配置 LLM 时抽取降级而 capture/FTS 照常；向量库异常降级空列表，关系型后端仍可用；详见 [上下游集成总览](../integrations/index.md) |
| 事实与组织树一致性 | `AtomCard`（`types.py:200`）、`_link_atom_to_tree`（`core.py:2025`） | 树叶子只存 `atom_id` 引用断言，不复制事实；更正追加后继并停用旧 atom（ADR-005/010） |

## 4. 分层红线与配置边界

- 公开 API 只有 `Memory` / `MemoryService`（`src/octop_memory/__init__.py:44-50`）；上层宿主（Octop / octop-harness）负责 agent-turn 接线与调度，本仓不实现其 UI 与模型选择（`docs/agent/PROJECT_MAP.md:180-201`）。
- 核心依赖为零，PostgreSQL / 向量 / LLM / LangGraph 均为可选注入（`pyproject.toml:12` / `:34-62`）；装依赖本身不启用向量检索或抽取（`README.md:111`、`docs/agent/PROJECT_MAP.md:122-137`）。
- 自动提示召回恒 `atom_only=True`（`src/octop_memory/pipeline/recall/__init__.py:340`）；显式工具检索才 `atom_only=False` 并保留 raw 兜底与宿主 Markdown，二者不可混用配置。

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

1. 新增接入形态：先在 [组件技术架构总表](../architecture/index.md) 登记组件模型 → 复用 `MemoryRuntime`，不得新建第二套算法 → 在 [模块依赖矩阵](../architecture/module-dep-matrix.md) 补依赖边 → 跑 `pytest tests/test_architecture_boundaries.py`。
2. 改启动装配：`src/octop_memory/server/app.py:88` 与 `src/octop_memory/adapters/bridge/server.py:233` 是两套独立入口，须分别验证；改 lifespan 停机顺序须同步 `registry.close()` / `control.close()` / `host_files.stop()`。
3. 改并发模型：核对 `asyncio.to_thread`（`server/mcp.py:124`）、每空间锁（`server/registry.py:70`）与 SQLite 锁（`sqlite.py:63`）；任何在事件循环内直连 DB 的新代码都须改回线程池。
4. 改降级边界：`src/octop_memory/storage/driver_errors.py` 的 `REPORTABLE_ERRORS` / `VECTOR_ERRORS` → 同步 [错误码字典](../contracts/error-codes.md) 与全部边界捕获点。
5. 交付前跑 `make all` 与 `pytest tests/test_backend_parity.py`（真实 `TEST_POSTGRES_DSN`），见 [构建与单测映射](../operations/dev-and-test.md)。
