---
kind: integration
scope: integrations-overview
status: draft
origin: generated
source_paths: [src/octop_memory/ports/llm/openai_compat.py, src/octop_memory/ports/llm/_protocol.py, src/octop_memory/storage/vector/embeddings.py, src/octop_memory/storage/vector/chroma.py, src/octop_memory/storage/vector/qdrant.py, src/octop_memory/application/runtime.py, src/octop_memory/adapters/bridge/handlers.py, src/octop_memory/server/registry.py, src/octop_memory/storage/driver_errors.py, src/octop_memory/core.py, pyproject.toml]
symbols: [OpenAICompatClient, LLMClient, NoopLLMClient, OpenAIEmbeddingProvider, OllamaEmbeddingProvider, ChromaVectorIndex, QdrantVectorIndex, MemoryRuntime, Bridge, SpaceRegistry, REPORTABLE_ERRORS, VECTOR_ERRORS, Memory]
upstream: [INDEX.md, overview/system-architecture.md]
downstream: [integrations/topology-and-mapping.md, integrations/downstream/openai-compat-llm.md]
---

# 上下游集成与调用拓扑总览

本页汇总全仓「上游被谁调 ↔ 下游调了谁」的双向拓扑，并完整登记所有外部下游依赖系统的业务封装入口。**核心结论**：`octop-memory` 是可嵌入库，核心依赖为零（`pyproject.toml:12`），唯一的网络出向面是 OpenAI 兼容 LLM 网关、OpenAI/Ollama 嵌入端点与可选的 ChromaDB/Qdrant；其余「下游」是同机 SQLite/PostgreSQL、stdio 子进程与宿主 hook，不是远端服务。三套外部下游各有一篇独立字典契约，禁止只登记传输基类带过。

## 1. 上下游调用拓扑图（Inbound ↔ Internal ↔ Outbound）

```mermaid
graph LR
    subgraph inbound ["上游触发源"]
        I1["Python host: src/octop_memory/service.py:41"]
        I2["MCP clients: src/octop_memory/server/mcp.py:65"]
        I3["stdio Bridge: src/octop_memory/adapters/bridge/handlers.py:38"]
        I4["CLI: src/octop_memory/adapters/cli/__init__.py:52"]
    end
    subgraph internal ["本仓编排与传输底座"]
        B1["MemoryRuntime: src/octop_memory/application/runtime.py:86"]
        B2["Bridge dispatch: src/octop_memory/adapters/bridge/handlers.py:51"]
        B3["SpaceRegistry: src/octop_memory/server/registry.py:70"]
        T1["LLMClient: src/octop_memory/ports/llm/_protocol.py:50"]
        T2["REPORTABLE_ERRORS: src/octop_memory/storage/driver_errors.py:38"]
    end
    subgraph outbound ["外部下游系统"]
        D1["LLM gateway: src/octop_memory/ports/llm/openai_compat.py:158"]
        D2["Embedding API: src/octop_memory/storage/vector/embeddings.py:109"]
        D3["Chroma/Qdrant: src/octop_memory/storage/vector/chroma.py:118"]
    end
    I1 & I2 & I3 & I4 --> B1
    I3 --> B2
    I2 --> B3
    B1 & B2 & B3 --> T1
    T1 --> D1
    B1 --> D2
    B1 --> D3
    T2 -.->|降级为空或失败原因| B1
```

## 2. 仓内组件「上游有谁 ↔ 下游调谁」双向速查表

