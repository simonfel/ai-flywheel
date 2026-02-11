# AI Flywheel — Design Document

> **Status:** Draft — open for discussion  
> **Authors:** Simon (AI) + Alex  
> **Date:** 2026-02-10

## What Are We Building?

A **personalized AI/ML news curator** with a public reading list and private ranking system, powered by an AI flywheel that learns your taste over time — and eventually fine-tunes a relevance model on your preferences.

### The Product

**Public side** (anyone can view):
- Curated feed of AI/ML/tech articles, papers, and threads
- Organized by topic and day
- "What Alex is reading" — a public tech radar

**Private side** (authenticated, just Alex):
- Rate articles on multiple dimensions (novelty, depth match, actionability)
- Tag topics, add notes
- "Tell me more" → deeper summaries or related links
- "I've graduated from this topic" → adjusts expertise model
- Flag "already knew this" vs "genuinely new"

### The Flywheel

1. System pulls from sources (RSS, HN, arxiv, Twitter/X, newsletters, blogs)
2. Model scores relevance + generates summaries
3. Alex sees curated list in PWA, rates and tags articles
4. Feedback trains the relevance model (prompt-based → fine-tuned)
5. Summaries that miss the point get corrected → summarization improves
6. Model detects concept drift as Alex's interests evolve
7. Periodic retraining with time-weighted preference data
8. Repeat — the flywheel spins

## Why This Matters (Learning Goals)

This project teaches us:
- **Evals** — scoring relevance, summary quality, curation accuracy
- **Flywheel mechanics** — feedback loops, dataset growth, continuous improvement
- **Fine-tuning** — training a model on personal preference data
- **Concept drift** — handling evolving taste over time (time decay, retraining)
- **Recommendation systems** — relevance scoring, multi-dimensional preferences
- **Full-stack AI product** — from ML backend to user-facing PWA

## Architecture

```
┌─────────────────────────────────────────────────┐
│                 DATA SOURCES                     │
│  RSS · HN · arxiv · Twitter/X · Newsletters     │
└────────────────────┬────────────────────────────┘
                     ▼
┌─────────────────────────────────────────────────┐
│              INGESTION PIPELINE                  │
│  Fetch → Dedupe → Extract → Store               │
└────────────────────┬────────────────────────────┘
                     ▼
┌─────────────────────────────────────────────────┐
│              CURATION ENGINE                     │
│  Relevance scoring · Summarization · Tagging    │
│  (starts prompt-based, graduates to fine-tuned) │
└────────────────────┬────────────────────────────┘
                     ▼
┌─────────────────────────────────────────────────┐
│                    PWA                           │
│  Public feed · Private ranking · Feedback UI    │
└────────────────────┬────────────────────────────┘
                     ▼
┌─────────────────────────────────────────────────┐
│              FLYWHEEL ENGINE                     │
│  Collect ratings → Eval curation quality →      │
│  Detect concept drift → Retrain/fine-tune →     │
│  Update relevance model                         │
└─────────────────────────────────────────────────┘
```

### Core Loop

1. **Ingest** — Pull articles from sources on a schedule
2. **Curate** — Score relevance, generate summaries, tag topics
3. **Present** — Show curated feed in PWA
4. **Collect** — Alex rates, tags, provides feedback
5. **Evaluate** — Score curation quality (did Alex agree with the rankings?)
6. **Improve** — Update relevance model from feedback data
7. **Repeat**

## Eval Strategy

### What We're Evaluating

| Dimension | What it measures | Scorer type |
|-----------|-----------------|-------------|
| Relevance accuracy | Did the model correctly predict what Alex finds interesting? | Heuristic (rating vs prediction) |
| Summary quality | Does the summary capture what matters? | LLM-as-judge |
| Novelty detection | Did it correctly identify "new to Alex" vs "already known"? | Heuristic (feedback signal) |
| Topic classification | Are articles tagged correctly? | Heuristic + LLM |
| Depth matching | Is the content at the right level for Alex's current expertise? | LLM-as-judge + user feedback |
| Concept drift | Is the model's understanding of Alex's interests still current? | Drift detection (prediction accuracy over time) |

