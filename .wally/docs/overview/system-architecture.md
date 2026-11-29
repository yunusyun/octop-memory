---
kind: panorama
scope: system-architecture
status: draft
origin: generated
source_paths: [src/octop_memory/core.py, src/octop_memory/service.py, src/octop_memory/application/runtime.py, src/octop_memory/server/app.py, src/octop_memory/server/registry.py, src/octop_memory/adapters/bridge/handlers.py, src/octop_memory/adapters/bridge/server.py, src/octop_memory/adapters/cli/__init__.py, src/octop_memory/adapters/cli/server_cmd.py, src/octop_memory/_config_io.py, src/octop_memory/storage/driver_errors.py, pyproject.toml]
symbols: [Memory, MemoryService, MemoryRuntime, build_app, SpaceRegistry, TokenAuthMiddleware, Bridge, main, serve, load_config, REPORTABLE_ERRORS]
upstream: [INDEX.md]
downstream: [architecture/index.md, integrations/index.md]
---

# 系统技术架构

`octop-memory` 是可独立发布的 Python 记忆库，运行形态为「同进程库 + 可选独立 HTTP MCP 服务 + stdio JSON-RPC 桥 + Click CLI」；核心零运行时依赖（`pyproject.toml:24` 的 `dependencies = []`，仅标准库与 SQLite/FTS5），PostgreSQL、向量索引与 LLM 全部通过可选依赖与注入接口接入。依赖方向恒为 `adapters → application → pipeline/core → storage`，`pipeline/storage/domain` 不反向依赖 adapters，后端专有 SQL 只留在 `storage/backends/`；完整模块清单见 [组件技术架构总表](../architecture/index.md)，外部系统边界见 [上下游集成总览](../integrations/index.md)。

## 1. 运行时分层与依赖拓扑

```mermaid
graph TB
    subgraph trigger ["接入与触发层"]
        PY["Python 宿主 / MemoryService"]
        CLI["CLI octop-memory / octopmemory-bridge"]
        HTTP["HTTP MCP /mcp/ 与 /api/admin"]
    end
    subgraph orchestration ["编排与业务封装层"]
        RT["MemoryRuntime 编排"]
        SVC["MemoryService 类型门面"]
        DASH["dashboard_data 管理协议"]
    end
    subgraph domain ["核心引擎与管线层"]
        CORE["Memory 公共存储 API"]
        PIPE["pipeline 抽取 / 晋升 / 召回 / 页面"]
    end
    subgraph infra ["存储与外部下游层"]
        SQLITE["SQLite FTS5 后端"]
        PG["PostgreSQL 后端"]
        VEC["Chroma / Qdrant 向量索引"]
        LLM["OpenAI 兼容 LLM / Embedding"]
    end
    PY --> SVC
    CLI --> RT
    HTTP --> RT
    SVC --> RT
    RT --> CORE
    RT --> DASH
    RT --> PIPE
    CORE --> SQLITE
    CORE --> PG
    PIPE --> VEC
    PIPE --> LLM
```

| 架构层 | 包含目录 / 文件 | 核心职责 | 越界禁令（Agent 修改红线） |
|---|---|---|---|
| 接入与触发层 | `src/octop_memory/adapters/cli/`、`adapters/bridge/`、`server/`、`plugins/{host}/` | 协议解析、Bearer 鉴权、参数初验、stdio 帧循环、CLI 命令分发 | 禁止直接拼装底层 SQL 或下游私有字典 |
| 编排与业务封装层 | `src/octop_memory/service.py`、`application/runtime.py`、`application/dashboard_data.py` | 捕获/抽取/检索编排、运行时策略、管理协议结果组装 | 禁止把 host 专属调度逻辑写进 host-neutral Runtime |
| 核心引擎与管线层 | `src/octop_memory/core.py`、`pipeline/`、`types.py`、`domain/` | 事实写入、抽取、五检查晋升、召回排序、页面再生成、数据契约 | 禁止耦合 FastAPI / Click / MCP 框架对象 |
| 存储与外部下游层 | `src/octop_memory/storage/`、`ports/llm/` | 参数化 SQL、FTS5/GIN 索引、命名空间、连接池、LLM/Embedding HTTP 客户端 | 外部地址与凭据一律走配置项，禁止硬编码 |

## 2. 进程启动装配与停机序列（Bootstrap Call Tree）

三种可执行入口共用同一 `MemoryRuntime`，但装配顺序不同：

