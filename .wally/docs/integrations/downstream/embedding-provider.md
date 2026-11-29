---
kind: downstream-contract
scope: embedding-provider
status: draft
origin: generated
source_paths: [src/octop_memory/storage/vector/embeddings.py, src/octop_memory/storage/vector/__init__.py, src/octop_memory/core.py, src/octop_memory/pipeline/recall/multi_source.py, src/octop_memory/storage/vector/chroma.py, pyproject.toml]
symbols: [OpenAIEmbeddingProvider, OllamaEmbeddingProvider, SentenceTransformerEmbeddingProvider, EmbeddingProvider, VectorIndex, _index_atom_vector, _gather_vector_atoms, ensure_collection]
upstream: [integrations/index.md, integrations/topology-and-mapping.md]
downstream: []
---

# 下游出向接口契约：Embedding 服务

`embedding-provider` 把文本转成向量，供**可选的**语义召回增强使用；关系型后端仍是事实权威，向量索引只是检索旁路。本仓业务封装文件是 `src/octop_memory/storage/vector/embeddings.py`，内置三个 Provider：OpenAI 兼容 HTTP、本地 Ollama HTTP、本地 sentence-transformers（无网络）。需要显式向 `Memory` 注入 `embedding_provider` 与 `vector_index` 才启用，安装依赖本身不会开启（`README.md:111`）；启用链见 [参数组装与字段映射矩阵](../topology-and-mapping.md) 场景 C，索引侧字典见 [Chroma](chroma.md) 与 [Qdrant](qdrant.md)。

## 1. 封装定位与连接契约

| 契约项 | 精确值 / 规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| 本仓业务封装文件 | `src/octop_memory/storage/vector/embeddings.py` | 三个 Provider 的请求字典组装与返回解包层 |
| 底层传输基类 | `EmbeddingProvider` Protocol（`embed(text) -> list[float]`） | `src/octop_memory/storage/vector/__init__.py:30-45` |
| OpenAI 端点与超时 | `base_url` 默认 `https://api.openai.com/v1`，`POST /embeddings`，`timeout=10` | `src/octop_memory/storage/vector/embeddings.py:83-100`,`:109-121` |
| Ollama 端点与超时 | `host` 默认 `http://localhost:11434`，`POST /api/embeddings`，`timeout=30` | `src/octop_memory/storage/vector/embeddings.py:157-166`,`:173-184` |
| SentenceTransformer | 本地 `SentenceTransformer(model, device=device)`，无网络 | `src/octop_memory/storage/vector/embeddings.py:226-252` |
| 公共请求信封 | OpenAI：`{"input": text, "model": self._model}`；Ollama：`{"model": ..., "prompt": text}` | `src/octop_memory/storage/vector/embeddings.py:110`,`:176` |
| 下游成功判定 | `urlopen` 返回体可 `json.loads`，且 `data[0]["embedding"]` / `data["embedding"]` 存在 | `src/octop_memory/storage/vector/embeddings.py:119-121`,`:182-184` |
| 向量维度表 | `_VECTOR_SIZES`：OpenAI 3-small/ada-002=1536、3-large=3072；Ollama nomic=768、mxbai=1024、all-minilm=384 | `src/octop_memory/storage/vector/embeddings.py:77-81`,`:151-155`,`:218-224` |
| 密钥环境变量 | `OPENAI_API_KEY`，缺失且未显式传 `api_key` 时抛 `ValueError` | `src/octop_memory/storage/vector/embeddings.py:91-97` |
| 可选依赖 | `sentence-transformers>=2.2`（`pyproject.toml:33`），未安装时构造抛 `ImportError` | `src/octop_memory/storage/vector/embeddings.py:37-42`,`:232-236` |

## 2. 本仓上游调用方反查表（Who Calls This Wrapper）

| 本仓封装方法 | 上游调用模块与函数 | 所属业务流 / 接口 | 调用点锚点（`路径:行号`） |
|---|---|---|---|
| `embed(text)` | `Memory._index_atom_vector` | 事实写入后的向量索引 | `src/octop_memory/core.py:1866-1905` |
| `embed(text)` | `_gather_vector_atoms` 查询向量 | `WF-02` 可选向量召回源 | `src/octop_memory/pipeline/recall/multi_source.py:401-454` |
| `vector_size` | `ChromaVectorIndex.ensure_collection` / `QdrantVectorIndex.ensure_collection` | 建集合维度 | `src/octop_memory/storage/vector/chroma.py:82-97`、`src/octop_memory/storage/vector/qdrant.py:98-116` |
| `_drop_atom_vector` | 事实作废时删除向量记录 | 生命周期 | `src/octop_memory/core.py:1906-1914` |
| `EmbeddingProvider` Protocol | `Memory.__init__` 注入校验 | 装配期 | `src/octop_memory/core.py:91-118` |

## 3. 封装方法总清单

| 序号 | 封装函数签名 | 下游目标 / 方法 | 读写类型 | 幂等 / 重试 / 上限 | 定义锚点（`路径:行号`） |
|---|---|---|---|---|---|
| 1 | `OpenAIEmbeddingProvider.embed(text) -> list[float]` | `POST {base_url}/embeddings` | 读（远端计费） | 无重试；`timeout=10` | `src/octop_memory/storage/vector/embeddings.py:107-121` |
| 2 | `OllamaEmbeddingProvider.embed(text) -> list[float]` | `POST {host}/api/embeddings` | 读 | 无重试；`timeout=30` | `src/octop_memory/storage/vector/embeddings.py:173-184` |
| 3 | `SentenceTransformerEmbeddingProvider.embed(text) -> list[float]` | 本地 `model.encode` | 读 | 无网络，无超时 | `src/octop_memory/storage/vector/embeddings.py:249-252` |
| 4 | `vector_size` (property) | 本地查表 | 读 | 未知模型回落 1536/768 或模型对象维度 | `src/octop_memory/storage/vector/embeddings.py:102-105`,`:168-171`,`:240-247` |

