---
kind: downstream-contract
scope: embedding-providers
status: draft
origin: generated
source_paths: [src/octop_memory/storage/vector/embeddings.py, src/octop_memory/storage/vector/__init__.py, src/octop_memory/core.py, src/octop_memory/_config_io.py, README.md, pyproject.toml]
symbols: [EmbeddingProvider, VectorIndex, OpenAIEmbeddingProvider, OllamaEmbeddingProvider, SentenceTransformerEmbeddingProvider, vector_size, embed, _index_atom_vector, _drop_atom_vector]
upstream: [integrations/index.md, integrations/topology-and-mapping.md]
downstream: [integrations/downstream/vector-index-backends.md]
---

# 下游出向接口契约：嵌入向量服务（OpenAI / Ollama / SentenceTransformer）

本页记录把文本转换为稠密向量的三个出向实现。它们不替代关系型后端，只是可选检索增强：`Memory` 在写入 atom 时经 `_index_atom_vector` 调用嵌入并同步到 `VectorIndex`（`src/octop_memory/core.py:1866`）。OpenAI 与 Ollama 是真实 HTTP 出向（服务端为仓外黑盒，见 [认知边界](../../operations/boundary.md)）；SentenceTransformer 为本地进程内推理，无网络出向。三个 Provider 的返回字典键必须逐一展开，禁止只写「调用嵌入接口」带过。

## 1. 封装定位与连接契约

| 契约项 | 精确值 / 规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| 本仓业务封装文件 | `src/octop_memory/storage/vector/embeddings.py` | 请求字典组装与返回解包层 |
| 抽象接口 | `EmbeddingProvider.embed` / `vector_size`（Protocol） | `src/octop_memory/storage/vector/__init__.py:30` / `:38` / `:43` |
| 注入位置 | `Memory(..., vector_index=..., embedding_provider=...)` | `src/octop_memory/core.py:97-98` / `:110-111` |
| 写入调用 | `_index_atom_vector`（写原子时）、`_drop_atom_vector`（删除时） | `src/octop_memory/core.py:1866` / `:1906` |
| 只读访问 | `Memory.vector_index` / `embedding_provider` 属性 | `src/octop_memory/core.py:1983` / `:1988` |
| 可选依赖 | `[embeddings]` = `sentence-transformers>=2.2`；核心依赖为零 | `pyproject.toml:34` / `:12` |
| 成熟度声明 | Chroma/Qdrant 真实集成仍用 fake/mock 验证，向量检索默认不启用 | `README.md:111` |
| 默认配置 | `DEFAULTS["qdrant"]["url"] = "http://localhost:6333"`（仅为配置占位，不自动建连） | `src/octop_memory/_config_io.py:56-58` |

## 2. 本仓上游调用方反查表（Who Calls This Wrapper）

| 本仓封装方法 | 上游调用模块与函数 | 所属业务流 | 调用点锚点（`路径:行号`） |
|---|---|---|---|
| `EmbeddingProvider.embed(text)` | `Memory._index_atom_vector` | 事实写入 / 更正 / 替换 | `src/octop_memory/core.py:1866` |
| `EmbeddingProvider.vector_size` | `VectorIndex.ensure_collection(vector_size)` | 索引初始化 | `src/octop_memory/storage/vector/__init__.py:61` |
| `VectorIndex.upsert` | `Memory._index_atom_vector` | 写入后同步向量 | `src/octop_memory/storage/vector/__init__.py:65` |
| `VectorIndex.delete` | `Memory._drop_atom_vector` | 删除原子时清理 | `src/octop_memory/storage/vector/__init__.py:99` |
| `VectorIndex.search` | `pipeline/recall/multi_source.py:401` `_gather_vector_atoms` | [召回流程](../../business/wf-recall.md) 的可选向量命中 | `src/octop_memory/pipeline/recall/multi_source.py:401` |

## 3. 封装方法总清单

| 序号 | 封装函数签名 | 下游目标 / `METHOD Path` | 读写类型 | 幂等 / 重试 / 超时 | 定义锚点（`路径:行号`） |
|---|---|---|---|---|---|
| 1 | `OpenAIEmbeddingProvider.embed(text) -> list[float]` | `POST {base_url}/embeddings` | 出向 HTTP 只读 | 超时 `10` 秒，无重试 | `src/octop_memory/storage/vector/embeddings.py:107-121` |
| 2 | `OllamaEmbeddingProvider.embed(text) -> list[float]` | `POST {host}/api/embeddings` | 出向 HTTP 只读 | 超时 `30` 秒，无重试 | `src/octop_memory/storage/vector/embeddings.py:173-184` |
| 3 | `SentenceTransformerEmbeddingProvider.embed(text) -> list[float]` | 本地 `model.encode` 推理 | 进程内只读 | 无网络、无重试 | `src/octop_memory/storage/vector/embeddings.py:249-252` |
| 4 | `OpenAIEmbeddingProvider.vector_size` | 本地查表 | 纯函数 | 未知模型回落 `1536` | `src/octop_memory/storage/vector/embeddings.py:102-105` |
| 5 | `OllamaEmbeddingProvider.vector_size` | 本地查表 | 纯函数 | 未知模型回落 `768` | `src/octop_memory/storage/vector/embeddings.py:168-171` |
| 6 | `SentenceTransformerEmbeddingProvider.vector_size` | 本地查表 / 模型反射 | 纯函数 | 表未命中取 `get_sentence_embedding_dimension()` 或 `384` | `src/octop_memory/storage/vector/embeddings.py:240-247` |

## 4. 逐 Provider 请求字典与响应解包契约（Full Dict Schemas）

