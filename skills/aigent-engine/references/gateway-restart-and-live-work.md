# A restart that will not happen, and whether live work is stuck

Use when a `/restart` (or any drain-triggered restart) is pending and the gateway is still serving, or when a background delegation looks stuck.

## What restart-when-idle actually does

- `/restart` writes `.restart_notify.json` and `.restart_last_processed.json` under `$HERMES_HOME`, acknowledges, and keeps serving. It fires at the first moment the live-work set is empty.
- Nothing is refused while it waits, and nothing is interrupted: the wait cap only logs `Restart still waiting after 1800s; live work is NOT interrupted (only a forced restart stops it)`.
- New inbound turns — webhooks, cron, chats — join the set, so one busy route can keep a restart pending indefinitely.
- A second `/restart` while one is pending answers "draining for restart (N active agent(s))". That reply is the design, not a failure.

## Read the live set

1. `hermes gateway status`: the `Gateway draining for restart (N active agent(s))` block lists each unit — kind, session, pid, elapsed, model, current tool.
2. `ps -o pid,lstart -p <Main PID>`: the only proof of which process is actually serving.
3. `grep -n -i restart $HERMES_HOME/logs/gateway.log`: the signatures are `Restart requested; waiting for idle`, `Restart wait complete`, `Restart still waiting after 1800s`, `Stopping gateway for restart`.

What counts as live: chat turns, cron jobs, background delegations, notify-watched processes, queued completion notices, API-server runs. Any unit that will deliver another turn blocks the restart.

## Progressing or wedged

State is in `$HERMES_HOME/state.db`. The `sqlite3` CLI is often absent; use Python's `sqlite3` module.

- `select id, message_count, tool_call_count, api_call_count, last_activity_at, last_activity_description from sessions where id=?`
- Sample twice, about two minutes apart. Counters rising means progressing. Counters frozen while `last_activity_at` keeps refreshing and the description still reads `tool running: …` means parked on a tool, not thinking.
- `session_turn_leases` holds `holder` and `expires_at` (acquired + roughly 16 minutes) per conversation.
- `async_delegations.state` flips only when the whole run settles, and `updated_at` stays at dispatch time. A delegation that already committed, pushed and printed its summary still reads `running` while the verify-on-stop continuation runs. Judge by the session counters, the transcript tail and the worktree — never by that column alone.

## Attribute a mystery subprocess

`tr '\0' '\n' < /proc/<pid>/environ | grep HERMES_SESSION` names the session and platform that spawned it; `ps -o lstart,etime,pcpu,stat -p <pid>` shows whether it is working. This is how a stray bash under an MCP server gets tied to the turn that caused it.

## The MCP cork

An MCP server can serialize its tool calls. One long call — a PTY child of the MCP node process running a polling loop — holds every other caller: many turns all reporting the same `tool running: mcp__…` with zero completed calls in `mcp-stderr.log` is one cork, not many stuck turns. Compare the last completion timestamp against the wall clock before blaming the turns, and let the loop hit its own cap; killing another session's tool subprocess is not the agent's call.

## Is the delegation stuck?

- Read the tail of its transcript: a final `## Summary` means the work is finished and only verification runs after it.
- Confirm durability independently — `git log --oneline -2` and `git rev-parse HEAD origin/<branch>` in its worktree. Matching SHAs prove the push landed even while the record still says running.
- Generated-file churn (Flutter plugin registrants and similar) is a working-tree artifact, not lost work, but it still has to be restored before the branch is staged.

## What the agent may do

- There is no per-turn cancel reachable from the CLI, and every in-process restart route is blocked. Do not smuggle a force stop through `gateway.control_socket.pause_gateway_for_update(force=True)` in a detached wrapper — same blocked class, and evading the guard is worse than waiting.
- When live work will not drain, name each unit, say whether its work is already on disk, and let him stop the process from his own shell. State the cost — which turns and delegations die — before he does.
