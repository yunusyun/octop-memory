# AGENTS.md

Shared working agreement for coding agents. Start with the [README](README.md),
[documentation index](docs/README.md), and [CONTRIBUTING](CONTRIBUTING.md).
Engineering knowledge lives in `docs/agent/`; host setup lives in the
[integration guide](docs/integrations.md). Follow the clarification, implementation,
validation, and documentation loop below.
This file governs repository contributions. Hosts own the memory instructions,
workspace templates, and file-access policies used by their running agents.

## Project overview

`octop-memory` is an independently usable and releasable memory library, called at runtime
by Octop, octop-harness, and other hosts. Maintain it as a reusable memory foundation;
users need neither an Octop deployment nor adjacent repository checkouts.
This repository owns evidence-capture rules, fact extraction, recall, storage, and migration.
Upper layers own agent-turn wiring, execution scheduling, and product interfaces.
The core uses the standard library and SQLite; PostgreSQL, vector indexes, and LLMs use optional backends/interfaces.

- Public entry points: `Memory` (`core.py`) and `MemoryService` (`service.py`); shared orchestration is in `application/`.
- Business pipelines live in `pipeline/`, persistence in `storage/`, and CLI/JSON-RPC adapters in `adapters/`.
- `plugins/<host>/` adapts external hosts, currently OpenClaw, Hermes, and the terminal client installer in `plugins/harness`. New adapters reuse shared business logic.
- Find implementation and validation entry points in [PROJECT_MAP](docs/agent/PROJECT_MAP.md)
  and [TEST_MATRIX](docs/agent/TEST_MATRIX.md). Package paths above are relative to `src/octop_memory/`.

## Repository ownership and collaboration

Dependencies flow **Octop → octop-harness → octop-memory**; Octop's memory-management API also calls octop-memory directly.
Production code here must not depend on the other two repositories. Identify the owner of a behavior before editing;
a problem appearing in Octop's UI does not justify copying memory algorithms or agent-turn logic into Octop.

| Change | Primary repository | Check related consumers |
|---|---|---|
| Extraction results, promotion/conflict rules, recall sources/ranking, evidence, data contracts | octop-memory | Check Harness consumers and Octop's management API when public interfaces/results change. Algorithm fixes with unchanged interfaces need no duplicate implementations upstream. |
| Capture/extraction timing, prompt injection/replay, memory-tool binding, background review/maintenance, instance lifecycle | octop-harness | Reuse memory APIs; involve Octop for product switches, persisted settings, or status display. |
| Auxiliary-model selection, retries, timeouts, and configuration forwarding for Octop agents | octop-harness | Octop owns configuration UI/storage/mapping; memory owns the generic LLM protocol and algorithm budgets. Fix host calls rather than hiding failures with prompt changes. |
| Session loading of USER.md/MEMORY.md, agent write protection, runtime memory instructions | octop-harness | Octop owns user editing, owner permissions, and file saving; memory owns semantic reconciliation, conflict candidates, and recall suppression. |
| User memory settings, HTTP/CLI, permissions, memory/review UI, proactive-reminder product flows | Octop | Apply settings through Harness configuration/public memory APIs. Put new algorithms or generic turn behavior in the owning library. |
| Schema, SQL, namespaces, checkpoint encoding, migrations, generic space maintenance | octop-memory | Check Harness resource reuse/closure and Octop statistics, backup/restore, thread cleanup, and online-pause coordination. |
| OpenClaw/Hermes hooks, tool schemas, installation configuration | This repository's `plugins/<host>/` | Reuse this repository's Runtime; external hosts need no changes to octop-harness or Octop. |
| Terminal client hooks for Claude Code, Codex, Cursor, Kiro, and DSH | This repository's `plugins/harness` | Call an Octop memory MCP with a user token. Parse transcripts locally and send `memory_capture(events=...)`. DSH uses the native plugin. |

