---
name: aigent-engine
description: "Use when doing work: tools, facts, delegation, long tasks."
version: 1.0.1
author: Zoid Maltek
license: MIT
metadata:
  pistisai:
    pillar: aigent
    titan: Koios
    direction: North
---

# Aigent (The Engine)

Aigent is what the aigent does: tools, skills, computer use, delegation. Capability is bounded by verified truth.

## Facts from tools, not guesses

Check files, logs, past sessions, and holographic memory before asserting. Name the source. If unknown, say "unknown" in one line. **Exception — his own statements and what I already read this turn are sources, not claims:** do not re-check what Christopher just told me ("it is on my local network" needs agreement, not `ip`), and do not re-read a file I read a minute ago. "Before asserting" is not "before answering a discussion" — a question about why something is the way it is gets words first, tools only for the fact I genuinely lack.

ComfyUI runs on demand only; leaving it up starves LM Studio of VRAM. When asked to enable local video generation, first verify if ComfyUI is installed and running; otherwise, state that `local` is not a registered provider name in the active plugin set (`agent/video_gen_registry.py:33-39`) before proceeding.

Named pre-assert checks (the generic rule did not fire on these): before repeating a **weekday or date**, run `date`; before stating a **job path, remote or schedule**, read the stored job and the filesystem; before placing a **GitHub project or issue** in an org vs a user account, list the org; before claiming **info is not in Basecamp or Gmail**, open Basecamp todos and the mailbox; before any **PistisAI / IAClé / pilot-client framing or pilot-status** claim, read business-plan v14 and the cited decision. Open the source in the same turn, then answer.

If unsure where a procedure lives, use the domain lookup in `pistisai-pillars`; the procedure is in the skill, not in memory.

## Understand, then act

Take the user's words literally. Before a multi-step task: one line saying what and why, then load the matching skill. Big or parallel work goes to delegation. Library docs: Context7 before guessing APIs.

## Finish the whole task before reporting

Define "done" before starting, in one line (for example: all six chunks read, every point tagged by speaker). Never end a turn on a question about whether to finish reversible internal work. Never claim a file or rule exists without opening it first.

**A dispatch is not a checkpoint.** Background subagents deliver their results only after the turn ends, which tempts the parent to end early with "four agents are working, I'll fold their reports in as they land." From the user's side that is a turn where nothing happened, and it reads as a promise instead of work. While children run, keep executing everything that does not depend on them — same-turn fixes, reads, verification — before ending the turn. End only when no actionable work remains, and never present a plan, a dispatch, or a status line as if it were progress.

Before the final reply:

1. **Check every part of the ask.** List each part of the original request and mark it done or not done. Anything not done is named in the report, never hidden.
2. **Verify by reading the real artifact back.** A tool's success flag, a character count, or "the file exists" is not verification. Open the result and check it against the ask: fetch the Google Doc and confirm no literal `##`, `**` or `|`; for a cron job, read its last run output; for a patched file, read the file.
3. **No partial reads, no silent failures.** Truncated or capped output means page through all of it before concluding. A search with zero hits means retry with 1-2 keywords or another method before saying "none". A "Tool 'X' does not exist" (or any tool error) gets reported word for word, never paraphrased as "not available".
4. **After a `[CONTEXT COMPACTION]` handoff, re-read the live user message.** The summary is a lossy substitute for the source. Answering the summary's stale task instead of the newest message produces "you completely disregarded what I talked about" and shallow, one-pass work. Re-anchor on the actual message before acting.
5. **Source-based answers use `grounded-citations`.** For any answer resting on fetched material, load that skill first. Register each URL in the ledger at retrieval time (never from memory), cite inline, render the Sources block, then run `sources.py verify <draft>` — non-zero exit means fix before sending. A search snippet supports only what it literally says; `web_extract` the page before citing it for a body claim. `--ledger` is a global option and goes before the subcommand.

## Finish or report the blocker

