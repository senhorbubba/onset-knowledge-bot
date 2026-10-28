# Onset Assistant — Case Study

A knowledge-base AI assistant for an ed-tech company. It answers **only** from curated content, cites its sources, and refuses when the answer isn't in the knowledge base — so every answer is trustworthy and traceable.

> ℹ️ The source code is private. This is a write-up of the product, how it was built, and the design decisions.
> 🛠️ Built with Claude Code under my direction, from spec to production deploy: I wrote the specs, reviewed every change and owned the architecture and data decisions.

## Problem

Teams and learners kept asking the same operational and product questions, but the answers were buried in scattered documents and long videos. Off-the-shelf chatbots **hallucinate** — unacceptable when an answer needs to be trusted and pointed back to a source.

## Solution

A **grounded assistant** that answers strictly from an admin-curated knowledge base, cites where each answer came from (including deep links to the exact **YouTube timestamp**), and declines when the knowledge base doesn't cover the question.

## What it does

- **Topic-scoped Q&A** grounded in curated content — never answers outside the knowledge base.
- **Source citations**, including timestamped links into the source videos.
- **Per-user experience level** (beginner / intermediate / advanced) that shapes the depth of answers.
- **Admin operations** — upload and manage knowledge per topic, and respond to questions the KB couldn't answer.
- **Multi-language** (EN / PT-BR) with in-app and email notifications.

## How I build new products (the meta point)

This project is a good example of how I approach building:

1. **Start from a sharp constraint** — "never answer outside the source." That single rule defined the entire design.
2. **Ship a thin vertical slice** — one topic, one flow, end to end — before adding breadth.
3. **Make the admin / ops experience first-class**, so non-technical owners can maintain it without me.
4. **Instrument the gaps** — capture unanswered questions so the knowledge base improves itself over time.

## Architecture (high level)

```mermaid
flowchart LR
  U["User"] --> C["React client"]
  C --> A["Express API"]
  A --> DB[("PostgreSQL · KB + sessions")]
  A --> AI["OpenAI"]
  KB["Curated knowledge base"] -. "grounds" .-> AI
  A --> OUT["Answer + source citations"]
```

- **React + Vite** front end, **Express** API, **PostgreSQL** for the knowledge base and sessions.
- **OpenAI** for generation, constrained to retrieved knowledge-base content.
- Google OAuth + email/password auth; admin panel for content and user management.

## Lessons

- **Grounding + refusal is a feature, not a limitation** — trust is the product.
- **The bottleneck is content curation, not the model.**
- **Operational tooling** (uploads, notifications, question triage) is what makes it stick in the real world.

**Stack:** React · Vite · Express · PostgreSQL · OpenAI · Google OAuth
