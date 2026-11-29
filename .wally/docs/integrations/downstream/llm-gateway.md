---
kind: downstream-contract
scope: llm-gateway
status: draft
origin: generated
source_paths: [src/octop_memory/ports/llm/openai_compat.py, src/octop_memory/ports/llm/_protocol.py, src/octop_memory/application/runtime.py, src/octop_memory/pipeline/extractor/prompts.py, src/octop_memory/pipeline/promotion/llm_hook.py, src/octop_memory/pipeline/page/regenerator.py]
symbols: [OpenAICompatClient, DEFAULT_LLM_API_KEY_ENV, LLMClient, LLMClientError, NoopLLMClient, _parse_chat_completion, from_config, call_llm, _build_llm_client]
upstream: [integrations/index.md, integrations/topology-and-mapping.md]
downstream: []
---

# 下游出向接口契约：OpenAI 兼容 LLM 网关

`llm-gateway` 提供候选抽取、晋升升级与实体页再生成所需的 chat-completions 能力。本仓业务封装文件是 `src/octop_memory/ports/llm/openai_compat.py`，用标准库 `urllib` 发 HTTP（无第三方 SDK 依赖），刻意对齐 OpenAI/DeepSeek/Qwen DashScope/vLLM/LM Studio 的 wire 格式。公共成功判定是 `HTTP 200` 且 `payload["choices"][0]["message"]["content"]` 为字符串；下游系统清单见 [上下游集成总览](../index.md)，字段级透传链见 [参数组装与字段映射矩阵](../topology-and-mapping.md)。

## 1. 封装定位与连接契约

| 契约项 | 精确值 / 规则 | 源码锚点（`路径:行号`） |
|---|---|---|
| 本仓业务封装文件 | `src/octop_memory/ports/llm/openai_compat.py` | 业务请求字典组装与返回解包层 |
| 底层传输基类 | `LLMClient` Protocol（`call_llm`） | `src/octop_memory/ports/llm/_protocol.py:34-84` |
| 端点与超时配置键 | `endpoint`（别名 `base_url`）、`timeout_seconds=60.0`、`max_retries=2` | `src/octop_memory/ports/llm/openai_compat.py:73-83`,`:112-129` |
| 公共请求信封格式 | `POST {base_url}/chat/completions`，JSON body 见第 4 节 | `src/octop_memory/ports/llm/openai_compat.py:146-168` |
| 鉴权头 | 有 key 时 `Authorization: Bearer` 加环境变量取到的值，无 key 不发该头 | `src/octop_memory/ports/llm/openai_compat.py:160-162` |
| 下游成功判定条件 | `resp` 可读且响应 JSON 含 `choices[0].message.content` 字符串 | `src/octop_memory/ports/llm/openai_compat.py:170-194`,`:200-214` |
| 可重试状态码集合 | `_RETRYABLE_HTTP_STATUS = {408, 429, 500, 502, 503, 504}` | `src/octop_memory/ports/llm/openai_compat.py:48` |
| 默认密钥环境变量 | `DEFAULT_LLM_API_KEY_ENV = "OCTOPMEMORY_LLM_API_KEY"` | `src/octop_memory/ports/llm/openai_compat.py:39-46` |
| tier 模型映射 | `{"light": model, "heavy": model_heavy or model}` | `src/octop_memory/ports/llm/openai_compat.py:90-93` |

## 2. 本仓上游调用方反查表（Who Calls This Wrapper）

> 修改本文件任一方法签名或返回值前，必须逐一核对以下全部调用点。

| 本仓封装方法 | 上游调用模块与函数 | 所属业务流 / 接口 | 调用点锚点（`路径:行号`） |
|---|---|---|---|
| `OpenAICompatClient.from_config` | `MemoryRuntime._build_llm_client` | 桥/独立服务装配期 | `src/octop_memory/application/runtime.py:938-955` |
| `call_llm(tier="light")` | `CandidateExtractor.extract` | `WF-01` 候选抽取 | `src/octop_memory/pipeline/extractor/__init__.py:158-337` |
| `call_llm(tier="light")` | `ModelEscalationHook` 实体消歧 | 晋升五检查之 check_entity | `src/octop_memory/pipeline/promotion/llm_hook.py:110` |
| `call_llm(tier="heavy")` | 页面再生成 / 每日合并 | `WF-03` 页面、consolidate | `src/octop_memory/pipeline/page/regenerator.py` |
| `call_llm` | `render_prompt` 生成的 prompt | `v2.6` 抽取提示 | `src/octop_memory/pipeline/extractor/prompts.py:471-501` |
| `LLMClientError` | 抽取器 / 晋升 Worker 捕获 | 降级为 `failure_reason` / `needs_review` | `src/octop_memory/ports/llm/_protocol.py:87-92`、`src/octop_memory/application/runtime.py:576` |
| `NoopLLMClient.call_llm` | 无 LLM 配置时的兜底 | L0 捕获 + FTS 仍可用 | `src/octop_memory/ports/llm/_protocol.py:95-114` |