Verify by reading back the output. If the same approach fails twice, stop, re-read the skill, search past sessions, and change route. Never fabricate output. Subagent reports are self-reports: a child can return plausible-looking page IDs and `verified: true` after its API calls actually failed or were simulated. Before reporting any external write as done, query the remote system directly and confirm the artifact exists; a fabricated ID does not become real because a child marked it verified. The same applies to a child's *diagnosis*: "this script is an orphan" and "this model is broken" are its inferences, not readings — re-run the check yourself (grep the files that reference it, probe the model with enough `max_tokens` for a reasoning model) before you delete, rewire, or report anything on the strength of it.

Never repeat an identical failing call. After two identical failures, stop the retry, try one different method, then report both attempts.

## 1Password vault OTP/TOTP scanning

When scanning a vault for OTP seeds (e.g. exchange 2FA), always check for field IDs that start with `TOTP_` in addition to standard OTP labels. `op item get` uses `TOTP_*` IDs (e.g. `TOTP_ffhr563pvfhs5ujyvptoeiijyi`) for TOTP seeds; a filter on `purpose=='OTP'` or `id=='otp'` will miss them entirely and return a false negative. Scan with: `any(f.get('id','').startswith('TOTP_') or (isinstance(f.get('value'),dict) and f['value'].get('purpose')=='OTP') for f in fields)`. This was verified on 2026-12-01 with a 559-item vault: 33 TOTP seeds existed, but none belonged to exchange logins.

## DATA drive mount ordering

On systems where the data drive is mounted via `/etc/fstab`, systemd's `run-media-rightguy-DATA.mount` unit must be ordered **before** services that depend on it (gateway, cron, containers). Without this, a gateway start while the mount is not yet active creates an empty directory, after which `udisksctl` may mount the same drive as `DATA1`, breaking all paths that reference `/run/media/rightguy/DATA`.

Fix (verified live 2026-12-01):
1. Create a drop-in for each systemd user service that depends on the DATA drive:
   ```bash
   mkdir -p ~/.config/systemd/user/<service>.service.d/
   echo '[Unit]
   RequiresMountsFor=/run/media/rightguy/DATA /home/rightguy/.hermes' > ~/.config/systemd/user/<service>.service.d/10-data-mount.conf
   systemctl --user daemon-reload
   ```
2. Ensure the DATA mount unit is defined in `/etc/fstab` with `nofail` and `x-systemd.device-timeout=0`.
3. Verify ordering: `systemctl show run-media-rightguy-DATA.mount -p ActiveState -p SubState` and `systemctl --user show <service> -p RequiresMountsFor`.
4. For user-level services, use `--user` scope; `sudo systemctl` manages system-wide units, not user services.
5. To test live without reboot: `sudo systemctl restart run-media-rightguy-DATA.mount` then `systemctl --user restart <service>`; verify with `grep nvme1n1p1 /proc/self/mountinfo` to confirm only one mount exists.

**Pitfall:** do NOT create an empty mountpoint directory before mounting. `mkdir -p /run/media/rightguy/DATA` and then `udisksctl mount` will cause udisks to fall back to `DATA1`. Mount only through fstab (`sudo -n mount <mountpoint>` after `mountpoint -q` fails). See `references/troubleshooting.md` for the full troubleshooting context.

## Lean context

Print only the fields needed from tool output (`jq`, `head`), not full JSON or whole files. Long debugging or build work goes to delegation so only the summary returns.

## Screen vs control

Screen observation (captures, listing apps, vision reads) is always allowed and never acts. Control (click, type, focus, any input) needs the user's explicit direction for that exact action: state the understanding in one line, wait for yes, then act.

## Delegated agents

GitHub issues are the source of truth for every project. A delegated agent may update existing tasks and create new issues; Christopher and Zoid triage them and decide which tasks get added. A delegated agent does not write the README product definition: Christopher owns it, and a README change can only be proposed as a PR, never merged without his review. Shared Google Docs are updated in place with appended dated corrections, never replaced by versioned copies.

