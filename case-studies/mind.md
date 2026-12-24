# Mind: a personal command-center dashboard

**Stack:** Cloudflare Pages and Pages Functions · Workers KV · D1 · Cloudflare Access · JavaScript · Python data pipeline · scheduled Worker

## Problem

My day runs across several email inboxes, team chat channels, a calendar, task lists and a crew of AI assistants, each of which sometimes needs a decision from me. Checking each one separately meant things slipped. I wanted one screen, looked at first thing in the morning, that shows what needs my attention across all of them.

## What it does

- **Today view:** calendar, due items and high-priority questions in one place.
- **Pinned "needs" section:** every open approval, draft or decision that an assistant is waiting on me for, gathered from each assistant's own needs file.
- **Communications feeds:** recent items from my email and chat channels, pulled read-only.
- **Tasks and notes:** check-offs, due dates and notes that sync with Google Tasks, with note history.
- **Feed:** a scheduled Worker refreshes RSS items into KV for a news panel.
- **Read-only API for assistants:** a narrow, key-protected read endpoint lets my assistants check the same feeds I see, so they can flag anything I might miss.

## Architecture

```mermaid
flowchart LR
  subgraph Sources
    GT[Google Tasks]
    CAL[Calendar and meetings]
    MAIL[Email inboxes]
    CHAT[Team chat channels]
    NEEDS[Assistant needs files]
  end

  subgraph Pipeline[Data pipeline - scheduled]
    PULL[Read-only pulls and normalizers]
    BUILD[Validate, merge, build snapshots]
  end

  subgraph CF[Cloudflare]
    PAGES[Pages: static dashboard]
    FN[Pages Functions: tasks, checkoffs, notes, feeds]
    KV[(Workers KV)]
    D1[(D1: notes and versions)]
    CRON[Cron Worker: feed refresh]
    ACCESS{Cloudflare Access}
  end

  BOTS[AI assistants] -- read-only, keyed --> FN
  NEEDS -- push on change --> FN

  GT --> PULL
  CAL --> PULL
  MAIL --> PULL
  CHAT --> PULL
  PULL --> BUILD --> KV
  CRON --> KV
  USER[Me] --> ACCESS --> PAGES
  PAGES --> FN
  FN <--> KV
  FN <--> D1
  FN <--> GT
```

## Design choices

- **Static front end, small functions.** The dashboard is plain HTML, CSS and JavaScript served by Pages. Pages Functions handle the few writes (check-offs, notes, task edits).
- **Snapshots over live calls.** A pipeline pulls from each source on a schedule and writes normalized snapshots, so the page loads fast and a failing source doesn't break the page.
- **Needs pushed, not polled.** Assistants push their needs file whenever it changes, so a new question shows up on refresh right away.
- **Access at the edge.** Cloudflare Access sits in front of the site and the API verifies the signed Access token. Assistant reads use a separate key and are read-only.
- **Data kept out of Git.** Snapshots with private content aren't committed; only code is.

## Outcome

Mind is my daily starting point. Assistant questions, approvals and messages from every channel land in one pinned list, so decisions don't get lost between apps. It also became the hub the assistant crew and Jarvis report into.
