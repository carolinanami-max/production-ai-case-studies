# Case Study 2 — Multi-Persona RAG Consultation Platform

**Client:** consumer consultation business (name withheld)
**Role:** architect and full-stack AI engineer: data model, RAG, orchestration, payments, deployment, operations
**Status:** public and live 24/7 since November 2026, with paid sessions

## Problem

The client's expertise sat with a few people, available only during working hours. They wanted customers to get a consultation at any time, in each specialist's own method and voice, without losing the referral path to the humans for high-value work.

## Solution

A web platform with **60 distinct AI personas**. Each one is grounded in its own knowledge base and method, with per-session metering and billing, and a hand-off to human specialists through WhatsApp.

```mermaid
flowchart LR
    U[Customer] --> FE[Next.js 14 frontend<br/>Vercel]
    FE --> API[FastAPI backend<br/>Railway]
    API --> LG[LangGraph orchestration]
    LG --> CL[Claude]
    LG --> PC[(Pinecone<br/>20 namespaces)]
    API --> SB[(Supabase / Postgres<br/>sessions, billing, personas)]
    API --> PAY[Payment provider]
    API -->|referral with context| WA[Human specialists via WhatsApp]
    API --> OBS[Sentry + LangSmith]
```

## Key engineering decisions

| Decision | Why |
|---|---|
| **One namespace per knowledge domain** (20 namespaces, ~480 vectors covering 60 personas) | Retrieval stays inside the right method; personas don't leak each other's content |
| **A single source-of-truth registry for persona methods** | Prompt identity sections are generated against it, so personas can't drift from their defined method |
| **A universal rules block shared by all personas** | Safety, tone and referral rules are defined once, not copied 60 times |
| **Session metering in the data model** (start, end, duration, amount charged, status, operator) | Billing is auditable and disputes are resolvable from data |
| **Referrals land in WhatsApp with a pre-filled context message** | The human picks up where the AI stopped; the platform does not mirror private conversations |
| **Shared database with the client's WhatsApp agent** | One customer view across channels, at the client's chosen cost level |

## Quality work

- Deduplicated and repaired prompt files with a script instead of by hand, across all 60 personas
- Fixed the language register (target-market variant) and factual errors in domain content
- LangSmith tracing to inspect retrieval and generation per persona

## Operations

- Git-triggered continuous deployment to Railway (backend) and Vercel (frontend)
- Sentry error monitoring and LangSmith traces
- Cloudflare DNS with canonical redirects
- Legal pages and payment flows aligned with the operating entity's registration

## Results

- 60 production personas live 24/7 with paid, metered sessions
- A new revenue channel that runs outside staff hours
- High-value requests routed back to the human team

**Stack:** Python, FastAPI, LangGraph, Claude (Anthropic API), Pinecone, Supabase/Postgres, Next.js 14, Vercel, Railway, Sentry, LangSmith, Cloudflare