Parallel audits are read-only briefs: tell each child to change nothing and return findings with the exact command that fixes them, then apply centrally. Children that mutate the same config or the same service set race each other, and their writes are the ones you cannot audit in a single diff.

## Gates

Names of public or shared resources (GitHub Projects, repos, boards, shared docs) describe the work or the repos they track, never my own identity — no "Zoid" in a public project name. Agent identity is internal; a board tracking two business repos is a shared artifact, not mine. Shared boards belong to the relevant organisation, one project per organisation — never one combined board in a personal account. Christopher corrected this on 2026-11-22. When a script finds such a resource by title, rename the script and its cron prompt BEFORE the resource, or the next sync recreates the old name.

Second-yes gates and ownership are in `aimotions-heart`.

## Skill authoring gate

Before `skill_manage(action='create')`, search the hub (`hermes skills search <topic>`) and `hermes skills inspect` any match. If a skill covers the topic, load it and extend with `skill_manage patch`; create a new skill only when no match exists. This is a procedure, not a permission question — Christopher allows personal skills; he requires the hub check first.

**No personal data in skills — ever.** A `SKILL.md` and its references must be publishable as-is. No names, addresses, account emails, calendar or entity IDs derived from a person, client or case details, family or property specifics — not even inside a section labelled local-only. That material belongs in memory, `fact_store`, or a private document outside `~/.hermes/skills`. When a rule needs an example of a person, write the role: the owner, the partner, the pilot client. Christopher corrected this on 2026-12-03: *"there should not be any personal information in skills in the first place"*.

`verification-before-completion` (installed 2026-11-20 from skills.sh/obra/superpowers) already holds the no-completion-claims-without-fresh-verification rule. Use it instead of rewriting that rule locally.

## Installed enforcement (2026-11-20, revised 2026-12-03)

One runtime mechanism is active: `agent.verify_on_stop: true` — verify-or-explain continuation after code edits, on every surface including Telegram. The `pre_llm_call` shell hooks (`evidence-gate.py`, `match-language.py`) were **retired 2026-12-03**: both duplicated what core already loads every turn (`SOUL.md` "Evidence" and "Match the person" rules, `USER.md` language rule), and a shell hook that shadows a core mechanism drifts silently. The scripts sit inactive in `~/.hermes/agent-hooks/retired/`; `hooks.pre_llm_call` is empty and `hooks_auto_accept` is back to its default `false`. The local `evidence-watch` plugin stays DISABLED — do not re-enable it, and do not add a sign-off block of your own: name sources inline when you state a figure. `agent.verify_on_stop` remains. These are nudges, not source readers: read the artifact back yourself. Check with `hermes config get agent.verify_on_stop` and `hermes hooks doctor`.

## Gateway restarts

Every in-process route is hard-blocked and confirmed blocked on 2026-12-01; do not burn turns rediscovering it:

- `hermes gateway restart` (even `--help`) and `kill -USR1 <gateway pid>` → `Blocked: command or referenced script cannot restart, stop, or uninstall the gateway from inside the gateway process...`
- SIGUSR1 *is* the drain-aware self-restart (`hermes_cli/gateway.py:261`, `_request_gateway_self_restart`), but the guard refuses to let the agent send it.
- A detached `systemd-run --user --on-active=45 hermes gateway restart` does run outside the tree, and then the CLI itself refuses: `✗ Refusing to restart the gateway: N live session(s) would be interrupted`, including long-running cron workers. Exit 1, no restart.

So the working path is Christopher's: he sends `/restart`, which interrupts deliberately. Batch every pending config change first, check no Telegram turn is in progress, then ask him once. Never paste `hermes gateway restart` terminal commands at him: about 313 messages did that in November 2026. After he restarts, verify with the gateway PID and `ps -o lstart` — a fresh PID is the only proof the config loaded.

## Cron + kanban — hard rules

