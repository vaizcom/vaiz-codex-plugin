---
name: vaiz-analytics
description: Answer counting and reporting questions about Vaiz work with execute_analytics_query — current task breakdowns and sums of estimates, history of completions, status changes, and reassignments, lead and cycle time, time in status, tracked hours, and plan vs actual.
---

# Vaiz analytics

`execute_analytics_query` runs a read-only JSON query and returns numbers the backend computed. Use it instead of fetching task or activity pages and tallying them yourself.

## Prerequisite

The Vaiz MCP server (`https://api.vaiz.com/mcp`) must be available through the installed Vaiz plugin and authorized with OAuth (open the Vaiz connection and complete OAuth sign-in). Analytics also needs the AI analytics feature for the user. An access error means no permission for this request: say so, and never replace it with an estimate or a zero.

Vaiz tools can appear under different names depending on how Vaiz is connected: `mcp__Vaiz__query_tasks` for a directly configured MCP server, or `mcp__codex_apps__vaiz_query_tasks` (sometimes with a longer app prefix such as `vaiz_testing_`) when Vaiz is installed as an app. Match tool names case-insensitively and by the tool suffix (`query_tasks`, `show_tasks`, …), not by an exact `Vaiz` prefix. Tools may also be loaded lazily: a Vaiz tool that is not in the current tool list is not missing — load it through tool search (for example `Vaiz execute_analytics_query`) before concluding it is unavailable. Work with Vaiz only through these tools: do not open app.vaiz.com in a browser or drive the Vaiz desktop app with Computer Use, even if the user's `@Vaiz` mention also resolves to that app.

## Pick the source

| Question | `source` |
| --- | --- |
| How things are **now**: tasks per status, assignee, or priority; sums of Number or Estimation fields; lead or cycle time; time in a status; "which tasks are stuck" | `tasks` |
| What **happened** in a period: completed, moved between statuses, reassigned, priority or due date changed, added to a sprint | `task_events` |
| Tracked **hours** per member, task, or week | `time_entries` |

Plan vs actual is one `tasks` query: a `sum` of the Estimation field (plan) plus a `sum` of `duration` with metric `source: "time_entries"` (actual), with `compute` columns for the difference. Report the backend's numbers, not your own arithmetic.

## Building a query

- Always `version: 1`, a `source`, a `scope` with exactly one of `boardIds`, `projectIds`, `milestoneIds` (a sprint), or `taskIds`, and 1–4 `metrics` with unique `id`s.
- Resolve names to ids first (`list_projects`, `list_boards`, `get_board`, `query_milestones`, `query_members`); never invent ids. Use `"me"` in member filters for "I / my".
- Status (`group`), `types`, `milestones`, and custom fields (`cf_<customFieldId>` from `get_board`) are per board: they need exactly one board in scope.
- `task_events` needs `time` (`field: "occurredAt"`, a relative period such as `last_week` or an absolute range of at most 366 days). Status transitions are `eventType eq status_changed`. `actorId` is who did it; `assigneesAtEvent` is who was assigned at that moment — not the current assignee.
- Up to 2 `groupBy` dimensions (dates need an `interval`: `day`, `week`, `month`); `having`, `orderBy`, and `top` for "top 5" lists. Exceeding `limit` is an error, not a truncated result.
- `count_distinct` is not additive: never sum grouped distinct counts into a total — run an ungrouped query.
- "Which tasks…" questions: `source: "tasks"`, `groupBy: [{field: "taskId"}]`, the measuring metric, `having` it `gt 0`, `orderBy` desc. Name the tasks by HRID and name from the result.

## Reading results

- Carry the result warnings into your answer. Captured events have no historical backfill: an empty `task_events` result means "0 in captured events; history may be incomplete", never "no work was done".
- Durations (`avg_duration`, `median_duration`) are in days, time entry sums and estimations in hours — state the unit.
- On a rate-limit error, wait instead of retrying in a loop. A validation error means fix the rejected part; do not drop a filter and answer a different question.
- If the requested breakdown is not supported, say so first, then offer a different query as an explicit alternative.

For a simple one-field count of current tasks, `query_tasks` with filters ("Found N") is enough (see `vaiz-tasks`). For a list of individual time entries use `get_time_entries` (see `vaiz-workspace`).

Further reading: https://vaiz.com/help/tutorials/how-to-connect-vaiz-to-mcp · https://vaiz.com
