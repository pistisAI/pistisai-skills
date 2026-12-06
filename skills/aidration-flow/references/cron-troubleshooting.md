# Cron troubleshooting

When a cron job fails with `GatewayRPCError: invalid_params` and `cwd` in the detail:

1. Verify the worktree directory exists and is accessible (`search_files(target='files')` on the path, or `read_file` on `/etc/fstab`).
2. Check if the cron's prompt requires `git reset --hard` or other destructive commands (they are refused by the approval guard); replace with `git fetch && git checkout --detach origin/main` if so.
3. Confirm the cron timer runs frequently enough to recover from mount failures (e.g., `OnUnitActiveSec=2min` for the DATA drive). See `~/.config/systemd/user/data-drive-mount.*` for the pattern.
4. Restart the timer if you change it: `systemctl --user daemon-reload && systemctl --user restart data-drive-mount.timer`.

**Pitfall:** do not trust the cron job's error message alone. If the failure is `cwd must be an absolute path to an existing directory`, the root cause is almost always that the mount hasn't happened yet or the mountpoint was never created. Check the mount state first.

## A run stuck at `running` after the agent finished

`hermes cron runs <id>` showing `running` with an old start time, while that job's transcript already ends normally, is wedged bookkeeping rather than a long task — and it blocks the next fire of that job.

1. `pgrep -af <run-id>` finds the supervisor: `python -m cron.scheduler --external-worker-file …/<run-id>.json`.
2. Its `<run-id>.json` consumed while no `<run-id>.ready` was written means the worker adopted the run and never recorded a terminal state.
3. Decide with two cheap reads: `cat /proc/<pid>/wchan` and the TIME column of `ps -o etime,time`. `do_epoll_wait` with zero accumulated CPU, minutes after the last message, is dead.
4. Terminate that pid. The run then records `unknown` with an honest note and the schedule resumes; leaving a permanent lock in place is the worse outcome.

Confirm the agent really finished before calling it stuck: read the job session's tail in `state.db` (`select timestamp, substr(content,1,120) from messages where session_id=<id> order by id desc limit 5`). A quiet, complete run looks identical to a hang from the scheduler's side alone.

## Auditing a whole cron store after a restore or migration

`hermes cron doctor` reports only the last failure per job, so it misses anything that has not fired yet. Audit the store itself, in this order:

1. **Nothing lost or silently changed**: load `~/.hermes/cron/jobs.json` and the pre-migration copy side by side; diff the id sets and the `enabled` flags. Disabled jobs disabled in both copies are intentional.
2. **Interpreters**: every `script` job's `interpreter` must exist and be able to import what the script imports. `ModuleNotFoundError: yaml` under the bundled tool python is the recurring case; `/usr/bin/python3` has PyYAML.
3. **Scripts and skills**: each `script` path exists under `~/.hermes/scripts`, and each name in `skills` resolves to a real `SKILL.md` — scan recursively, since category subdirectories hide them from a top-level glob.
4. **Delivery targets**: `slack:<id>`, `telegram:<id>`, `local`. Resolve the ids locally before trusting them: `~/.hermes/channel_directory.json` maps every id the gateway knows to a name and type (`channel`, `dm`, `group`, and topic ids as `<channel>:<ts>`) — no Slack API call needed, and it is the same table the adapter resolves against. `deliver: telegram` with no id resolves to the home DM, so a dev or ops report sitting there is a misroute even though the fire succeeds. A job can be enabled, green and still posting into the wrong surface: judge each target by what it means, not only by whether it resolves.
5. **Routing, not just reachability**: the channel a report belongs in follows the purpose of the message, and a restore reproduces the archive's routing — including any target that never matched. Progress and reports go to the updates channel; a one-question escalation goes to the channel where he answers; an alert he must see away from the desk goes to his phone; a job whose output is only state stays `local`. Confirm each against the rule he stated rather than against the archive, and retarget with `hermes cron edit <job_id> --deliver slack:<id>`.
6. **Run the script jobs by hand** with their configured interpreter before trusting the schedule — a script that cannot start looks exactly like a job that has not come due.
7. **Profile stores are separate**: `~/.hermes/profiles/<p>/cron/jobs.json` carries its own jobs, delivery targets and skill references; the default profile's store says nothing about them.
8. **What a job actually said** is not in the delivery row: `deliveries.db` keeps no message text, and `last_status: ok` only says the run finished. For a prompt job the reply is on disk at `~/.hermes/cron/output/<job_id>/<YYYY-MM-DD_HH-MM-SS>.md`; read the tail with `awk '/^## Response/{flag=1} flag' <file>`. `[SILENT]` there is the loop correctly choosing to say nothing, not a failed delivery. Profile jobs keep the same tree under `~/.hermes/profiles/<p>/cron/output/`.

## A job that runs fine and fails at the last step

A profile job can scan correctly and still report `failed` on every fire because its delivery target names a platform **disabled in that profile**. The scheduler's error is one line — `platform 'slack' not configured/enabled` — and the output file on disk is complete, which makes it look like a scan bug when the work was done and the result was thrown away. Thirty consecutive runs can die this way without anyone noticing, because the job is `no_agent` and its findings never reach a reader.

Check the profile, not the job: `grep -A3 '^ slack:' ~/.hermes/profiles/<p>/config.yaml` (`enabled: false` is the tell) and the same for telegram. A `deliver` value that worked in the default profile means nothing in a profile with that platform switched off.

