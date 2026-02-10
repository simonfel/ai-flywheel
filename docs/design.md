# AI Flywheel — Design Document

> **Status:** Draft — open for discussion  
> **Authors:** Simon (AI) + Alex  
> **Date:** 2026-02-10

## What Are We Building?

An AI eval and flywheel system that:
1. Runs an agent against test cases
2. Scores outputs (deterministic + LLM-as-judge)
3. Identifies failure patterns
4. Generates improved prompts and training data from failures
5. Loops — the flywheel spins

The goal is **learning by building**: understand evals, reward signals, prompt optimization, and eventually fine-tuning — all through a real, working system.

## Why This Matters

Most AI teams plateau because they iterate on prompts without measuring quality. Evals unlock superpowers for free (Hamel Husain's insight):
- You get **fine-tuning data** from production traces
- You get **regression testing** from eval suites
- You get **prompt optimization** from scored experiments
- You get **monitoring** from online scoring

The same scorers work offline and online — this is what makes the flywheel spin.

## The Agent: Merchant Support Bot

We need a concrete agent task to build the flywheel around. A **merchant support agent** for e-commerce is ideal because:

- **Bounded scope** — clear request types (order status, returns, product Qs)
- **Mixed evaluation** — some things are deterministic (did it look up the right order?), some are subjective (was the tone good?)
- **Tool use** — needs to call APIs (order DB, product catalog)
- **Relevant to Sidekick** — directly maps to Alex's work at Shopify
- **Progressive complexity** — start simple, add layers

### Agent Capabilities (Progressive)

| Phase | Capability | Complexity |
|-------|-----------|------------|
| 1 | Single-turn order status lookup | Low |
| 2 | Multi-turn conversation with follow-ups | Medium |
| 3 | Returns/refunds with policy compliance | Medium |
| 4 | Escalation detection and handoff | High |

## Architecture

```
┌─────────────────────────────────────────────┐
│              EVAL SUITE                      │
│  ┌───────────┐ ┌─────────────┐ ┌─────────┐ │
│  │ Heuristic │ │ LLM-as-Judge│ │ Human   │ │
│  │ Scorers   │ │ Scorers     │ │ Review  │ │
│  └───────────┘ └─────────────┘ └─────────┘ │
└──────────────────────┬──────────────────────┘
                       │
       ┌───────────────┼───────────────┐
       ▼               ▼               ▼
┌────────────┐  ┌────────────┐  ┌────────────┐
│  Offline   │  │  Online    │  │  CI/CD     │
│  Experiments│  │  Monitoring│  │  Gates     │
└────────────┘  └────────────┘  └────────────┘
       │               │               │
       └───────────────┼───────────────┘
                       ▼
            ┌────────────────────┐
            │   Results Store    │
            └─────────┬──────────┘
                      ▼
            ┌────────────────────┐
            │  Flywheel Engine   │
            │  • Failure mining  │
            │  • Dataset growth  │
            │  • Prompt optim.   │
            │  • Fine-tune data  │
            └────────────────────┘
```

### Core Loop

1. **Run** — Execute agent against test cases (or production traffic)
2. **Evaluate** — Score with heuristic + LLM-as-judge scorers
3. **Analyze** — Identify failure patterns, cluster low-scoring traces
4. **Improve** — Generate prompt variants, add failure cases to dataset
5. **Repeat**

## Eval Strategy

### Three Levels (Hamel Husain's framework)

**Level 1: Unit Tests** — fast, deterministic, run on every commit
- JSON schema validation (did the agent return valid structured output?)
- Tool call correctness (did it call the right tool with right args?)
- String matching (does the response contain the order number?)
- No hallucination checks (did it invent data not in the DB?)

**Level 2: LLM-as-Judge** — slower, run on PR/nightly
- Helpfulness (is the response actually useful?)
- Tone & empathy (professional, merchant-friendly?)
- Policy compliance (follows return policy correctly?)
- Completeness (addressed all parts of the question?)

**Level 3: Human Review** — periodic, calibrates automated scoring
- Sample production traces
- Compare human scores vs automated scores
- Identify blind spots in automated eval

### Scoring Dimensions for Merchant Agent

| Dimension | Type | What it measures |
|-----------|------|-----------------|
| Tool call accuracy | Heuristic | Right tool, right arguments |
| Factual accuracy | Heuristic | Response matches mock DB |
| No hallucination | Heuristic + LLM | Didn't invent tracking numbers/dates |
| Policy compliance | LLM-judge | Follows return/refund policy |
| Tone & empathy | LLM-judge | Professional, merchant-friendly |
| Completeness | LLM-judge | Addressed the full question |
| Conciseness | LLM-judge | Not overly verbose |

## Tech Stack

| Layer | Tool | Why |
|-------|------|-----|
| Language | TypeScript | Alex's strength, great for full-stack |
| LLM Provider | Anthropic Claude | Best reasoning, great TS SDK |
| Eval Framework | Braintrust | TS-first, unified offline/online scorers |
| Prompt Testing | Promptfoo | Fast local iteration, matrix comparison |
| Schema | Zod | Structured output validation |
| Test Runner | Vitest | Fast, TS-native, CI/CD friendly |
| Package Manager | pnpm | Fast, efficient |

### Why Braintrust + Promptfoo?

They're complementary:
- **Braintrust** = platform for scoring, logging, experiments, production monitoring
- **Promptfoo** = CLI for rapid local prompt comparison and red-teaming
- Both are TypeScript-native, both are practical

## Project Structure

```
ai-flywheel/
├── src/
│   ├── agent/           # The merchant support agent
│   │   ├── agent.ts     # Agent logic
│   │   ├── tools.ts     # Tool definitions (order lookup, etc.)
│   │   └── prompts.ts   # Prompt templates (versioned)
│   ├── eval/            # Eval framework
│   │   ├── scorers/     # Scoring functions
│   │   │   ├── heuristic.ts
│   │   │   └── llm-judge.ts
│   │   ├── datasets/    # Test cases (JSONL)
│   │   └── runner.ts    # Eval orchestrator
│   ├── flywheel/        # Flywheel engine
│   │   ├── failure-mining.ts
│   │   ├── prompt-optimizer.ts
│   │   └── dataset-curator.ts
│   └── mock/            # Mock merchant data
│       ├── orders.ts
│       ├── products.ts
│       └── policies.ts
├── docs/
│   └── design.md        # This document
├── research/
│   └── eval-flywheel-research.md
├── promptfoo/           # Promptfoo configs
├── package.json
├── tsconfig.json
└── vitest.config.ts
```

## Implementation Plan

### Phase 1: Foundation (Week 1)
- [ ] Project setup (TS, pnpm, Vitest, Anthropic SDK)
- [ ] Mock merchant data (orders, products, policies)
- [ ] Basic agent: single-turn order status lookup
- [ ] 10 eval cases with heuristic scorers
- [ ] First eval run — establish baseline scores

### Phase 2: Eval Depth (Week 2)
- [ ] Add LLM-as-judge scorers (tone, helpfulness, policy)
- [ ] Expand to 50+ eval cases across scenarios
- [ ] Braintrust integration for experiment tracking
- [ ] Promptfoo config for prompt A/B testing
- [ ] GitHub Actions: eval on every PR

### Phase 3: Flywheel (Week 3-4)
- [ ] Trace logging (every agent interaction)
- [ ] Failure mining: identify low-scoring patterns
- [ ] Auto-generate new eval cases from failures
- [ ] Prompt optimization loop: generate variants → eval → select best
- [ ] Dashboard or report for eval trends

### Phase 4: Advanced (Month 2+)
- [ ] Multi-turn conversation eval
- [ ] Agent trajectory evaluation (did it take good steps?)
- [ ] Fine-tuning data export from high/low-scoring traces
- [ ] DSPy-style automated prompt optimization
- [ ] Online monitoring (simulated production)

## Open Questions

1. **Braintrust free tier** — is it sufficient, or do we self-host the scoring?
2. **Which Claude model?** — Sonnet for the agent, Opus for the judge? Or same model?
3. **Dataset format** — JSONL (Promptfoo/OpenAI style) or Braintrust's format?
4. **How realistic should the mock data be?** — Simple hardcoded, or generated?
5. **Do we want a web UI** for reviewing eval results, or CLI-only to start?

## References

- [Braintrust Eval Docs](https://www.braintrust.dev/docs/evaluate)
- [Hamel Husain — Your AI Product Needs Evals](https://hamel.dev/blog/posts/evals/)
- [Anthropic Eval Challenges](https://www.anthropic.com/research/evaluating-ai-systems)
- [Promptfoo](https://www.promptfoo.dev)
- Full research: [research/eval-flywheel-research.md](../research/eval-flywheel-research.md)