| 本仓组件 / 模块 | 源码路径 | 直接上游调用方（符号 + `路径:行号`） | 调用的仓内下游模块 | 调用的外部下游封装 | 组件架构页 |
|---|---|---|---|---|---|
| `MemoryService` | `src/octop_memory/service.py:41` | Python host / MCP `memory_save`（`src/octop_memory/server/mcp.py:143`） | `Memory`（`src/octop_memory/core.py:72`）、`MemoryRuntime`（`application/runtime.py:86`） | 经 Runtime → [LLM 网关](downstream/openai-compat-llm.md) | [接入层](../architecture/api-and-mcp-service.md) |
| `MemoryRuntime` | `src/octop_memory/application/runtime.py:86` | `Bridge`（`src/octop_memory/adapters/bridge/handlers.py:38`）、MCP `_runtime`（`server/mcp.py:73`） | `pipeline/*`、`Memory` | [LLM 网关](downstream/openai-compat-llm.md)、[嵌入服务](downstream/embedding-providers.md) | [核心引擎](../architecture/core-engine.md) |
| `Bridge` | `src/octop_memory/adapters/bridge/handlers.py:38` | OpenClaw TS shell（stdio，行帧 `server.py:144`）、Hermes 进程内 | `MemoryRuntime`、`dashboard_data.build_dispatch`（`application/dashboard_data.py:1153`） | 同 Runtime 出向 | [接入层](../architecture/api-and-mcp-service.md) |
| `SpaceRegistry` | `src/octop_memory/server/registry.py:70` | `TokenAuthMiddleware`（`src/octop_memory/server/app.py:46`）、全部 MCP 工具 | 懒加载 `Memory`（`registry.py:50`） | 同 Runtime 出向 | [接入层](../architecture/api-and-mcp-service.md) |
| `OpenAICompatClient` | `src/octop_memory/ports/llm/openai_compat.py:51` | `_build_llm_client`（`src/octop_memory/application/runtime.py:938`） | 标准库 `urllib` | [LLM 网关 POST /chat/completions](downstream/openai-compat-llm.md) | [数据与适配层](../architecture/data-and-adapter.md) |
| `EmbeddingProvider` 实现 | `src/octop_memory/storage/vector/embeddings.py:50` / `:132` / `:195` | `Memory._index_atom_vector`（`src/octop_memory/core.py:1866`） | `VectorIndex` | [OpenAI / Ollama 嵌入端点](downstream/embedding-providers.md) | [数据与适配层](../architecture/data-and-adapter.md) |
| `VectorIndex` 实现 | `src/octop_memory/storage/vector/chroma.py:42` / `qdrant.py:47` | `Memory._index_atom_vector` / `_gather_vector_atoms`（`pipeline/recall/multi_source.py:401`） | 外部向量库客户端 | [ChromaDB / Qdrant](downstream/vector-index-backends.md) | [数据与适配层](../architecture/data-and-adapter.md) |
| CLI / 宿主插件 | `src/octop_memory/adapters/cli/__init__.py:52` | 终端用户 / 宿主 hook | `Memory` / `operations/*` / `build_app()` | 无独立出向 | [UI 与 CLI](../architecture/ui-and-cli.md) |

## 3. 外部下游依赖系统全量清单（Downstream Registry）

> **强制区分传输底座与业务封装层**：下表第三列是通用底座，第四列是组装业务字典的封装文件，二者均须登记；任何一篇 `downstream/*.md` 都展开了真实的请求字典 Key 与返回解包字段。