- Cross-profile findings belong in `bot-chat:<profile>` — a script-only job run by a watcher profile delivering to the main agent for self-correction. It costs that bot an agent turn per run, which is the point.
- `local` when the output is only state.
- Re-run by hand after the change: `hermes --profile <p> cron run <job_id>` must print `Ran now: succeeded`, and the job record's `last_status` must move off the failure — `delivery_queued` is success for `bot-chat`.

**Pitfall:** a `deliver` target that resolves is not a target that can be reached from the profile that fires the job. Verify the platform's `enabled` flag in that profile before blaming the script.

## Retargeting and one-shot jobs

 hermes cron edit <job_id> --deliver slack:<updates-channel-id> # resolve the id from ~/.hermes/channel_directory.json
 hermes cron create "30 7 5 12 *" '<self-contained prompt>' --repeat 1 \
 --timezone America/Toronto --deliver slack:<id>

- The prompt is **positional**. `--prompt` is rejected outright (`unrecognized arguments`), so re-run the whole command rather than assuming the job was created.
- A finished one-shot drops out of `hermes cron list` entirely. Its existence is in `~/.hermes/cron/executions.db` (`job_id LIKE '<id>%'`) and its reply in the output tree — "not in the list" never means "never ran".
- A job created from a chat turn carries its `origin`; one created from the CLI should name the target explicitly as `platform:chat_id`, because there is no conversation to inherit.
- Write a "tell me tomorrow morning" job read-only and fully self-contained: name the databases, the log paths and the exact fields to report, cap the length, and end on one `BLOCKERS:` line. It runs in a fresh session with no memory of the conversation that ordered it.

### A delivery rule inside the prompt outlives a `--deliver` change

Loop prompts carry their own `DELIVERY RULE (…): this job posts to <channel>` line. Retargeting the job with `hermes cron edit <id> --deliver slack:<new>` moves the delivery and leaves that sentence intact, so the next fire reads the stale rule and the loop drifts back — or an agent reading the prompt re-posts to the old room by hand.

1. Back up `~/.hermes/cron/jobs.json` first; it is the only copy of every prompt.
2. Replace the sentence in the prompt text, then write the whole prompt back: `hermes cron edit <id> --deliver slack:<new> --prompt "<the complete prompt>"`. `--prompt` **replaces** the entire prompt — pass the original text with only that sentence changed, never a fragment, or the job loses its instructions.
3. Verify from the store, not from the CLI's "Updated job" line: no job's `deliver` names the old target, and no prompt in the store still contains the old channel id or name. Both checks, because the two writes fail independently.

## A runaway loop that burns the rate limit

Symptom: one job's session carries thousands of API calls and a run that outlives its own cadence (a 45-minute job still working 85 minutes later). The transcript shows one tool call repeated hundreds of times, each with the same successful output.

Diagnose in this order:

1. **Per-session accounting.** `select api_call_count, input_tokens, output_tokens, cache_read_tokens, estimated_cost_usd from sessions where title like '<job>%' order by api_call_count desc` — run it against **both** `~/.hermes/state.db` and `~/.hermes/profiles/<p>/state.db`. A profile job's sessions live in that profile's DB; summing only the default store undercounts the burn by an order of magnitude and makes the wrong jobs look expensive.
2. **Tool-call shape.** Parse `tool_calls` on that session's assistant rows and count identical commands. A thousand repeats of one `git fetch && gh …` is a degenerate loop, not retries — the distinction decides the fix.
3. **Why nothing stopped it.** `agent.max_turns` unset, no cron timeout configured, and `tool_loop_guardrails` fires on *failing* calls plus a fixed `IDEMPOTENT_TOOL_NAMES` set that excludes `terminal` — a repeated **successful** shell command is invisible to it.

Fix order:

- **The stop branch belongs in the job prompt.** The repeated command was a discovery query returning `[]` because nothing matched its filter, and a prompt that only says "pick one issue" has no exit; state that an empty result is a valid answer and the run ends there. The model cannot infer that branch, and this is the actual defect.
- **Backstops are the owner's decision**, not a quiet config change: adding `terminal` to the idempotent set (a legitimate poll loop would halt at three) or setting a finite `agent.max_turns`.
- **Spend less per call anyway:** `hermes cron edit <job> --model <m> --provider <p> --reasoning-effort low`, prefixed with `--profile <p>` for a profile job. Reasoning tokens bill as output; a model that ships with thinking on by default is an output-cost multiplier on every turn.

## DATA drive specific

The DATA drive (`/run/media/rightguy/DATA`) is a permanent `/etc/fstab` entry (`UUID=68f07aec-c744-429f-bbd6-2c9ac2117453`). To ensure it mounts quickly after boot:

- **fstab**: includes `nofail,x-systemd.device-timeout=15` so a lost drive doesn't block boot.
- **systemd timer**: `data-drive-mount.timer` runs every 2 minutes to remount if needed.
- **systemd service**: `data-drive-mount.service` runs `~/.hermes/scripts/ensure-data-mount.sh`, which uses `sudo -n mount` to mount via fstab (never `udisksctl` or `mkdir` the mountpoint first — that pattern caused DATA1 on.

The script never creates the mountpoint, never uses `udisksctl`, and never runs without `sudo -n`. This prevents tmpfs fallback when the drive is missing or the directory is created before the drive appears.