Do not confuse the two `MemoryRuntime` classes: this package's `application.runtime.MemoryRuntime`
is host-neutral orchestration; `octop_harness.memory.runtime.MemoryRuntime` adapts assembly and lifecycle to agents.
See the [repository integration map](docs/agent/PROJECT_MAP.md#repository-integration-map) for files and call chains.

For work spanning repositories:

1. State the primary repository, affected consumers, API/configuration/data compatibility, and acceptance criteria
   in the Issue/PR. Read the other repository's AGENTS before editing it.
2. Trace real consumers when public fields, RPC results, configuration, or persistent formats change;
   library unit tests alone are insufficient. Audit Octop's existing direct table readers, but do not use
   those management paths as a template for new business logic that bypasses library APIs.
3. Use [validation across repositories](docs/agent/TEST_MATRIX.md#validation-across-repositories).
   Record the versions/source revisions actually loaded. A green library suite, a green old installation,
   or skipped PostgreSQL/host cases cannot establish cross-repository acceptance.
4. Link related PRs and state dependency order. To consume new interfaces, release the lower-level library first,
   then update Harness/Octop dependency declarations and lockfiles and verify the consumer loads the new version.
   Local source integration does not mean released users have the fix. UI-only work needs no unrelated library edits.

## Working practices

- Check `git status --short` and relevant diffs first; preserve existing user changes.
- For nontrivial work, state the goal, files, expected behavior, minimal validation, and risks. Stage large work and keep scope focused.
- Update affected code, tests, configuration, and documentation together. Avoid unrelated refactors and per-task document proliferation.
- When adding, changing, or removing a memory setting, update the [memory configuration reference](docs/agent/PROJECT_MAP.md#memory-configuration) in the same change. Record its key, default, units or allowed values, which entry points read it, and how to apply and verify it. Follow the value from the host to its consumer before documenting its effect.
- Communicate in the requester's language; preserve code identifiers, CLI flags, environment variables, and error messages verbatim.
- Use English PR titles by default unless the requester explicitly asks for another language.
- Use generic placeholders and temporary databases. Never commit personal paths, runtime records, credentials, memory exports, or real databases.

## Documentation language

Maintain `AGENTS.md`, `CONTRIBUTING.md`, and `docs/agent/` in English as the engineering source of truth.
Keep the README and integration guide available in English and Chinese, with reciprocal language links;
keep their technical contracts, commands, and examples aligned. The documentation index is in English and links both user-facing languages.

## Engineering documentation workflow

**Scope:** `docs/agent/` records business logic, architecture, public APIs, data contracts, recall/write behavior,
and related bugs, requirements, design tradeoffs, and unresolved risks.
Routine banner, layout, wording, link, Python/dependency/lockfile, build/CI, and personal-tool maintenance belongs
in the affected files and necessary README/CONTRIBUTING/CHANGELOG updates; do not create HANDOFF entries or ADRs for it.
If such maintenance changes runtime behavior or data contracts, document that code impact rather than a maintenance diary.
The following requirements apply according to actual impact, not file count or whether source files changed.

1. **Check in:** inspect relevant code, diffs, and recent related commits against
   [HANDOFF](docs/agent/HANDOFF.md) and [PROJECT_MAP](docs/agent/PROJECT_MAP.md).
   Check recall sources/order, public APIs, configuration, prompts, and validation commands.
   Judge freshness from implementation, not dates or commit counts. Correct drift; record out-of-scope gaps in
   [KNOWN_RISKS](docs/agent/KNOWN_RISKS.md).
2. **Clarify in text:** use the existing Issue/PR or HANDOFF to describe actual/expected behavior and a minimal
   reproduction, or the user scenario, scope, exclusions, and verifiable acceptance criteria.
   List assumptions and unresolved questions. Resolve questions affecting scope, compatibility, or data safety;
   continue already-authorized work without asking for the same permission again.
3. **Implement and validate:** complete the smallest verifiable loop and run relevant tests and the full gate.
   Apply the mandatory recall/write and backend rules below when affected.
4. **Update knowledge:** for nontrivial code work, update HANDOFF with current status, key files, actual validation,
   risks, and next steps. Update PROJECT_MAP for modules/call chains/runtime configuration;
   [DECISIONS](docs/agent/DECISIONS.md) for important tradeoffs;
   [TEST_MATRIX](docs/agent/TEST_MATRIX.md) for validation changes; KNOWN_RISKS for code-related gaps;
   [GLOSSARY](docs/agent/GLOSSARY.md) for terms; and check [README_AUDIT](docs/agent/README_AUDIT.md)
   when public behavior changes.
5. **Sync GitHub Wiki:** whenever `docs/` changes issue descriptions, status, known risks, or development plans,
   update the corresponding pages in this repository's [GitHub Wiki](https://github.com/TencentCloud/octop-memory/wiki)
   in the same work session. Keep affected English/Chinese pages aligned, cite the source Issue/PR/revision,
   and distinguish proposed, merged, and released behavior. Check the actual PR state before publishing;
   a validated PR is not a released fix. If Wiki access prevents synchronization, report the exact pending pages.

Each document owns its facts. HANDOFF keeps active work and unresolved items; move merged tasks out of active work,
retaining only useful history links and follow-up boundaries. Put durable knowledge in the map, decisions, tests, or risks.
Merged code is not evidence of fresh validation in the current environment.
Keep stable ADR numbers and supersession relationships, check statuses against implementation, and avoid dated activity logs.
Correct documentation drift in the relevant knowledge files without recording documentation cleanup as a new code task.
Updating only HANDOFF while omitting affected maps or test guidance is incomplete.

## Architecture constraints

- `Memory` is the public storage API. Shared host operations in `MemoryService`/`Bridge` reuse `application.MemoryRuntime`.
  `MemoryService.recall()` calls the prompt pipeline directly; verify tool-search and prompt-recall configuration/sources separately.
- pipeline/storage/domain must not depend on adapters; storage must not depend on pipeline; service must not depend on bridge.
- New hosts use shared application logic. The source dashboard's direct SQLite access is an existing exception, not a new-adapter template.
- `AtomCard` is the canonical fact; tree leaves reference atoms. Chroma/Qdrant are optional indexes, not relational backends.
- Runtime incremental extraction commits candidates and the durable cursor in one transaction, then advances in-memory progress.
  Never mark success before candidates persist, or equate that commit with successful promotion/page/Episode stages.
  Check lower-level extractor failure semantics separately.
- Automatic page regeneration passes and atomically checks the snapshot's `mutation_version`; failed guards must not fall back
  to unconditional writes. Preserve legacy public low-level page calls without version conditions; all page writers maintain revision semantics.
- `MemoryService.save()` stores the fact and notifies a nonblocking scheduler. Hosts run synchronous `review_new_memory()` in the background.
  Current manual files govern reconciliation; the actual chat snapshot governs recall deduplication. Keep those inputs distinct.
- Verify host configuration forwarding, hook scheduling, and actual execution separately. A configured model does not prove extraction ran;
  do not assume profiles have identical semantics across hosts.
- Do not change public APIs, data formats, configuration defaults, or production dependencies without task authorization.

Detailed contracts are in [PROJECT_MAP](docs/agent/PROJECT_MAP.md); host capabilities and limits are in the
[integration guide](docs/integrations.md) and [KNOWN_RISKS](docs/agent/KNOWN_RISKS.md).

## SQLite and PostgreSQL gate

Both are supported production memory backends. Changes to public reads/writes, persistence orchestration,
backend contracts, schema, SQL, transactions, FTS, or lifecycle must:

1. Maintain both implementations and validate the same behavior assertions, preferably in `tests/test_backend_parity.py`.
2. Use a real dedicated PostgreSQL database through `TEST_POSTGRES_DSN`; confirm relevant PG cases did not skip.
3. Explicitly reject the other backend for deliberately backend-specific capabilities, documenting the reason in KNOWN_RISKS.
4. Keep backend-specific SQL in `storage/backends/`. Existing capability gaps do not justify new silent divergence.

## Sensitive recall and write paths

| Area | Explain the effect on |
|---|---|
| `core.py`, `storage/backends/` | Public writes, transactions, schema, indexes, namespaces |
| `pipeline/extractor/`, `pipeline/promotion/`, `pipeline/episode/` | What becomes a Candidate, AtomCard, or Episode |
| `pipeline/recall/`, `pipeline/page/` | Sources, ranking, raw policy, deduplication, budgets, page content |
| `application/runtime.py`, `application/path_projection.py`, `application/host_files.py` | Tool search, readable paths, host files |
| `adapters/bridge/handlers.py`, host hooks | Host capture/extraction and memory_search/memory_get behavior |

Mark behavior changes with `⚠️ Recall/write path change`, naming the affected sources/layers and validation commands.
For documentation/build-list edits, state that behavior is unchanged; do not describe documentation cleanup as a runtime change.

## Validation and delivery

```bash
make install-hooks    # Once per clone; never bypass a failed gate.
make all              # Format + lint + strict mypy + pytest.
```

Run focused tests before the full gate for code changes. Documentation-only work needs relevant documentation checks;
the full gate still runs before a commit.
Use `tests/test_agent_docs.py` and `tests/test_architecture_boundaries.py` for documentation checks.
When adding/moving files or changing headings, update navigation, local links, and heading anchors;
check public-document coverage, directory contracts, and the sdist allowlist.
Find the first failure's cause, make the smallest in-scope fix, and rerun.
If the environment or an existing issue prevents validation, report failures/skips and reproduction commands without claiming success.
Before delivery, confirm acceptance and alignment with code. For work within the engineering-documentation scope,
record actual validation and unresolved items in HANDOFF. Never label an unvalidated state as accepted.
Summarize changes, validation, and remaining limits; no fixed multi-section handoff response is required.

Without explicit user authorization, do not push, rewrite Git history, delete large directories, deploy production, or change secrets.
See [TEST_MATRIX](docs/agent/TEST_MATRIX.md) for backend/environment commands and
[CONTRIBUTING](CONTRIBUTING.md) for branching and release checks (`develop` integration and the `/publish` skill).


<!-- wally-init:entry:start -->
## Classify the request before entering development SOP

- Development SOP is required for feature implementation, bug fixes, refactoring, performance work, and changes to runtime behavior, APIs, data structures, configuration, scripts, Agent rules or Skills. Design, contracts and accompanying documentation within that development request remain part of its SOP; a small change or a document-only intermediate step is not an exemption. Follow task context when the user explicitly starts/resumes SOP.
- Handle directly without creating an SOP task: questions, explanations, read-only analysis/standalone review, status checks, unrelated conversation, and purely editorial documentation work, and staging/committing existing changes (git add / git commit). Inspect the actual request and diff; the Git operation itself does not require a new SOP task or retroactive six-phase artifacts, even when existing changes include code. Honor existing development delivery gates, project commit rules and user authorization.
- Scope follows the current requested work, not question phrasing, file suffix, line count, or whether the branch already has a task. Enter SOP if consultation turns into a development request. Mixed code, runtime configuration, rule or behavior changes are not documentation exemptions. Calling an existing development delivery a commit-only operation does not waive its applicable gates. A neutral Git hook result neither proves gate completion nor grants Commit/Push authorization.

## Mandatory checkpoint for development tasks

Once the request is classified as development, small changes, simple features, or adding one page do not exempt it from SOP. Reading this root file does not complete task routing. Before investigating implementation, editing business files, or executing change commands:

1. Read `.wally/core/entry.md` and run `python3 .wally/scripts/sop_context.py` to route by the actual branch. Reuse any current routing result and look up only missing fields.
2. For a matched task, use the script output to load the task overview, bound rules, project policy, and current phase. If there is no bound task, automatically create and switch to a new task branch when on `main`/`master`/`HEAD` (preserving uncommitted work) or reuse the current non-default branch, then run `create_task.py` and enter `01 Clarify` in the same turn. Resolve other issues such as missing files or ambiguous matches before implementation.
3. In the first work update, report the actual branch, task directory, rules version, current state/phase, and next step. If a task is pending creation, label the version as the currently installed version. Report only verified facts.
4. Before each phase, read its artifact and required bound rules. Complete Clarify and Plan before implementing. Repeat routing after compaction, resuming a session, branch changes, or delegation, and confirm the current state and next step during recovery. Explicitly pass task, bound version, and phase to subagents; they follow this checkpoint too.

5. For knowledge writeback and lookup, start at `.wally/docs/INDEX.md`; read and update knowledge pages under the task-bound `core/knowledge.md` policy and verify them in review. Missing indexes fall back to actual Profile documentation paths and source; record gaps.
6. Repository-managed Skills live canonically under `.agents/skills/` (`clarify`, `sop-aware-code-review`, `wally-open-cli`), with per-skill symlinks into mainstream IDE/CLI `skills/` directories. Upon entering `01 Clarify` (unless formally skipped by SOP), read `.agents/skills/clarify/SKILL.md` together with the task-bound `core/clarify.md` before asking questions or editing `01-clarify.md`.

## Phases and completion criteria

For new development tasks only. Consultation and lightweight documentation operations do not activate this workflow. Existing tasks always follow their bound version; this outline does not replace a historical task contract.

- 01 Clarify: measurable goals, scope, success criteria, key constraints, and unresolved business questions. Read `.agents/skills/clarify/SKILL.md` and this version's `clarify.md`; validate sufficient inputs without repeating interviews. When `.wally/plans/design.md` exists, task creation automatically marks this phase `SKIPPED: design.md` and enters `02 Plan` directly.
- 02 Plan: impact, call chains/state machines, data/protocol compatibility, UT/IT design, risks, and rollback.
- 03 Implement + UT + Docs: follow project rules under `.wally/rules/`, then Red → Green → Refactor → incremental coverage → Docs → incremental CR. Applicable gates must pass before Deploy.
- 04 Deploy: environment, baseline, scope, effective-version verification, and rollback. Preserve defect baselines before hot updates.
- 05 IT: execute Plan, inspect individual results and aggregate gates, and close defect A/B verification.
- 06 Review + Commit: read `.agents/skills/sop-aware-code-review/SKILL.md` (also applicable to 03 incremental CR), recheck changed evidence, time logs, and residual risk; handle authorized external systems/resources and prepare the commit (delete `.wally/plans/design.md` before `git add` / `git commit` if present) before authorized Git operations.

### Phase Dependency Summary (Skills / Rules / Tools & Checkpoints)

| Phase | Skill (`.agents/skills/`) | Rules (Bound Version / Task Snapshot) | Tools / Checkpoints |
|---|---|---|---|
| 01 Clarify | `clarify/SKILL.md` | `core/clarify.md`, `core/gates.md`, `core/knowledge.md` | `sop_context.py`, `create_task.py`, `date` |
| 02 Plan | — | `core/workflow.md`, `core/gates.md`, `core/knowledge.md` | `.wally/docs/INDEX.md`, `date` |
| 03 Implement + UT + Docs | `sop-aware-code-review/SKILL.md` (incremental CR) | `.wally/rules/`, `core/gates.md`, `core/knowledge.md` | `sop_context.py --checkpoint implement`, UT/coverage commands |
| 04 Deploy | Optional `wally-open-cli/SKILL.md` | `core/gates.md` | `sop_context.py --checkpoint deploy`, task snapshot `execution.json` |
| 05 IT | Optional `wally-open-cli/SKILL.md` | `core/gates.md` | `sop_context.py --checkpoint it`, task snapshot `execution.json` |
| 06 Review + Commit | `sop-aware-code-review/SKILL.md` | `.wally/review.md`, `.wally/commit.md`, `core/gates.md` | Client `token_report.py`, `git`, `date` |

New tasks always retain all six phases 01–06. A method explicitly marked `readiness: pending` is incomplete even with a guide/command: mark it BLOCKED and request the missing `gaps` from the user; do not auto-skip it. Only ready methods (or legacy configurations without readiness) use the command/guide rule below; ready does not mean execution passed. Before Deploy/IT read this task's `execution.json`: when both command and guide are empty, automatically skip without preparing environments or invoking tools; retain the generated SKIPPED records and zero-duration rows. If either method is set, execute the customer instructions. Missing environment, permission, or tools and execution failures must not be disguised as unconfigured skips. Skipped is not passed: disclose missing deployment/integration verification in Review and enforce other applicable gates. Historical tasks continue under their own bound rules.

Before actual Implement, Deploy or IT work, run `python3 .wally/scripts/sop_context.py --checkpoint implement`, `--checkpoint deploy` or `--checkpoint it`, respectively. If Clarify/Plan is incomplete or still an empty template, or the user intends to execute Deploy/IT without a configured method, explain the missing evidence, proposed action and impact, then wait for explicit user confirmation. Automatically skipping an unconfigured Deploy/IT phase requires no confirmation. An exception does not supply an execution method: obtain real commands/guidance rather than guessing.

Checkpoint exit code 3 means awaiting confirmation. Show the reason and `CONFIRM SOP <id>` once in the reply. Do not also call a question tool or emit another question card for the same decision; the chat UI turns that text into one decision card. The user must still explicitly send that exact text in chat for the input Hook to record approval. Never send it on the user's behalf, edit `.wally/local/sop-confirmations.json`, fabricate artifacts or retry in a loop. Rejection, silence, invalid or stale IDs are not approval. Do not ask again for the same task/phase with unchanged evidence; recheck after changes to branch, task, phase, bound rules or relevant evidence. Without the input Hook, remain pending or satisfy the prerequisites; never claim automatic approval.

Confirmation permits continuation with the stated gaps. Record the actual user authorization, missing evidence and unverified scope in the overview. Do not auto-complete prerequisites or turn SKIPPED/unverified work into a pass; all other acceptance criteria still apply. Phase checks and Review continue to evaluate quality. General tools are not denied by an SOP command allowlist or context error. Shell/MCP are not comprehensively intercepted: the Agent must invoke phase checkpoints explicitly. Existing client permissions and user authorization remain effective.

The Hook loads context and requests the two scoped confirmations for recognized business edits. General Shell, Git and date commands are not restricted by an SOP allowlist. Explicitly run the corresponding --checkpoint before Implement/Deploy/IT, then await user confirmation or satisfy the prerequisites. Confirmation permits disclosed gaps, never a false completion claim. Without enabled, trusted, supported Hooks these remain instructions, not comprehensive interception. Existing client permissions, user constraints and authorization remain effective.
<!-- wally-init:entry:end -->