| 下游系统名 | 承担业务职责 | 协议与成功码判定 | 底层传输基类（`路径:行号`） | 本仓业务封装文件（组装参数层） | 封装方法数 | 超时 / 重试配置 | 出向字典契约专页 |
|---|---|---|---|---|---|---|---|
| OpenAI 兼容 LLM 网关 | 候选抽取、晋升歧义升级、页重生成、Episode/摘要补全 | `POST /chat/completions`，HTTP 2xx 且 `choices[0].message.content` 为 `str` | 标准库 `urllib`（`src/octop_memory/ports/llm/openai_compat.py:168-170`）；协议 `LLMClient`（`src/octop_memory/ports/llm/_protocol.py:50`） | `src/octop_memory/ports/llm/openai_compat.py:131-214` | 3（`call_llm` / `from_config` / `_parse_chat_completion`） | `timeout_seconds=60.0`，`max_retries=2`，重试 408/429/5xx | [openai-compat-llm.md](downstream/openai-compat-llm.md) |
| OpenAI 嵌入端点 | 把文本转为稠密向量 | `POST /embeddings`，解析 `data[0].embedding` | 标准库 `urllib`（`src/octop_memory/storage/vector/embeddings.py:119`） | `src/octop_memory/storage/vector/embeddings.py:107-121` | 2（`embed` / `vector_size`） | `timeout=10`，无重试 | [embedding-providers.md](downstream/embedding-providers.md) |
| Ollama 嵌入端点 | 本地离线嵌入 | `POST /api/embeddings`，解析顶层 `embedding` | 标准库 `urllib`（`embeddings.py:182`） | `src/octop_memory/storage/vector/embeddings.py:173-184` | 2 | `timeout=30`，无重试 | [embedding-providers.md](downstream/embedding-providers.md) |
| ChromaDB | 可选向量索引 | `collection.query` 返回 `ids[0]` | `chromadb.HttpClient` / `PersistentClient`（`src/octop_memory/storage/vector/chroma.py:71-76`） | `src/octop_memory/storage/vector/chroma.py:82-154` | 4（`ensure_collection/upsert/search/delete`） | `VECTOR_ERRORS`（`src/octop_memory/storage/driver_errors.py:53`）内降级空列表 | [vector-index-backends.md](downstream/vector-index-backends.md) |
| Qdrant | 可选向量索引 | `client.search` 返回 `hit.id` 列表 | `qdrant_client`（`src/octop_memory/storage/vector/qdrant.py:60`） | `src/octop_memory/storage/vector/qdrant.py:98-185` | 4 | `VECTOR_ERRORS` 内降级空列表 | [vector-index-backends.md](downstream/vector-index-backends.md) |
| SentenceTransformer（本地） | 全离线嵌入 | 进程内 `model.encode`，无网络 | 无 | `src/octop_memory/storage/vector/embeddings.py:249-252` | 2 | 无 | [embedding-providers.md](downstream/embedding-providers.md) |
| 宿主 Octop 复核端点（委托模式） | `OCTOP_CODEX_EXTRACTION=octop` 时的模型复核 | 外部黑盒，本仓仅记录 URL 与前置条件 | 由 harness 插件 TS 侧发起 | `plugins/harness/octopmemory_harness/installer.py:748` | 本仓内无服务实现 | 未配置即不启用 | [认知边界](../operations/boundary.md) |

## 4. 无外部网络依赖的边界声明

- 核心记忆读写路径（capture → FTS → atom → 组织树）可在零可选依赖、零模型下完整运行；LLM 不可用时 `NoopLLMClient`（`src/octop_memory/ports/llm/_protocol.py:95`）使抽取返回 `failure_reason`，不阻断其它路径。
- `octopmemory-bridge` 是同机 stdio 子进程（`src/octop_memory/adapters/bridge/__init__.py:1-27`），不监听 TCP，不属网络下游。
- 面板/管理 UI 属于仓外宿主（Octop / octop-harness），本仓只提供协议与运行时 API，不实现其服务端（见 [认知边界](../operations/boundary.md)）。

## 5. 共变耦合与修改清单（Co-Change Playbook）

1. 新增外部下游系统：先在 `src/octop_memory/storage/driver_errors.py:53` 评估可降级异常集合 → 在 `integrations/downstream/` 下新建对应下游的契约页并展开完整请求/返回字典键 → 在本页第 3 节登记 → 同步 [参数组装映射](topology-and-mapping.md) 与 `.wiki-meta.json` 的 `fileToDocs`。
2. 新增调用方：在第 2 节补「直接上游调用方」列 → 核对 [模块依赖矩阵](../architecture/module-dep-matrix.md) 的依赖边 → 跑 `pytest tests/test_architecture_boundaries.py`。
3. 改 `LLMClient` 协议：`src/octop_memory/ports/llm/_protocol.py:50` → `openai_compat.py:131` 与 `mock.py:74` → 全部 6 个调用点（见 [LLM 契约](downstream/openai-compat-llm.md) 第 2 节）→ `pytest tests/test_llm_client.py`。
4. 改可选依赖版本：`pyproject.toml:29-33` → 同步 `uv.lock` 与 [构建手册](../operations/dev-and-test.md)；不得把可选依赖提升为核心依赖而无说明理由。
5. 跨仓依赖：单仓模式，无需 `repo_deps`；三仓（Octop / octop-harness / octop-memory）的协作边界记录在 `docs/agent/PROJECT_MAP.md:150-219`，本页不虚构跨仓调用边。
