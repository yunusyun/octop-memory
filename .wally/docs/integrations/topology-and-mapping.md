---
kind: mapping
scope: inbound-to-outbound-mapping
status: draft
origin: generated
source_paths: [src/octop_memory/server/mcp.py, src/octop_memory/application/runtime.py, src/octop_memory/adapters/bridge/handlers.py, src/octop_memory/adapters/bridge/server.py, src/octop_memory/ports/llm/openai_compat.py, src/octop_memory/storage/vector/embeddings.py, src/octop_memory/service.py, src/octop_memory/core.py]
symbols: [memory_capture, memory_save, MemoryRuntime.capture, MemoryRuntime.extract, Bridge.handle, _parse_bridge_config, OpenAICompatClient.call_llm, OpenAIEmbeddingProvider.embed, MemoryService.save, Memory.add_raw]
upstream: [contracts/api-reference.md, integrations/index.md]
downstream: [integrations/downstream/openai-compat-llm.md, integrations/downstream/embedding-providers.md, integrations/downstream/vector-index-backends.md]
---

# 上下游参数组装与字段映射矩阵

专为「上游加字段透传给下游」或「下游返回字段回填给上游」需求设计：精确追踪字段在入向请求、中间编排字典与出向请求字典之间的变形规则。本仓无传统 RPC 下游，出向面为 [LLM 网关](downstream/openai-compat-llm.md)、[嵌入服务](downstream/embedding-providers.md)、[向量库](downstream/vector-index-backends.md) 与本地存储；入向面契约见 [入向接口全集](../contracts/api-reference.md)。

## 1. 上游入口 → 下游扇出编排顺序表（Fan-Out Sequence）

| 上游入口（Tool / RPC / 命令） | 主编排函数（`路径:行号`） | 按序调用的下游封装方法链（含条件分支） | 短路 / 聚合规则 |
|---|---|---|---|
| MCP `memory_capture`（`src/octop_memory/server/mcp.py:270`） | `MemoryRuntime.capture`（`src/octop_memory/application/runtime.py:404`） | 1. 规范化 `events` → 2. 去重 `_event_key`（`mcp.py:361`）→ 3. `runtime.capture({...})`（`:394-403`）→ 4. `[if extract]` `runtime.extract`（`:404-406`） | `events > 200` 抛 `ValueError("[batch_too_large]")`；空正文条目丢弃；全重复直接返回 `accepted=0` 且记幂等说明（`:384-393`） |
| MCP `memory_save`（`:143`） | `MemoryService.save`（`src/octop_memory/service.py:196`） | 构造 `metadata`（`mcp.py:150-152`）→ `save(content, topic, metadata)` → `Memory.store`（`src/octop_memory/core.py:133`）→ 组织树叶子写入 | `_require("write")` 失败即 `PermissionError`；`supersedes` 仅作为 metadata 键透传 |
| Bridge `capture`（`src/octop_memory/adapters/bridge/handlers.py:57`） | `MemoryRuntime.capture`（同 `runtime.py:404`） | `Bridge.handle`（`:65`）分发 → 参数字典直传 Runtime | 异常按 handlers.py:80-94 映射 JSON-RPC 错误码，不抛穿 |
| Bridge `extract` / MCP `memory_extract` | `MemoryRuntime.extract`（`src/octop_memory/application/runtime.py:529`） | 读 raw → `CandidateExtractor.extract`（分期）→ 单事务提交候选+游标 → promote/page/Episode 阶段 | 任一模型批次失败即整轮 `failure_reason`，游标不推进 |
| `octopmemory-bridge --config-json` | `_parse_bridge_config`（`src/octop_memory/adapters/bridge/server.py:297`） | JSON → `MemoryRuntimeConfig(recall/capture/privacy/llm/extraction)`（`_:306-314`）→ `_build_llm_client`（`runtime.py:938`） | 非对象 JSON 直接 `SystemExit`；`llm` 缺 endpoint 降级 `NoopLLMClient` |
| 任意 LLM 调用方 | `OpenAICompatClient.call_llm`（`src/octop_memory/ports/llm/openai_compat.py:131`） | 组装 `body` 字典（`:146-156`）→ `POST /chat/completions` → `_parse_chat_completion`（`:200`） | 瞬态状态重试；耗尽抛 `LLMClientError`，由调用方降级 |
| 原子写入 | `Memory._index_atom_vector`（`src/octop_memory/core.py:1866`） | `EmbeddingProvider.embed(text)`（`src/octop_memory/storage/vector/embeddings.py:107`）→ `VectorIndex.upsert(atom_id, embedding, payload)` | 未注入 `embedding_provider`/`vector_index` 时整段跳过 |

