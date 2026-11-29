---
kind: workflow
scope: WF-04
status: draft
origin: generated
source_paths: [src/octop_memory/operations/migration/__init__.py, src/octop_memory/operations/migration/export.py, src/octop_memory/operations/migration/import_.py, src/octop_memory/operations/migration/rename.py, src/octop_memory/operations/migration/preview.py, src/octop_memory/operations/migration/backfill.py, src/octop_memory/operations/migration/portable/sources.py, src/octop_memory/operations/migration/portable/packer.py, src/octop_memory/operations/migration/portable/adopter.py, src/octop_memory/operations/migration/portable/doctor.py, src/octop_memory/operations/migration/portable/models.py, src/octop_memory/adapters/cli/migration_cmd.py, src/octop_memory/adapters/cli/portable_cmd.py, src/octop_memory/storage/backends/namespace.py]
symbols: [EXPORT_VERSION, EXPORT_TABLES, export_namespace, import_namespace, plan_rename, apply_rename, render_rename_plan, backfill_namespace, list_sources, pack, adopt, doctor, SourceInfo, normalize_namespace]
upstream: [business/index.md, contracts/api-reference.md]
downstream: [business/domain-models/index.md, operations/deployment-and-runtime.md]
---

# WF-04 · 版本化 JSONL 迁移与 `.hmpkg` 便携包

本流程负责把记忆在不同后端/命名空间/宿主之间搬运：流式 JSONL 导出/导入、SQLite 命名空间改名（含 FTS 影子表与触发器）、历史会话抽取回填，以及跨宿主的 `.hmpkg` 打包/采纳/体检。所有格式以 `EXPORT_VERSION`（`src/octop_memory/operations/migration/__init__.py:24`）为破坏性变更通道，`.hmpkg` 只含记忆数据，须排除出源码控制。CLI 契约见 [CLI 命令页](../contracts/api/cli-commands.md)。

## 1. 符号级端到端执行调用树（End-to-End Symbolic Call Tree）

```text
Trigger A: memory export (src/octop_memory/adapters/cli/migration_cmd.py:46)
  -> export_namespace (src/octop_memory/operations/migration/export.py:249)
       ├─ [header] _write_record(fp, "__header__", {created_at, namespace, tool_version}) (export.py:239)
       ├─ [stream] _iter_table_rows 逐表按 EXPORT_TABLES 顺序 (export.py:71 / migration/__init__.py:29)
       └─ [footer] "__footer__" {counts} -> ExportSummary (export.py:47)
Trigger B: memory import (src/octop_memory/adapters/cli/migration_cmd.py:84)
  -> _iter_records (src/octop_memory/operations/migration/import_.py:88) 逐行校验 v 与 table
       ├─ [build] _build_raw_event/_build_candidate/_build_atom/_build_entity/... (import_.py:123-206)
       └─ [apply] 按依赖顺序写入目标 backend -> ImportSummary (import_.py:48)
Trigger C: memory migrate 改名 (src/octop_memory/adapters/cli/migration_cmd.py:161)
  -> plan_rename (src/octop_memory/operations/migration/rename.py:141) -> RenamePlan (:58)
       ├─ [preview] render_rename_plan (src/octop_memory/operations/migration/preview.py:26)
       └─ [apply] apply_rename(plan, allow_overwrite=False) (rename.py:197)
            ├─ 收集 FTS 影子表 (_collect_fts_tables :304) 与触发器 (_collect_triggers :320)
            └─ 事务内 ALTER TABLE + 重建触发器
Trigger D: portable list-sources / pack / adopt / doctor (src/octop_memory/adapters/cli/portable_cmd.py:30-229)
  -> list_sources (src/octop_memory/operations/migration/portable/sources.py:188) -> SourceInfo (models.py:73)
  -> pack (src/octop_memory/operations/migration/portable/packer.py:127) -> .hmpkg + manifest
  -> adopt (src/octop_memory/operations/migration/portable/adopter.py:177) -> AdoptSummary (models.py:145)
  -> doctor (src/octop_memory/operations/migration/portable/doctor.py:212) -> DoctorReport (models.py:202)
Trigger E: backfill (src/octop_memory/adapters/cli/migration_cmd.py:225)
  -> backfill_namespace (src/octop_memory/operations/migration/backfill.py:132)
       └─ _SlidingWindowLimiter.acquire (backfill.py:106) 限流后按会话补跑抽取
```

