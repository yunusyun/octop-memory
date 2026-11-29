---
kind: downstream-contract
scope: chroma
status: draft
origin: generated
source_paths: [src/octop_memory/storage/vector/chroma.py, src/octop_memory/storage/vector/__init__.py, src/octop_memory/storage/vector/embeddings.py, src/octop_memory/core.py, src/octop_memory/pipeline/recall/multi_source.py, src/octop_memory/storage/driver_errors.py, pyproject.toml]
symbols: [ChromaVectorIndex, VectorIndex, EmbeddingProvider, ensure_collection, upsert, search, delete, _index_atom_vector, _gather_vector_atoms, VECTOR_ERRORS]
upstream: [integrations/index.md, architecture/data-and-adapter.md]
downstream: []
---

# 下游出向接口契约：ChromaDB 向量索引

`chroma` 提供可选的本地/HTTP 向量相似检索，是 SQLite/PostgreSQL 关系后端之外的**检索增强**，不是关系数据的替代或事务来源。本仓业务封装文件是 `src/octop_memory/storage/vector/chroma.py`，用 `chromadb` SDK 的 `get_or_create_collection` / `upsert` / `query` / `delete` 四个方法组装下游调用；成功判定为 SDK 调用不抛 `VECTOR_ERRORS`，查询返回 `result["ids"][0]` 列表。向量来源见 [Embedding 服务](embedding-provider.md)，同协议另一实现见 [Qdrant](qdrant.md)。

## 1. 封装定位与连接契约

| 契约项 | 精确值 / 规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| 本仓业务封装文件 | `src/octop_memory/storage/vector/chroma.py` | SDK 调用字典组装与返回解包层 |
| 底层传输基类 | `VectorIndex` Protocol | `src/octop_memory/storage/vector/__init__.py:49` |
| 可选依赖 | `chromadb>=0.4`，未安装构造抛 `ImportError` | `pyproject.toml:31`、`src/octop_memory/storage/vector/chroma.py:30-35`,`:61-64` |
| 连接模式与端点 | 本地持久 `PersistentClient(path=expanduser(persist_directory))`；HTTP 模式 `HttpClient(host=host, port=port)`，默认端口 8000 | `src/octop_memory/storage/vector/chroma.py:53-76` |
| 默认持久化目录 | `~/.octop-memory/chroma` | `src/octop_memory/storage/vector/chroma.py:57` |
| 公共集合信封 | `get_or_create_collection(name=..., metadata={"hnsw:space":"cosine","vector_size":...}, embedding_function=None)` | `src/octop_memory/storage/vector/chroma.py:90-97` |
| 下游成功判定 | SDK 调用不抛异常；`query` 返回 `ids` 列表 | `src/octop_memory/storage/vector/chroma.py:137-145` |
| 失败降级 | `VECTOR_ERRORS` 捕获后 `query` 返回 `[]`，`delete` 记 warning 后返回 | `src/octop_memory/storage/vector/chroma.py:139-142`,`:151-154` |
| 元数据过滤 | 仅 `str/int/float/bool` 值写入 `safe_meta`，其他类型丢弃 | `src/octop_memory/storage/vector/chroma.py:109-110` |

## 2. 本仓上游调用方反查表（Who Calls This Wrapper）

| 本仓封装方法 | 上游调用模块与函数 | 所属业务流 / 接口 | 调用点锚点（`路径:行号`） |
|---|---|---|---|
| `ensure_collection(vector_size)` | 宿主显式注入后初始化；维度来自 `EmbeddingProvider.vector_size` | 装配期 | `src/octop_memory/storage/vector/embeddings.py:102-105` |
| `upsert(atom_id, embedding, payload)` | `Memory._index_atom_vector` | 事实写入后向量索引 | `src/octop_memory/core.py:1866-1905` |
| `search(embedding, limit, where)` | `_gather_vector_atoms` | `WF-02` 可选向量召回源 | `src/octop_memory/pipeline/recall/multi_source.py:401-454` |
| `delete(atom_id)` | `Memory._drop_atom_vector` | 事实作废 / GC | `src/octop_memory/core.py:1906-1914` |
| `VectorIndex` Protocol | `Memory.__init__` 注入校验 | 装配期 | `src/octop_memory/core.py:91-118` |

## 3. 封装方法总清单

| 序号 | 封装函数签名 | 下游目标命令字 / 方法 | 读写类型 | 幂等 / 重试 / 上限 | 定义锚点（`路径:行号`） |
|---|---|---|---|---|---|
| 1 | `ensure_collection(vector_size: int) -> None` | `get_or_create_collection` | 写 | 幂等，重复调用不清空数据 | `src/octop_memory/storage/vector/chroma.py:82-97` |
| 2 | `upsert(atom_id, embedding, payload) -> None` | `collection.upsert` | 写 | 无自动重试；未初始化抛 `RuntimeError` | `src/octop_memory/storage/vector/chroma.py:99-116` |
| 3 | `search(embedding, *, limit=10, where=None) -> list[str]` | `collection.query` | 读 | 默认 `limit=10`；异常降级 `[]` | `src/octop_memory/storage/vector/chroma.py:118-145` |
| 4 | `delete(atom_id) -> None` | `collection.delete` | 写 | 未初始化直接返回；异常记 warning | `src/octop_memory/storage/vector/chroma.py:147-154` |

## 4. 逐方法请求字典与响应解包契约（Full Dict Schemas）

### 4.1 `ensure_collection` → `get_or_create_collection`（`src/octop_memory/storage/vector/chroma.py:82-97`）

