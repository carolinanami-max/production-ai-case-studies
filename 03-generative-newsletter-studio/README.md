# Case Study 3 — Generative Newsletter Studio

**Client:** European e-commerce company (name withheld)
**Role:** architect and engineer: AI composer, image pipeline, CRM/ESP integration, send safety
**Status:** used for live campaigns to 7,000+ recipients

## Problem

Every newsletter took manual design, copywriting, product selection and list handling. The client wanted to brief a theme, get a complete on-brand campaign, and adjust it themselves without routing every change through a developer.

## Solution

A studio where a short brief (theme, mood, occasion, products) becomes a complete newsletter: layout, copy, imagery, live product data and personalised greeting. Layouts are block sequences that the team can reorder, edit and save.

```mermaid
flowchart LR
    E[Editor brief] --> ST[Studio<br/>Next.js]
    ST --> CO[AI composer<br/>Claude → strict JSON]
    CO --> V{Validation in code}
    V -->|valid| R[Block renderer]
    V -->|invalid| RT[One retry, then reject]
    ST --> IMG[Image generation<br/>Gemini + guardrails]
    IMG --> PIPE[Image pipeline<br/>convert, resize, compress]
    ST --> API[FastAPI backend]
    API --> PD[Live product data]
    API --> SB[(Supabase)]
    API --> GUARD{Send guards}
    GUARD --> ESP[Email service provider]
```

## Key engineering decisions

| Decision | Why |
|---|---|
| **The LLM outputs structure, not HTML.** Claude returns a block sequence as strict JSON; code renders it | Output is predictable, testable and editable |
| **Validation before rendering**: unknown blocks, off-palette colours and length violations are rejected; one retry, then a clear error | Nothing unvalidated reaches a customer's inbox |
| **Layouts as data** (templates are preset block sequences) | The client edits layouts without code changes |
| **Golden-output test harness** | A major refactor shipped with byte-identical output for all existing templates |
| **Brand guardrails as shared constants with regression tests** | A style rule once drifted when one generation path was rebuilt; consolidating into shared constants with presence tests prevents that |

## Image generation guardrails

Hard rules that no user keyword can override:
- only fictional, non-identifiable people
- no brand logos and no text baked into images
- **products are never generated**: real product photos are composited in, so the merchandise shown is always accurate

Editors get inline notices when their keywords conflict with a guardrail, so a stripped instruction is never silent.

## Send safety (fail closed)

- Test sends are isolated from the customer list. If no test list is configured, the send refuses instead of falling back to the real list.
- Real sends require multiple independent locks, including an explicit arming flag and a confirmation that echoes the exact recipient count back to the operator.
- Unsupported segmented sends are blocked server-side until segmentation is proven end to end.
- Unsubscribed contacts can never be re-subscribed by a sync, because opt-out fields are never written.

## Personalisation and data quality

- Greetings are built from CRM attributes with conditional fallbacks; unknown values fall back to a neutral greeting and are never guessed
- Diagnosed a silent failure where the email provider returned category values as strings, which broke every personalised greeting
- UTM tagging and campaign IDs captured at send time for reporting

## Results

- Complete, on-brand campaigns composed from a brief and sent to **7,000+ recipients**
- Inbox placement confirmed on first real sends
- Layout changes moved from developer tickets to editor self-service

**Stack:** Next.js, TypeScript, Python, FastAPI, Claude (Anthropic API), Gemini image models, Supabase, email service provider API, automated test suite with golden outputs
