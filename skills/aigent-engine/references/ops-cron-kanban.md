# Ops pitfalls — cron, kanban, restore, snapshots

Read this before touching cron jobs, kanban boards, or restoring a profile after a wipe.
The pillar (`aigent-engine`) keeps only the hard prohibitions; the verified detail and the
specific failures that produced each rule live here.

## DATA drive mount ordering

On systems where the data drive is mounted via `/etc/fstab`, systemd's `run-media-rightguy-DATA.mount` unit must be ordered **before** services that depend on it (gateway, cron, containers). Without this, a gateway start while the mount is not yet active creates an empty directory, after which `udisksctl` may mount the same drive as `DATA1`, breaking all paths that reference `/run/media/rightguy/DATA`.

Verified incident (2026-12-01): `cron.submit refused ... invalid_params field=cwd` appeared 22 times for `pistisai-queue-progress` because the cron `workdir` (`/run/media/rightguy/DATA/dev/worktrees/cron-main`) was not under a mounted filesystem — the gateway had started before `udisksctl` mounted the drive, and the empty `/run/media/rightguy/DATA` directory was a tmpfs mount. The gateway never discovered the underlying btrfs.

Fix (verified live):
1. Create a drop-in for each systemd user service that depends on the DATA drive:
   ```bash
   mkdir -p ~/.config/systemd/user/<service>.service.d/
   echo '[Unit]
   RequiresMountsFor=/run/media/rightguy/DATA /home/rightguy/.hermes' > ~/.config/systemd/user/<service>.service.d/10-data-mount.conf
   systemctl --user daemon-reload
   ```
2. Ensure the DATA mount unit is defined in `/etc/fstab` with `nofail` and `x-systemd.device-timeout=0`.
3. Verify ordering: `systemctl show run-media-rightguy-DATA.mount -p ActiveState -p SubState` and `systemctl --user show <service> -p RequiresMountsFor`.
4. To test live without reboot: `sudo systemctl restart run-media-rightguy-DATA.mount` then `systemctl --user restart <service>`; verify with `grep nvme1n1p1 /proc/self/mountinfo` to confirm only one mount exists.

**Pitfall:** do NOT create an empty mountpoint directory before mounting. `mkdir -p /run/media/rightguy/DATA` and then `udisksctl mount` will cause udisks to fall back to `DATA1`. Mount only through fstab (`sudo -n mount <mountpoint>` after `mountpoint -q` fails).

## Cron workdir and firing

Cron `workdir` must be a durable path (a real git worktree such as `/run/media/rightguy/DATA/dev/worktrees/cron-main`), never under `cache/scratch`: scratch is pruned after 24h idle and the gateway then refuses every fire with `cron.submit refused ... invalid_params field=cwd`. `pistisai-queue-progress` failed 22 runs in a row that way until 2026-12-01. Never run `hermes cron run` in a foreground terminal with a timeout: the CLI owns the run and the timeout kills it mid-flight (side effects unknown). Fire jobs with `cronjob_manage action=run`, which runs them in the gateway.

**Never `hermes cron run` from a terminal, ever.** The gateway's duplicate-run guard (`try_register_running_job`) lives in one process's memory; a separate CLI process bypasses it. On 2026-12-01 two queue runs executed the same job at once in the same worktree (00:49 CLI fire plus 00:55 gateway fire), interleaving `git checkout`, rebase and `gh pr merge` on the same repo, and the CLI one was recorded `unknown` when the scheduler lost its owner. Before any manual fire, run `hermes cron runs <id>` and confirm nothing is `running`.

Never overwrite or hand-write `~/.hermes/cron/jobs.json` (no `cp backup jobs.json`, no python json rewrite). On 2026-11-30 a `cp jobs.json.zoid-original jobs.json` restored a Nov 18 copy and silently deleted 4 live project crons (iacle-queue-progress, both issue-progress monitors, Basecamp sync). Change jobs only via `hermes cron edit|pause|resume|create` or `cronjob_manage`, and diff the enabled-job list before/after.

## Restore after a wipe or profile rebuild

