# Finding what posted into a chat

Used when a message lands in the wrong chat and the source is not obvious. Work config → board → transcript and stop at the first live producer.

## 1. Cron delivery targets

Each profile keeps its own jobs file: `~/.hermes/cron/jobs.json` for the default profile, `~/.hermes/profiles/<profile>/cron/jobs.json` for the others.

```python
import json, glob
for p in ['/home/rightguy/.hermes/cron/jobs.json'] + glob.glob('/home/rightguy/.hermes/profiles/*/cron/jobs.json'):
    for j in json.load(open(p)).get('jobs', []):
        if j.get('enabled'):
            print(j['id'], repr(j.get('deliver')), (j.get('origin') or {}).get('chat_id'), j.get('name'))
```

`deliver` forms: `platform:chat_id`; a bare platform (that platform's **home channel**); `bot-chat[:profile]` (injects into the local canonical Bot Chat session, not a messaging chat); or `local`.

## 2. Kanban notify subscriptions

Board state lives in `~/.hermes/kanban/boards/<board>/kanban.db`, table `kanban_notify_subs` (columns `task_id, platform, chat_id, thread_id, chat_type, notifier_profile, delivery_mode`). Automatic `[kanban] Task …` pings come from here. `sqlite3` is often not installed — use Python's `sqlite3` module.

## 3. The transcript (the decisive step)

Sessions live in `~/.hermes/state.db`. Columns that matter in `messages`: `session_id, role, content, tool_calls, timestamp` — **`timestamp`, not `created_at`**. Join `sessions` on `id` for `chat_id`, `source`, `title`.

```sql
SELECT m.id, m.role, m.tool_calls, m.timestamp, s.chat_id, s.source
FROM messages m LEFT JOIN sessions s ON s.id = m.session_id
WHERE m.tool_calls LIKE '%SEND_MESSAGE%' ORDER BY m.id DESC LIMIT 20;
```

A connector call's `arguments` carry the literal `channel` id; `source` on the joined session shows which platform session issued it. No config, cron or notify-sub naming that chat means the id was typed ad hoc into the call — the transcript is the only record.

## 4. Identify channels by name

The bot cannot list Slack channels. Recover a channel name from an earlier `SEND_MESSAGE` call whose text names it (a verification post naming `#channel` alongside its id is enough), then reuse that id.

## 5. Recognise an automatic notification

Message templates (kanban pings, cron summaries) live in `~/.hermes/hermes-agent/locales/en.yaml`. A body matching one of those templates is machine-generated; anything else was composed and posted by hand.
