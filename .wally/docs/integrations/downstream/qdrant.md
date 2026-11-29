---
kind: downstream-contract
scope: qdrant
status: draft
origin: generated
source_paths: [src/octop_memory/storage/vector/qdrant.py, src/octop_memory/storage/vector/__init__.py, src/octop_memory/storage/vector/embeddings.py, src/octop_memory/core.py, src/octop_memory/pipeline/recall/multi_source.py, pyproject.toml]
symbols: [QdrantVectorIndex, VectorIndex, EmbeddingProvider, ensure_collection, upsert, search, delete, PointStruct, VectorParams, Filter, _index_atom_vector, _gather_vector_atoms, VECTOR_ERRORS]
upstream: [integrations/index.md, architecture/data-and-adapter.md]
downstream: []
---

# 下游出向接口契约：Qdrant 向量索引

`qdrant` 提供内存 / 本地持久 / 远程 HTTP-gRPC 三种模式的可选向量相似检索，只是关系后端之外的检索增强，不承载事实权威与事务。本仓业务封装文件是 `src/octop_memory/storage/vector/qdrant.py`，用 `qdrant_client` SDK 的 `create_collection` / `upsert` / `search` / `delete` 组装调用；成功判定为 SDK 调用不抛 `VECTOR_ERRORS`，`search` 返回 `hit.id` 列表。同协议另一实现见 [Chroma](chroma.md)，向量来源见 [Embedding 服务](embedding-provider.md)。

## 1. 封装定位与连接契约

| 契约项 | 精确值 / 规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| 本仓业务封装文件 | `src/octop_memory/storage/vector/qdrant.py` | SDK 对象构造与返回解包层 |
| 底层传输基类 | `VectorIndex` Protocol | `src/octop_memory/storage/vector/__init__.py:49` |
| 可选依赖 | `qdrant-client>=1.7`，未安装构造抛 `ImportError` | `pyproject.toml:32`、`src/octop_memory/storage/vector/qdrant.py:34-40`,`:69-73` |
| 连接模式 | `url` → `QdrantClient(url, api_key, prefer_grpc)`；`path` → `QdrantClient(path=expanduser(path))`；两者皆空 → `QdrantClient(":memory:")` | `src/octop_memory/storage/vector/qdrant.py:78-92` |
| 优先级 | `url` 优先于 `path`；都为空用内存模式（进程退出即丢数据） | `src/octop_memory/storage/vector/qdrant.py:78-92` |
| 公共集合信封 | `create_collection(collection_name=..., vectors_config=VectorParams(size=..., distance=Distance.COSINE))` | `src/octop_memory/storage/vector/qdrant.py:110-116` |
| 下游成功判定 | SDK 调用不抛异常；`search` 返回 `hit.id` 列表 | `src/octop_memory/storage/vector/qdrant.py:161-175` |
| 失败降级 | `VECTOR_ERRORS` 捕获后 `search` 返回 `[]`，`delete` 记 warning | `src/octop_memory/storage/vector/qdrant.py:170-173`,`:184-185` |
| 元数据过滤 | 仅 `str/int/float/bool` 值写入 `safe_payload` | `src/octop_memory/storage/vector/qdrant.py:127` |

## 2. 本仓上游调用方反查表（Who Calls This Wrapper）

| 本仓封装方法 | 上游调用模块与函数 | 所属业务流 / 接口 | 调用点锚点（`路径:行号`） |
|---|---|---|---|
| `ensure_collection(vector_size)` | 宿主注入后按 `EmbeddingProvider.vector_size` 初始化 | 装配期 | `src/octop_memory/storage/vector/embeddings.py:102-105` |
| `upsert(atom_id, embedding, payload)` | `Memory._index_atom_vector` | 事实写入后向量索引 | `src/octop_memory/core.py:1866-1905` |
| `search(embedding, limit, where)` | `_gather_vector_atoms` | `WF-02` 可选向量召回源 | `src/octop_memory/pipeline/recall/multi_source.py:401-454` |
| `delete(atom_id)` | `Memory._drop_atom_vector` | 事实作废 / GC | `src/octop_memory/core.py:1906-1914` |
| `VectorIndex` Protocol | `Memory.__init__` 注入校验 | 装配期 | `src/octop_memory/core.py:91-118` |

## 3. 封装方法总清单

| 序号 | 封装函数签名 | 下游目标命令字 / 方法 | 读写类型 | 幂等 / 重试 / 上限 | 定义锚点（`路径:行号`） |
|---|---|---|---|---|---|
| 1 | `ensure_collection(vector_size: int) -> None` | `get_collections` + `create_collection` | 写 | 幂等：已存在同名集合直接复用 | `src/octop_memory/storage/vector/qdrant.py:98-116` |
| 2 | `upsert(atom_id, embedding, payload) -> None` | `client.upsert` + `PointStruct` | 写 | 无自动重试 | `src/octop_memory/storage/vector/qdrant.py:118-137` |
| 3 | `search(embedding, *, limit=10, where=None) -> list[str]` | `client.search` + `Filter` | 读 | 默认 `limit=10`；异常降级 `[]` | `src/octop_memory/storage/vector/qdrant.py:139-175` |
| 4 | `delete(atom_id) -> None` | `client.delete` + `PointIdsList` | 写 | 异常记 warning 后返回 | `src/octop_memory/storage/vector/qdrant.py:177-185` |

## 4. 逐方法请求字典与响应解包契约（Full Dict Schemas）

### 4.1 `ensure_collection` → `create_collection`（`src/octop_memory/storage/vector/qdrant.py:98-116`）

#### A. 发往下游的组装字典表

```json
{
  "collection_name": "demo",
  "vectors_config": {"size": 1536, "distance": "Cosine"}
}
```

