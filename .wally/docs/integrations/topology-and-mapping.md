---
kind: mapping
scope: inbound-to-outbound-mapping
status: draft
origin: generated
source_paths: [src/octop_memory/server/mcp.py, src/octop_memory/service.py, src/octop_memory/application/runtime.py, src/octop_memory/ports/llm/openai_compat.py, src/octop_memory/pipeline/extractor/parser.py, src/octop_memory/storage/vector/embeddings.py, src/octop_memory/storage/vector/chroma.py, src/octop_memory/storage/vector/qdrant.py]
symbols: [memory_capture, MemoryRuntime.capture, MemoryRuntime.extract, MemoryRuntime.memory_search, OpenAICompatClient.call_llm, parse_extractor_output, MemoryService.save, from_config]
upstream: [contracts/api-reference.md, integrations/index.md]
downstream: [integrations/downstream/llm-gateway.md, integrations/downstream/postgresql.md]
---

# 上下游参数组装与字段映射矩阵

专为「上游加字段透传/转换给下游、或下游返回字段回填给上游」需求设计，精确追踪字段在入向 DTO、中间编排函数与下游请求字典之间的变形规则。全量下游系统清单见 [上下游集成总览](index.md)，每个下游的完整字典键表见 `downstream/*.md`；接口契约见 [入向接口契约全集](../contracts/api-reference.md)。

## 1. 上游入口 → 下游扇出编排顺序表（Fan-Out Sequence）

| 上游入口（Tool / 方法 / 命令） | 主编排函数（`路径:行号`） | 按序调用的下游封装方法链（含条件分支） | 短路 / 聚合规则 |
|---|---|---|---|
| `memory_capture` (`src/octop_memory/server/mcp.py:270`) | `MemoryRuntime.capture` (`src/octop_memory/application/runtime.py:404`) | `1. _event_key 去重` → `2. _prepare_content/_prepare_payload 过滤` → `3. Memory.add_raw_batch` → `4. [if extract] Runtime.extract` | 空 payload 抛 `ValueError`；`dry_run` 不写盘；全重复返回 `accepted=0` 且幂等 |
| `memory_save` (`src/octop_memory/server/mcp.py:143`) | `MemoryService.save` (`src/octop_memory/service.py:196`) | `1. 组装 metadata` → `2. Memory.store` → `3. [if scheduler] 通知后台复核` | 不调模型、不做文档比对；`kind` 缺省 `Fact` |
| `MemoryService.extract` (`src/octop_memory/service.py:254`) | `MemoryRuntime.extract` (`src/octop_memory/application/runtime.py:529`) | `1. _load_seen_ids` → `2. _chunk_events` → `3. OpenAICompatClient.call_llm` → `4. parse_extractor_output` → `5. _persist_seen_ids + add_candidates 同事务` → `6. promote_candidates` → `7. mark_entity_dirty_after_promote` → `8. [并行] extract_episodes_for_session` | 任一模型批失败即写 `failure_reason` 并中止，游标不推进；Episode 失败非致命 |
| `memory_search` (`src/octop_memory/server/mcp.py:77`) | `MemoryRuntime.memory_search` (`src/octop_memory/application/runtime.py:241`) | `1. RecallCache.get` → `2. parse_query` → `3. route` → `4. gather_candidates(atom/raw/page/vector)` → `5. rerank` → `6. diversify` → `7. suppress` → `8. budget` → `9. render` | `corpus == "raw"` 走 `Memory.search_raw` 独立分支；`atom` 强制 `atomOnly=true` |
| `memory_propose` (`src/octop_memory/server/mcp.py:163`) | `Memory.propose_codex_facts` (`src/octop_memory/core.py:459`) | `1. 校验 quote ≤200 字符` → `2. 校验 event 归属 caller` → `3. 事务化生成/合并候选` | `facts` 与旧版参数互斥；重复投递返回原始 candidate IDs |
| `portable pack` (`src/octop_memory/adapters/cli/portable_cmd.py:69`) | `pack_memory` (`src/octop_memory/operations/migration/portable/packer.py`) | `1. list_sources` → `2. 逐层读取 Memory` → `3. 写 .hmpkg` | 只发现不自动搬移；目标需显式 `adopt` |

