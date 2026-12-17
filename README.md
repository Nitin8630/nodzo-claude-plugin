# Nodzo AI for Claude

Bring your Nodzo AI sales-calling data into Claude. Ask about your lead pipeline, review AI call transcripts, see which follow-ups are due, and compare agent performance, in plain language.

## Connect your Nodzo account

The plugin connects to the Nodzo AI server at `https://web.nodzo.ai/mcp`. The first time you use it, Claude asks you to connect Nodzo: sign in with your usual Nodzo login on Nodzo's own page. Claude never sees your password, and you can disconnect at any time from Claude's connector settings.

Access is read-only: the plugin can read leads, calls, transcripts, follow-ups and agent reports, and cannot change anything in Nodzo.

## What you can ask

| Skill | Example requests |
|---|---|
| Pipeline briefing | "Give me this week's lead pipeline summary" |
| Call review | "Review the worst 3 calls this week", "Show this call's report in Hindi" |
| Follow-up tracker | "Who do we need to call back today?" |
| Agent performance | "Agent leaderboard for the last 30 days" |
| Lead lookup | "Find the lead Sharma Furniture", "All qualified IndiaMART leads" |

If your Nodzo account has more than one company, name the company in your request; otherwise the company currently selected in Nodzo is used.

## Support and privacy

- Website: https://www.nodzo.ai
- Privacy policy: https://www.nodzo.ai/privacy-policy

## License

MIT. See [LICENSE](LICENSE).