## 2. 核心场景入向 → 出向字段级映射矩阵（Field-Level Mapping）

### 场景：MCP `memory_capture` 批量事件落库

#### A. 上游入参字段 → 中间事件字典 → 落库字典键映射

| 上游入参字段路径（类型） | 转换/校验/默认值注入逻辑 | 目标下游与封装方法 | 中间/落库字典精确 Key 路径（类型） | 组装源码锚点（`路径:行号`） |
|---|---|---|---|---|
| `content` (`str`) | 非空才收；缺省不产生事件 | `Memory.add_raw_batch`（`src/octop_memory/core.py:341`） | `event["event_type"]="user_message"`、`event["content"]` | `src/octop_memory/server/mcp.py:317-319` |
| `assistant` (`str`) | 非空才追加第二条 | 同上 | `event["event_type"]="assistant_message"` | `src/octop_memory/server/mcp.py:319-320` |
| `events[]` (`list[dict]`，上限 200) | `dict(event)` 浅拷贝；空 `content` 丢弃 | 同上 | `event["event_type"]`（缺省 `"user_message"`）、`event["content"]`、`event["payload"]`、`event["timestamp_iso"]` | `src/octop_memory/server/mcp.py:312-315` / `:336-360` |
| `source` / `_current_client_name` / `_current_token` | 上下文隐式注入 | 同上 | `base_payload = {"source", "source_host", "caller"}` | `src/octop_memory/server/mcp.py:310` |
| `session_id`（缺省 `ext:{source}:{token_id}`） | 缺省拼接 | `runtime.capture` 参数字典 | `capture({"session_id", "thread_id", "user", "host", "events", "evidence_for_turn"})` | `src/octop_memory/server/mcp.py:309` / `:394-403` |
| 去重键 | `src_key` 优先，否则 `sha256(event_type+content+timestamp_iso)` | 同上 | `event["payload"]["octop_event_key"]` | `src/octop_memory/server/mcp.py:31-42` / `:361-365` |
| `evidence_for_turn` / `octop_model_review` | 仅 `source=="codex" and not extract` 时生效 | 同上 | `event["payload"]["codex_review"]` 或 `["octop_model_review"]` | `src/octop_memory/server/mcp.py:347-357` |

#### B. 下游/落库返回字典 → 上游出参回填映射

| 返回键路径（类型） | 判空 / 兜底 / 格式转换逻辑 | 回填目标字段路径（类型） | 解包源码锚点（`路径:行号`） |
|---|---|---|---|
| `result["accepted"]` (`int`) | `int(result.get("accepted") or 0)` | `recorded` (`bool`) = `accepted > 0` | `src/octop_memory/server/mcp.py:418` / `:434` |
| `result["user_event_ids"]` | 与 `evidence["user_event_ids"]` 合并 | 出参 `user_event_ids`（`evidence_for_turn` 时） | `src/octop_memory/server/mcp.py:430-431` |
| `result["skipped_*"]` | 前缀剥离后聚合成 `skipped` 字典 | 出参 `skipped` | `src/octop_memory/server/mcp.py:439-443` |
| 库内已有 `octop_event_key` | 与 `seen` 集合比对算 `duplicates` | 出参 `skipped_duplicates` | `src/octop_memory/server/mcp.py:369-383` |

### 场景：运行时配置 → LLM 出向请求字典

#### A. 配置字段 → 出向字典键映射

