# Export Action Reference

Project export uses browser rendering on the online Project page. Server-side headless rendering (`aixcut_export`) is currently disabled; always use `aixcut_frontend(action="export_timeline")` when the Project page is online.

## Common fields

- `project_id`: optional; omitted means the current Project.
- `workspace_id`: optional; usually omitted.
- `timeout_ms`: optional page-action wait limit; usually omitted.
- Tool inputs are strict objects. Extra fields are rejected.

## Actions

| Tool | action | Required fields besides `action` | Optional fields | Behavior |
| --- | --- | --- | --- | --- |
| aixcut_frontend(action="export_timeline") | — | — | `timeline_id`, `expected_revision`, `format`, `width`, `height`, `frame_rate`, `timeout_ms`, `workspace_id` | Open the user-facing export dialog in the online Project page. Returns `prompt_opened=true`; do not poll or wait for a file. |
| aixcut_frontend(action="export_timeline_status") | — | — | `timeout_ms`, `workspace_id` | Manual status read only when the user explicitly asks about an export they started. |

`export_timeline` fields are top-level. Never wrap them in `params`; `params` belongs to shared `media.*` and `timeline.*` frontend actions, not to page export.

## Submit example

```json aixcut_frontend
{
  "action": "export_timeline"
}
```

## Result fields

The export prompt result contains:

| Field | Available when | Meaning |
| --- | --- | --- |
| `state` | Always | `awaiting_user_confirmation` after the dialog opens. |
| `prompt_opened` | Always | `true` means the Agent action is complete and the user owns the export. |
| `action_selector` | Always | Selector for the export entry associated with the opened dialog. |

Do not convert this result into a render job, poll `export_timeline_status`, or claim that a file exists. Continue only if the user later reports the export result.
