---
kind: integration
scope: integrations-overview
status: draft
origin: generated
source_paths: [src/octop_memory/ports/llm/openai_compat.py, src/octop_memory/storage/vector/embeddings.py, src/octop_memory/storage/backends/postgres.py, src/octop_memory/storage/vector/chroma.py, src/octop_memory/storage/vector/qdrant.py, src/octop_memory/adapters/bridge/server.py, src/octop_memory/application/runtime.py, src/octop_memory/storage/driver_errors.py, src/octop_memory/server/app.py]
symbols: [OpenAICompatClient, OpenAIEmbeddingProvider, OllamaEmbeddingProvider, PostgresMemoryBackend, ChromaVectorIndex, QdrantVectorIndex, Bridge, MemoryRuntime, VECTOR_ERRORS, TokenAuthMiddleware]
upstream: [INDEX.md, overview/system-architecture.md]
downstream: [integrations/topology-and-mapping.md]
---

# 上下游集成与调用拓扑总览

本页汇总本仓全部组件「上游被谁调 ↔ 下游调了谁」的双向拓扑，并完整登记 6 类外部下游依赖系统的业务封装入口。**强制区分传输底座与业务封装层**：`LLMClient` / `VectorIndex` / `MemoryBackend` Protocol 是底座，真正组装请求字典与解包返回字段的是 `ports/llm/openai_compat.py`、`storage/vector/embeddings.py`、两个向量索引实现与 `storage/backends/postgres.py`；仅登记底座而漏掉这些封装会触发 G2 的「三明治夹心盲区」判定。逐系统字典契约见 [参数组装与字段映射矩阵](topology-and-mapping.md) 与下方各 `downstream/*.md`。

## 1. 上下游调用拓扑图（Inbound ↔ Internal ↔ Outbound）

```mermaid
graph LR
    subgraph inbound ["上游触发源"]
        IN1["Python 宿主 / MCP 客户端"]
        IN2["CLI / 宿主定时 tick"]
    end
    subgraph internal ["本仓编排与业务封装层"]
        BIZ["MemoryRuntime 编排"]
        WRAP["业务封装：LLM / Embedding / 向量 / SQL"]
        BASE["传输底座：LLMClient / VectorIndex / MemoryBackend"]
    end
    subgraph outbound ["外部下游系统"]
        D1["OpenAI 兼容 LLM 网关"]
        D2["Embedding 服务"]
        D3["PostgreSQL"]
        D4["Chroma / Qdrant"]
        D5["宿主 stdio / 编辑器进程"]
    end
    IN1 --> BIZ
    IN2 --> BIZ
    BIZ --> WRAP --> BASE
    BASE --> D1 & D2 & D3 & D4
    BIZ --> D5
```

## 2. 仓内组件「上游有谁 ↔ 下游调谁」双向速查表

| 本仓组件 / 模块 | 源码路径 | 直接上游调用方（符号 + `路径:行号`） | 调用的仓内下游模块 | 调用的外部下游封装 | 组件架构页 |
|---|---|---|---|---|---|
| `MemoryService` | `src/octop_memory/service.py` | Python 宿主、`memory_save` (`src/octop_memory/server/mcp.py:143`) | `MemoryRuntime`、`pipeline/recall/`、`core.py` | [LLM 网关](downstream/llm-gateway.md) | [`architecture/core-engine.md`](../architecture/core-engine.md) |
| `MemoryRuntime` | `src/octop_memory/application/runtime.py` | `Bridge.handle` (`src/octop_memory/adapters/bridge/handlers.py:65`)、`build_mcp` (`src/octop_memory/server/mcp.py:73`) | `pipeline/extractor|promotion|episode`、`core.py` | [LLM 网关](downstream/llm-gateway.md)、[Embedding 服务](downstream/embedding-provider.md) | [`architecture/core-engine.md`](../architecture/core-engine.md) |
| `Memory` | `src/octop_memory/core.py` | 全部适配器与管线 | `storage/backends/`、可选 `vector_index` | [PostgreSQL](downstream/postgresql.md)、[Chroma](downstream/chroma.md)、[Qdrant](downstream/qdrant.md) | [`architecture/core-engine.md`](../architecture/core-engine.md) |
| `server/` HTTP MCP | `src/octop_memory/server/mcp.py` | MCP 客户端 / Octop 面板 | `SpaceRegistry`、`MemoryRuntime` | [PostgreSQL](downstream/postgresql.md)（space 后端为 PG 时） | [`architecture/api-service.md`](../architecture/api-service.md) |
| `adapters/bridge/` | `src/octop_memory/adapters/bridge/server.py` | OpenClaw TS 外壳子进程 | `Bridge` → `MemoryRuntime` | [宿主进程](downstream/host-processes.md) | [`architecture/ui-and-cli.md`](../architecture/ui-and-cli.md) |
| `operations/migration/portable/` | `src/octop_memory/operations/migration/portable/` | CLI `portable` 组 | `Memory`、宿主配置文件 | [宿主进程](downstream/host-processes.md) | [`architecture/data-and-adapter.md`](../architecture/data-and-adapter.md) |

## 3. 外部下游依赖系统全量清单（Downstream Registry）

> 强制区分传输底座与业务封装层：严禁只登记 `BaseAdapter`/Protocol 而漏掉组装业务字典的封装模块。6 个下游各有一篇独立契约页，且都展开了真实请求组装字典 Key 与返回解包字段。

