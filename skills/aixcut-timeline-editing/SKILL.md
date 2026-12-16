---
name: aixcut-timeline-editing
description: "Edit Aixcut clips, text, audio, tracks, canvas, and user-selected Project uploads. Do not use for voice scripts, full assembly, or export. Chinese triggers: 剪切、拼接、裁剪、删除片段、加文字、加音乐、轨道、画布、上传素材."
---

# Aixcut Timeline Editing

## Conversation guidance

State what timeline change is underway and what happens next when useful. Read current state and proceed when the request is clear and safe. Ask one question only when a missing decision materially changes the edit. If a local file or browser action requires the user, name the exact action and the condition for continuing.

Use the real MCP Tools. Do not use curl, hand-written JSON as a substitute for a call, direct database writes, or local files to reconstruct a result.

Voice, captions, and export have dedicated Skills: `aixcut-voice`, `aixcut-captions`, and `aixcut-export`.

## Minimal workflow

1. Read every view needed for the requested edit and use only stable returned refs; never guess IDs.
2. Create a fresh UUID v4 `idempotency_key` for each new write intent.
3. Call the narrowest Tool and action matching the intent.
4. Read affected views after a successful write; use `aixcut_review(view="timeline")` or `aixcut_review(view="renderability")` when structure or visual placement needs confirmation.
5. Report the actual result fields when present: `status`, `mutation_id`, `operation_id`, `revision_after`, `created`, `removed`, `ref_map`, and `warnings`.
6. After the requested edit passes final verification, invoke `aixcut-export` when the user requests a deliverable. Do not duplicate an export already owned by `aixcut-video-assembly`.

### Batching writes

- Send one call per published action and track, not one call per element: pass the whole set through `items[]`, or every target through `targets`, in that single call. Both `add`/`set` lists and atomic `targets: [...]` batch actions (`aixcut_text` `style`/`delete`, `aixcut_clip` `fade`/`delete`, `aixcut_audio` `fade`/`update`/`delete`) apply to all targets in one mutation.
- `aixcut_layout(action="update")` accepts exactly one `target`. For a batch of picture clips, use `aixcut_layout(action="set")` with `items[]`; never put `items` on `update`.
- Never issue one call per clip, per label, or per segment when one supported call can carry the batch.
- Never merge different actions, different tracks, or different domains into one call; only the live Tool Schema decides what may be combined.
- Do not run structural writes on the same timeline concurrently.
- After each write, treat the returned `revision_after` as the next revision. Derived caption writes may advance it even when the root write succeeded.
- `aixcut_arrange(action="close_gaps")` moves linked tracks. Use it only after the primary structure is frozen, then reread speech and captions because their positions may have changed.
- Reuse the last read while the timeline is unchanged; write responses return compact `created` and `updated` summaries (including `ref`, `start_ms`, `duration_ms`, `track_id` when applicable) alongside `revision_after`, so reuse them directly instead of issuing redundant reads between consecutive edits, and reread only when you need full surrounding timeline state.
- Reuse the existing primary video track instead of creating duplicate empty tracks; before final review or delivery, run `aixcut_track(action="cleanup")` so no stray empty non-system tracks remain on the timeline.

## Time coordinates

- For `aixcut_clip` and `aixcut_audio` edits, `split.at_ms` and move positions are timeline milliseconds. A trim takes the retained source window with `source_start_ms` and `end_ms`. When trimming with `duration_ms`, give the new visible duration after applying the current speed.
- With a clip at timeline 5000 ms, source in-point 1000 ms and speed 2×, the playhead at 5300 ms is 300 ms into the visible clip and samples source 1600 ms. Split at 5300, trim the source with 1600 as the desired boundary, or place a keyframe at `local_time_ms=300`.
- After trimming, retiming, splitting or copying, read the affected clips again when the next operation depends on their positions or source windows. Use returned clip refs for both halves and target the destination timeline for a copy.

## Multiple timelines and versions