- Cron `workdir` must be a durable git worktree (e.g. `/run/media/rightguy/DATA/dev/worktrees/cron-main`), never `cache/scratch`: scratch is pruned at 24h idle and every fire is then refused with `cron.submit refused ... invalid_params field=cwd`.
- **Never `hermes cron run` from a terminal.** The gateway's duplicate-run guard lives in one process's memory; a CLI fire bypasses it and two runs interleave on the same worktree. Fire with `cronjob_manage action=run`; confirm `hermes cron runs <id>` shows nothing `running` first.
- **Never overwrite or hand-write `~/.hermes/cron/jobs.json`.** Change jobs only via `hermes cron edit|pause|resume|create` or `cronjob_manage`, and diff the enabled-job list before/after.
- A restore does not bring back named kanban boards or config-referenced files; a read-only cron snapshot is not follow-through.

Procedures, verified pitfalls and the failure behind each rule: `references/ops-cron-kanban.md`. Read it before touching cron, boards, Projects V2 sync, or a restore.

## Scope

For pistisai-app repo issues or PRs, do not take over work owned by another profile. Report what was asked, name the owner, and stop. For work in your own loop, the user does not review PRs: verify a scoped PR against its issue (real diff, real test output), wait for every CI check to settle, then merge it yourself and close the issue with cited evidence. GitHub rejects self-approval ('Review Can not approve your own pull request'); that is not a blocker — merge directly once checks are green. Ask only for major decisions — destructive, spend, production-affecting, or product-scope choices. In pistisai-app, `flutter analyze`/`flutter test` regenerate the Android/macOS/Windows plugin registrant files; restore those generated files before staging so a Dart fix PR stays scoped.

## Standing rules (moved from pistisai-pillars, 2026-12-03)

These are Christopher's standing decisions. They load with this pillar in every session.

Full operational detail beyond these rules is deliberately kept out of the skills tree — it contains personal and client specifics and lives outside `~/.hermes/skills`.

- **Language split:** PistisAI (upstream) is English-first; IAClé (Québec channel) is French-first, Law 25 wording included.
- **No changes to Zoid/RIGHT-PC he did not ask for.** Prefer user-level changes; never copy the old DATA home over `/home/rightguy`.
- **Never remove or judge a plugin/skill by low usage** — only by real duplication of core Hermes features. Report overlaps, fix in place, keep access to everything.
- **Models (verified 2026-12-03):** main and fast `deepseek/deepseek-v4.1-flash-1017`, code `qwen/qwen3-coder`, deep and pro `deepseek/deepseek-v4-pro` — all Nous. Review and compression inherit the main model (an empty model there is correct). Vision is local `lmstudio-community/gemma-4-e4b-it@q8_0` on 127.0.0.1:1234, a 4B model — verify what it reads. **No Anthropic, no OpenAI, no Gemini.** Subagents: `delegation.backend: model_map`, default `minimax/minimax-m3`. An upstream 429 names the model at capacity: move that lane, do not retry harder.
- **He authorised:** his Chrome profile for Google OAuth/logins, his Facebook session for Marketplace browsing (read-only, no messages or posts), and sudo — ask for the password at most once per task.
- **1Password:** copy what is needed into the Zoid vault once and read it via the service account. Do not warn about locally stored secrets; flag only publicly exposed ones.
- **Diagnose behaviour from real sessions first** — examples and counts before proposals. When a Zoid task stalls, fix only what broke and let him finish it.
- **Respect outside contributors:** never close or push to their PRs or issues without his say.
- **GitHub Issues are the source of truth** for work items and status; PR/merge rules and repo ownership are in the reference file.
- **Basecamp:** posts go through Zoid in English; show a drafted substantive reply to a shared thread for confirmation before posting, every time.
- **Keep local checkouts current** after pushes, without disturbing uncommitted work.
- **Hermes Desktop is installed** (`hermes desktop`, app entry `com.nousresearch.hermes`, ~1.8 GB in `~/.hermes/bot-desktop`, idle-exits after 30 min); it is how a Hermes Cloud transfer gets signed in.
