# Jarvis: two-way SMS and voice alerts with escalation

**Stack:** Cloudflare Workers · D1 · Cron Triggers · TypeScript · Twilio (SMS and Voice) · Vitest

## Problem

Approvals and urgent blockers shouldn't wait until I next open a dashboard. I wanted a way to get a short text with the items that need me, answer by replying, and be sure a genuinely urgent alert reaches me even if I miss the text.

## What it does

- **Consent-aware outbound SMS and voice.** Messages go only to contacts with recorded opt-in, or to me. Inbound STOP, START and HELP keywords are handled automatically.
- **Numbered items.** A text can list numbered items (a task, an assistant question, an alert). I reply with commands like `DONE 2`, `SNOOZE 2 tomorrow`, or `YES 3` / `NO 3`, and the numbers stay stable across later texts.
- **Urgent escalation.** An urgent text asks me to reply OK. If it's still unacknowledged after a set time, the Worker places one phone call. Calls are held overnight unless the alert is marked critical, and an alert is never called twice.
- **Action queue.** Replies turn into queued actions (complete a task, approve or decline a question, snooze). A scheduled routine applies them to the right system and marks them done.
- **Delivery tracking.** Status callbacks update the message and call logs.

## Architecture

```mermaid
flowchart LR
  SENDERS[Digest and assistant alerts] -- keyed API --> W

  subgraph W[Jarvis Worker]
    API[Send and admin API]
    CMD[Reply parser: DONE / SNOOZE / YES / NO / OK]
    ESC[Escalation job]
    HOOKS[Twilio webhooks + signature check]
  end

  DB[(D1: contacts, logs, items, alerts, actions)]
  CRON{{Cron Trigger: every minute}}
  TW[Twilio]
  ME[Me - phone]
  ROUTINE[Scheduled routine applies queued actions]
  TARGETS[Tasks and assistant needs files]

  API --> DB
  API --> TW --> ME
  ME -- reply --> TW --> HOOKS --> CMD --> DB
  CRON --> ESC
  ESC -- read replies --> TW
  ESC -- unacknowledged urgent alert --> TW
  ROUTINE -- poll --> API
  ROUTINE --> TARGETS
  DB --- CMD
```

## Design choices

- **Fail closed.** If the API key secret is missing, protected routes reject every request. Key checks compare hashes in constant time.
- **Verified webhooks.** Twilio requests are checked with HMAC-SHA1 signatures through Web Crypto.
- **Strict command parsing.** The whole reply has to be a command, so an ordinary note is never mistaken for one. Each inbound message is processed once.
- **Exactly one escalation call.** The alert moves from pending to calling atomically, so overlapping runs can't double-call.
- **Privacy in logs.** Structured logs mask phone numbers.

## Outcome

I can clear routine approvals from my phone with a two-word reply, and urgent crew blockers have a reliable path to reach me without flooding my phone with alerts.
