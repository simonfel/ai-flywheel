# AI Flywheel 🔄

A personalized AI/ML news curator with an eval flywheel that learns your taste over time.

## What is this?

A full-stack AI project that:

1. **Curates** AI/ML/tech news from multiple sources
2. **Scores** relevance using an LLM (starting prompt-based, graduating to fine-tuned)
3. **Presents** a public reading list + private ranking UI (Next.js PWA)
4. **Learns** from your feedback via an eval flywheel
5. **Evolves** as your interests change (concept drift detection + retraining)

## Stack

- Next.js (PWA) + NextAuth.js (GitHub OAuth)
- Neon (Postgres) + Drizzle ORM
- Anthropic Claude (LLM)
- Braintrust + Promptfoo (eval)
- Vitest + Zod

## Docs

- [Design Document](docs/design.md) — Architecture, plan, and open questions
- [Research](research/eval-flywheel-research.md) — Background research on evals and flywheels
