---
name: aixcut-export
description: "Export an Aixcut Project only after explicit user authorization, using browser rendering on the online Project page. Server-side headless rendering is currently unavailable. Do not use for editing, voiceover, or captions. Chinese triggers: 导出、渲染、下载成片."
---

# Export from Aixcut

## Conversation guidance

After the export prompt opens, stop and let the user export locally. Do not poll, wait for a file, or report render completion unless the user later says the export finished.

## Authorization gate

Finishing an edit is not export authorization. After final review, stop and tell the user they can export manually in the editor or explicitly ask the Agent to export. Do not start exporting until the user asks for the file or confirms an export prompt.

## Tool selection

| Intent | Tool |
| --- | --- |
| Open the local browser export dialog | `aixcut_frontend(action="export_timeline")` |
| Read the timeline, sources or captions before exporting | `aixcut_read` |
| Check structure and renderability | `aixcut_review` |
| Probe or recover the Project page | `aixcut_open`, `aixcut_frontend(action="page_status")` |

## Render path after authorization

Always use **browser rendering** on the online Project page. Server-side headless rendering (`aixcut_export`) is currently disabled and must not be called or offered as a fallback.

1. Probe the Project page with `aixcut_frontend(action="page_status")` (omit `timeline_id`).
2. When the target Project page is online and its `capabilities` include `export_timeline`, call `aixcut_frontend(action="export_timeline")` (pass `timeline_id` when targeting a specific timeline).
3. If the target Project page is offline, call `aixcut_open(target="project", ...)`, open the complete `result.browser_handoff.url` once, and verify `presence_connections >= 1`. Do not retry `export_timeline` before the target page is online. After one handoff attempt, stop and ask the user to open the Project page manually and click Export.
4. If the browser page cannot be opened or `export_timeline` is unavailable, report the blocker and ask the user to open the Project page in their browser and export manually. Do not fall back to headless rendering or ask to upload originals via `aixcut_upload_link` for headless rendering.

## Browser rendering

1. Call `aixcut_frontend(action="export_timeline")` only after checking that the Project page is online and advertises `export_timeline`.
2. Stop when the result has `prompt_opened=true`. The page opened the user's export dialog; the Agent's job is finished.
3. Do not call `export_timeline_status`, wait for rendering, inspect the download location, or claim a file exists.
4. If the user later says the export is complete and asks for follow-up, continue from that user message.

## Analysis after export

Export and post-export analysis are separate user intents. The default export path does not verify media content.

If the user later asks to analyze or verify the finished file:

- Browser result with a host-provided local path: analyze that path.
- Browser result without a verifiable path: ask the user to upload the finished file, or explicitly authorize a new browser-render-to-library/artifact workflow. Do not silently re-export.

## Error handling

| Error | Meaning and action |
| --- | --- |
| `MCP_EXPORT_ALREADY_RUNNING` | The page already has an active export. Tell the user and let them finish it; do not start another or poll automatically. |
| `MCP_EXPORT_INVALID_INPUT` | Correct the format, dimensions, or frame rate and submit again. |
| `MCP_EXPORT_FAILED` | Explain `error_message`; retry once only with a justified parameter change. |
| `MCP_EXPORT_CANCELLED` | Report that the user cancelled the export. Do not retry as a system failure. |
| `MCP_FRONTEND_NOT_BOUND`, `MCP_FRONTEND_CLIENT_OFFLINE`, `MCP_FRONTEND_PAGE_NOT_ACTIVE` | Follow `error.next_action`; perform at most one bounded page handoff and then stop. |
| `MCP_HEADLESS_EXPORT_DISABLED` | Server-side headless rendering is disabled. Open or verify the Project page and use `aixcut_frontend(action="export_timeline")` instead. |
| `CAPTURE_PERMISSION_REQUIRED` | Ask the user to click the Project page once, then retry the original browser-render request. Do not reimport media. |

## Boundaries

- Export does not change timeline content. Do not make unrequested edits.
- Never export to report progress, close an intermediate stage, or verify a partial edit.
- Do not call `aixcut_export` for new renders; use browser rendering only.
- For local media recovery, see `aixcut-timeline-editing`. For a full production workflow, see `aixcut-video-assembly`.

## Completion

For local browser export, complete the Agent action when `prompt_opened=true`. The user owns the remaining export and download. Do not wait for a second signal.