| 下游字典键路径 | 类型 | 必填条件 | 默认值 / 固定值 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|---|
| `collection_name` | `str` | 必填 | — | `self._collection_name` | `:111` |
| `vectors_config.size` | `int` | 必填 | — | `VectorParams(size=vector_size, ...)`，维度来自 EmbeddingProvider | `:112-115` |
| `vectors_config.distance` | enum | 必填 | `Distance.COSINE` | 常量字面量 | `:114` |
| 前置探测 | `list` | 必填 | — | `get_collections().collections` 取 `{c.name}` 集合判重 | `:106-109` |

### 4.2 `upsert` → `client.upsert`（`src/octop_memory/storage/vector/qdrant.py:118-137`）

#### A. 发往下游的组装字典表

```json
{
  "collection_name": "demo",
  "points": [
    {"id": "atom-123", "vector": [0.1, 0.2], "payload": {"entity_id": "proj-A"}}
  ]
}
```

| 下游字典键路径 | 类型 | 必填条件 | 默认值 / 固定值 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|---|
| `collection_name` | `str` | 必填 | — | `self._collection_name` | `:129` |
| `points` | `list[PointStruct]` | 必填 | 单元素列表 | 由 `PointStruct` 包装 | `:130-136` |
| `points[0].id` | `str` | 必填 | — | `atom_id` 原值（注释说明已是 UUID 格式） | `:132` |
| `points[0].vector` | `list[float]` | 必填 | — | `embedding` 原值 | `:133` |
| `points[0].payload` | `dict` | 必填 | — | `safe_payload`，由 `payload` 过滤 `str/int/float/bool` 后得到 | `:127`,`:134` |

#### B. 返回字典与解包规则表

| 下游返回键路径 | 类型 | 本仓提取、判空兜底与转换规则 | 解包行号 |
|---|---|---|---|
| （无返回值） | `None` | `upsert` 不读取返回，方法返回 `None` | `:118-137` |

### 4.3 `search` → `client.search`（`src/octop_memory/storage/vector/qdrant.py:139-175`）

#### A. 发往下游的组装字典表

```json
{
  "collection_name": "demo",
  "query_vector": [0.1, 0.2],
  "limit": 5,
  "query_filter": {"must": [{"key": "entity_id", "match": {"value": "proj-A"}}]},
  "with_payload": false,
  "with_vectors": false
}
```

| 下游字典键路径 | 类型 | 必填条件 | 默认值 / 固定值 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|---|
| `collection_name` | `str` | 必填 | — | `self._collection_name` | `:163` |
| `query_vector` | `list[float]` | 必填 | — | `embedding` 原值 | `:164` |
| `limit` | `int` | 必填 | `10` | `limit` 参数 | `:165` |
| `query_filter` | `Filter|None` | `if where:` 且条件非空才传 | `None` | `Filter(must=[FieldCondition(key=k, match=MatchValue(value=v)) ...])`，仅标量值 | `:147-159`,`:166` |
| `with_payload` | `bool` | 必填 | `False` | 常量字面量，只要 id | `:167` |
| `with_vectors` | `bool` | 必填 | `False` | 常量字面量 | `:168` |

#### B. 下游返回字典与解包规则表

| 下游返回键路径 | 类型 | 本仓提取、判空兜底与转换规则 | 解包行号 |
|---|---|---|---|
| `results[i].id` | `str|int` | `[str(hit.id) for hit in results]`，统一转字符串 | `:175` |
| （异常路径） | — | `VECTOR_ERRORS` 捕获后返回 `[]` | `:170-173` |

#### C. 下游错误码拦截与翻译

| 下游错误码 / 条件 | 下游语义 | 本仓转换后的异常 / 降级返回值 | 代码行号 |
|---|---|---|---|
| 集合为空 / 客户端失败 | 无可检索数据 | `search` 捕获 `VECTOR_ERRORS` 后记 warning 并返回 `[]` | `:170-173` |
| `delete` 抛 `VECTOR_ERRORS` | 删除失败 | 记 warning 后静默返回 | `:184-185` |
| 未安装 `qdrant-client` | 可选依赖缺失 | 构造期抛 `ImportError` 并提示 `[qdrant]` extra | `:69-73` |
| `where` 含非标量值 | 过滤条件不合法 | 该条件被跳过；全部非标量时 `query_filter` 保持 `None` | `:150-159` |

## 5. 共变耦合与修改清单（Co-Change Playbook）

- **给该下游方法新增入参键**：改 `src/octop_memory/storage/vector/qdrant.py:128-169` 的调用参数 → 核对第 2 节 `Memory._index_atom_vector` 与 `_gather_vector_atoms` → 同步 [Chroma](chroma.md) 保持 `VectorIndex` Protocol 四个方法签名一致 → 更新 [参数组装与字段映射矩阵](../topology-and-mapping.md) 场景 C。
- **修改过滤条件构造**：`FieldCondition` + `MatchValue` 只支持标量（`src/octop_memory/storage/vector/qdrant.py:150-157`），新增嵌套过滤需同步 `ChromaVectorIndex.search` 的 `where` 透传语义，否则两个后端召回结果分歧。
- **特殊协议陷阱**：`url` 与 `path` 同时给出时 `url` 优先（`src/octop_memory/storage/vector/qdrant.py:78-89`）；内存模式数据随进程退出消失；`hit.id` 必须 `str()` 归一，与 Chroma 直接返回 `str` 不同；真实 Qdrant 集成目前仅 fake/mock 验证（`README.md:111`）。
- **诚实边界**：Qdrant Cloud 的认证、限流与 gRPC 行为不在本仓内，见 [认知边界声明](../../operations/boundary.md)；`VECTOR_ERRORS` 完整元组见 [错误码字典](../../contracts/error-codes.md)。
