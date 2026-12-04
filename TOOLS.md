# IST MCP tool glossary

The MCP server enforces these actions. Your agent should explain the result of
each write and use the same run ID throughout a conversation. A shared HTN
organization token carries all IST capabilities. Persistent configuration changes
require a separate, explicit user confirmation in chat.

| Tool | What it does | Effect |
|---|---|---|
| `get_data_status` | Shows uploaded weeks, source freshness, and completeness. | Read |
| `create_upload_ticket` | Issues a short-lived, one-use URL and upload session ID. A coding agent can POST attached Excel bytes to it; otherwise the planner can use its file-picker page. | Enables staging; does not import |
| `stage_workbooks` | Stages authorized Excel file references when this chatbot has a connected attachment fetcher. That direct handoff is not yet configured. | Stages files when connected |
| `validate_upload` | Rechecks a staged upload and reports weeks, changes, errors, and warnings. | Read/check |
| `commit_upload` | Saves validated data. A changed upload may automatically start a full or reallocation run. | Writes data; may start run |
| `get_import_job` | Follows a background import and its forecast `run_id`. | Read |
| `get_config` | Reads the persistent policy revision and counts of available choices. | Read |
| `search_config_options` | Finds current store, style, season, channel, or region choices. | Read |
| `preview_config_change` | Shows an exact proposed setting/exclusion diff and warnings. | Preview only |
| `apply_config_change` | Saves a proposal after the user confirms that exact diff. Settings persist until changed again. | Writes policy |
| `start_run` | Queues `full` or `reallocate` with optional `target_season` and `planning` for this run. | Starts run |
| `get_run_status` | Reports the stage or error for one run ID. | Read |
| `list_runs` | Lists recent run IDs and states. | Read |
| `get_run_results` | Reads forward and historical-audit summaries for one completed run. | Read |
| `query_plan` | Searches the complete selected transfer lines beyond the dashboard preview. | Read |
| `download_report` | Issues a short-lived, single-use forward or audit Excel link for one run ID. | Read/download |

## Winter weekly plans

Production `early` and `mid` weekly plans include last-piece consolidation for
Winter 2026 (`10590`) style-colours at **85% or higher** in the latest completed
sales week's IST Style Status. The Top 10 ranking uses cumulative units across
sizes from week **0928**, including that week. Missing readings make the
affected colours ineligible for consolidation. Regular transfers still consider
every eligible colour. Both move types share the stock and transfer limits.

If a Style Status-only upload returns no run ID, use `start_run` in `reallocate`
mode with the saved `early` or `mid` phase after a completed full run covers the
latest sales inputs. The plan settings show the count of missing Winter readings.

## One-off seasonal runs

Check that the connected `start_run` tool exposes `target_season` and `planning`
before submitting a one-off seasonal run. If either is unavailable, tell the
planner their connector cannot submit the requested override. Use
`search_config_options` with `kind: "seasons"` to resolve the season code.
Pass the code as `target_season` and set `planning.phase` to `early`, `mid`, or
`end`. For `end`, include `planning.season_start` and `planning.season_end` as
`YYYY-MM-DD` dates. The forecast service uses its defaults for omitted fields in
the `planning` object. Read `get_config` and copy applicable settings into the
override when the planner wants those values carried into the run.

These options apply to the submitted run only. To change the phase for future
runs, use `preview_config_change` and `apply_config_change`. Submit the phase and
required dates as `set` operations in the same proposal.

An `end` draft produces last-piece moves only. Winter uses the same 85% rule
and Top 10 ranking as the weekly plan.

## Tool choices that matter

- Before sending a workbook, check its filename, size, Excel format, and sheet
  weeks locally when the agent can access it. Report a filename/sheet-week
  mismatch. The server's `validate_upload` result remains authoritative.
- After a ticket upload, call `validate_upload` with its session ID and show
  errors, warnings, affected weeks, and row-count changes before committing.
  A coding agent keeps the one-use URL out of chat; share it only when the
  planner needs the file-picker page.
- An uploaded weekly sales/order change may start its own full run. Use the
  `run_id` in `get_import_job`; avoid a second `start_run` call.
- Save a requested policy change **before** committing an upload that will
  automatically run, so that run captures the intended revision.
- Excluding a season or changing a policy dial affects allocation alone. After
  a completed full run for the current weekly inputs, use `reallocate` to apply
  that change. It reuses the cached forecast.
- Changed weekly sales or order inputs need a `full` run to rebuild the
  forecast and allocation. Follow the upload's automatic run when it starts
  one. If no usable full-run cache exists, start `full` before reallocation.
- `get_run_results` is a summary. Use `query_plan` for a store/style question
  about the complete selected plan. The dashboard preview alone is incomplete.
- A forward result recommends moves for an unobserved week. Historical audit
  estimates are simulated; neither is a measured sales increase from that plan.