- For versions, A/B variants, aspect-ratio adaptations, or “keep the original and make another”, call `aixcut_timeline(action="list")` first.
- Create a new version with `aixcut_timeline(action="duplicate", source_timeline_id=...)`; use `create` only when the user explicitly wants a blank timeline.
- When creating a timeline, pass the requested or source-derived aspect ratio/frame rate in the create call. Do not create a default-shaped timeline and correct it after content is placed.
- Creating or duplicating a timeline does not by itself switch the visible Project page. After the write, require `data.active_timeline_id` to equal the new `timeline_id`; if it is absent, or the result warns `TIMELINE_ACTIVATION_DEFERRED`, call `aixcut_frontend(action="activate_timeline", timeline_id=...)` and verify the returned `status` is `ready` before saying the user is working in the new version.
- After selecting a `timeline_id`, include it in every later read, edit, capture, and review for that version. Do not mix refs across timelines.
- Do not create an extra timeline for a single-version request.

## Tool selection

| Intent | Tool |
| --- | --- |
| Read or review | `aixcut_read(view="timeline")`, `aixcut_review(view="timeline")` |
| Main video sequence | `aixcut_primary(action="add")`, `aixcut_primary(action="replace")` |
| Voice segments | `aixcut_speech(action="set")`, `aixcut_speech(action="trim")` |
| Video, image, or Motion Graph clips | `aixcut_clip(action="add")`, `aixcut_clip(action="update")` |
| Regular on-screen text | `aixcut_text(action="add")`, `aixcut_text(action="update")` |
| Music, effects, or placed voice audio | `aixcut_audio(action="add")`, `aixcut_audio(action="update")` |
| Canvas placement of picture clips | `aixcut_layout(action="update")`, `aixcut_layout(action="set")` |
| Text and caption styling | `aixcut_style(action="update")`, `aixcut_style(action="set")` |
| Batch delete, copy, move, gaps and playhead trims | `aixcut_arrange(action="delete")`, `aixcut_arrange(action="move")` |
| Tracks | `aixcut_track(action="ensure")`, `aixcut_track(action="update")` |
| Versions and timelines | `aixcut_timeline(action="list")`, `aixcut_timeline(action="duplicate")` |
| Canvas or full cleanup | `aixcut_project(action="canvas")`, `aixcut_project(action="clear")` |
| Remote browser actions | `aixcut_frontend(action="page_status")`, `aixcut_frontend(action="capture_timeline_frames")` |
| Upload a file the Agent itself holds | `aixcut_media(action="prepare_upload")`, `aixcut_media(action="complete_upload")` |
| Upload through a temporary upload link | `aixcut_upload_link(action="create")`, `aixcut_upload_link(action="status")` |

Send only fields declared by the selected Tool Schema. Speech operations edit the main voice track; text operations do not edit captions. After a structural change, reread before issuing a position-dependent command.

Writable clip kinds are `video`, `audio`, `text`, `motion-graph`, and `effect`. Images use `kind="video"`; do not create `graphic` or `composition`, because the editor cannot project, capture, or render those public MCP inputs.

## Keep visual layers separate

- The caption track is only for text that follows spoken words. Ingredient labels, arrows, circles, callouts, titles, and other visual annotations are not captions.
- Add static or editable text annotations with `aixcut_text(action="add")` on a non-caption text track. For an existing Motion Graph asset, add it with `aixcut_clip(action="add")` on a video overlay track and set that item's `kind` to `motion-graph`; the default `video` kind rejects Motion Graph media. Never target a text or caption track with a Motion Graph.
- Before adding an annotation, read the track list and choose a track whose kind matches the asset. After the write, read back the clip kind and track. If placement fails or lands on the wrong layer, correct or move the requested element; do not silently delete it or count subtitles as a replacement.
- Before placing a caption plate, badge, sticker, or CTA, define the intended stacking and safe zones. At every overlapping time, the plate must remain below caption text and must not cover a higher-priority overlay; verify the composed frame after the layer order is final.
- If no supported asset or operation can create the requested animation, report that limitation and preserve it as unfinished work; do not substitute a caption or claim the animation is complete.

### Motion Graph placement protocol

Treat every requested visual annotation as a typed timeline element before writing it:

