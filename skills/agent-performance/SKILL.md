---
name: agent-performance
description: This skill should be used when the user asks "how are my agents/telecallers doing", "agent leaderboard", "who has the best conversion", "compare agents", "talk time report", or "performance of <agent name>" — per-agent Nodzo AI sales performance.
---

# Nodzo Agent Performance

Compare sales agents on activity, quality and results.

## Steps

1. Call `agent_reports` with `days` from the request (default 30) and `company` if specified.
2. For a single named agent, also call `lead_status_summary` with that `agent_id` and `list_calls` (same `days`, `limit` 100) to see score spread and recent outcomes.
3. Compute per agent: calls per day, average talk time per call, average AI score, win rate (won ÷ (won + lost)), and leads per agent. Run the arithmetic; do not estimate.

## Output

- **Leaderboard table** — agent, calls, talk time, avg AI score, assigned leads, won, lost, win rate. Sort by win rate, then AI score.
- **Highlights** — top performer and what stands out (volume vs quality).
- **Coaching flags** — high volume but low score, low talk time, many assigned leads with no wins.
- **Suggested actions** — e.g. reassign stale leads, review two low-scoring calls with an agent (hand off to the call-review skill).

Keep feedback factual and constructive. For sharing with the team, offer a dashboard.