### 4.1 `OpenAIEmbeddingProvider.embed` → `POST /embeddings`（`src/octop_memory/storage/vector/embeddings.py:107-121`）

#### A. 发往下游的组装字典表（Outbound Payload Dict）

```json
{"input": "text to embed", "model": "text-embedding-3-small"}
```

| 下游字典键路径 | 类型 | 必填条件 | 默认值 / 固定值 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|---|
| `input` | `str` | 必填 | — | 直接取 `embed(text)` 入参 | `:110` |
| `model` | `str` | 必填 | `"text-embedding-3-small"` | `self._model`（`:98`） | `:110` |
| `Header: Authorization` | `str` | 必填 | — | `f"Bearer {self._api_key}"`；key 来自构造参数或 `OPENAI_API_KEY` | `:115` / `:91` |
| `Header: Content-Type` | `str` | 必填 | `"application/json"` | 常量 | `:116` |
| `base_url` | `str` | 必填 | `"https://api.openai.com/v1"` | `self._base_url.rstrip("/")`（`:99`） | `:88` / `:109` |

#### B. 下游返回字典与解包规则表

| 下游返回键路径 | 类型 | 本仓提取、判空兜底与转换规则 | 解包行号 |
|---|---|---|---|
| （顶层） | `dict` | `json.loads(resp.read())` | `:120` |
| `data` | `list` | 取 `data[0]`；无兜底，缺失即抛 `KeyError`/`IndexError` | `:121` |
| `data[0].embedding` | `list[float]` | `list(...)` 原样返回，不做归一化或维度校验（调用方须比对 `vector_size`） | `:121` |

#### C. 错误与前置校验

| 条件 | 本仓行为 | 代码行号 |
|---|---|---|
| 构造时无 `api_key` 且无 `OPENAI_API_KEY` | 抛 `ValueError("OpenAIEmbeddingProvider requires an api_key...")`，不发起请求 | `:91-97` |
| 未知 `model` | `vector_size` 回落 1536（`_VECTOR_SIZES` 见 `:77-81`） | `:102-105` |

### 4.2 `OllamaEmbeddingProvider.embed` → `POST /api/embeddings`（`src/octop_memory/storage/vector/embeddings.py:173-184`）

#### A. 发往下游的组装字典表

```json
{"model": "nomic-embed-text", "prompt": "text to embed"}
```

| 下游字典键路径 | 类型 | 必填条件 | 默认值 / 固定值 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|---|
| `model` | `str` | 必填 | `"nomic-embed-text"` | `self._model`（`:164`） | `:176` |
| `prompt` | `str` | 必填 | — | 直接取 `embed(text)` 入参（**注意键名是 `prompt`，不是 `input`**） | `:176` |
| `Header: Content-Type` | `str` | 必填 | `"application/json"` | 常量，无鉴权头 | `:180` |
| `host` | `str` | 必填 | `"http://localhost:11434"` | `self._host.rstrip("/")`（`:165`） | `:161` / `:175` |

#### B. 下游返回字典与解包规则表

| 下游返回键路径 | 类型 | 本仓提取、判空兜底与转换规则 | 解包行号 |
|---|---|---|---|
| （顶层） | `dict` | `json.loads(resp.read())` | `:183` |
| `embedding` | `list[float]` | `list(data["embedding"])` 原样返回（**注意是顶层键，不是 `data[0].embedding`**） | `:184` |

### 4.3 `SentenceTransformerEmbeddingProvider.embed`（`src/octop_memory/storage/vector/embeddings.py:249-252`）

| 项目 | 精确规则 | 源码锚点 |
|---|---|---|
| 无网络出向 | 本地模型推理，`vec = self._model.encode(text, convert_to_numpy=True)` → `list(vec.tolist())` | `:251-252` |
| 依赖缺失 | `_ST_AVAILABLE` 为假时构造抛 `ImportError("...pip install 'octop-memory[embeddings]'")` | `:232-236` |
| 维度表 | `all-MiniLM-L6-v2`=384、`paraphrase-multilingual-MiniLM-L12-v2`=384、`BAAI/bge-small-zh-v1.5`=512 等（`_VECTOR_SIZES`） | `:218-224` |
| 设备 | `device` ∈ `cpu`（默认）/ `cuda` | `:230` |

## 5. 共变耦合与修改清单（Co-Change Playbook）

- **给任一 Provider 改请求/返回键**：改 `src/octop_memory/storage/vector/embeddings.py` 对应分支 → 核对 `EmbeddingProvider` Protocol（`src/octop_memory/storage/vector/__init__.py:30`）与 `Memory._index_atom_vector`（`src/octop_memory/core.py:1866`）→ 更新 [参数组装映射](../topology-and-mapping.md) 与 `pytest tests/test_vector_chroma.py`。
- **新增 Provider**：实现 `embed` + `vector_size` → 在 `__all__`（`src/octop_memory/storage/vector/embeddings.py:258-262`）登记 → 同步 `pyproject.toml` 可选依赖与 `README.md:111` 的成熟度说明。
- **特殊协议陷阱**：OpenAI 用 `input`、Ollama 用 `prompt`；OpenAI 返回 `data[0].embedding`、Ollama 返回顶层 `embedding`；三者键名互不兼容，禁止写通用「类似」封装。向量维度必须与 `VectorIndex.ensure_collection(vector_size)` 一致，否则写入被拒（见 [向量库契约](vector-index-backends.md)）。
- **诚实边界**：真实 Chroma/Qdrant 与远端嵌入服务的线上行为未在本仓验证（`README.md:111`、`docs/agent/KNOWN_RISKS.md:79-80`），不得据 mock 结果声称已核验。
