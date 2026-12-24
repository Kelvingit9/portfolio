# 7Bay Financials: client reporting, scenarios and tax estimates

**Stack:** Next.js · React · TypeScript · Supabase (Postgres, auth) · Stripe Financial Connections · AI SDK · Vercel · Vitest · GitHub Actions

## Problem

Small-business owners want to understand their numbers and plan ahead, not just get a monthly statement. Advisors need reporting that ties to the books, plus a way to model "what if" questions and estimate taxes before year end.

## What it does

- **Live reporting:** financial statements and summaries built on top of the client's QuickBooks data.
- **Scenario modeler:** change assumptions and see the effect on results and cash.
- **Tax estimator:** forward-looking estimates to support planning conversations.
- **Bank and card feeds:** clients can link accounts; balances and transactions are stored as their own record for cash views and forecasts.
- **Statement uploads:** PDF statements stored privately per account.
- **Roadmap:** a fuller set of books that could let a client move off QuickBooks over time.

## Architecture

```mermaid
flowchart LR
  OWNER[Client owner] --> APP
  FIRM[Firm controller / advisor] --> APP
  CPA[CPA / lender - limited views] --> APP

  subgraph V[Vercel]
    APP[Next.js app]
    REP[Reporting]
    SCN[Scenario modeler]
    TAX[Tax estimator]
    FEED[Bank feed sync + webhook handler]
    CRON[Scheduled balance refresh]
  end

  subgraph S[Supabase]
    PG[(Postgres + row-level security)]
    AUTH[Auth]
  end

  QBO[QuickBooks]
  DP[DrawPoint job data]
  STRIPE[Stripe Financial Connections]
  AI[AI model - assisted reading and summaries]

  APP --> AUTH
  APP --> PG
  APP --> REP & SCN & TAX
  QBO --> REP
  DP --> REP
  FEED <--> STRIPE
  CRON --> STRIPE
  FEED --> PG
  APP -.-> AI
```

## Design choices

- **Role-based access.** Owners, firm staff, CPAs and lenders each see only what their role allows.
- **Cost-aware syncing.** Bank transactions arrive by webhook rather than polling, and balances refresh at most weekly.
- **Verified webhooks, idempotent writes.** A notice that doesn't verify is refused, and a repeated notice changes nothing.
- **Minimal account data.** Only the last four digits of account numbers are stored, and ownership details aren't requested.
- **Mode safety.** Test and live payment keys must match; a mismatch is refused.

## Outcome

7Bay Financials turns bookkeeping data into forward-looking reporting and planning for clients, and it's designed so the firm can add deeper bookkeeping features over time.