## 2. 核心场景入向 → 出向字段级映射矩阵（Field-Level Mapping）

### 场景 A：`memory_capture` 入向事件 → L0 `RawEvent` 落库字段

#### A. 上游入参字段 → 下游/存储字典键映射

| 上游入参字段路径（类型） | 转换/校验/默认值注入逻辑 | 目标下游与封装方法 | 下游请求字典精确 Key 路径（类型） | 组装源码锚点（`路径:行号`） |
|---|---|---|---|---|
| `content` (`str`) | 非空才收；`_prepare_content` 脱敏、去 think 标签 | `Runtime.capture` | `events[i]["content"]` (`str`) | `src/octop_memory/server/mcp.py:317-319`、`src/octop_memory/application/runtime.py:1121-1126` |
| `assistant` (`str`) | 非空才收 | `Runtime.capture` | `events[i]["event_type"]="assistant_message"` | `src/octop_memory/server/mcp.py:319-320` |
| `events` (`list[dict]`) | 逐条 `dict(event)` 拷贝；`>200` 抛 `[batch_too_large]` | `Runtime.capture` | `events[i]["event_type"]` / `["content"]` / `["payload"]` | `src/octop_memory/server/mcp.py:312-315`、`mcp.py:340-344` |
| `session_id` (`str|None`) | 缺省 `ext:{source}:{token_id}` | `Runtime.capture` | `params["session_id"]` (`str`) | `src/octop_memory/server/mcp.py:309`、`mcp.py:396-402` |
| `source` (`str`) | 缺省 `mcp`；写入 `host` | `Runtime.capture` | `params["host"]` / `payload["source"]` | `src/octop_memory/server/mcp.py:310`,`mcp.py:399` |
| *(上下文隐式注入)* | 从令牌 ContextVar 提取 | `Runtime.capture` | `payload["source_host"]`、`payload["caller"]`、`params["user"]` | `src/octop_memory/server/mcp.py:310`,`mcp.py:396-402` |
| `evidence_for_turn` (`str|None`) | 仅 `source=="codex"` 且 `extract=false` 时置 `codex_review`/`octop_model_review` | `Runtime.capture` | `payload["codex_review"]` / `payload["octop_model_review"]` (`bool`) | `src/octop_memory/server/mcp.py:347-357` |
| `timestamp_iso` (`str|None`) | 仅合法字符串才透传 | `Runtime.capture` | `events[i]["timestamp_iso"]` (`str`) | `src/octop_memory/server/mcp.py:358-360` |
| *(去重指纹)* | `src_key` 优先，否则 sha256(event_type+content+timestamp) | `Runtime.capture` | `payload["octop_event_key"]` (`str`) | `src/octop_memory/server/mcp.py:31-42`,`mcp.py:361-365` |

#### B. 下游返回字典 → 本仓对象 / 上游出参回填映射

| 下游返回键路径（类型） | 判空 / 兜底 / 格式转换逻辑 | 回填目标字段路径（类型） | 解包源码锚点（`路径:行号`） |
|---|---|---|---|
| `result["accepted"]` (`int`) | `int(result.get("accepted") or 0)` | `recorded` (`bool`)、`accepted` (`int`) | `src/octop_memory/server/mcp.py:418`,`mcp.py:434-436` |
| `result["skipped_*"]` (`dict`) | 仅保留真值项，`removeprefix("skipped_")` | `skipped` (`dict`) | `src/octop_memory/server/mcp.py:439-443` |
| `result["user_event_ids"]` (`list[str]`) | 与 `evidence["user_event_ids"]` 合并 | 出参 `user_event_ids` | `src/octop_memory/server/mcp.py:430-431` |
| `skipped_duplicates` (`int`) | `len(normalized) - len(fresh)` | 出参 `skipped_duplicates` | `src/octop_memory/server/mcp.py:383`,`mcp.py:438` |

