# Changelog

## 1.2.1

- `vaiz-code-links` names the current OAuth scopes: `code:read` and `code:write` instead of the old `github:*` and `gitlab:*`.
- `vaiz-memories` sets `clientName` to `ChatGPT` in ChatGPT, including coding sessions, and to `Codex CLI` in the standalone command-line client.
- The README links to the Grok Build plugin (formerly Cursor).

## 1.2.0

- New skill `vaiz-analytics` for `execute_analytics_query`: current task breakdowns and sums, task history (completions, status changes, reassignments), lead and cycle time, time in status, tracked hours, and plan vs actual.
- `vaiz-tasks` covers task templates (`list_task_templates`, `create_task_from_template`) and points counting questions to analytics.
- `vaiz-code-links` covers `query_code_changes` for pull and merge requests across all connected repositories.
- `vaiz-workspace` points time totals to analytics.

## 1.1.0

- Skills follow the current Vaiz MCP tool names:
  - `get_tasks` → `show_tasks` (widget for the user) and `query_tasks` (rows for the agent);
  - `list_members` → `show_members` / `query_members`, `list_milestones` → `show_milestones` / `query_milestones`;
  - GitHub tools → code tools with GitLab support: `get_code_repositories`, `search_code_entities`, `link_code_entity`, `get_code_links`, `unlink_code_entity`;
  - `create_devlog` takes `relatedCodeEntities` and `linkCodeEntitiesToRelatedTasks`.
- Renamed the `vaiz-github-links` skill to `vaiz-code-links`.
- New skills: `vaiz-automations`, `vaiz-agents`, and `vaiz-safe-changes`.
- Covered new tools: `get_started`, `search_knowledge_base`, `setup_space`, `create_project`, `create_board`, `get_board_templates`, `configure_board`, `reorder_board`, `edit_project`, `edit_milestone`, archive tools for tasks, milestones, projects, boards, and documents, `delete_board`, `delete_document`, `add_task_to_board`, `remove_task_from_board`, `set_followers`, `replace_document_fragment`, `edit_document`, `move_document`, `edit_comment`, `delete_comment`, `invite_members`, `set_member_role`, `set_member_deactivated`, `mark_notifications_read`, time entry creation and deletion, automation tools, and AI agent tools.

## 1.0.1

- Skills now tell the agent that Vaiz tools may be deferred and must be loaded through tool search instead of being treated as missing.
- Skills forbid falling back to the browser or Computer Use for Vaiz.

## 1.0.0

- Initial portable plugin for ChatGPT and Codex.
- Added the hosted Vaiz MCP server at `https://api.vaiz.com/mcp` with OAuth.
- Added skills for Space Memory, tasks, projects, milestones, documents, files, workspace activity, GitHub links, and Vaiz help.
