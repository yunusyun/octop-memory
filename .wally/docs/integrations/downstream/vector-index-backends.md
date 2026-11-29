---
kind: downstream-contract
scope: vector-index-backends
status: draft
origin: generated
source_paths: [src/octop_memory/storage/vector/chroma.py, src/octop_memory/storage/vector/qdrant.py, src/octop_memory/storage/vector/__init__.py, src/octop_memory/storage/driver_errors.py, src/octop_memory/core.py, src/octop_memory/pipeline/recall/multi_source.py, pyproject.toml, README.md]
symbols: [VectorIndex, ChromaVectorIndex, QdrantVectorIndex, ensure_collection, upsert, search, delete, VECTOR_ERRORS, _index_atom_vector, _gather_vector_atoms]
upstream: [integrations/index.md, integrations/topology-and-mapping.md]
downstream: [integrations/downstream/embedding-providers.md]
---

# 下游出向接口契约：ChromaDB / Qdrant 向量索引

`VectorIndex`（`src/octop_memory/storage/vector/__init__.py:49`）是可选检索增强的出向面，本仓提供 ChromaDB 与 Qdrant 两个实现。二者把 `AtomCard` 的嵌入向量与受限元数据写入外部向量库，并在召回时以向量相似度补充 atom 命中。远端服务端实现不在本仓内（[认知边界](../../operations/boundary.md)）；本页逐一展开两库真实的调用字典键与返回解包字段。**诚实边界**：真实 Chroma/Qdrant 线上集成仍用 mock/fake 验证，向量检索默认不启用（`README.md:111`）。

## 1. 封装定位与连接契约

| 契约项 | 精确值 / 规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| 本仓业务封装文件 | `chroma.py`（ChromaDB）、`qdrant.py`（Qdrant） | 参数字典组装与返回解包层 |
| 抽象接口 | `VectorIndex.ensure_collection / upsert / search / delete` | `src/octop_memory/storage/vector/__init__.py:49` / `:61` / `:65` / `:80` / `:99` |
| 注入位置 | `Memory(..., vector_index=...)` | `src/octop_memory/core.py:97` / `:110` |
| 写入调用 | `_index_atom_vector`（事实写入）、`_drop_atom_vector`（删除） | `src/octop_memory/core.py:1866` / `:1906` |
| 召回消费 | `_gather_vector_atoms` 把命中 id 汇入多源候选 | `src/octop_memory/pipeline/recall/multi_source.py:401` |
| 可选依赖 | `[chroma]`=`chromadb>=0.4`、`[qdrant]`=`qdrant-client>=1.7` | `pyproject.toml:29-33` |
| 连接模式（Chroma） | `host` 非空走 `chromadb.HttpClient(host, port=8000)`；否则 `PersistentClient(path=~/.octop-memory/chroma)` | `src/octop_memory/storage/vector/chroma.py:69-76` |
| 连接模式（Qdrant） | 由构造参数 `url`/`api_key` 建立 `QdrantClient`；默认配置占位 `http://localhost:6333` | `src/octop_memory/storage/vector/qdrant.py:60` / `src/octop_memory/_config_io.py:56-58` |
| 可降级异常集合 | `VECTOR_ERRORS`（含 `DRIVER_ERRORS`、值错误、JSON 错误及可选客户端异常） | `src/octop_memory/storage/driver_errors.py:53-64` |
| 依赖缺失行为 | 构造时抛 `ImportError` 提示安装对应 extra | `src/octop_memory/storage/vector/chroma.py:61-64` |

## 2. 本仓上游调用方反查表（Who Calls This Wrapper）

| 本仓封装方法 | 上游调用模块与函数 | 所属业务流 | 调用点锚点（`路径:行号`） |
|---|---|---|---|
| `VectorIndex.upsert(atom_id, embedding, payload)` | `Memory._index_atom_vector` | 事实写入 / 更正 / 替换 | `src/octop_memory/core.py:1866` |
| `VectorIndex.delete(atom_id)` | `Memory._drop_atom_vector` | 删除原子 | `src/octop_memory/core.py:1906` |
| `VectorIndex.search(embedding, limit, where)` | `_gather_vector_atoms` | [召回流程](../../business/wf-recall.md) 可选向量 atom 命中 | `src/octop_memory/pipeline/recall/multi_source.py:401` |
| `VectorIndex.ensure_collection(vector_size)` | 宿主初始化（配合 `EmbeddingProvider.vector_size`） | 启动装配 | `src/octop_memory/storage/vector/__init__.py:61` |

