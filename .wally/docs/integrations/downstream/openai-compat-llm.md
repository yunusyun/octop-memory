---
kind: downstream-contract
scope: openai-compat-llm-gateway
status: draft
origin: generated
source_paths: [src/octop_memory/ports/llm/openai_compat.py, src/octop_memory/ports/llm/_protocol.py, src/octop_memory/application/runtime.py, src/octop_memory/adapters/bridge/server.py, src/octop_memory/pipeline/extractor/__init__.py, src/octop_memory/pipeline/promotion/llm_hook.py, src/octop_memory/pipeline/page/regenerator.py, src/octop_memory/pipeline/episode/__init__.py, src/octop_memory/pipeline/episode/digest.py]
symbols: [OpenAICompatClient, call_llm, from_config, _parse_chat_completion, LLMClient, LLMClientError, NoopLLMClient, _build_llm_client, CandidateExtractor, ModelEscalationHook, regenerate_page, generate_digest]
upstream: [integrations/index.md, integrations/topology-and-mapping.md]
downstream: []
---

# 下游出向接口契约：OpenAI 兼容 Chat Completions 网关

本仓唯一的模型推理出向面。`src/octop_memory/ports/llm/openai_compat.py:51` 的 `OpenAICompatClient` 把抽取、晋升歧义升级、实体页重生成、情景/摘要补全统一编译为 OpenAI 风格 `POST {base_url}/chat/completions` 请求；服务端实现（OpenAI / DeepSeek / Qwen / vLLM / LM Studio / 内部网关）不在本仓内，属外部黑盒（见 [认知边界](../../operations/boundary.md)）。无配置时降级为 `NoopLLMClient`，抽取返回 `failure_reason` 而不报错（[错误码字典](../../contracts/error-codes.md)）。

## 1. 封装定位与连接契约

| 契约项 | 精确值 / 规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| 本仓业务封装文件 | `src/octop_memory/ports/llm/openai_compat.py` | 业务请求字典组装与返回解包层 |
| 底层传输底座 | 标准库 `urllib.request.Request` + `urlopen`（无第三方 HTTP 依赖） | `src/octop_memory/ports/llm/openai_compat.py:168-170` |
| 协议接口 | `LLMClient.call_llm`（Protocol） | `src/octop_memory/ports/llm/_protocol.py:50` |
| 端点路径 | `f"{self._base_url}/chat/completions"`，`base_url` 末尾斜杠去除（`:89`） | `src/octop_memory/ports/llm/openai_compat.py:158` |
| 配置来源 | bridge `--config-json` 的 `llm` 块（`src/octop_memory/adapters/bridge/server.py:127`），经 `_parse_bridge_config`（`:297`）构造 `MemoryRuntimeConfig.llm` | `src/octop_memory/ports/llm/openai_compat.py:104` (`from_config`) |
| 客户端装配 | `_build_llm_client`：无 endpoint/base_url 或配置损坏均降级 `NoopLLMClient` | `src/octop_memory/application/runtime.py:938` |
| 公共请求信封 | `{"model": str, "messages": [{"role": "system"|"user", "content": str}], "stream": false, ...可选}` | `src/octop_memory/ports/llm/openai_compat.py:141-156` |
| 鉴权头 | 仅当 `self._api_key` 非空才写 `Authorization: Bearer <key>`；`Content-Type: application/json` 恒有 | `src/octop_memory/ports/llm/openai_compat.py:160-162` |
| 密钥来源 | `api_key`（内联，不推荐）或 `api_key_env`，默认 `OCTOPMEMORY_LLM_API_KEY`（`:39`） | `src/octop_memory/ports/llm/openai_compat.py:98-101` |
| 成功判定 | HTTP 2xx 且 `choices[0].message.content` 为字符串 | `src/octop_memory/ports/llm/openai_compat.py:200-214` |
| 超时与重试 | `timeout_seconds=60.0`，`max_retries=2`，退避 `base * 2**n`（`retry_backoff_seconds=1.0`），重试状态集合 `{408,429,500,502,503,504}`（`:48`） | `src/octop_memory/ports/llm/openai_compat.py:73-96` / `:165-192` |
| 降级边界 | `LLMClientError` 由抽取器/晋升工人捕获，绝不冒泡到用户回复（ADR-038） | `src/octop_memory/ports/llm/_protocol.py:87-92` |

## 2. 本仓上游调用方反查表（Who Calls This Wrapper）

> 修改 `call_llm` 签名、请求字典键或返回解包规则前，必须逐一核对以下全部调用点。