| 配置/入向字段路径（类型） | 转换/校验/默认值注入逻辑 | 目标下游与封装方法 | 出向字典精确 Key 路径（类型） | 组装源码锚点（`路径:行号`） |
|---|---|---|---|---|
| `llm.model` / `llm.model_heavy` | `from_config` 校验为非空 `str`；`tier` 选 `light`/`heavy` 映射 | `OpenAICompatClient.call_llm` | `body["model"]` (`str`) | `src/octop_memory/ports/llm/openai_compat.py:112-120` / `:147` |
| `llm.endpoint`（别名 `base_url`） | 非空 `str` 校验，`rstrip("/")` | 同上 | `POST {base_url}/chat/completions`（路径，非字典键） | `src/octop_memory/ports/llm/openai_compat.py:114-115` / `:158` |
| `llm.api_key_env`（默认 `OCTOPMEMORY_LLM_API_KEY`） | 读环境变量，空则不写鉴权头 | 同上 | `Header: Authorization` = `Bearer <key>` | `src/octop_memory/ports/llm/openai_compat.py:39` / `:101` / `:161-162` |
| `llm.timeout_seconds` / `max_retries` | 仅 `int/float` / `int` 才纳入 kwargs；`max(0, int(...))` | 同上 | `urlopen(req, timeout=...)` 与重试次数 | `src/octop_memory/ports/llm/openai_compat.py:125-128` / `:94-95` |
| `extraction.max_tokens` / `keep_rules` / `skip_rules` | `coerce_runtime_config` 归一化；规则截断 2000 字符 | 抽取器 → `call_llm` | `body["max_tokens"]`；规则拼入 `body["messages"][*]["content"]` | `src/octop_memory/application/config.py:70-91` / `src/octop_memory/pipeline/extractor/__init__.py:276-281` |
| `call_llm(prompt, system, temperature, response_format)` | `json` 时注入 `{"type":"json_object"}`，否则省略该键 | 同上 | `body["messages"]` / `["stream"]` / `["temperature"]` / `["max_tokens"]` / `["response_format"]` | `src/octop_memory/ports/llm/openai_compat.py:141-156` |

#### B. LLM 返回字典 → 上游结果回填映射

| 下游返回键路径（类型） | 判空 / 兜底 / 格式转换逻辑 | 回填目标字段 | 解包源码锚点（`路径:行号`） |
|---|---|---|---|
| `choices[0].message.content` (`str`) | 必须字符串；否则抛 `LLMClientError` | 抽取器解析为 `Candidate`，晋升 hook 解析为判定 JSON | `src/octop_memory/ports/llm/openai_compat.py:208-214` |
| `data[0].embedding`（OpenAI）/ `embedding`（Ollama） | `list(...)`，不做维度校验 | `VectorIndex.upsert` 的 `embedding` | `src/octop_memory/storage/vector/embeddings.py:121` / `:184` |

## 3. 通用字典拼装模式与幂等去重键

- **公共信封构造器**：`base_payload`（`src/octop_memory/server/mcp.py:310`）固定包裹 `{"source": ..., "source_host": ..., "caller": token_id}`，所有 capture 事件 `payload` 都 `{**item_payload, **base_payload}`（`:343`）。
- **上下文 ContextVar 注入器**：`TokenAuthMiddleware`（`src/octop_memory/server/app.py:63-68`）把 space/scopes/token/client 写入四个 `ContextVar`，各 MCP 工具用 `_current_*.get()` 读取，不通过函数参数逐层传递。
- **分批/限流器**：`_chunk_events`（`src/octop_memory/pipeline/extractor/__init__.py:106`，100 事件 / 20000 估算字符）与 `_SlidingWindowLimiter`（`src/octop_memory/operations/migration/backfill.py:90`）；MCP `events` 硬上限 200（`mcp.py:313-314`）。
- **幂等去重键**：`_event_key`（`src/octop_memory/server/mcp.py:31-42`）以 `src_key` 优先、否则 `sha256(event_type+content+timestamp_iso)` 生成 `octop_event_key`，与库内 `known` 集合比对算 `skipped_duplicates`（`:369-383`）；这决定了「上游重复投递」不产生第二条事件字典。
- **映射边界**：以上装配均为本仓内部字典变形；真正发往外部下游的完整键表见 [LLM 网关契约](downstream/openai-compat-llm.md) 与 [嵌入服务契约](downstream/embedding-providers.md)，本页不复写其逐键字典。

## 4. 共变耦合与修改清单（Co-Change Checklist）

- **新增透传字段标准改动链（Agent Checklist）**：
  1. 入向 Schema/Tool 参数新增字段与校验：`src/octop_memory/server/mcp.py:270-282`（或对应 `contracts/api/*.md`）。
  2. 中间编排函数提取并映射键名/类型：`src/octop_memory/application/runtime.py:404`（capture）或 `:529`（extract）。
  3. 下游封装方法写入请求 `dict`：见 [LLM 网关契约](downstream/openai-compat-llm.md) 与 [嵌入服务契约](downstream/embedding-providers.md)。
  4. 如需回显，更新响应序列化函数：`src/octop_memory/server/mcp.py:432-444` 或 `src/octop_memory/application/dashboard_data.py`。
  5. 更新下游 Mock 夹具并运行回归单测：`pytest tests/test_server.py tests/test_bridge_extract.py tests/test_llm_openai_compat.py`。