## 3. 封装方法总清单

| 序号 | 封装函数签名 | 下游目标 | 读写类型 | 幂等 / 降级 | 定义锚点（`路径:行号`） |
|---|---|---|---|---|---|
| 1 | `ChromaVectorIndex.ensure_collection(vector_size)` | `get_or_create_collection` | 写元数据 | 幂等，重复调用不清数据 | `src/octop_memory/storage/vector/chroma.py:82-97` |
| 2 | `ChromaVectorIndex.upsert(atom_id, embedding, payload)` | `collection.upsert` | 写 | 同 id 覆盖 | `:99-116` |
| 3 | `ChromaVectorIndex.search(embedding, *, limit=10, where=None)` | `collection.query` | 读 | `VECTOR_ERRORS` 时返回 `[]` | `:118-145` |
| 4 | `ChromaVectorIndex.delete(atom_id)` | `collection.delete` | 写 | 异常仅记 warning | `:147-154` |
| 5 | `QdrantVectorIndex.ensure_collection(vector_size)` | `create_collection` | 写 | 已存在同维集合则复用 | `src/octop_memory/storage/vector/qdrant.py:98-116` |
| 6 | `QdrantVectorIndex.upsert(atom_id, embedding, payload)` | `client.upsert` | 写 | 同 id 覆盖 | `:118-137` |
| 7 | `QdrantVectorIndex.search(embedding, *, limit=10, where=None)` | `client.search` | 读 | `VECTOR_ERRORS` 时返回 `[]` | `:139-175` |
| 8 | `QdrantVectorIndex.delete(atom_id)` | `client.delete` | 写 | 异常仅记 warning | `:177-185` |

## 4. 逐库请求字典与响应解包契约（Full Dict Schemas）

### 4.1 ChromaDB（`src/octop_memory/storage/vector/chroma.py:82-154`）

#### A. `ensure_collection` 发往下游的参数字典

| 参数键 | 类型 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|
| `name` | `str` | `self._collection_name`（构造参数，建议与 namespace 一致） | `:90-91` |
| `metadata["hnsw:space"]` | `str` | 固定 `"cosine"` | `:93` |
| `metadata["vector_size"]` | `int` | 直接取 `ensure_collection(vector_size)` 入参 | `:94` |
| `embedding_function` | `None` | 固定 `None`，声明由本仓自行管理向量 | `:96` |

#### B. `upsert` 发往下游的参数字典

| 参数键 | 类型 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|
| `ids` | `list[str]` | `[atom_id]` 单元素列表 | `:113` |
| `embeddings` | `list[list[float]]` | `[embedding]` 单元素列表 | `:114` |
| `metadatas` | `list[dict]` | `[safe_meta]`；`safe_meta` 由 `payload` 过滤，仅保留 `str/int/float/bool` 值（`:110`），其余类型静默丢弃 | `:115` / `:110` |

#### C. `search` 发往下游的参数字典与返回解包

```json
{"query_embeddings": [embedding], "n_results": 10, "include": [], "where": {"namespace": "demo"}}
```

| 参数键 | 类型 | 必填条件 | 默认值 / 固定值 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|---|
| `query_embeddings` | `list[list[float]]` | 必填 | — | `[embedding]` | `:130` |
| `n_results` | `int` | 必填 | `limit=10` | 直接取 `limit` | `:131` |
| `include` | `list` | 必填 | 固定 `[]`（只要 id） | 常量，避免回传文档/向量/距离 | `:132` |
| `where` | `dict` | `where` 非空才写入 | 不传该键 | 原样透传（`:134-135`） | `:135` |

| 下游返回键路径 | 本仓提取规则 | 解包行号 |
|---|---|---|
| `result["ids"]` | `result.get("ids", [[]])[0]` 取首批 id，再 `list(...)`；空集合或 `VECTOR_ERRORS` 返回 `[]` | `:139-145` |

