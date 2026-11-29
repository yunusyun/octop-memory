---
kind: workflow
scope: WF-04
status: draft
origin: generated
source_paths: [src/octop_memory/operations/migration/export.py, src/octop_memory/operations/migration/import_.py, src/octop_memory/operations/migration/rename.py, src/octop_memory/operations/migration/preview.py, src/octop_memory/operations/migration/backfill.py, src/octop_memory/operations/migration/portable/sources.py, src/octop_memory/operations/migration/portable/packer.py, src/octop_memory/operations/migration/portable/adopter.py, src/octop_memory/operations/migration/portable/doctor.py, src/octop_memory/operations/migration/portable/models.py, src/octop_memory/adapters/cli/migration_cmd.py, src/octop_memory/adapters/cli/portable_cmd.py]
symbols: [export_namespace, import_namespace, plan_rename, apply_rename, render_rename_plan, backfill_namespace, list_sources, pack, adopt, doctor, SourceInfo, DEFAULT_RATE_LIMIT_PER_MINUTE, DEFAULT_OPENCLAW_CONFIG]
upstream: [business/index.md, architecture/ui-and-cli.md]
downstream: [architecture/data-and-adapter.md, operations/dev-and-test.md]
---

# WF-04 · 导出导入、命名空间迁移与便携包

触发条件是 CLI `export` / `import` / `migrate` / `backfill` / `portable *`；业务目标是把某命名空间的 L0–L4 记录迁移到另一后端、另一 namespace 或另一宿主，且不破坏证据引用与审计链。所有操作都是显式命令驱动、先预览后应用、默认不自动搬移数据；`.hmpkg` 文件含记忆数据，禁止进源码控制（`README.md:164`）。CLI 全量命令见 [CLI 命令契约](../contracts/api/cli-commands.md)，宿主路径边界见 [宿主进程契约](../integrations/downstream/host-processes.md)。

## 1. 符号级端到端执行调用树（End-to-End Symbolic Call Tree）

```text
Trigger: octop-memory export / import / migrate / backfill / portable list-sources|pack|adopt|doctor
  ├─ [分支 A: JSONL 导出] export_namespace (src/octop_memory/operations/migration/export.py:249)
  │    ├─ _iter_table_rows (export.py:71) 逐表读，_coerce (export.py:200) 转 JSON 可序列化
  │    ├─ _write_record (export.py:239) 写一行 {"table": ..., "data": {...}}
  │    └─ _open_output (export.py:227) 可选 gzip
  ├─ [分支 B: JSONL 导入] import_namespace (src/octop_memory/operations/migration/import_.py:332)
  │    ├─ _iter_records (import_.py:88) 逐行解析 + 行号校验
  │    ├─ _build_raw_event/_build_candidate/_build_atom/_build_entity/_build_alias/
  │    │    _build_entity_page/_build_active_entity/_build_journal (import_.py:123-250)
  │    └─ _apply_row (import_.py:252) 按 table 分派写入目标后端
  ├─ [分支 C: 命名空间改名] plan_rename (src/octop_memory/operations/migration/rename.py:141)
  │    ├─ _list_namespace_tables (rename.py:112) + _table_row_count (rename.py:127)
  │    ├─ render_rename_plan (src/octop_memory/operations/migration/preview.py:26) text/json 预览
  │    └─ apply_rename (rename.py:197) -> _rebuild_fts_and_triggers (rename.py:348)
  ├─ [分支 D: 历史回填] backfill_namespace (src/octop_memory/operations/migration/backfill.py:132)
  │    └─ DEFAULT_RATE_LIMIT_PER_MINUTE=30 (backfill.py:48) 控制模型调用节奏
  ├─ [分支 E: 便携包] portable list-sources (src/octop_memory/operations/migration/portable/sources.py:188)
  │    ├─ pack (src/octop_memory/operations/migration/portable/packer.py:127) 写 .hmpkg + manifest
  │    ├─ adopt (src/octop_memory/operations/migration/portable/adopter.py:177) 目标 host-rewrite + 迁移 journal
  │    └─ doctor (src/octop_memory/operations/migration/portable/doctor.py:212) 五项健康检查
  └─ [收尾] 目标 Memory 后端事务提交；meta 游标不随包迁移
```

## 2. 分阶段业务规则与分支判定表（Exact Code Rules & Thresholds）