| 下游系统名 | 承担业务职责 | 协议与成功码判定 | 底层传输基类（`路径:行号`） | 本仓业务封装文件（组装参数层） | 封装方法数 | 超时 / 重试配置 | 出向字典契约专页 |
|---|---|---|---|---|---|---|---|
| `llm-gateway` | 候选抽取、晋升升级、页面再生成的 chat-completions | `POST {base_url}/chat/completions` JSON，`payload["choices"][0]["message"]["content"]` | `LLMClient` (`src/octop_memory/ports/llm/_protocol.py:34-84`) | `src/octop_memory/ports/llm/openai_compat.py` | 2（`from_config`、`call_llm`）+ 1 解析 | 60s，2 次重试，指数退避 | [`downstream/llm-gateway.md`](downstream/llm-gateway.md) |
| `embedding-provider` | 把文本转为向量，供可选向量召回 | `POST /embeddings` 或 `/api/embeddings`，取 `data[0]["embedding"]` / `data["embedding"]` | `EmbeddingProvider` (`src/octop_memory/storage/vector/__init__.py:30`) | `src/octop_memory/storage/vector/embeddings.py` | 3 个 Provider × `embed` | OpenAI 10s / Ollama 30s / 本地推理 | [`downstream/embedding-provider.md`](downstream/embedding-provider.md) |
| `postgresql` | 服务器部署的关系存储后端 | psycopg3 游标执行参数化 SQL，无 HTTP 成功码 | `MemoryBackend` (`src/octop_memory/storage/backends/__init__.py:99`) | `src/octop_memory/storage/backends/postgres.py`、`postgres_pool.py` | `PostgresMemoryBackend` 全量 CRUD + 池 | 业务池 8 / 维护池 4，64 排队，30s checkout | [`downstream/postgresql.md`](downstream/postgresql.md) |
| `chroma` | 本地/HTTP 向量相似检索 | `collection.query(...)` 返回 `ids` 列表 | `VectorIndex` (`src/octop_memory/storage/vector/__init__.py:49`) | `src/octop_memory/storage/vector/chroma.py` | 4（`ensure_collection`/`upsert`/`search`/`delete`） | 无显式超时，`VECTOR_ERRORS` 降级 `[]` | [`downstream/chroma.md`](downstream/chroma.md) |
| `qdrant` | 内存/本地/远程向量相似检索 | `client.search(...)` 返回 `hit.id` 列表 | `VectorIndex` (`src/octop_memory/storage/vector/__init__.py:49`) | `src/octop_memory/storage/vector/qdrant.py` | 4 | 无显式超时，`VECTOR_ERRORS` 降级 `[]` | [`downstream/qdrant.md`](downstream/qdrant.md) |
| `host-processes` | stdio JSON-RPC 帧、外部编辑器子进程、宿主 CLI 配置 | 逐行 JSON / `subprocess.run` 返回码 / `--probe` 退出码 | 无统一基类 | `src/octop_memory/adapters/bridge/server.py`、`src/octop_memory/adapters/cli/page_cmd.py` | 帧循环 + 编辑器 + `--probe` | 桥轮询 30s，编辑器无超时 | [`downstream/host-processes.md`](downstream/host-processes.md) |

## 4. 凭据与边界安全规则

- 所有外部地址与凭据走配置项，禁止硬编码内部域名：LLM `endpoint`/`api_key_env`（`src/octop_memory/ports/llm/openai_compat.py:103-129`）、PG `dsn`（`src/octop_memory/adapters/bridge/server.py:251-257`）、Embedding `base_url`（`src/octop_memory/storage/vector/embeddings.py:88-91`）。
- 密钥不明文落 argv：`--config-json` 只传 `api_key_env` 名，实际值由宿主进程环境变量继承（`src/octop_memory/ports/llm/openai_compat.py:39-46`）；PG DSN 同理只从 `--dsn-env` 指向的环境变量读取（`src/octop_memory/adapters/bridge/server.py:85-93`）。
- 未配置下游时的降级：无 LLM → `NoopLLMClient` 抛 `LLMClientError` 并被抽取器收敛为 `failure_reason`（`src/octop_memory/ports/llm/_protocol.py:95-114`）；向量库失败 → `VECTOR_ERRORS` 返回空列表（`src/octop_memory/storage/driver_errors.py:53-64`）；无 PG → 默认 SQLite 后端。
- 入向鉴权：`TokenAuthMiddleware` 把 Bearer 解析成 space 上下文（`src/octop_memory/server/app.py:36-73`），逐接口 scope 见 [MCP 与 RPC 契约](../contracts/api/mcp-and-rpc.md)。

## 5. 共变耦合与修改清单（Co-Change Playbook）

1. 新增外部下游系统：先在本页第 3 节登记，再创建 `integrations/downstream/{target}.md` 并展开完整请求/返回字典键，最后补 [参数组装与字段映射矩阵](topology-and-mapping.md) 的扇出顺序表；只写 Protocol 不写字典层会被判 G2 FAIL。
2. 修改任一封装的请求字典：按对应 `downstream/*.md` 第 2 节「上游调用方反查表」逐一核对调用点，更新 [错误码字典](../contracts/error-codes.md) 的下游翻译矩阵与 Mock 夹具，跑对应 `tests/test_llm_openai_compat.py` / `tests/test_backend_parity.py`。
3. 调整凭据读取方式：同步 [配置项全集](../contracts/configuration.md) 的凭据表与 [认知边界声明](../operations/boundary.md) 的黑盒清单，确认无密钥进入 argv、日志或文档。
4. 变更拓扑边：复核 [模块依赖矩阵](../architecture/module-dep-matrix.md) 第 2 节与 [主干调用链全景](../overview/callchain-panorama.md) 的桥接表，确保 `repoDeps` 与静态跳转记录同步。
