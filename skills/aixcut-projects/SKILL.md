---
name: aixcut-projects
description: "List, create, open, switch, or exit an Aixcut Project. Do not use for timeline edits. Chinese triggers: 打开项目、新建项目、切换项目、退出项目."
---

# Aixcut Projects

If navigation is NO_NAVIGATION and the built-in browser is unavailable, stop. Reply directly in the user's language: “The built-in browser is unavailable, so I can't display this project.” Do not call another tool. Never launch a shell or external browser. For a list-only result, return the supplied list directly.
For OPEN_INTERNAL use the visible built-in browser with a private handoff. For REUSE_EXISTING focus the matching tab. For WAIT_READY with navigation_rechecked=true, report that the page is still loading and stop. Otherwise wait and recheck page status once.
For a requested switch, verify the selected built-in tab matches the target project before reporting it is visible. A queued response, page readiness or a focused flag alone cannot confirm foreground selection. If selection cannot be verified, report that limitation without reopening.

Use result.navigation on aixcut_open and result.data.navigation on page_status. Set internal_browser_available=false when no private built-in browser is available. Only pass a fresh browser_handoff.url privately to the original host's visible built-in browser. Never expose the token. After opening a Project, check page_status with the target project_id and navigation_pending=true. Only if WAIT_READY lacks navigation_rechecked, wait 5 seconds and recheck once. Never claim readiness before project_page_ready=true. OPEN_INTERNAL on a preflight probe requires aixcut_open(target="project") first. Never repeat new_project. If these fields are absent on an older server, verify the exact bound Project before reuse. OAuth stays with the host.

“调出来给我看”, “show” and “switch to” request navigation. Never focus a different Project. Set navigate=true on project_list only for explicit list-page navigation. Omit optional fields unsupported by the live schema.

For list-only requests use `aixcut_open(target="project_list")` and return `data.projects`. Ignore the handoff for this request. For navigation, never send a handoff to another client. If asked for a link, share only the clean `editor_url`.

For workspace-only media calls, use workspace_id without requiring a Project. Before Project page work, follow next_action and call page_status with project_id and no timeline_id. Require project_page_ready=true or, on older servers, a matching ready Project page on the bound client. If still loading, wait once and recheck, then stop. Never repeat creation, import, paid submission or a write on timeout. Recover by receipt or read back state. Before editing, reuse current project and revision data, validate media ranges and track refs, and batch compatible cuts. Quote before generation and poll the same job_id.

## Conversation guidance

State whether the user is selecting, opening, creating, or leaving a Project and what happens next. After an open or create request, verify the page and active Project state before saying the user is ready to edit. If a required choice is missing, ask one concise question and recommend an option.

## Active Project choice

A new standalone video or deliverable is not permission to reuse the current MCP Project. If `active_project_id` is set and the user did not explicitly choose that Project for this deliverable or provide a `project_id`, ask one concise question before any edit: create a new Project, or continue the current Project `<title/id>`. Recommend creating a new Project for a new standalone video. Never silently edit the active Project because it happens to be open.

After the user chooses, do not edit until the target is established. If they choose the current Project, state which Project will receive the work and verify its existing active binding instead of reopening an already connected page. If they choose a new Project, require a title, create it with `target="new_project"`, and verify the returned `active_project_id`.

## Session availability

If the current session has no Aixcut tools because OAuth completed after its tool catalog was created, let Kimi finish authorization and start a new conversation before calling `aixcut_open`. Never use a subprocess, subagent, another MCP client, or a plain Project URL as a substitute; `browser_handoff` is bound to the Kimi session that opens it. If the tools remain unavailable, stop before creating a Project.

## Open a page

Call the one open operation that matches the request:

| Intent | Arguments |
| --- | --- |
| Open Studio | `aixcut_open(target="studio")` |
| Open the Project list | `aixcut_open(target="project_list", navigate=true)` |
| Create and enter a Project | `aixcut_open(target="new_project", title="...", description="optional")` |
| Open a specific Project | `aixcut_open(target="project", project_id="...")` |

When later work needs the editor page (frame capture, page-based export, or asking the user to upload media), use `aixcut_open(target="project")`. Opening Studio or the Project list does not bind editor actions to a Project.

Only for requested navigation with a fresh handoff, open the complete `result.browser_handoff.url` in Kimi's built-in browser using the host's browser-opening capability. If that capability is unavailable, report the limitation and stop.

Preserve the URL and its one-time `session_token` exactly. Do not compose a plain Project URL or use `editor_url` for MCP session binding. Do not print or persist the handoff URL.

## After creating a Project

`new_project` creates the Project skeleton synchronously, including the default sequence, video/text/audio tracks, and an empty voice document. It can be read or edited immediately; the page itself may still be opening.

- Do not edit any Project before `new_project` returns. Until `active_project_id` equals the returned `project_id`, pass that explicit `project_id` to every subsequent Project or timeline write; canvas also requires the returned `timeline_id`.
- Canvas, clear, and rename operations require their target `project_id` explicitly. Never let a Project-level mutation resolve its target from the previous active Project.
- `result.data.project_id`, `result.data.sequence_id`, and `result.data.project` identify the created Project and sequence.
- `result.page_open_requested: true` means the server requested that the page open; it does not prove the page is connected. A host opening result of `queued` also does not mean it is connected.
- Top-level `next_action` is usually `wait_then_read`. Wait about 5 seconds, then call `aixcut_frontend(action="page_status", project_id=target_id, navigation_pending=true)` if the next operation needs the page.

Only confirm page presence when the next action needs it. Timeline reads/writes and voice script/settings writes do not require the editor page; voice rendering, frame capture, page export, and user-assisted upload do. Require `presence_connections >= 1` and confirm that the target Project appears in `pages`; a different online Project is not sufficient. If the target is absent, stop and ask the user to open or switch to that Project in this MCP session. Do not call an open operation again or treat `queued` as connected. Once the target is online, retry the original page action at most once.

## Returned data

- `studio` and `project_list`: `result.data.projects` and `result.data.total` describe the current Workspace directory and can answer a listing request directly.
- `project`: `result.data.project` is the same Project summary returned by `aixcut_read(view="project")`; do not read the same summary again.
- `new_project`: creates and initializes the Project synchronously; the returned `project_id`, `sequence_id`, and `project` are the creation result.
- `result.active_project_id` is the current MCP Project. `project` and `new_project` target that Project; `studio` and `project_list` only navigate and do not change it.
- If `active_project_id` is empty, never select the first Project by default. Ask for a Project name or `project_id`, then open that target.
- The page loads business data itself. Treat returned data as facts for this call, not as a replacement for later reads.

## Switch or exit

- When the user explicitly asks to leave the current Project, call `aixcut_exit_project` with no arguments. Do not substitute Studio or the Project list.
- Only an explicit exit clears the current Project. Project tools that omit `project_id` continue using the current value.

## Authentication and constraints

- If authorization is missing, Kimi completes OAuth but does not resume the original call: tell the user to finish authorizing in the browser and send one more message, then continue from that message. Do not call `aixcut_login` first, repeat `aixcut_open`, or operate the authorization page.
- If authorization is denied, cancelled, fails, or times out, stop and report that the page was not opened.
- Use only the fields declared by the selected open operation. Do not pass arbitrary URLs, `return_to`, undeclared fields, or guessed IDs.
- `title` is required for a new Project. Do not pass `idempotency_key` when creating one; each call creates a new Project.
- Never output, record, or copy a complete returned URL containing `session_token`.