| 本仓封装方法 | 上游调用模块与函数 | 所属业务流 / 接口 | 调用点锚点（`路径:行号`） |
|---|---|---|---|
| `call_llm(tier="light", response_format="json")` | `CandidateExtractor._call_with_retry` | [抽取流程](../../business/wf-capture-extract-promote.md) / `candidate extract`、`memory_extract` | `src/octop_memory/pipeline/extractor/__init__.py:276-281` |
| `call_llm(response_format="json", temperature=0.0)` | `ModelEscalationHook._safe_complete` | 晋升五检歧义升级 | `src/octop_memory/pipeline/promotion/llm_hook.py:217-223` |
| `call_llm(tier="heavy", response_format="json")` | `regenerate_page` | 脏页重生成 `page regen` | `src/octop_memory/pipeline/page/regenerator.py:166-169` |
| `call_llm(tier="light", response_format="json")` | `EpisodeExtractor` | Episode 抽取（并行旁路） | `src/octop_memory/pipeline/episode/__init__.py:156-161` |
| `call_llm(tier="heavy", temperature=0.3)` | `generate_digest` | 周期摘要 `digest generate` | `src/octop_memory/pipeline/episode/digest.py:338` |
| `from_config(cfg)` | `_build_llm_client` | bridge 启动装配 | `src/octop_memory/application/runtime.py:938-955` |

## 3. 封装方法总清单

| 序号 | 封装函数签名 | 下游目标命令字 / `METHOD Path` | 读写类型 | 幂等 / 重试 / 单批上限 | 定义锚点（`路径:行号`） |
|---|---|---|---|---|---|
| 1 | `call_llm(prompt, *, tier="light", system=None, max_tokens=None, temperature=None, response_format="text") -> str` | `POST /chat/completions` | 出向只写（不改本仓库） | 重试 `max_retries` 次；调用方抽取按 100 事件 / 20000 字符分批 | `src/octop_memory/ports/llm/openai_compat.py:131-197` |
| 2 | `OpenAICompatClient.from_config(cfg) -> OpenAICompatClient` | 本地构造（无网络） | 读配置 | 缺 `endpoint`/`model` 抛 `LLMClientError`（`:114-117`） | `src/octop_memory/ports/llm/openai_compat.py:104-129` |
| 3 | `_parse_chat_completion(payload_bytes) -> str` | 本地解包 | 纯函数 | 非 JSON 或形状异常均抛 `LLMClientError` | `src/octop_memory/ports/llm/openai_compat.py:200-214` |

## 4. 逐方法请求字典与响应解包契约（Full Dict Schemas）

### 4.1 `call_llm` → `POST /chat/completions`（`src/octop_memory/ports/llm/openai_compat.py:131-197`）

#### A. 发往下游的组装字典表（Outbound Payload Dict）

```json
{
  "model": "light-tier-model-id",
  "messages": [
    {"role": "system", "content": "optional system prompt"},
    {"role": "user", "content": "prompt"}
  ],
  "stream": false,
  "temperature": 0.0,
  "max_tokens": 2048,
  "response_format": {"type": "json_object"}
}
```

| 下游字典键路径 | 类型 | 必填条件 | 默认值 / 固定值 | 值来源与转换逻辑（含动态透传说明） | 组装行号 |
|---|---|---|---|---|---|
| `model` | `str` | 必填 | `self._models["light"]` 或 `["heavy"]` | `self._models.get(tier, self._models["light"])`（`src/octop_memory/ports/llm/openai_compat.py:90-93`）；`heavy` 默认回落 `model`，可由 `model_heavy` 覆盖 | `:147` |
| `messages` | `list[dict]` | 必填 | 至少 1 条 user 消息 | `system` 非空时先追加 `{"role":"system","content":system}`（`:142-143`），再追加 `{"role":"user","content":prompt}`（`:144`） | `:141-144` |
| `messages[].role` | `str` | 必填 | `"system"` / `"user"` | 常量字面量 | `:143-144` |
| `messages[].content` | `str` | 必填 | — | 直接取入参 `system` / `prompt`，不做模板包装 | `:143-144` |
| `stream` | `bool` | 必填 | 固定 `false` | 常量字面量，禁用流式 | `:149` |
| `temperature` | `float` | `is not None` 才写入 | 不传该键（由服务端默认） | `float(temperature)`；抽取器默认 `0.0`（`src/octop_memory/pipeline/extractor/__init__.py:173`），摘要 `0.3`（`src/octop_memory/pipeline/episode/digest.py:338`） | `:151-152` |
| `max_tokens` | `int` | `is not None` 才写入 | 不传该键 | `int(max_tokens)`；抽取器默认 `DEFAULT_EXTRACT_MAX_TOKENS=2048`（`src/octop_memory/ports/llm/_protocol.py:24`） | `:153-154` |
| `response_format` | `dict` | `response_format == "json"` 才写入 | 不传该键 | `{"type": "json_object"}` 固定结构；取值 `"text"` 时完全省略该键 | `:155-156` |
| `Header: Content-Type` | `str` | 必填 | `"application/json"` | 常量 | `:160` |
| `Header: Authorization` | `str` | `self._api_key` 非空才写入 | 不传该头 | `f"Bearer {self._api_key}"`；本地网关无 key 时不发送 | `:161-162` |
| Body 编码 | `bytes` | 必填 | — | `json.dumps(body, ensure_ascii=False).encode("utf-8")` | `:159` |

