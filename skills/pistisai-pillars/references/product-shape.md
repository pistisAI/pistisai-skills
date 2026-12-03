# Product shape — self-contained interface (owner, 1 Dec 2026)

Reference for `pistisai-pillars`.

The app is a one-stop interface across the user's devices to talk to their agent.
**No external chat platform is part of the product.**

- **Slack, Telegram, Discord exist only as optional connectors** — if the user already has an
  account there and chooses to connect it, it can be reached. They are never the notification
  path, never a required host, and never a dependency of a journey.
- **Simplicity is a requirement, not a preference.** Every "just add a bot on platform X" idea
  is measured against the self-contained requirement and loses.
- **The desktop is the hub; other devices are mirrors in sync through the per-user tunnel.**
  Adding a chat platform between them puts a third party where there should be direct sync.
- **In-app notifications only** — approvals, triage drafts, progress updates all appear in the
  app on every mirrored device, not in someone's Slack workspace or Telegram chat.

This is the primary filter: if an idea requires a third-party chat platform as middleware, it is
rejected unless the user explicitly wants to connect that platform as a connector.
