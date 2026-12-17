---
name: aixcut-basics
description: "Mandatory entry for every Aixcut task: context, intent routing, read-before-write, refs, idempotency, async jobs and host boundaries. Load before any MCP call. Do not use alone: pair with one specialist workflow. Chinese triggers: 项目、时间轴、字幕、配音、生成、导出、报错."
---

# Aixcut MCP Basics

Follow live schemas. Reuse receipts for the same project, timeline and revision. For source_lines request include=["time","word-time"]. Map words by (source time − source in) / speed + clip start. Fall back to sentence boundaries, never even spacing. Batch caption.add with items[].style. caption.style requires target/targets even with style_scope. Read view=style with track once. For view=component use owner=clip:<id> to list or target=component:<id> to inspect. After trimming check caption end and duration_ms.
keyframe.set takes top-level owner/property_id/value_type and replaces the curve with items. Append with add. Use target=kf:<id> for update. Poll exports per retry_after_seconds or next_action.after_seconds and stop on completion.

筛选素材用 `aixcut_read(view="sources")`，按需传顶层 `query`（标题子串）和 `media_type`，不要嵌套在 sources 下。只分析时不写入。

Follow [language](references/language.md), [conversation guidance](references/conversation-guidance.md), and [ownership](references/model.md). Choose [one route](references/intent-routing.md). Load specialists on demand.

Check selector, fields and enums first. Only without Skills or when required, bootstrap by intent (speech: `aixcut_agent_bootstrap(action="start", intent="talking_head")`). Edit/export only through Aixcut.

Kimi owns plugin installation and updates through its plugin center. Do not run package-manager or marketplace commands from this Skill. After the user updates the plugin, start a new conversation before relying on newly loaded Skills or MCP tools.

Shared Core policy lives in [orchestration](../../references/core/orchestration.md) and [workflow boundaries](../../references/core/workflow-boundaries.md). Live schemas and current user authorization remain authoritative.

Inspect `active_project_id`. If empty, ask for a Project name or `project_id`; never choose the first listed Project.

For a new deliverable, unless the user specifies `project_id` or requests continuation, ask once: create a new Project (recommended) or continue `<title/id>`? Never silently reuse or overwrite it.

Read before writes; use returned refs. Reuse read evidence while Project, timeline, and revision are unchanged. A successful write invalidates `plan_context`; reread the affected Timeline, update `base_revision` from `revision_after`, and rebuild `plan_context` before the next mutation.

Keep independent read calls parallel. Structural writes on the same timeline stay serial. Group same-action items in one call and keep per-item timing, style, and highlight data inside each item. Only the live Tool Schema decides what may be combined. Read affected views after each atomic batch.

`page_status`: omit `timeline_id`. Edits: omit auto-keys or supply UUID v4. `schedule_run_now` and `preview_synthetic_avatar` require keys. `mutation_receipt`: original key/ID.

Reuse `idempotency_key` only for identical, authorized retries. Resolve `status_unknown` before dependent writes. For `async`, follow `job_id` and `next_action` until terminal. Read `result`. `noop` is final. Report `applied_with_warning` warnings.

Kimi handles OAuth; do not call `aixcut_login` first. Never use curl, direct database writes, invented server paths or results, bypass permissions, or expose tokens. Verify responses before reporting success.

## Intent and recovery contract

For every request use `intent → inspect → plan → execute → verify → deliver`. Mechanical edits stay narrow: add voice, music, B-roll, Motion Graphics, or export only when requested. Heavyweight actions — export, generation or submission, deletion, and overwrite — require explicit user authorization and never serve as checkpoints. Assembly may expand scope only after `EditPlan` names the stages.

On `status_unknown`, keep the original `idempotency_key`/`mutation_id` and query `aixcut_read(view="mutation_receipt")`; `pending`, `unknown`, and `not_found` remain unresolved until `applied`, `duplicate`, `noop`, or `rejected`. Never create a new key for a lost response. Save a `Checkpoint` with Project, timeline, revision, mutation identity, and next action before leaving a recoverable stage.

Use packaged `node ${KIMI_SKILL_DIR}/../../scripts/workflow-host.mjs`. Validate `EditPlan`, attach `plan_context` to every planned mutation, and follow [executable workflow](references/workflow-host.md). After each batch, save a Checkpoint; only `persisted: true` proves cross-turn storage. On resume, inspect Project/timeline/revision, then call `resume` with `{plan_id,current:{project_id,timeline_id,revision}}`. Follow `next_step`; never replay completed steps. Without a host directory, work is not durable.

Default repair budget: one schema correction, two revision-conflict read/replan cycles, and two provider attempts per generation target. Save a Checkpoint when exhausted and report the recoverable state.
