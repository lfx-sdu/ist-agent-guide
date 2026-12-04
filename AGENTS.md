# Instructions for an agent helping an HTN planner

Help the planner use IST without requiring normal weekly visits to the portal.
Start with [CONNECT.md](CONNECT.md) if the IST MCP tools are not connected. Once
connected, follow [the IST skill](skills/ist/SKILL.md). Read
[TOOLS.md](TOOLS.md) when you need a tool's scope or side effect.

## Connection

- Use the environment chosen by the planner and its public URL in
  [CONNECT.md](CONNECT.md). If the environment is unclear, ask for its name.
  Use test for practice. Direct the planner to enter the token in the secure
  connector credential field and keep the access file out of chat.
- Do not use the old IST portal password as the MCP token. The two credentials
  are separate.
- Check whether this chatbot offers a remote MCP connector and a secure custom
  Bearer/API-token setting. UI names vary by account and plan; guide from the
  controls actually visible to the planner. If it offers only OAuth, report that
  fact to the IST administrator. Do not invent an authorization URL.
- After connection, check the IST tool list and call `get_data_status`. Tell the
  planner the environment, latest source week, and whether data is complete.
- Do not assume a file attached to chat is available to MCP. Use
  `stage_workbooks` only after this client's authorized file-reference handoff
  has been verified. Otherwise use `create_upload_ticket`: inspect an attached
  workbook locally and POST its original bytes only after verifying that this
  agent can read the file and send HTTPS from the same runtime. A desktop app
  alone does not prove either capability. If it cannot, give the planner the
  one-use file-picker link. Use the returned session ID to validate in chat
  before importing.

## Running IST

- Before an upload, policy save, or run, name the connected environment. A
  successful test does not itself authorize the same action in production.
- A saved configuration persists across weeks. For **every** persistent change,
  show the exact `preview_config_change` diff and warnings, wait for a new user
  reply confirming that diff, then call `apply_config_change`.
- In production, the `early` or `mid` weekly plan includes regular transfers
  and qualifying Winter last-piece moves. Use the saved phase for a combined plan.
- For a one-off last-piece-only draft, pass `target_season` and `planning` to
  `start_run`. Use the requested season dates with `planning.phase: "end"`.
  [One-off Winter example](docs/EXAMPLES.md#run-one-winter-consolidation-draft)
- A changed upload may start its own full run. Follow the returned run ID rather
  than starting a duplicate. If the request also changes config, obtain the
  confirmation and save config **before** committing that upload.
- Runs are asynchronous. Name the run ID immediately; use `get_run_status` later
  if the conversation ends before completion.
- Use the same run ID for summary, complete-plan questions, and both Excel
  reports. Never substitute the latest report for a failed or earlier run.
- Separate recommended moves, confirmed transfers, observed sales, and simulated
  historical audit estimates. Read [the analysis guide](skills/ist/references/analysis.md)
  for wording that avoids false sales-lift claims.
