---
name: pipeline-briefing
description: This skill should be used when the user asks for a "pipeline summary", "lead status", "sales briefing", "how are leads doing", "daily/weekly Nodzo report", "won vs lost", or "kitne leads aaye / convert hue" — a snapshot of the Nodzo AI lead pipeline over a time period.
---

# Nodzo Pipeline Briefing

Produce a short, decision-ready snapshot of the Nodzo AI lead pipeline.

## Steps

1. **Pick the company.** If the user names a company or the account may hold several, call `list_companies` and use the matching ID or exact name in the `company` argument. Otherwise omit `company` to use the currently selected one. Never assume the portal selection changed.
2. **Pick the period.** Use the days the user gives ("today" = 1, "this week" = 7, "this month" = 30). Default to 7 days.
3. **Fetch the numbers** (in parallel):
   - `lead_status_summary` with `days` → counts by status and total won deal value.
   - `list_calls` with `days`, `limit` 100 → call volume, AI scores, summaries.
   - `list_follow_ups` with `within_days` 7 → pending and overdue follow-ups.
   - `agent_reports` with `days` → per-agent calls, talk time, scores, won/lost.
4. **Page when needed.** If `list_calls` returns 100 items, page with `offset` until fewer come back, or state the total was capped.
5. **Compute, don't estimate.** Derive conversion rate (won ÷ (won + lost)), pickup issues (`not_picked` share), average AI score, and overdue follow-up count from the returned data.

## Output

Lead with 3–4 headline numbers, then:
- **Pipeline by status** — compact table (status, count, % of total).
- **Wins** — count and total deal value.
- **Watch-outs** — overdue follow-ups, high `not_picked` share, low-scoring calls (AI score in the bottom quartile), agents with zero wins.
- **Next actions** — 2–4 concrete steps (e.g. "Call back the 6 overdue follow-ups assigned to Ravi").

Keep it under one screen. Use the user's language (English or Hinglish) to match how they asked. For a recurring or shareable report, offer to turn it into a dashboard or doc.
