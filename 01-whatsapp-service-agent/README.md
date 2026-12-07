# Case Study 1 — 24/7 WhatsApp Service Agent

**Client:** service business with appointment booking, events and online payments (name withheld)
**Role:** sole architect, engineer and operator, from scoping to live operation
**Status:** in production, running unattended 24/7

## Problem

The team answered every WhatsApp message by hand: appointment requests, event questions, prices and payment confirmations. Response times depended on staff availability, and messages were lost outside working hours.

## Solution

A WhatsApp agent that handles first-line service around the clock and hands anything sensitive to a named human, with the full conversation context.

```mermaid
flowchart LR
    U[Customer on WhatsApp] --> GW[WhatsApp API gateway]
    GW --> B[n8n bridge on VPS]
    B --> A[Agent service<br/>Python / Flask on Railway]
    A --> R[(Redis<br/>message debounce)]
    A --> C{Intent classification<br/>Claude}
    C -->|simple| H[Claude Haiku]
    C -->|complex flows| S[Claude Sonnet]
    A --> SCH[Scheduling system sync]
    A --> DB[(Operational data store)]
    A --> PAY[Payment confirmation matching]
    A -->|rescheduling, exceptions| HU[Human team member]
    A --> D[Ops dashboard, 5 views]
```

## Key engineering decisions

| Decision | Why |
|---|---|
| **Cost-optimised model routing**: Haiku for routine turns, Sonnet forced for a defined list of complex flows | Keeps cost per conversation low without degrading the conversations that matter |
| **LLM intent classification runs before keyword matching** | Keyword-first routing misclassified natural phrasing; the model decides, keywords are the fallback |
| **Redis debounce** | Customers send several short messages in a row; the agent answers the whole thought once, instead of each fragment |
| **Prompt caching (1h TTL)** | Lower latency and cost; deploys account for cache expiry |
| **Country detection from the phone prefix** | Prices show in the right currency for international customers |

## Guardrails enforced in code

- **The agent never reschedules.** After an early incident, rescheduling was removed from the agent's capabilities entirely and routed to a human. It is enforced in code, so no prompt can override it.
- **No invented appointments.** A hallucinated booking was traced to three separate root causes (context assembly, date handling, missing lookup validation). All three were fixed, and every appointment the agent mentions must exist in the scheduling system.
- **No day-of-week errors.** Weekday names were removed from dates injected into prompts; the model was contradicting the calendar.
- **Payment matching:** a defined lookback window and normalised phone matching (last 9 digits) prevent false confirmations.

## Production incidents and fixes

| Incident | Root cause | Fix |
|---|---|---|
| Scheduled jobs lost after redeploys | In-memory scheduler state reset on restart | Boot-time sync check reads the last successful sync from persistent config, so the system **self-heals on every deploy** |
| ~20h messaging outage | Network timeouts between the bridge VPS and the hosting edge | Diagnosed at network level and moved to a new domain/edge; added a **silence monitor** that alerts when traffic stops |
| Wrong currency shown to a customer | Locale inferred from language, not location | Country now derived from the phone prefix |

## Results

- 24/7 autonomous first-line service with **zero unsupervised rescheduling**
- Human escalation with full context instead of lost messages
- Operations visible to the client in a 5-view dashboard

**Stack:** Python 3.11, Flask, Redis, Claude Sonnet + Haiku (Anthropic API), n8n, WhatsApp API gateway, Railway, Google Workspace APIs, scheduling-system API, payment provider API
