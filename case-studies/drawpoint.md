# DrawPoint: construction finance for contractors

**Stack:** Next.js (App Router) · React · TypeScript · Supabase (Postgres with row-level security, auth, private storage) · Capacitor (iOS/Android) · Vercel · Vitest · GitHub Actions

## Problem

Contractors run on progress billing, retainage, job cost and compliance paperwork. General bookkeeping tools don't model those well, and field staff, project managers and the office often work from different versions of the truth.

## What it does

- **Bills and approvals:** capture vendor bills, route them for approval, and track what's owed.
- **AIA-style pay applications:** schedule of values, progress billing and retainage.
- **Job cost:** costs by job, including payroll labor.
- **Compliance:** track insurance certificates, lien waivers and other documents with expiry dates.
- **Accounting connection:** a connector layer with one interface and an adapter per accounting system, starting with QuickBooks Online.
- **Mobile apps:** iOS and Android builds through Capacitor for use in the field.
- **Demo company:** seeded fake data so reviewers can explore without seeing real records.

## Architecture

```mermaid
flowchart LR
  WEB[Browser] --> APP
  MOB[iOS / Android app - Capacitor] --> APP

  subgraph V[Vercel]
    APP[Next.js app: screens + server routes]
    PERM[Roles and permissions]
    CONN[Accounting connector interface]
  end

  subgraph S[Supabase]
    AUTH[Auth: email sign-in links]
    PG[(Postgres + row-level security per company)]
    STORE[(Private file storage)]
  end

  QBO[QuickBooks Online]
  OTHER[Other accounting systems - future adapters]

  APP --> AUTH
  APP --> PG
  APP --> STORE
  APP --> PERM
  APP --> CONN
  CONN --> QBO
  CONN -.-> OTHER
```

## Design choices

- **Multi-tenant by company.** Row-level security in Postgres keeps each company's data separate at the database level.
- **Role-based navigation.** Admins, project managers, superintendents and foremen see only the screens their permissions allow.
- **Adapter pattern for accounting.** Business logic talks to one interface, so a new accounting system is a new adapter rather than a rewrite.
- **Tested and checked in CI.** Unit tests with Vitest and linting run on GitHub Actions.

## Outcome

DrawPoint gives contractors one place for billing, job cost and compliance, connected to their accounting system, and it feeds the reporting in 7Bay Financials.