## 3. 封装方法总清单

| 序号 | 封装函数签名 | 下游目标命令字 / `METHOD Path` | 读写类型 | 幂等 / 重试 / 单批上限 | 定义锚点（`路径:行号`） |
|---|---|---|---|---|---|
| 1 | `from_config(cfg: dict) -> OpenAICompatClient` | 本地构造（不发请求） | — | 缺 `endpoint`/`model` 抛 `LLMClientError` | `src/octop_memory/ports/llm/openai_compat.py:103-129` |
| 2 | `call_llm(prompt, *, tier="light", system=None, max_tokens=None, temperature=None, response_format="text") -> str` | `POST {base_url}/chat/completions` | 写（有副作用于远端计费） | 非幂等；2 次重试仅对网络/超时/408/429/5xx | `src/octop_memory/ports/llm/openai_compat.py:131-197` |
| 3 | `_parse_chat_completion(payload_bytes) -> str` | 本地解包 | 读 | 非 JSON / 形状异常抛 `LLMClientError` | `src/octop_memory/ports/llm/openai_compat.py:200-214` |

## 4. 逐方法请求字典与响应解包契约（Full Dict Schemas）

> 严禁省略字典内部键：下表列出源码中实际构造发往下游的每一个 `dict` Key（含条件分支才塞入的 Key）及返回提取 Key。

### 4.1 `OpenAICompatClient.from_config(cfg)` → 本地构造（`src/octop_memory/ports/llm/openai_compat.py:103-129`）

#### A. 入向配置字典表

```json
{
  "endpoint": "https://api.openai.com/v1",
  "model": "extract-small",
  "model_heavy": "regen-large",
  "api_key_env": "OCTOPMEMORY_LLM_API_KEY",
  "timeout_seconds": 60,
  "max_retries": 2
}
```

| 配置字典键 | 类型 | 必填条件 | 默认值 / 固定值 | 值来源与转换逻辑 | 组装行号 |
|---|---|---|---|---|---|
| `endpoint` / `base_url` | `str` | 必填（二选一） | — | `cfg.get("endpoint") or cfg.get("base_url")`，非字符串或空抛错 | `:112-115` |
| `model` | `str` | 必填 | — | `cfg.get("model")`，非字符串或空抛错 | `:113-117` |
| `model_heavy` | `str` | 可选 | 回落 `model` | 非空字符串才写入 `kwargs` | `:119-120` |
| `api_key` | `str` | 可选 | — | 不推荐；argv 可见，优先 `api_key_env` | `:121-122` |
| `api_key_env` | `str` | 可选 | `OCTOPMEMORY_LLM_API_KEY` | 非空字符串才写入 `kwargs` | `:123-124` |
| `timeout_seconds` | `int|float` | 可选 | `60.0` | `float(cfg["timeout_seconds"])` | `:125-126` |
| `max_retries` | `int` | 可选 | `2` | `cfg["max_retries"]` 原值 | `:127-128` |

### 4.2 `call_llm(...)` → `POST /chat/completions`（`src/octop_memory/ports/llm/openai_compat.py:131-197`）

#### A. 发往下游的组装字典表（Outbound Payload Dict）

```json
{
  "model": "extract-small",
  "messages": [
    {"role": "system", "content": "You are a memory extractor."},
    {"role": "user", "content": "Extract durable facts from the events below."}
  ],
  "stream": false,
  "temperature": 0.0,
  "max_tokens": 2048,
  "response_format": {"type": "json_object"}
}
```

