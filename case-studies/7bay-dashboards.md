# 7Bay client dashboards: live finance dashboards per client

**Stack:** HTML · JavaScript · Python build · Cloudflare Pages and Pages Functions · Cloudflare Access · GitHub Actions · QuickBooks report data

## Problem

Clients want to see how the business is doing without learning accounting software, and they want to trust the numbers. I also needed a working view with internal notes that clients never see.

## What it does

- **One dashboard per client,** each on its own subdomain, all served by one Pages project.
- **Two views from one build:** an admin view with internal notes, and a client view rendered ahead of time with every internal part removed.
- **Standard cards for every client:** year to date vs last year, period comparisons, and balance-sheet health ratios (current, quick, debt to equity, working capital, days of cash, coverage ratios), with contractor-specific bonding checks where relevant.
- **Drill-down to transactions:** click an amount to see the QuickBooks transactions behind it, filter, sort and download CSV. A figure becomes unclickable if its transactions no longer tie to the dashboard.
- **Exports:** PDF of a page, a full report PDF, or CSV. Exports always come from the client view.
- **Accessible design:** losses shown in blue rather than red, and consistent headline number formatting.

## Architecture

```mermaid
flowchart LR
  QBO[QuickBooks reports] --> GL[GL detail builder: tie-out checks]
  QBO --> DATA[Per-client data files]
  SYNC[Scheduled sync - GitHub Actions] --> DATA

  subgraph Build[Python build]
    DATA --> B[Build admin copy + client copy]
    GL --> B
    B --> SCAN{Scan client copy for internal content}
  end

  SCAN -- pass --> DIST[Built pages]
  SCAN -- fail --> STOP[Build stops]

  subgraph CF[Cloudflare Pages]
    MW[Middleware: role check on signed Access token]
    DIST2[Static pages]
  end
  DIST --> DIST2

  ADMIN[Admin] --> ACCESS{Cloudflare Access} --> MW
  CLIENT[Client viewers] --> ACCESS
  MW -- admin --> DIST2
  MW -- viewer --> DIST2
  MW -- anyone else --> DENY[No access]
```

## Design choices

- **Client copy is pre-rendered without internal content,** so nothing internal is even in the page source a client receives.
- **Build-time leak checks.** The build fails if a client page mentions internal names or still carries raw data; stricter clients get an extra scan for names, addresses and account endings.
- **Numbers must tie.** GL detail is checked against QuickBooks' own totals and the P&L lines before it's shown.
- **Deny by default.** Unknown emails, hostnames or paths get nothing.

## Outcome

Clients get clear, trustworthy dashboards they can export for banks or partners, and I keep a private working view, all from one codebase.