### 场景 B：抽取编排 → OpenAI chat-completions 出向字典

#### A. 上游入参 → LLM 请求字典键映射

| 上游入参字段路径（类型） | 转换/校验/默认值注入逻辑 | 目标下游与封装方法 | 下游请求字典精确 Key 路径（类型） | 组装源码锚点（`路径:行号`） |
|---|---|---|---|---|
| `prompt` (`str`) | 由 `render_prompt` 生成（`src/octop_memory/pipeline/extractor/prompts.py:471`） | `OpenAICompatClient.call_llm` | `messages[last]["content"]` (`str`) | `src/octop_memory/ports/llm/openai_compat.py:141-144` |
| `system` (`str|None`) | 非空才插入 `{"role":"system"}` | `call_llm` | `messages[0]["role"]="system"`、`messages[0]["content"]` | `src/octop_memory/ports/llm/openai_compat.py:142-143` |
| `tier` (`light|heavy`) | 查 `self._models` 表，`heavy` 缺省回落 `model` | `call_llm` | `body["model"]` (`str`) | `src/octop_memory/ports/llm/openai_compat.py:90-93`,`:147` |
| `max_tokens` (`int|None`) | 非空才 `int()` | `call_llm` | `body["max_tokens"]` (`int`) | `src/octop_memory/ports/llm/openai_compat.py:153-154` |
| `temperature` (`float|None`) | 非空才 `float()` | `call_llm` | `body["temperature"]` (`float`) | `src/octop_memory/ports/llm/openai_compat.py:151-152` |
| `response_format` (`text|json`) | 为 `json` 时追加 | `call_llm` | `body["response_format"]={"type":"json_object"}` (`dict`) | `src/octop_memory/ports/llm/openai_compat.py:155-156` |
| *(固定信封)* | 常量 | `call_llm` | `body["stream"]=False`、`body["messages"]` (`list`) | `src/octop_memory/ports/llm/openai_compat.py:146-150` |
| `api_key_env` (`str`) | `os.environ.get(api_key_env) or None` | `call_llm` | `headers["Authorization"]` 取 `Bearer` 加环境变量取到的令牌值 | `src/octop_memory/ports/llm/openai_compat.py:98-101`,`:161-162` |
| `endpoint` / `base_url` (`str`) | `rstrip("/")` 后拼 `/chat/completions` | `from_config` | URL 路径 | `src/octop_memory/ports/llm/openai_compat.py:89`,`:112-118`,`:158` |

#### B. LLM 返回字典 → 本仓候选对象回填映射

| 下游返回键路径（类型） | 判空 / 兜底 / 格式转换逻辑 | 回填目标字段路径（类型） | 解包源码锚点（`路径:行号`） |
|---|---|---|---|
| `choices[0]["message"]["content"]` (`str`) | 缺键/非字符串抛 `LLMClientError` | 交 `parse_extractor_output` 解析 JSON | `src/octop_memory/ports/llm/openai_compat.py:200-214` |
| LLM JSON `candidates[i]` 各字段 | `_validate_enum` / `_validate_str` / `_validate_str_list` 逐项校验 | `Candidate.title/assertion/verbatim_quote/...` (`src/octop_memory/types.py:171-191`) | `src/octop_memory/pipeline/extractor/parser.py:152-315` |
| `search_phrases`（可选） | 有界复制到 atom 索引 | `AtomCard.search_terms` (`src/octop_memory/types.py:222`) | `docs/agent/PROJECT_MAP.md:330-332` |
| `failure_reason` (`str|None`) | 非空即中止，不提交事务 | `Runtime.extract` 响应字典 | `src/octop_memory/application/runtime.py:667-670` |