#### A. 发往下游的组装字典表

```json
{
  "name": "demo",
  "metadata": {"hnsw:space": "cosine", "vector_size": 1536},
  "embedding_function": null
}
```

| 下游字典键路径 | 类型 | 必填条件 | 默认值 / 固定值 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|---|
| `name` | `str` | 必填 | — | `self._collection_name` | `:91` |
| `metadata.hnsw:space` | `str` | 必填 | `"cosine"` | 常量字面量，适合文本嵌入 | `:93` |
| `metadata.vector_size` | `int` | 必填 | — | `vector_size` 参数，来自 EmbeddingProvider 维度表 | `:94` |
| `embedding_function` | `None` | 必填 | `None` | 显式关闭内置嵌入，由本仓自管向量 | `:96` |

### 4.2 `upsert` → `collection.upsert`（`src/octop_memory/storage/vector/chroma.py:99-116`）

#### A. 发往下游的组装字典表

```json
{
  "ids": ["atom-123"],
  "embeddings": [[0.1, 0.2]],
  "metadatas": [{"entity_id": "proj-A", "importance": "high"}]
}
```

| 下游字典键路径 | 类型 | 必填条件 | 默认值 / 固定值 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|---|
| `ids` | `list[str]` | 必填 | — | `[atom_id]` 单元素列表 | `:113` |
| `embeddings` | `list[list[float]]` | 必填 | — | `[embedding]` 包一层 | `:114` |
| `metadatas` | `list[dict]` | 必填 | — | `[safe_meta]`，由 `payload` 过滤 `str/int/float/bool` 后得到 | `:110`,`:115` |

#### B. 返回字典与解包规则表

| 下游返回键路径 | 类型 | 本仓提取、判空兜底与转换规则 | 解包行号 |
|---|---|---|---|
| （无返回值） | `None` | `upsert` 不读取返回，方法返回 `None` | `:99-116` |

### 4.3 `search` → `collection.query`（`src/octop_memory/storage/vector/chroma.py:118-145`）

#### A. 发往下游的组装字典表

```json
{
  "query_embeddings": [[0.1, 0.2]],
  "n_results": 5,
  "include": [],
  "where": {"entity_id": "proj-A"}
}
```

| 下游字典键路径 | 类型 | 必填条件 | 默认值 / 固定值 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|---|
| `query_embeddings` | `list[list[float]]` | 必填 | — | `[embedding]` 包一层 | `:130` |
| `n_results` | `int` | 必填 | `10` | `limit` 参数 | `:131` |
| `include` | `list` | 必填 | `[]` | 常量空列表，只要 ids | `:132` |
| `where` | `dict` | `if where:` 才写入 | 不传该键 | `where` 参数原值透传 | `:134-135` |

#### B. 下游返回字典与解包规则表

| 下游返回键路径 | 类型 | 本仓提取、判空兜底与转换规则 | 解包行号 |
|---|---|---|---|
| `ids` | `list[list[str]]` | `result.get("ids", [[]])[0]`，缺失兜底空列表 | `:144` |
| `ids[0]` | `list[str]` | `list(ids)` 按相似度降序返回 atom_id 列表 | `:145` |

#### C. 下游错误码拦截与翻译

| 下游错误码 / 条件 | 下游语义 | 本仓转换后的异常 / 降级返回值 | 代码行号 |
|---|---|---|---|
| 集合为空 / SDK 抛 `VECTOR_ERRORS` | 无可检索数据 | `query` 捕获后记 warning 并返回 `[]` | `:137-142` |
| `delete` 抛 `VECTOR_ERRORS` | 删除失败 | 记 warning 后静默返回 | `:151-154` |
| 未调 `ensure_collection` | 集合句柄为 `None` | `upsert`/`search` 抛 `RuntimeError("Call ensure_collection() first...")` | `:106-107`,`:126-127` |
| 未安装 `chromadb` | 可选依赖缺失 | 构造期抛 `ImportError` 并提示 `[chroma]` extra | `:61-64` |

## 5. 共变耦合与修改清单（Co-Change Playbook）

- **给该下游方法新增入参键**：改 `src/octop_memory/storage/vector/chroma.py:112-135` 的 kwargs 字典 → 核对第 2 节 `Memory._index_atom_vector` 与 `_gather_vector_atoms` 调用点 → 同步 [Qdrant](qdrant.md) 保持 `VectorIndex` Protocol 一致 → 更新 [参数组装与字段映射矩阵](../topology-and-mapping.md) 场景 C。
- **修改元数据过滤规则**：`safe_meta` 只接受 `str/int/float/bool`（`src/octop_memory/storage/vector/chroma.py:110`），新增嵌套 dict/list 字段会被静默丢弃；需联动事实写入端 `src/octop_memory/core.py:1866-1905` 的 payload 组装。
- **特殊协议陷阱**：`include=[]` 表示只要 ids，若下游版本要求显式 `include=["metadatas"]` 才能取元数据，本仓不会读；空集合 `query` 会抛异常，靠 `VECTOR_ERRORS` 降级（`src/octop_memory/storage/driver_errors.py:53-64`）；真实 Chroma 集成目前仅 fake/mock 验证（`README.md:111`）。
- **诚实边界**：ChromaDB 服务端内部实现、HTTP 模式的限流与认证不在本仓内，见 [认知边界声明](../../operations/boundary.md)；下游错误翻译全表见 [错误码字典](../../contracts/error-codes.md)。
