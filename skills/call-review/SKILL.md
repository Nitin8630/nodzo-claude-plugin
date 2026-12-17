---
name: call-review
description: This skill should be used when the user asks to "review a call", "summarise this call", "show the transcript", "coach the agent on this call", "why did this lead not convert", "worst/best calls this week", or wants a call report in Hindi — analysing Nodzo AI call transcripts and AI scores.
---

# Nodzo Call Review

Turn Nodzo call transcripts into clear takeaways and coaching.

## Finding the call(s)

- **Call ID given** → go straight to `get_call_report`.
- **Lead name/phone given** → `list_leads` with `search`, then `list_calls` with that `lead_id` (or `phone`).
- **Agent given** → find the agent ID via `agent_reports`, then `list_calls` with `agent_id`.
- **"Best/worst calls"** → `list_calls` with `days` (default 7) and `limit` 100; sort by AI score and pick the top or bottom 3–5.
- Use `kind: "meeting"` when the user means uploaded meetings rather than phone calls.

## Reviewing

Call `get_call_report` for each chosen call. Use `language: "hi"` only when the user asks for Hindi; if no Hindi version exists, say so and review in English.

For each call, report:
1. **Snapshot** — lead, agent, date, duration, AI score, outcome.
2. **What happened** — 3–5 line summary in your own words.
3. **Customer signals** — needs, objections (price, timing, trust, product fit), buying intent.
4. **Agent performance** — what went well; what to improve, citing a short moment from the transcript.
5. **Next step** — the single best follow-up action and suggested timing.

When reviewing several calls, end with the recurring patterns across them (common objections, repeated coaching points).

Do not paste full transcripts unless the user explicitly asks; quote only short lines that support a point.
