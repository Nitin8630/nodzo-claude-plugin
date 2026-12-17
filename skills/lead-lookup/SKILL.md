---
name: lead-lookup
description: This skill should be used when the user asks to "find a lead", "look up <name/phone/company>", "what's the status of this lead", "lead history", "show all qualified/new/not picked leads", or "leads from IndiaMART/Meta/JustDial" — searching and profiling leads in Nodzo AI.
---

# Nodzo Lead Lookup

Find leads and give a full picture of any one of them.

## Searching

Call `list_leads` with:
- `search` for a name, phone, email or company.
- `status` for filters (e.g. new, contacted, qualified, won, lost, not_picked).
- `source` for lead source (e.g. IndiaMART, Meta, JustDial — match the user's wording).
- `agent_id` for one agent's leads.

Page with `offset` (limit 100) when the user wants a complete list, and state the total. If several leads match a search, list them briefly and ask which one, unless the user wants all.

## Lead profile

For one lead, call `get_lead`, then `list_calls` with its `lead_id` if more call history is needed. Present:
1. **Contact & source** — name, phone, company, source, assigned agent.
2. **Status & stage answers** — current status and the qualification answers captured.
3. **Call history** — date, AI score and one-line summary per call, newest first.
4. **Pending follow-up** — if any (check `list_follow_ups`).
5. **Recommended next step** — based on stage, last call and objections.

Only share lead contact details with the user in chat; never send them anywhere else unless the user asks.