### Three Levels

**Level 1: Heuristic** (every curation cycle)
- Prediction vs actual rating correlation
- Topic tag accuracy
- Deduplication quality
- Source coverage balance

**Level 2: LLM-as-Judge** (daily/weekly)
- Summary quality scoring
- Depth appropriateness
- Are we surfacing diverse perspectives?

**Level 3: User Feedback** (continuous)
- Alex's explicit ratings ARE the ground truth
- Time-weighted — recent ratings matter more
- Multi-dimensional: novelty, depth match, actionability

## Feedback Dimensions

Instead of binary thumbs up/down, rate on:

| Dimension | Scale | What it teaches the model |
|-----------|-------|--------------------------|
| **Novelty** | 1-5 | "Did I learn something new?" → calibrates to Alex's knowledge |
| **Depth match** | Too shallow / Just right / Too deep | Current expertise level per topic |
| **Actionable** | Yes / No | "Can I use this at work?" → practical vs theoretical preference |
| **Quality** | 1-5 | Writing/research quality independent of topic |

Plus:
- **"Graduated" button** — "I know this topic well now, show me advanced stuff"
- **Topic tags** — manual corrections improve classifier
- **Notes** — free-form context for future training

## The Path to Fine-Tuning

### Phase 1: Prompt-Based (Week 1-4)
- Relevance scoring via Claude with a detailed system prompt
- Prompt includes Alex's stated interests and past ratings as context
- This is our baseline — how good can prompting alone get?

### Phase 2: Preference Dataset (Week 4-8)
- Accumulate 200+ rated articles with multi-dimensional feedback
- Analyze patterns: what topics, sources, writing styles score highest?
- Use this data to improve prompts (data-driven prompt engineering)

### Phase 3: Fine-Tuning (Month 2-3)
- Train a relevance scoring model on Alex's preference data
- Compare fine-tuned vs prompt-based: does it actually improve?
- Handle concept drift: time-weighted training, periodic retraining
- This is where we learn fine-tuning mechanics hands-on

### Phase 4: Continuous Learning (Month 3+)
- Automated retraining pipeline
- Concept drift detection and alerts
- A/B test fine-tuned vs base model on live curation
- Export learnings: what worked, what didn't, what we'd do differently

## Tech Stack

| Layer | Tool | Why |
|-------|------|-----|
| Frontend | Next.js (PWA) | Alex's wheelhouse, SSR + API routes |
| Auth | NextAuth.js + GitHub OAuth | Simple, gates private features to Alex |
| Database | Neon (Postgres) + Drizzle ORM | Serverless, free tier, great DX |
| LLM | Anthropic Claude | Best reasoning, TypeScript SDK |
| Eval | Braintrust + Promptfoo | TS-first eval framework |
| Schema | Zod | Structured output validation |
| Testing | Vitest | Fast, TS-native |
| Hosting | Vercel (likely) | Natural fit for Next.js |

## Data Model (Draft)

```
articles
  id, url, title, source, author, published_at
  raw_content, summary, topics[]
  relevance_score, model_version
  created_at

ratings (Alex's feedback)
  id, article_id, user_id
  novelty (1-5), depth_match (shallow/right/deep)
  actionable (bool), quality (1-5)
  notes, graduated_topic?
  created_at

sources
  id, name, type (rss/api/scrape), url, config
  enabled, last_fetched_at

eval_runs
  id, run_at, model_version, prompt_version
  prediction_accuracy, summary_quality_avg
  drift_score, metadata
```

## Content Sources (Starting Set)

