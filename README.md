# Portfolio: Kelvin Galos

Case studies for the tools I've built as a finance leader and hands-on builder. The source code for each project is private. These write-ups explain the problem, the design and the result at a level that's safe to share.

All diagrams are architecture sketches. There are no screenshots of real data, and no client names or figures.

## Case studies

| Project | What it is | Stack |
|---|---|---|
| [Mind](case-studies/mind.md) | Personal command-center dashboard: inboxes, chats, calendar, tasks, and assistant questions in one place | Cloudflare Pages + Functions, KV, D1, Access, JavaScript, Python pipeline |
| [Jarvis](case-studies/jarvis.md) | Two-way SMS and voice Worker with consent handling, numbered replies and urgent-alert escalation | Cloudflare Workers, D1, Cron Triggers, TypeScript, Twilio |
| [AI assistant crew](case-studies/assistant-crew.md) | About 17 specialist bots coordinating through shared needs files, Mind and Jarvis | AI agents, JSON needs files, Mind, Jarvis |
| [DrawPoint](case-studies/drawpoint.md) | Construction finance: bills and approvals, AIA pay apps with retainage, job cost, compliance | Next.js, TypeScript, Supabase (Postgres + RLS), Capacitor, Vercel |
| [7Bay Financials](case-studies/7bay-financials.md) | Client reporting, scenario modeling, tax estimates and bank/card feeds on top of QuickBooks | Next.js, TypeScript, Supabase, Stripe Financial Connections, AI SDK |
| [7Bay client dashboards](case-studies/7bay-dashboards.md) | Live finance dashboards per client, with separate admin and client views | HTML/JavaScript, Python build, Cloudflare Pages + Access, QuickBooks data |

## Open-source sample

[needs-tracker-demo](https://github.com/Kelvingit9/needs-tracker-demo) is a small, freshly written Cloudflare Worker + KV app that demonstrates the shared "needs" pattern behind the assistant crew. It uses fake data only and is MIT licensed.

## How I work

- **Finance first.** Every tool starts from an accounting question: what's owed, what's due, what changed, and who needs to approve it.
- **Approval by design.** Anything that goes to a client or changes the books waits for a human OK.
- **Least data.** Dashboards separate internal and client views, builds scan client pages for anything internal, and secrets stay in the platform's secret store, never in Git.

## Links

- [7bayfinances.com](https://7bayfinances.com)
- [AI visibility (AEO) audit](https://7bayfinances.com/aeo-audit)