After an OS wipe/profile rebuild, config and memory restores do NOT restore boards: Hermes keeps named boards at `~/.hermes/kanban/boards/<slug>/kanban.db` (plus `board.json`), and the active slug at `~/.hermes/kanban/current`; the `default` DB at `~/.hermes/kanban.db` holds no named cards. If boards look empty, copy the board tree and `current` from the newest data-drive snapshot (e.g. `/run/media/rightguy/DATA/ZOID/hermes/kanban/`) back into `~/.hermes/kanban/`, backing up the live dir first, then verify with `hermes kanban boards list` and a `--json` card count. Drop copied `-shm`/`-wal` sidecars before reopening.

Config restore also leaves referenced files behind: grep config.yaml for paths (hooks, mcp-tokens, assets) and confirm each resolves in the live profile — a restored `hooks:` block pointing at a missing agent-hooks/*.py only warns (non-fatal) but a missing `mcp-tokens/` silently breaks that MCP server. Restore those from the canonical data-drive snapshot and checksum-verify.

After a verified restore, snapshot the working build BEFORE archiving old backups: copy the live profile's config/tokens/skills/cron/plugins/profiles/memories/hooks/kanban to DATA/ZOID/snapshots/build-<stamp>/, using SQLite's online backup API for state.db, memory_store.db and every board DB (not raw file copies — WAL content). Generate SHA-256 MANIFEST.sha256 LAST, after all files are final (a manifest written while another file is still open hashes a changing file), then verify with `sha256sum -c`; include a RESTORE.md. Then MOVE (never delete) old backup sets into DATA/archive/ with an ARCHIVE-INDEX.md and README-MOVED.md pointers at the old paths.

When a small config-referenced file is missing from every backup, the session DB is a legitimate recovery source: query `messages.tool_calls` for the original `write_file` arguments and restore the content verbatim instead of fabricating it.

Remember the physical topology: OS and DATA are separate NVMe disks, so an OS crash is covered, but a DATA-disk failure is not — a second medium is still required for 3-2-1.

## Kanban follow-through

A read-only cron snapshot is not progress. To make a scheduled job follow through: create one kanban board per project (`hermes kanban boards create <slug> --name <name>`; slug is positional, not `--slug`), sync GitHub items to cards each run, and have the cron mark cards complete with evidence. Verified pitfalls: an unassigned `ready` card is NOT auto-dispatched by the gateway dispatcher (a throwaway test card stayed `ready` with only a `created` event), so unassigned cards are a safe durable ledger — pass `--idempotency-key gh-<N>` so re-seeding never duplicates. `hermes kanban create` takes the title positionally; `boards create` takes the slug positionally. `comment <id> <text>`, `complete <id> --result <text>`, `block <id> --kind needs_input <reason>` are the closing verbs; always read back with `--json` to verify counts. Editing a cron prompt: write it to a file and use `hermes cron edit <job_id> --prompt "$(cat file)"` — avoids fragile JSON/tool escaping. Verify the stored prompt in `~/.hermes/cron/jobs.json` after editing.

Kanban reconciliation pitfall: `gh-project-sync.py` seeds cards for OPEN GitHub items but never closes them. Hundreds of cards for closed issues stay `ready`, and a naive autoassign script dispatches workers to finished work. Filter autoassign by the sync's `gh-project-sync.snapshot.json` open-item card ids, and reconcile stale cards inside the sync. Skip any card whose body mentions an OPEN issue key/URL: duplicate cards for an open issue can hold a real `needs_input` owner question. Back up the board DB before bulk completion; the CLI has no reopen verb — restore a wrongly completed row from the backup with a single SQLite transaction and add a blocking event with the reason.

## GitHub Projects V2 sync

For a shared GitHub Projects V2 kanban mirror, run the sync as its OWN deterministic job (`cronjob_manage create` with `script`, `no_agent=true`, `deliver=local`); the project crons then just read the snapshot instead of each paying the ~90s sync. Verified pitfalls in `gh-project-sync.py`: Projects V2 needs the `project` scope (`gh auth refresh -s project`; `write:project` is invalid); `hermes kanban create` prints `Created t_...`, not JSON; `gh api ... --jq .node_id` returns a bare string, not JSON; `fields { nodes }` is a `ProjectV2FieldConfiguration` union so selections need inline fragments (`... on ProjectV2Field { id name }`), and `createProjectV2Field` returns `projectV2Field`, not `field`. Each cross-run cron also needs its OWN state file (`~/.hermes/cron/state/<project>-queue-state.md`) so it carries merged/closed/blocked forward instead of re-reporting unchanged blockers.