## 2. 分阶段业务规则与分支判定表（Exact Code Rules & Thresholds）

| 阶段 | 负责函数（`路径:行号`） | 精确布尔条件 / 校验规则 / 阈值常量 | 命中分支行为（正常流 vs 拒绝/降级流） | 状态或数据副作用 |
|---|---|---|---|---|
| 信封版本 | `_iter_records`（`src/octop_memory/operations/migration/import_.py:88`） | 首行必须为 `{"v":1,"table":"__header__",...}`；`v` 与 `EXPORT_VERSION=1`（`migration/__init__.py:24`）比对 | 版本不兼容直接拒绝，不流式导入半包 | 无写入或整包回滚 |
| 表顺序 | `EXPORT_TABLES`（`src/octop_memory/operations/migration/__init__.py:29-38`） | 固定 8 表顺序：raw_events→candidates→entities→atoms→aliases→entity_pages→thread_active_entities→journal | 导入按此顺序解析，保证引用先于被引用 | 保持依赖闭包 |
| 流式与压缩 | `export_namespace`（`src/octop_memory/operations/migration/export.py:249`） / `_open_output`（`:227`） | 默认纯 JSONL；`--gzip` 或 `.gz` 后缀启用 gzip；`_write_record`（`:239`）逐行写 | 大命名空间不整库载入内存 | 无额外内存占用 |
| 改名冲突 | `RenamePlan.has_conflicts`（`src/octop_memory/operations/migration/rename.py:79`） | 目标命名空间表已存在 | 默认 `allow_overwrite=False` 拒绝；显式 `--overwrite` 才合并 | 事务内原子改名 |
| FTS 兼容 | `_is_fts_shadow` / `_is_fts_virtual`（`rename.py:96` / `:101`） | 识别 `{ns}_*_fts` 影子表与虚表 | 跳过虚表、随主表重建影子表与触发器（`:304` / `:320`） | 保证改名后 FTS 可用 |
| 命名空间规范化 | `normalize_namespace`（`src/octop_memory/storage/backends/namespace.py:10`） | 小写、非 `a-z0-9_` 替换为 `_` | `team-blue` 与 `team_blue` 归一为同一前缀，须分文件 | 注册时校验别名冲突（SERVER.md:34-40） |
| 便携包来源发现 | `list_sources`（`src/octop_memory/operations/migration/portable/sources.py:188`） | 默认扫 `~/.octop/agents/*/memory.sqlite` 与 `~/.octop-harness/*/memory.sqlite`；`extra_paths` 可追加 | 不自动搬数据，仅列 `SourceInfo`（`models.py:73`） | 只读 |
| 采纳幂等 | `_check_already_adopted`（`src/octop_memory/operations/migration/portable/adopter.py:88`） | 目标库已有相同 `source_namespace` + `packed_at` 的迁移 journal | 返回已采纳说明，不重复写入 | 无写入 |
| 采纳宿主改写 | `_rewrite_host_in_data`（`adopter.py:108`） / `_write_migration_journal`（`:145`） | 按 `host_kind` 重写 host 字段并留 journal | 保留来源可追溯 | 写 journal |
| 体检项 | `doctor`（`src/octop_memory/operations/migration/portable/doctor.py:212`） | schema 版本（`:46`）、FTS 索引（`:76`）、外键（`:123`）、journal 序列（`:156`）、召回冒烟（`:186`） | 任一失败即 `DoctorReport.all_passed()` 为假（`models.py:219`） | 只读诊断 |
| 回填限流 | `_SlidingWindowLimiter`（`src/octop_memory/operations/migration/backfill.py:90`） | `cap` + `window_seconds=60.0`，`acquire()` 返回等待秒数（`:106`） | 超限睡等，不并发压垮模型端点 | 仅补跑抽取 |