1. Read `aixcut_read(view="timeline")` and inspect each track's `kind`, `role`, and stable ref. A `role=caption` track is reserved for spoken or user-supplied subtitle text.
2. If the required layer is missing, ensure it before adding content: use `aixcut_track(action="ensure", kind="text", role="art-text", name="Art Text")` for static labels and `aixcut_track(action="ensure", kind="video", role="overlay", name="Motion Graphics")` for animated labels, arrows, circles, and other Motion Graphs.
3. Always pass the returned explicit track ref. Never omit `track` and never rely on the first text or video track. Use `aixcut_text(action="add")` only for static art text; use `aixcut_clip(action="add")` with `kind="motion-graph"` and the explicit video overlay track for an existing Motion Graph asset.
4. Read `timeline` immediately after each annotation write. Confirm the new clip's source, `kind`, `track_id`, and the track's non-caption role before continuing to the next requested stage. Export is never part of this step.
5. If an annotation landed on the wrong track, move or correct it with the appropriate clip action and reread. Never delete the requested annotation to hide a placement error, and never count a caption as its replacement.

## Idempotency and result states

- Treat `applied`, `noop`, and `applied_with_warning` according to their literal meanings.
- `created` contains typed entries `{ id, ref, type }`. A caption or text write can create both clip rows and component rows, so count the `clip:` entries when reporting actual clips.
- `duplicate: true` means the UUID replayed an earlier successful write and did not add another change.
- For `status_unknown`, preserve every original parameter and reuse the same UUID.
- Never reuse a UUID for different parameters or intent. A same-key retry against the same project, timeline and action is treated as a replay (`duplicate: true`) even when the re-planned payload drifted; `NLE_IDEMPOTENCY_CONFLICT` means the key was reused for a different target, so check the timeline before redoing with a fresh UUID.

## Canvas, audio, and tracks

- A new Project may start at `0×0`. The first visual write chooses the source dimensions; if none are available, the server falls back to `1920×1080` and returns `MCP_CANVAS_DEFAULTED`. Use `aixcut_project(action="canvas")` for an explicit portrait or other ratio.
- Canvas presets are `landscape|fhd|fullhd|1080p` = 1920×1080, `portrait|vertical` = 1080×1920, `square` = 1080×1080, `hd|720p` = 1280×720, and `uhd|4k` = 3840×2160. An unknown preset returns `MCP_CANVAS_PRESET_INVALID`; it is never silently ignored. `aixcut_timeline(action="create")` does not accept canvas fields; create first, then call `aixcut_timeline(action="update", ...)`.
- `aixcut_read` clip-list views (`clips`, `captions`, `text`, `audio`) accept top-level `track` and `kind` filters, and also the legacy nested `filters.track_id` and `filters.kind` forms. The top-level form is preferred.
- A caption `update` that only changes clip columns such as `start_ms` or `duration_ms` does not require text component values. Add `text`, `style`, `x`, or `y` only when the component itself must change.
- Set known levels and fades once with `aixcut_audio(action="add", items=[{media_id: id, gain_db: -20, fade_in_ms: 120, fade_out_ms: 400}])`. Choose gain_db or volume, never both. For existing audio use `aixcut_audio(action="update", target="clip:...", volume=0.25)` for level and `aixcut_audio(action="fade", target="clip:...", fade_in_ms=120, fade_out_ms=400)` for fades.
- When the user wants a video's original sound separately, call `aixcut_frontend(action="media.extract_audio", params={media_id: ..., expected_file_revision: ...})`, then poll `aixcut_frontend(action="operation.get", params={operation_id: ...})` until it succeeds, and add the resulting published audio media. Never send a video media ref directly to `aixcut_audio(action="add")`.
- Before adding audio, ensure an audio track exists with `aixcut_track(action="ensure")`. If read-back reports `MCP_TRACK_ENSURE_NOT_APPLIED`, retry once with a new UUID.
- Change track mute or enabled state only after reading the current track state.

### Audio roles and write boundaries

Original/source audio or narration, AI-generated voice, BGM/music, and SFX/sound effects are different audio roles. Keep each role on its separate dedicated track; never treat an AI voice clip as a replacement for original audio unless replacement was explicitly requested.

Sound can carry a scene across visual cuts. Let an existing voice, room tone, or music continue when it supports the thought; do not restart BGM or add a new sound effect at every cut. Trim or fade music to the real content end, keep every instance inside its source range, and use a separate audio clip when a J/L-cut or a cross-shot bed is intentional. A natural loop requires a known loop point or actual listening evidence; a duration match alone is not proof.

Add a short sound effect only when it makes an action, transition, or result easier to understand or feel. Do not duplicate a click, whoosh, or impact for every caption or edit point. Before adding one, identify the visual event, the sound's meaningful sync point, and the dedicated SFX track; place the clip so that the embedded sync point lands on the event, then read back its range and listen with the dialogue. If no suitable source or listening evidence exists, report the sound effect as unverified instead of treating its presence as a quality pass.