| 阶段 | 负责函数（`路径:行号`） | 精确布尔条件 / 校验规则 / 阈值常量 | 命中分支行为 | 状态或数据副作用 |
|---|---|---|---|---|
| 源发现 | `list_sources` (`src/octop_memory/operations/migration/portable/sources.py:188`) | 默认扫 `~/.octop/agents/*/memory.sqlite`、`~/.octop-harness/*/memory.sqlite`，`extra_paths` 可追加 | 只发现列清单，不自动搬移 | 无写入 |
| OpenClaw 配置 | `DEFAULT_OPENCLAW_CONFIG = ~/.openclaw/openclaw.json` (`sources.py:32`) | 读 `plugins.entries.octopmemory.config` 的 namespace/db_path | 缺失回落默认 `openclaw__default` | 无写入 |
| schema 探测 | `_get_schema_version` (`sources.py:125`)、`_probe_db` (`sources.py:135`) | 读取每个 namespace 的 schema 版本与表行数 | 不兼容版本在 doctor 中标记 | 无写入 |
| 导出记录格式 | `_write_record` (`export.py:239`) | 每行一个 `{"table": "raw_events", "data": {...}}` | gzip 可选 | 生成 JSONL 文件 |
| 导入字段重建 | `_build_atom` 等 (`import_.py:123-250`) | 缺字段用 `_dt` (`import_.py:115`) 等兜底转换 | 非法行跳过并报错 | 目标库写入 |
| 改名预演 | `plan_rename` (`rename.py:141`) / `render_rename_plan` (`preview.py:26`) | 先列出全部 namespace 表与行数，生成预览 | 未 `apply` 前不写盘 | 无写入 |
| 改名覆盖保护 | `apply_rename(plan, *, allow_overwrite=False)` (`rename.py:197`) | 目标 namespace 已存在且未置 `allow_overwrite` | 拒绝覆盖，避免清空存量 | 无写入 |
| FTS 重建 | `_rebuild_fts_and_triggers` (`rename.py:348`) | 改名后重建 FTS 虚表与触发器 | 否则旧索引指向不存在的表 | 目标库 DDL |
| 回填限速 | `DEFAULT_RATE_LIMIT_PER_MINUTE=30` (`backfill.py:48`) | 每分钟最多 30 次模型调用 | 超限等待 | 生成候选 |
| 目标 host 改写 | `_rewrite_host_in_data` (`adopter.py:108`) | `--host-rewrite=target` 时改写 `RawEvent.host` | 未指定则保留原 host，doctor 可能提示 | 目标库写入 |
| 已导入幂等 | `_check_already_adopted` (`adopter.py:88`) | 目标库已有同 `source_namespace` + `packed_at` 的迁移 journal | 跳过重复 adopt | 无写入 |
| doctor 检查 | `doctor` (`doctor.py:212`) | schema 版本、FTS 索引、外键、journal 序列、召回冒烟五项 | 任一失败输出检查项 | 只读 |

## 3. 迁移计划状态机与合法迁移约束

```mermaid
stateDiagram-v2
    [*] --> discovered
    discovered --> planned: list_sources 或 plan_rename
    planned --> previewed: render_rename_plan
    previewed --> applied: 显式 apply 或 adopt
    previewed --> discovered: 预览未确认
    applied --> verified: doctor 五项通过
    applied --> failed: 目标冲突或写入失败
```

- **不可违反的业务不变量**：`apply_rename` 默认 `allow_overwrite=False`（`src/octop_memory/operations/migration/rename.py:197`），必须先读完整存量列表合并再写回，禁止只传新增项导致清空；便携包 `adopt` 用 `_check_already_adopted` (`src/octop_memory/operations/migration/portable/adopter.py:88`) 保证重复执行幂等。meta 中的 `extracted_ids/v1/{session}` 游标属源库进度，**不随 `.hmpkg` 迁移**，目标库需自行重建抽取进度。

## 4. 幂等、并发互斥与异常补偿回滚表

| 边界 / 故障场景 | 源码检测条件（`路径:行号`） | 保护/回滚/降级动作 |
|---|---|---|
| 目标 namespace 已存在 | `apply_rename` 的 `allow_overwrite` (`rename.py:197`) | 默认拒绝，需显式确认才覆盖 |
| 重复 adopt | `_check_already_adopted` (`adopter.py:88`) | 返回已导入标记，跳过写入 |
| JSONL 单行损坏 | `_iter_records` (`import_.py:88-113`) | 带行号报错，坏行跳过而非整批静默吞掉 |
| FTS 影子表残留 | `_is_fts_shadow` / `_is_fts_virtual` (`rename.py:96-101`) | 改名时识别并 `_rebuild_fts_and_triggers` 重建 |
| 缺 host 改写提示 | `adopter.py:348` 的 `consider using --host-rewrite=target` | 只告警不阻断，保留原 host 值 |
| 中途写失败 | 目标 `Memory` 后端事务 | 事务回滚；`--dry-run` 路径完全不写盘 |
| 密钥/真实库误提交 | `.gitignore` 与 `README.md:164` | `.hmpkg`、临时库、导出 JSONL 一律不进源码控制 |

## 5. 共变耦合与修改清单（Agent Co-Change Playbook）

- **修改本流程业务规则时必查联动点**：
  1. 入向命令与选项：`src/octop_memory/adapters/cli/migration_cmd.py:46-260`、`src/octop_memory/adapters/cli/portable_cmd.py:19-230`。
  2. 记录序列化与重建：`src/octop_memory/operations/migration/export.py:200-249`、`src/octop_memory/operations/migration/import_.py:123-332`。
  3. 后端兼容：任何表/字段变更必须同时改 `src/octop_memory/storage/backends/sqlite.py` 与 `postgres.py`，并跑 `tests/test_backend_parity.py`。
  4. 必跑回归：`pytest tests/test_cli_migration_gc.py tests/test_backend_parity.py` 及便携包相关用例。
- 新增记录类型：必须在 `_write_record` 的 table 白名单、`_apply_row` 的分派分支与 `SourceInfo`/`manifest` 模型（`src/octop_memory/operations/migration/portable/models.py`）三处同步登记。
- 调整宿主默认路径：联动 [宿主进程契约](../integrations/downstream/host-processes.md) 与 [部署与运行时](../operations/deployment-and-runtime.md) 的目录树，并确认 `HERMES_HOME` / `OCTOP_MEMORY_DIR` 在 [配置全集](../contracts/configuration.md) 中一致。