```text
[A. Python 库 / CLI] main() (src/octop_memory/adapters/cli/__init__.py:75)
  ├─ [1. config] load_config() (src/octop_memory/_config_io.py:62-78) -> DEFAULTS 与 config.json 深合并
  ├─ [2. resolve] ctx.obj[backend/namespace/db/dsn] (src/octop_memory/adapters/cli/__init__.py:95-111)
  ├─ [3. register] main.add_command(...) x26 (src/octop_memory/adapters/cli/__init__.py:114-142)
  └─ [4. open] Memory(namespace, backend, backend_config) (src/octop_memory/core.py:91-118)

[B. 独立 HTTP MCP] serve() (src/octop_memory/adapters/cli/server_cmd.py:166-178)
  ├─ [1. config] load_server_config() (src/octop_memory/server/config.py:37-56) -> ServerConfig/ControlConfig
  ├─ [2. control] ControlStore(sqlite_path, cfg) (src/octop_memory/server/app.py:91) -> 建表与会话/令牌库
  ├─ [3. registry] SpaceRegistry(control) (src/octop_memory/server/registry.py:22-33) -> 每空间一把锁
  ├─ [4. mcp] build_mcp(registry) (src/octop_memory/server/mcp.py:65-74) -> 13 个 @mcp.tool
  ├─ [5. mount] app.mount("/mcp", TokenAuthMiddleware(inner, control)) (src/octop_memory/server/app.py:110)
  ├─ [6. lifespan] manager.run() + registry.close()/control.close() (src/octop_memory/server/app.py:98-107)
  └─ [7. listen] uvicorn.run(host=127.0.0.1, port=8790) (src/octop_memory/server/config.py:15-18)

[C. stdio JSON-RPC 桥] main() (src/octop_memory/adapters/bridge/server.py:233-294)
  ├─ [1. probe] --probe -> _run_probe() (server.py:187-230) 校验 FTS5/版本后退出
  ├─ [2. parse] _build_parser() (server.py:52-136) -> namespace/db-path/backend/dsn-env/config-json
  ├─ [3. storage] Memory(...) (server.py:251-260)，PG 的 DSN 只从 os.environ[dsn_env] 读 (server.py:252)
  ├─ [4. host-files] HostFilesIndex.start_polling() (server.py:264-278)，默认 30s 周期
  ├─ [5. dispatch] Bridge(memory, host_files, config) (adapters/bridge/handlers.py:41-63)
  ├─ [6. loop] serve(bridge) (server.py:144-164) -> 逐行 json.loads -> Bridge.handle -> stdout 一行 JSON
  └─ [7. shutdown] finally: host_files.stop() (server.py:291-293)
```

## 3. 跨切面工程机制速查表

| 机制维度 | 核心符号与源码锚点 | 全局实现规则 |
|---|---|---|
| 认证鉴权与租户隔离 | `TokenAuthMiddleware.__call__` (`src/octop_memory/server/app.py:36-73`)、`ControlStore.authenticate` (`src/octop_memory/server/control.py:341-347`) | 每请求解析 `Authorization: Bearer`，校验令牌未吊销、`X-Octop-Space` 与令牌 space 一致、拒绝 `X-Octop-Agent-Id`，再 `record_use` 计数 |
| 并发、锁与线程卸载 | `SpaceRegistry.call` (`src/octop_memory/server/registry.py:70-78`)、`asyncio.to_thread` (`src/octop_memory/server/mcp.py:124`) | 每个 space 一把 `threading.Lock` 串行化单线程 `Memory`；所有阻塞 IO 用 `to_thread` 卸载，避免卡住事件循环 |
| 缓存与指纹失效 | `RecallCache` (`src/octop_memory/pipeline/recall/cache.py:56`)、`hash_query` (`src/octop_memory/pipeline/recall/cache.py:44`)、`DEFAULT_TTL_SECONDS=60.0` (`src/octop_memory/pipeline/recall/cache.py:39`) | 缓存键含 query、结果上限、覆盖阈值、atom-only 模式、raw 策略、会话与人工文档快照 |
| 异常到协议状态映射 | `Bridge.handle` (`src/octop_memory/adapters/bridge/handlers.py:65-96`)、`REPORTABLE_ERRORS` (`src/octop_memory/storage/driver_errors.py:38`) | 内部异常收敛为 JSON-RPC `error.code` 负数字典，不向宿主抛栈；错误码全表见 [错误码与降级字典](../contracts/error-codes.md) |
| 外部边界与默认降级 | `NoopLLMClient` (`src/octop_memory/ports/llm/_protocol.py:95-114`)、`VECTOR_ERRORS` (`src/octop_memory/storage/driver_errors.py:53-64`)、`failure_reason` (`src/octop_memory/application/runtime.py:576`) | 未配置 LLM 时抽取返回 `failure_reason` 而非抛错；向量库失败降级为空列表；L0 捕获与 FTS 召回仍可用 |

## 4. 分层红线与静态校验

依赖方向约束由 `docs/agent/PROJECT_MAP.md:21-25` 与 `AGENTS.md` 明文规定，并由 `tests/test_architecture_boundaries.py` 静态断言：`pipeline/storage/domain` 不得 import `adapters`，`storage` 不得 import `pipeline`，`service` 不得 import `bridge`，后端专有 SQL 只出现在 `storage/backends/`。唯一既有例外是源码版 dashboard 的直连 SQLite（`src/octop_memory/adapters/dashboard/server.py`），不得作为新适配器的模板。`MemoryService.recall()` 直接调提示召回管线（`src/octop_memory/service.py:113-121`），而工具检索走 `MemoryRuntime.memory_search`（`src/octop_memory/application/runtime.py:241`），两条路径的配置源不同，详见 [主干调用链全景](callchain-panorama.md)。

## 5. 共变耦合与修改清单（Co-Change Playbook）

1. 新增接入协议（新 MCP tool / CLI 组 / JSON-RPC method）：先登记 [入向接口契约全集](../contracts/api-reference.md) 与对应分组页，再改 `server/mcp.py:76-574`、`adapters/cli/__init__.py:114-142` 或 `adapters/bridge/handlers.py:51-63` 的分发表，最后补 `tests/test_server.py` / `tests/test_bridge_server.py`。
2. 调整分层边界：任何跨层 import 变更后跑 `pytest tests/test_architecture_boundaries.py`，并同步 [模块依赖矩阵](../architecture/module-dep-matrix.md)。
3. 新增运行形态入口：同步 `pyproject.toml:89-91` 的 `[project.scripts]`、[部署与运行时](../operations/deployment-and-runtime.md) 的进程拓扑表与 [配置项全集](../contracts/configuration.md) 的装配顺序。
4. 修改启动装配顺序时，必须复核 `src/octop_memory/server/app.py:98-107` 的 lifespan 释放顺序与 `src/octop_memory/adapters/bridge/server.py:291-293` 的轮询线程停止，避免连接池或守护线程泄漏。