## 4. 逐方法请求字典与响应解包契约（Full Dict Schemas）

### 4.1 `OpenAIEmbeddingProvider.embed` → `POST /embeddings`（`src/octop_memory/storage/vector/embeddings.py:107-121`）

#### A. 发往下游的组装字典表

```json
{
  "input": "User prefers Python for backend services",
  "model": "text-embedding-3-small"
}
```

| 下游字典键路径 | 类型 | 必填条件 | 默认值 / 固定值 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|---|
| `input` | `str` | 必填 | — | `text` 参数原值 | `:110` |
| `model` | `str` | 必填 | `"text-embedding-3-small"` | `self._model` | `:110` |
| `headers.Authorization` | `str` | 必填 | — | `f"Bearer {self._api_key}"` | `:115` |
| `headers.Content-Type` | `str` | 必填 | `"application/json"` | 常量字面量 | `:116` |
| URL path | `str` | 必填 | `/embeddings` | `f"{self._base_url}/embeddings"` | `:109` |

#### B. 下游返回字典与解包规则表

| 下游返回键路径 | 类型 | 本仓提取、判空兜底与转换规则 | 解包行号 |
|---|---|---|---|
| `data` | `list` | `data["data"][0]["embedding"]`，无兜底，缺失即抛 `KeyError`/`IndexError` | `:121` |
| `data[0]["embedding"]` | `list[float]` | `list(...)` 转 Python 列表返回 | `:121` |

#### C. 下游错误码拦截与翻译

| 下游错误码 / 条件 | 下游语义 | 本仓转换后的异常 / 兜底返回值 | 代码行号 |
|---|---|---|---|
| 缺 `OPENAI_API_KEY` 且未传 `api_key` | 未配置凭据 | 构造期抛 `ValueError`，提示显式传参或设环境变量 | `:91-97` |
| `urlopen` 网络/HTTP 错误 | 服务不可达 | 未捕获，向上冒泡；向量检索调用方由 `VECTOR_ERRORS` 兜底 | `:119`、`src/octop_memory/storage/driver_errors.py:53-64` |

### 4.2 `OllamaEmbeddingProvider.embed` → `POST /api/embeddings`（`src/octop_memory/storage/vector/embeddings.py:173-184`）

#### A. 发往下游的组装字典表

```json
{
  "model": "nomic-embed-text",
  "prompt": "User prefers Python for backend services"
}
```

| 下游字典键路径 | 类型 | 必填条件 | 默认值 / 固定值 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|---|
| `model` | `str` | 必填 | `"nomic-embed-text"` | `self._model` | `:176` |
| `prompt` | `str` | 必填 | — | `text` 参数原值 | `:176` |
| `headers.Content-Type` | `str` | 必填 | `"application/json"` | 常量字面量 | `:180` |
| URL path | `str` | 必填 | `/api/embeddings` | `f"{self._host}/api/embeddings"` | `:175` |

#### B. 下游返回字典与解包规则表

| 下游返回键路径 | 类型 | 本仓提取、判空兜底与转换规则 | 解包行号 |
|---|---|---|---|
| `embedding` | `list[float]` | `list(data["embedding"])` 直接返回，无兜底 | `:184` |

### 4.3 `SentenceTransformerEmbeddingProvider.embed` → 本地推理

| 出入向项 | 精确值 / 规则 | 源码锚点 |
|---|---|---|
| 模型初始化 | `SentenceTransformer(model, device=device)`，`device` 默认 `"cpu"` | `src/octop_memory/storage/vector/embeddings.py:226-238` |
| 推理调用 | `self._model.encode(text, convert_to_numpy=True)` | `src/octop_memory/storage/vector/embeddings.py:249-252` |
| 返回转换 | `list(vec.tolist())` → `list[float]` | `src/octop_memory/storage/vector/embeddings.py:252` |
| 维度兜底 | 未知名模型取 `get_sentence_embedding_dimension() or 384` | `src/octop_memory/storage/vector/embeddings.py:240-247` |

## 5. 共变耦合与修改清单（Co-Change Playbook）

- **给 embed 新增入参键**：改 `src/octop_memory/storage/vector/embeddings.py:110`/`:176` 字典拼装 → 核对第 2 节 `Memory._index_atom_vector` 与 `_gather_vector_atoms` 调用点 → 更新 [参数组装与字段映射矩阵](../topology-and-mapping.md) 场景 C → 更新 [Chroma](chroma.md) / [Qdrant](qdrant.md) 的维度契约 → 跑 `pytest tests/test_extractor.py` 中向量相关用例。
- **增加新模型维度**：同步三个 `_VECTOR_SIZES` 字典（`src/octop_memory/storage/vector/embeddings.py:77-81`,`:151-155`,`:218-224`），否则 `ensure_collection` 会用错误维度建集合且后续 upsert 全部失败。
- **特殊协议陷阱**：Ollama 用 `prompt` 而非 OpenAI 的 `input`，返回键是顶层 `embedding` 而非 `data[0]["embedding"]`；两个 HTTP Provider 都没有重试与异常捕获，与 [LLM 网关](llm-gateway.md) 的 2 次重试语义不同，不要把两者的错误处理混为一谈。
- **诚实边界**：真实 Chroma/Qdrant 集成仍用 fake/mock 验证（`README.md:111`），本页只记录本仓组装的出向字典，远端模型/限流行为属 [认知边界声明](../../operations/boundary.md) 的黑盒范围。
