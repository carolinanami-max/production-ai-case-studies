# Production AI Case Studies — Carolina Nami

Three AI systems I designed, built, deployed and operate for paying clients. Client names, data, code and interfaces are withheld under confidentiality; these write-ups cover architecture, engineering decisions, guardrails and what broke in production and how it was fixed.

| # | System | What it does | Core stack |
|---|--------|--------------|------------|
| 1 | [Conversational service agent](./01-whatsapp-service-agent/) | 24/7 WhatsApp first-line service: scheduling, event info, payment confirmation, human escalation | Python, Flask, Claude Sonnet + Haiku, Redis, n8n, Railway |
| 2 | [Multi-persona RAG platform](./02-multi-persona-rag-platform/) | Paid, session-metered consultation platform with 60 AI personas, each grounded in its own knowledge base | FastAPI, Next.js, LangGraph, Claude, Pinecone, Supabase |
| 3 | [Generative newsletter studio](./03-generative-newsletter-studio/) | Composes complete brand-safe email campaigns from a short brief and sends them to 7,000+ recipients | Next.js, FastAPI, Claude, Gemini, Supabase, Brevo |

## How I work

- **Guardrails live in code, not only in prompts.** Anything that could hurt a customer or a client relationship is enforced deterministically.
- **Fail closed.** If configuration is missing or ambiguous, the system refuses instead of guessing.
- **Self-healing operations.** Systems recover their own state after restarts and redeploys.
- **Verify in the live environment.** A fix counts when it works on the real render and the real data.
- **Business case first.** Before AI, I spent 8 years in enterprise performance marketing (OMD, Mediaplus, Zalando Marketing Services, crealytics), managing teams of up to 10 and budgets of €30M+. I build for ROI, cost and adoption, not demos.

## Toolbox and practices in production

| Area | What I use and how |
|---|---|
| **Model management** | Routing by task and complexity: Claude Haiku for routine turns, Sonnet for complex flows, Opus for structured composition, Gemini image models for generation and editing. Prompt caching (1h TTL) for cost and latency, with cache-aware deploys. Model IDs tracked as configuration, so a retired model is a config change and not an outage. |
| **Structured outputs** | The LLM returns strict JSON that is validated in code (schema, allowed values, length limits) before anything renders or sends. One retry, then a clear error. Pydantic for typed API contracts. |
| **Orchestration and tool use** | LangGraph for multi-step persona flows with retrieval steps; n8n for integration and automation bridges; MCP for connecting agents to external systems. |
| **Retrieval (RAG)** | Pinecone with namespace-per-domain isolation, a single source-of-truth registry for persona methods, and scripted prompt maintenance across 60 personas. |
| **Guardrails** | Business-critical rules enforced in code rather than prompts; hard generation rules defined as shared constants with regression tests; human-in-the-loop escalation with full context. |
| **Monitoring and outcomes** | LangSmith traces for retrieval and generation; Sentry error monitoring; a silence monitor that alerts when traffic stops; ops dashboards; per-session metering for billing; campaign IDs and UTM tagging captured at send time for outcome reporting. |
| **Testing** | Golden-output harness (byte-identical renders across refactors), guardrail presence tests, and verification on live renders and real data. |
| **Delivery** | Git-triggered CI/CD to Railway and Vercel, environment separation, fail-closed configuration, self-healing state on redeploy. Development with Claude Code. |
| **Data and integrations** | Supabase/Postgres, Redis, CRM and email-provider APIs, scheduling and payment APIs, WhatsApp API gateways. |

## Compliance

GDPR-by-design (consent handling, data minimisation, no unrequested data in third-party systems) and EU AI Act readiness, including AI-literacy training under Art. 4.

---
Carolina Nami · AI Consultant & Engineer · [namiaistudio.com](https://namiaistudio.com) · Available in Germany immediately