### 场景 C：文本 → Embedding → 向量库字典（可选链路）

| 上游入参字段路径（类型） | 转换/校验/默认值注入逻辑 | 目标下游与封装方法 | 下游请求字典精确 Key 路径（类型） | 组装源码锚点（`路径:行号`） |
|---|---|---|---|---|
| `text` (`str`) | 直接作为 `input` / `prompt` | `OpenAIEmbeddingProvider.embed` / `OllamaEmbeddingProvider.embed` | `{"input": text, "model": self._model}` / `{"model":..., "prompt": text}` | `src/octop_memory/storage/vector/embeddings.py:107-121`,`:173-184` |
| `atom_id` (`str`) | 作为向量记录主键 | `ChromaVectorIndex.upsert` / `QdrantVectorIndex.upsert` | `ids=[atom_id]` / `PointStruct(id=atom_id, ...)` | `src/octop_memory/storage/vector/chroma.py:99-116`、`src/octop_memory/storage/vector/qdrant.py:118-137` |
| `payload` (`dict`) | 只保留 `str/int/float/bool` 值 | 两个 `upsert` | `metadatas=[safe_meta]` / `payload=safe_payload` | `src/octop_memory/storage/vector/chroma.py:110`,`qdrant.py:127` |
| 下游 `data[0]["embedding"]` | `list(...)` 转 `list[float]` | 回填 `embedding` 参数 | `embeddings=[embedding]` / `vector=embedding` | `src/octop_memory/storage/vector/embeddings.py:121`、`chroma.py:112-116` |
| 下游 `ids[0]` / `hit.id` | 空集合或异常降级 `[]` | 回填召回 atom_id 列表 | `result.get("ids",[[]])[0]` / `[str(hit.id) ...]` | `src/octop_memory/storage/vector/chroma.py:144-145`、`qdrant.py:175` |

## 3. 通用字典拼装模式

- **公共信封构造器**：`OpenAICompatClient.call_llm` (`src/octop_memory/ports/llm/openai_compat.py:146-162`) 固定骨架为 `{"model": "extract-small", "messages": [{"role":...,"content":...}], "stream": False}`（`model` 值由 tier 映射决定） + 可选 `temperature` / `max_tokens` / `response_format`；`headers` 固定 `Content-Type: application/json`，仅在有 key 时追加 `Authorization`。
- **分批汇聚器**：`_chunk_events` (`src/octop_memory/pipeline/extractor/__init__.py:106-131`) 单批上限 100 事件 / 20000 估算字符；`_merge_results` (`:134-155`) 合并 candidates / warnings / cap_warning / failure_reason / llm_calls。
- **捕获事件公共信封**：`src/octop_memory/server/mcp.py:310` 的 `base_payload = {"source", "source_host", "caller"}`，逐事件再叠加 `octop_event_key` 与条件标记。

## 4. 共变耦合与修改清单（Co-Change Playbook）

- **新增透传字段标准改动链（Agent Checklist）**：
  1. 入向 Schema 定义与校验：`src/octop_memory/server/mcp.py:76-574` 的 `@mcp.tool()` 参数或 `src/octop_memory/types.py` 的数据类。
  2. 中间转换函数提取并映射键名/类型：`src/octop_memory/application/runtime.py:404-528`、`:614-751`。
  3. 下游封装方法写入请求 `dict`：`src/octop_memory/ports/llm/openai_compat.py:146-162` 或 [PostgreSQL 契约](downstream/postgresql.md) 的参数化 SQL（详见对应 `downstream/*.md`）。
  4. 如需回显，更新响应序列化：`src/octop_memory/server/mcp.py:432-444`、`src/octop_memory/service.py:167-177`。
  5. 更新下游 Mock 夹具并跑回归：`pytest tests/test_llm_openai_compat.py tests/test_bridge_extract.py tests/test_server.py`。