#### D. `delete` 参数字典

| 参数键 | 值 | 行号 |
|---|---|---|
| `ids` | `[atom_id]` | `:152` |

### 4.2 Qdrant（`src/octop_memory/storage/vector/qdrant.py:98-185`）

#### A. `ensure_collection` 发往下游的参数字典

| 参数键 | 类型 | 值来源 | 组装行号 |
|---|---|---|---|
| `collection_name` | `str` | `self._collection_name` | `:111` |
| `vectors_config.size` | `int` | `vector_size` 入参 | `:113` |
| `vectors_config.distance` | `enum` | `qmodels.Distance.COSINE` 固定 | `:114` |

#### B. `upsert` 发往下游的参数字典

| 参数键 | 类型 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|
| `collection_name` | `str` | `self._collection_name` | `:129` |
| `points[0].id` | `str` | `atom_id`（本仓已是 UUID 格式，直接使用） | `:132` |
| `points[0].vector` | `list[float]` | `embedding` 原样 | `:133` |
| `points[0].payload` | `dict` | `safe_payload`，仅保留 `str/int/float/bool` 值（`:127`） | `:134` / `:127` |

#### C. `search` 发往下游的参数字典与返回解包

| 参数键 | 类型 | 必填条件 | 默认值 / 固定值 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|---|
| `collection_name` | `str` | 必填 | — | `self._collection_name` | `:163` |
| `query_vector` | `list[float]` | 必填 | — | `embedding` 原样 | `:164` |
| `limit` | `int` | 必填 | `10` | 直接取 `limit` | `:165` |
| `query_filter` | `Filter \| None` | `where` 非空且可转条件才写入 | `None` | `{k:v}` → `FieldCondition(key=k, match=MatchValue(value=v))`（`:150-157`）→ `Filter(must=conditions)`（`:159`） | `:166` / `:147-159` |
| `with_payload` | `bool` | 必填 | 固定 `False` | 常量 | `:167` |
| `with_vectors` | `bool` | 必填 | 固定 `False` | 常量 | `:168` |

| 下游返回键路径 | 本仓提取规则 | 解包行号 |
|---|---|---|
| `results[].id` | `[str(hit.id) for hit in results]`；`VECTOR_ERRORS` 时返回 `[]` | `:170-175` |

#### D. `delete` 参数字典

| 参数键 | 值 | 行号 |
|---|---|---|
| `collection_name` | `self._collection_name` | `:181` |
| `points_selector` | `qmodels.PointIdsList(points=[atom_id])` | `:182` |

## 5. 共变耦合与修改清单（Co-Change Playbook）

- **改 `upsert`/`search` 键名**：同时改 `chroma.py:99-145` 与 `qdrant.py:118-175` → 核对 `VectorIndex` Protocol（`src/octop_memory/storage/vector/__init__.py:49`）与 `Memory._index_atom_vector`（`src/octop_memory/core.py:1866`）→ 更新 [参数组装映射](../topology-and-mapping.md) 与 `pytest tests/test_vector_chroma.py`。
- **改元数据白名单**：`chroma.py:110` 与 `qdrant.py:127` 是两处独立过滤，必须同步；漏改会让复杂类型 payload 在某一后端静默丢失，导致 `where` 过滤失效。
- **特殊协议陷阱**：Chroma 的 `where` 直接透传，Qdrant 的 `where` 需转成 `Filter(must=[FieldCondition...])`；两库查询返回结构也不同（Chroma `ids[0]` vs Qdrant `hit.id`）。`atom_id` 必须是 UUID 才能作为 Qdrant point id（`qdrant.py:125-126`）。
- **降级契约**：两库 `search` 在 `VECTOR_ERRORS`（`src/octop_memory/storage/driver_errors.py:53`）内返回空列表，绝不把异常抛进召回主链；新增异常类型必须评估是否加入该窄集合。
- **诚实边界**：不得据 mock 结果声称真实向量后端已验证（`README.md:111`）；启用向量检索需宿主显式注入 `vector_index` 与 `embedding_provider`，安装依赖本身不会开启（见 [配置手册](../../contracts/configuration.md)）。