| 下游字典键路径 | 类型 | 必填条件 | 默认值 / 固定值 | 值来源与转换逻辑（含动态透传说明） | 组装行号 |
|---|---|---|---|---|---|
| `model` | `str` | 必填 | `light` 模型 | `self._models.get(tier, self._models["light"])` | `:147` |
| `messages` | `list[dict]` | 必填 | — | 固定 `messages` 列表 | `:141-148` |
| `messages[0].role` | `str` | `if system:` 才存在 | `"system"` | 常量字面量 | `:143` |
| `messages[0].content` | `str` | `if system:` 才存在 | — | `system` 参数原值 | `:143` |
| `messages[last].role` | `str` | 必填 | `"user"` | 常量字面量 | `:144` |
| `messages[last].content` | `str` | 必填 | — | `prompt` 参数原值 | `:144` |
| `stream` | `bool` | 必填 | `False` | 常量字面量 | `:149` |
| `temperature` | `float` | `if temperature is not None` | 不传该键 | `float(temperature)` | `:151-152` |
| `max_tokens` | `int` | `if max_tokens is not None` | 不传该键 | `int(max_tokens)` | `:153-154` |
| `response_format.type` | `str` | `if response_format == "json"` | 不传该键 | 固定 `{"type": "json_object"}` | `:155-156` |
| `headers.Content-Type` | `str` | 必填 | `"application/json"` | 常量字面量 | `:160` |
| `headers.Authorization` | `str` | `if self._api_key` | 不传该头 | `f"Bearer {self._api_key}"` | `:161-162` |
| URL path | `str` | 必填 | `/chat/completions` | `f"{self._base_url}/chat/completions"` | `:158` |

#### B. 下游返回字典与解包规则表（Response Unpacking）

| 下游返回键路径 | 类型 | 本仓提取、判空兜底与转换规则 | 解包行号 |
|---|---|---|---|
| `choices` | `list` | 缺键或空列表 → 抛 `LLMClientError("unexpected response shape")` | `:208-210` |
| `choices[0].message.content` | `str` | 非字符串 → 抛 `LLMClientError("message.content is not a string")`；否则直接返回该字符串 | `:208-214` |
| 响应体整体 | `bytes` | 非 JSON → 抛 `LLMClientError("non-JSON response")` 并截取前 300 字节 | `:200-204` |
| `HTTPError.code` | `int` | 属 `_RETRYABLE_HTTP_STATUS` 则重试，否则抛 `LLMClientError` 并附响应体前 500 字符 | `:172-184` |

#### C. 下游错误码拦截与翻译

| 下游错误码 / 条件 | 下游语义 | 本仓转换后的异常 / 错误码 / 兜底返回值 | 代码行号 |
|---|---|---|---|
| `HTTP 408 / 429 / 5xx` | 瞬态失败 | 指数退避 `base * 2**n` 后重试，耗尽仍抛 `LLMClientError` | `:166-167`,`:181-183` |
| `HTTP 4xx`（非重试集合） | 鉴权/参数错误 | 立即抛 `LLMClientError`，上游收敛为 `failure_reason` | `:184` |
| `TimeoutError` | 读超时 | 重试；耗尽抛 `LLMClientError("... timed out after {timeout}s")` | `:185-188` |
| `URLError` | 网络不可达 | 重试；耗尽抛 `LLMClientError("network error reaching...")` | `:189-192` |
| 非 JSON / 形状异常 | 网关返回不合规 | `LLMClientError`，不猜测字段 | `:200-214` |

## 5. 共变耦合与修改清单（Co-Change Playbook）

- **给该下游方法新增入参键**：改 `src/octop_memory/ports/llm/openai_compat.py:146-162` 字典拼装 → 核对第 2 节全部上游调用点传参（`CandidateExtractor`、`ModelEscalationHook`、页面再生成）→ 更新 [参数组装与字段映射矩阵](../topology-and-mapping.md) 场景 B → 更新单测桩 `tests/test_llm_openai_compat.py` 并执行 `pytest tests/test_llm_openai_compat.py`。
- **修改重试/超时策略**：同步 [配置项全集](../../contracts/configuration.md) 的 `timeout_seconds`/`max_retries` 表与 [错误码字典](../../contracts/error-codes.md) 的下游翻译矩阵，确认 `_RETRYABLE_HTTP_STATUS` 变更不会把 401 误判为可重试。
- **特殊协议陷阱**：`api_key` 内联会随 `--config-json` 出现在 `ps` 输出，部署必须用 `api_key_env`（`src/octop_memory/ports/llm/openai_compat.py:39-46`）；`response_format="json"` 只是追加 `response_format` 键，下游若不支持仍返回字符串，由 `src/octop_memory/pipeline/extractor/parser.py:89-151` 负责抽 JSON；`tier="heavy"` 未配置 `model_heavy` 时静默回落 `light` 模型。
- **关联页面**：无模型降级链见 [错误码字典](../../contracts/error-codes.md)，抽取游标事务见 [核心引擎](../../architecture/core-engine.md)，黑盒边界见 [认知边界声明](../../operations/boundary.md)。