Before every audio write, read the current timeline and track list, then confirm the target track and the intended start/end range. Read the source audio and existing voice state when deciding whether a human voice already covers that range. Reuse a correct existing narration for edit-only requests and skip new voice placement; this prevents double voice or overlapping narration.

Before muting a video item's source audio, inspect its component roster. If the item has no `audio` component or audio payload, it has nothing to mute: report the structural fact and do not call `aixcut_audio(action="update")` or guess an audio ref. Video-only B-roll does not require a mute write.

Only add BGM/music when it is explicitly enabled, requested, or confirmed. When music is enabled, place it on its own track with both fade-in and fade-out; if listening reveals masking, lower it through `aixcut_audio(action="update", target="clip:...", volume=0.2–0.4)` under voice or narration. Leave optional or unmentioned music off until confirmation. SFX follows the same separate-track and range-confirmation rule.

## Local media

Kimi has one supported local-media route: ask the user to select files in the Project page. A local path mentioned in chat does not authorize the plugin to read it.

### User-selected Project upload

Call:

```json aixcut_frontend
{"action":"prompt_add_material"}
```

A completed response means only that the upload area is open, not that a file was uploaded, and it returns no import ID. Tell the user to select or drag files, then end your turn and wait for the user's confirmation; do not read `sources`, retry, or draw conclusions before the user replies that the files are selected. After the confirmation, read `aixcut_read(view="sources")` and match the new source by `file_name`. If the file is not listed yet, wait about 15 seconds and reread `sources` once. Do not reopen the prompt for the same upload or assume it succeeded.

ASR is independent of the user's file selection and upload. When the task depends on speech or transcript text, call `aixcut_read(view="sources")`, match the uploaded source by `file_name`, and check its `transcript_status` and `transcription_tasks`. Active transcription states are `pending`, `queued`, `running`, `processing`, `submitted`, or `retrying`; wait briefly and reread `sources`. If needed to confirm whether transcription should exist, call `aixcut_read(view="source", source=media_id)` and check `has_audio`. Do not wait for ASR when there is no audio or the task only needs visual evidence. Read `source_lines` only after the matching source has `transcript_status=available`; report empty, outdated, or failed transcription instead of fabricating text or asking the user to upload again.

Local video does not require a complete server-side video copy. The browser keeps the user-selected original and sends extracted audio for transcription; use `capture_source_frames` or `capture_timeline_frames` for visual evidence. If `CAPTURE_PERMISSION_REQUIRED` occurs, ask the user to click the Project page once and retry the original capture. Local files reach Kimi only after the user selects them in the Project page.
## Captures and visual placement

Use `capture_source_frames` or `capture_timeline_frames` when visual evidence is needed. The result returns temporary JPEG URLs in `result.data.artifacts`. To save them locally, pass the exact JSON Tool result through stdin to `${KIMI_SKILL_DIR}/../../scripts/download-capture-artifacts.mjs <output-directory>`. Report a local path only after the helper succeeds; the remote MCP server does not write files to the local machine.

For `aixcut_layout(action="update")`, provide exactly one of `preset` or `box`. `box` uses 0–1 canvas ratios; `fit` is `contain`, `cover`, `fill`, or `none`; `opacity` is 0–1. Use `aixcut_layout(action="set")` with `items` for several picture clips. Never pass layout fields to `aixcut_clip`. After changing layout, capture one timeline frame and match each composition entry to its ref. Skip capture only when the final visible composition is unchanged; timing edits that change the visible image, subtitle placement or layer relationship require affected timeline frames. Volume and fades need audio evidence; without listening, audio quality is unjudgeable.

The editor does not expose reliable zoom, rotation, or anchor edits. Use `box` dimensions or a supported preset instead.

## Content language

Tool and workflow terms stay in English. Explain confirmations in the user's current conversation language. Text added to the timeline, including overlays and titles, follows the user's requested content or target-audience language; do not infer English from this Skill.

## Authentication and failures

Kimi handles OAuth. Do not call `aixcut_login` first or bypass permissions. For stable error-code recovery, load `aixcut-known-errors`. Report real status and read-back evidence.

Parameter details are in [references/actions.md](references/actions.md).
