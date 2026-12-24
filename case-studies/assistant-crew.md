# AI assistant crew: specialist bots with shared needs and human approval

**Stack:** AI assistant agents · shared JSON "needs" files · Mind dashboard (Cloudflare Pages + KV) · Jarvis SMS/voice Worker · scheduled routines

## Problem

Running a finance firm and a full-time treasury role leaves little time for follow-ups, reporting prep, inbox triage and marketing. I wanted a team of AI assistants to carry that work, without giving up control over anything that goes to a client, changes the books, or commits me to something.

## What it does

- **Specialists, not one general bot.** Around 17 assistants each own an area, such as coordination, email and communications, bookkeeping support, marketing and outreach, web publishing, documents and drive hygiene, recruiting leads, and personal bills.
- **A coordinator.** One assistant runs regular crew check-ins, tracks commitments, and prepares a daily team performance report covering what was due, what got done, what's blocked and what's next.
- **Shared needs files.** Each assistant keeps one small JSON file listing the cards, approvals, drafts and decisions waiting on me. Whenever it changes, the assistant pushes it, and Mind shows all of them in one pinned list.
- **Questions in two places.** A question for me appears in the assistant's own chat and on Mind, so nothing depends on me seeing one channel.
- **Escalation by text.** Open needs can be sent to me as a numbered text through Jarvis. I can reply `YES 3` or `NO 3`, and the answer is applied to the owning assistant's needs file and passed back to it. Urgent blockers can trigger an alert that escalates to a call.
- **Read-only by default.** Assistants read and prepare; outside email, publishing and writes to accounting systems wait for my approval.

## Architecture

```mermaid
flowchart TB
  subgraph Crew[Specialist assistants]
    COORD[Coordinator]
    A1[Communications]
    A2[Accounting support]
    A3[Marketing and outreach]
    A4[Web and publishing]
    A5[Other specialists]
  end

  subgraph Shared[Shared needs files]
    N1[(needs / assistant-a.json)]
    N2[(needs / assistant-b.json)]
    N3[(needs / assistant-c.json)]
  end

  MIND[Mind dashboard: pinned needs + comms feeds]
  JARVIS[Jarvis: numbered SMS + urgent escalation]
  ME[Me]

  COORD -. check-ins .-> A1 & A2 & A3 & A4 & A5
  A1 & A2 --> N1
  A3 & A4 --> N2
  A5 --> N3
  N1 & N2 & N3 -- push on change --> MIND
  MIND --> ME
  N1 & N2 & N3 -- digest of open needs --> JARVIS
  JARVIS -- text --> ME
  ME -- YES 3 / NO 3 / DONE --> JARVIS
  JARVIS -- queued actions --> N1 & N2 & N3
```

## Needs file shape (generic)

```json
{
  "agent": "Example assistant",
  "updated": "2026-01-15T09:00:00-05:00",
  "needs": [
    {
      "id": "approve-draft-0115",
      "title": "Approve the draft monthly report",
      "detail": "Draft is ready for review.",
      "since": "2026-01-15",
      "priority": "normal"
    }
  ]
}
```

## Design choices

- **One writer per file.** Each assistant owns its own file, which avoids write conflicts between bots.
- **Plain, inspectable state.** JSON files are easy for any assistant to read, diff and audit, and easy for me to understand.
- **Human in the loop.** The needs list is the approval queue. Assistants propose; I decide.
- **Escalation with limits.** Only genuinely urgent blockers go to text or call, with quiet hours overnight.

## Outcome

The crew handles recurring preparation, monitoring and follow-up across the business, while every decision that matters is collected in one list I can clear from Mind or by text.

## Try the pattern

[needs-tracker-demo](https://github.com/Kelvingit9/needs-tracker-demo) is a minimal, freshly written version of the shared-needs board on Cloudflare Workers + KV, with fake data.