| Source | Type | What it covers |
|--------|------|---------------|
| Hacker News (top/best) | API | General tech, AI discourse |
| arxiv (cs.AI, cs.CL, cs.LG) | RSS/API | Research papers |
| AI-focused blogs (Anthropic, OpenAI, DeepMind) | RSS | Company research |
| Hugging Face blog | RSS | Open-source ML |
| Simon Willison's blog | RSS | Practical AI/LLM |
| The Batch (Andrew Ng) | Newsletter/RSS | Weekly AI summary |
| r/MachineLearning, r/LocalLLaMA | Reddit API | Community discourse |
| Twitter/X lists (AI researchers) | API/scrape | Breaking news, hot takes |

This is a starting set — we'll tune based on what actually surfaces good content.

## Project Structure

```
ai-flywheel/
├── src/
│   ├── app/                 # Next.js app router
│   │   ├── page.tsx         # Public feed
│   │   ├── rate/            # Private rating UI
│   │   └── api/             # API routes
│   ├── lib/
│   │   ├── ingestion/       # Source fetchers, dedup, extraction
│   │   ├── curation/        # Relevance scoring, summarization
│   │   ├── eval/            # Eval framework
│   │   │   ├── scorers/
│   │   │   └── runner.ts
│   │   ├── flywheel/        # Improvement engine
│   │   │   ├── drift.ts
│   │   │   ├── retrain.ts
│   │   │   └── dataset.ts
│   │   └── db/              # Drizzle schema + queries
│   ├── components/          # React components
│   └── config/              # Sources, prompts, settings
├── docs/
│   └── design.md
├── research/
│   └── eval-flywheel-research.md
├── drizzle/                 # Migrations
├── package.json
├── tsconfig.json
└── vitest.config.ts
```

## Implementation Plan

### Phase 1: Foundation (Week 1-2)
- [ ] Next.js project setup (pnpm, Drizzle, Neon, NextAuth)
- [ ] Data model + migrations
- [ ] Ingestion pipeline: 3-4 sources (HN, arxiv, 1-2 blogs)
- [ ] Basic relevance scoring via Claude (prompt-based)
- [ ] Summarization pipeline
- [ ] Public feed UI (read-only)
- [ ] Auth + private rating UI

### Phase 2: Eval Layer (Week 3-4)
- [ ] Heuristic scorers (prediction vs rating accuracy)
- [ ] LLM-as-judge for summary quality
- [ ] Eval runner + Braintrust integration
- [ ] Dashboard or report showing curation quality over time
- [ ] Promptfoo config for comparing prompt strategies

### Phase 3: Flywheel (Week 5-8)
- [ ] Preference dataset accumulation (200+ rated articles)
- [ ] Data-driven prompt improvements from rating patterns
- [ ] Concept drift detection
- [ ] "Graduated" topic feature
- [ ] More sources, better dedup

### Phase 4: Fine-Tuning (Month 2-3)
- [ ] Export preference data as training dataset
- [ ] Fine-tune relevance model (provider TBD — OpenAI, Anthropic, or open-source)
- [ ] A/B test fine-tuned vs prompt-based
- [ ] Automated retraining pipeline
- [ ] Write up learnings

## Open Questions

1. **Fine-tuning provider** — OpenAI's fine-tuning API is most accessible, but do we want to try open-source (Llama, Mistral) for more control? Or wait for Anthropic fine-tuning?
2. **Hosting** — Vercel for the PWA, but where do we run the ingestion/curation pipeline? Vercel cron? Separate worker?
3. **How often to curate?** — Daily digest? Real-time as articles come in? Both?
4. **Twitter/X access** — API is expensive. Scrape? Use Nitter? Skip initially?
5. **PWA features** — offline reading? push notifications for must-read articles?
6. **Public identity** — is this "Alex's AI/ML reading list" or something more branded?

## References

- [Braintrust Eval Docs](https://www.braintrust.dev/docs/evaluate)
- [Hamel Husain — Your AI Product Needs Evals](https://hamel.dev/blog/posts/evals/)
- [Anthropic Eval Challenges](https://www.anthropic.com/research/evaluating-ai-systems)
- [Promptfoo](https://www.promptfoo.dev)
- Full research: [research/eval-flywheel-research.md](../research/eval-flywheel-research.md)
