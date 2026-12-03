# Technical Assessment Pattern

Use this when the user asks for an evaluation of a library, project, or technical claim — not a review of his own code, but an objective assessment of something external.

## Workflow

1. **Read the claim** (README, blog, video description).
2. **Verify the claim with tools**:
   - GitHub stats: `stars`, `forks`, `open_issues`, `pushed_at` via `api.github.com`.
   - Issue/PR state: `GET /repos/{owner}/{repo}/issues?state=open&per_page=40`.
   - GitHub search: `repo:owner/repo is:issue label:bug`.
   - Extract web content, run a script, call an API — anything that returns raw data.
3. **Look for field reports** (GitHub issues, Hacker News comments, forum posts).
4. **Cross-check** the claimed numbers and status against the actual state.
5. **Store verifiable facts** in `fact_store` with `keywords` that match the topic (not the incident).
6. **Report**:
   - What the claim is.
   - What the tools show (data, links, counts).
   - The gap between claim and reality.
   - A one-line verdict.

## Pitfalls

- **Don't trust README numbers**: `stars` can be inflated by bot traffic; `forks` and `open_issues` are real, `pushed_at` shows activity. Always fetch from `api.github.com`.
- **Issues are the reality**: a project can claim "stable" while having 30 open issues about crashes. Read the latest 30, not just the top-level description.
- **No synthesis**: if you cannot point at the exact GitHub issue or API response that contains a fact, write `[TO COMPLETE]` or "unknown". The test: could I point at the exact source if asked "where did you get that?" If not, it was synthesized.

## Example use

- Video about an open-source NVIDIA driver? Fetch the HN front-page post, the GitHub repo state, the 40 most recent open issues, and extract the actual crash reports. Store the facts about V100 instability in `fact_store` with `keywords: ["NVIDIA driver", "V100", "instability"]`.
- Blog about a new LLM framework? Fetch the GitHub, check the number of contributors in the last 90 days, read the issue labels, and verify the benchmark tables against the cited models.