## 3. 实体状态机与合法迁移约束

```mermaid
stateDiagram-v2
    [*] --> discovered: list_sources 产出 SourceInfo
    discovered --> packed: pack 生成 .hmpkg 与 manifest
    packed --> validated: doctor 全部检查通过
    validated --> adopted: adopt 写入目标库并记迁移 journal
    packed --> exported: export_namespace 流式 JSONL
    exported --> imported: import_namespace 按依赖顺序写入
    adopted --> [*]
    imported --> [*]
```

- **不可违反的业务不变量**：JSONL 首行必须是 `__header__`，末行为 `__footer__` 且带 `counts`（`src/octop_memory/operations/migration/export.py:239`）；导入必须按 `EXPORT_TABLES` 顺序解析，否则外键式引用悬空；改名必须在一个事务内同步主表、FTS 影子表与触发器（`src/octop_memory/operations/migration/rename.py:197`）；`.hmpkg` 属数据产物，禁止提交进源码库。

## 4. 幂等、并发互斥与异常补偿回滚表

| 边界 / 故障场景 | 源码检测条件（`路径:行号`） | 保护/回滚/降级动作 |
|---|---|---|
| 导入中途格式错误 | `_iter_records`（`src/octop_memory/operations/migration/import_.py:88`） | 逐行校验 `v`/`table`，拒绝整包，不留半包数据 |
| 改名目标已存在 | `has_conflicts`（`src/octop_memory/operations/migration/rename.py:79`） | 默认拒绝；显式覆盖需调用方授权，事务失败整体回滚 |
| 重复采纳 | `_check_already_adopted`（`src/octop_memory/operations/migration/portable/adopter.py:88`） | 依据迁移 journal 判定，直接返回已采纳，不重复写入 |
| 体检失败 | `DoctorReport.all_passed`（`src/octop_memory/operations/migration/portable/models.py:219`） | 报告具体 `DoctorCheckResult`（`models.py:179`），不自动修复 |
| 回填触发模型限流 | `_SlidingWindowLimiter.acquire`（`src/octop_memory/operations/migration/backfill.py:106`） | 按 60 秒滑窗限速，失败可重跑且按会话去重 |
| 旧 PG 模式合并 | `Memory.merge_legacy_schema`（`src/octop_memory/core.py:1322`） | 跳过已存在 key，可能留下相似实体/分支两次；旧 schema 不删不改（见 [高危雷区](../operations/pitfalls-and-adr.md)） |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

- **修改本流程业务规则时必查联动点**：
  1. 格式版本与表集合：`src/octop_memory/operations/migration/__init__.py:24-38` → 同步 `export.py:249`、`import_.py:88` 与 `tests/test_migration_export_import.py`。
  2. 新增表/字段：必须同时改 `EXPORT_TABLES`、`_iter_table_rows`（`export.py:71`）、`_build_*`（`import_.py:123-206`）与两个后端 DDL；漏改即往返丢数据。
  3. 改名/命名空间：`src/octop_memory/operations/migration/rename.py:141` / `:197` 与 `src/octop_memory/storage/backends/namespace.py:10` → `pytest tests/test_migration_rename_preview.py tests/test_cli_migration_gc.py`。
  4. 便携包：`src/octop_memory/operations/migration/portable/{sources,packer,adopter,doctor}.py` 与 `models.py:73-222` → `pytest tests/test_portable_sources.py tests/test_portable_e2e.py`。
  5. 必跑闭环回归单测：`pytest tests/test_migration_export_import.py tests/test_migration_backfill.py tests/test_migration_rename_preview.py tests/test_portable_e2e.py`。
