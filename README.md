# AI Flywheel 🔄

An AI eval and continuous improvement system — built to learn ML by doing.

## What is this?

A TypeScript project that builds a complete AI flywheel:

1. **Agent** — A merchant support bot (order status, returns, product Qs)
2. **Eval Suite** — Heuristic + LLM-as-judge scoring
3. **Flywheel Engine** — Failure mining → dataset growth → prompt optimization → repeat

## Why?

Most AI teams iterate on prompts without measuring quality. This project builds the infrastructure that makes AI systems actually improve over time.

## Stack

- TypeScript + pnpm
- Anthropic Claude (LLM)
- Braintrust (eval framework)
- Promptfoo (prompt testing)
- Vitest (test runner)
- Zod (schema validation)

## Getting Started

```bash
pnpm install
pnpm eval        # Run eval suite
pnpm test        # Run tests
```

## Docs

- [Design Document](docs/design.md) — Architecture, plan, and open questions
- [Research](research/eval-flywheel-research.md) — Background research on evals and flywheels