#### B. 下游返回字典与解包规则表（Response Unpacking）

| 下游返回键路径 | 类型 | 本仓提取、判空兜底与转换规则 | 解包行号 |
|---|---|---|---|
| （顶层） | `dict` | `json.loads(payload_bytes.decode("utf-8"))`；解析失败抛 `LLMClientError("non-JSON response")` | `src/octop_memory/ports/llm/openai_compat.py:202-204` |
| `choices` | `list` | 取 `choices[0]`；`KeyError/IndexError/TypeError` 统一抛 `LLMClientError("unexpected response shape")` | `:206-210` |
| `choices[0].message.content` | `str` | 必须为字符串，否则抛 `LLMClientError("message.content is not a string")`；原样返回，不剥离包装 | `:208-214` |
| HTTP 错误体 | `bytes` | `HTTPError` 时读取最多 500 字符作为 `body_excerpt` 拼入异常消息，不写入业务数据 | `:172-180` |

#### C. 下游错误码拦截与翻译

| 下游错误码 / 条件 | 下游语义 | 本仓转换后的异常 / 错误码 / 兜底返回值 | 代码行号 |
|---|---|---|---|
| `HTTP 408 / 429 / 5xx`（`{408,429,500,502,503,504}`） | 瞬态故障 | 记 warning 后 `continue` 重试；耗尽后抛最后一次 `LLMClientError` | `src/octop_memory/ports/llm/openai_compat.py:48` / `:181-183` / `:196-197` |
| 其它 4xx（含 401） | 鉴权/参数错误 | 立即 `raise LLMClientError`，不重试 | `:184` |
| `TimeoutError` | 读超时 | `LLMClientError("request ... timed out after {timeout}s")` 并重试 | `:185-188` |
| `urllib.error.URLError` | 网络不可达 | `LLMClientError("network error reaching ...")` 并重试 | `:189-192` |
| 抽取器捕获 `LLMClientError` | 模型不可用 | 该批置 `failure_reason="LLM call failed: ..."`，整轮抽取不推进游标 | `src/octop_memory/pipeline/extractor/__init__.py:290` / `:250` |
| 晋升 hook 捕获异常 | 歧义升级失败 | `_safe_complete` 返回 `None`，上游按「uncertain」处理，不静默丢弃 | `src/octop_memory/pipeline/promotion/llm_hook.py:217-228` |
| 配置缺失/损坏 | 无模型 | `_build_llm_client` 返回 `NoopLLMClient`；抽取结果 `failure_reason`，capture/FTS 仍可用 | `src/octop_memory/application/runtime.py:938-955` / `src/octop_memory/ports/llm/_protocol.py:95-114` |

## 5. 共变耦合与修改清单（Co-Change Playbook）

- **给请求字典新增键**：改 `src/octop_memory/ports/llm/openai_compat.py:146-156` → 核对第 2 节全部 6 个调用点是否需传新参 → 更新 [参数组装映射](../topology-and-mapping.md) → 更新单测桩 `pytest tests/test_llm_openai_compat.py tests/test_extractor.py`。
- **改返回解包字段**：改 `_parse_chat_completion`（`:200`）→ 同步 `LLMClient` 协议文档（`src/octop_memory/ports/llm/_protocol.py:50-84`）与 `ModelEscalationHook._safe_json_object`（`src/octop_memory/pipeline/promotion/llm_hook.py:230`）。
- **特殊协议陷阱**：`api_key` 绝不能内联在 `--config-json`（会出现在 `ps` 输出），一律走 `api_key_env`（`src/octop_memory/ports/llm/openai_compat.py:39-46`）；`stream` 固定 `false`，调用方不处理 SSE；`response_format="json"` 只是请求结构化输出，服务端仍可能返回非 JSON 文本，解析层必须继续校验。
- **改重试/超时默认值**：`src/octop_memory/ports/llm/openai_compat.py:73-96` → 同步 `PROJECT_MAP.md` 运行时设置表、`tests/test_llm_client.py` 与排障 Runbook 的超时症状分支（[Runbook](../../operations/runbook-and-observability.md)）。
