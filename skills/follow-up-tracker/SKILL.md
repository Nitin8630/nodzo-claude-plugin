---
name: follow-up-tracker
description: This skill should be used when the user asks "which follow-ups are pending", "overdue follow-ups", "who should we call back today", "follow-up list for this week", or "aaj kisko call karna hai" — prioritised Nodzo AI follow-up lists.
---

# Nodzo Follow-up Tracker

Build a prioritised call-back list from Nodzo follow-ups.

## Steps

1. Call `list_follow_ups`. Set `within_days` from the request ("today" = 1, "this week" = 7); default 7. Add `agent_id` if the user asks about one agent (look the ID up with `agent_reports` if only a name is given).
2. For the top items (up to 10), call `get_lead` to pull status, stage answers and latest call context, so each row explains *why* the call-back matters.
3. Group and order:
   - **Overdue** — oldest first.
   - **Due today**
   - **Upcoming** — by date.
   Within each group, rank hotter leads (qualified / high intent / high AI score) above colder ones.

## Output

A table per group: lead name, phone, agent, due date, lead status, one-line context and suggested opener. Finish with totals (overdue / today / upcoming) and the per-agent load if more than one agent is involved.

If the user wants it as a working checklist the team will tick off, offer to put it into a sheet.
