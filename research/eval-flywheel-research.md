# AI Eval Systems & Flywheel Architecture — Research Summary

> **Date:** 2026-02-10  
> **Purpose:** Inform the design of an AI eval + flywheel system in TypeScript  
> **Status:** Initial research

---

## Table of Contents

1. [Eval Frameworks & Patterns](#1-eval-frameworks--patterns)
2. [AI Flywheel Architecture](#2-ai-flywheel-architecture)
3. [Practical TypeScript Implementations](#3-practical-typescript-implementations)
4. [Good First Agent Tasks](#4-good-first-agent-tasks)
5. [Recent Innovations (2025-2026)](#5-recent-innovations-2025-2026)
6. [Recommended Architecture](#6-recommended-architecture)

---

## 1. Eval Frameworks & Patterns

### Industry Approaches

#### Braintrust
- **URL:** https://www.braintrust.dev/docs/evaluate
- **Model:** Three-part eval anatomy: **Data** (datasets), **Task** (the AI function), **Scores** (scoring functions 0-1)
- **Key innovation:** Unified scorer library works for both offline experiments AND online production scoring
- **Scorer types:**
  - **Autoevals** — pre-built, deterministic (factuality, semantic similarity, Levenshtein, JSON validation, SQL validation). Open-source: https://github.com/braintrustdata/autoevals
  - **LLM-as-a-judge** — natural language criteria, supports CoT reasoning, choice-to-score mapping
  - **Custom code** — TypeScript or Python, full control, can score spans or entire traces
- **Feedback loop:** Offline experiments → deploy → online scoring → feed production insights back into datasets
- **TypeScript-first** with full SDK support

#### LangSmith (LangChain)
- **URL:** https://docs.langchain.com/langsmith/evaluation-concepts
- **Model:** Offline (experiments on datasets) + Online (scoring production runs/threads)
- **Key concept:** Start with 5-10 manually curated "what good looks like" examples per component
- **Targets differ:** Offline evals have reference outputs (ground truth); online evals don't — they use quality heuristics, safety checks, reference-free techniques
- **Thread-level eval:** Can evaluate entire multi-turn conversations, not just single turns
- **TypeScript SDK available**

#### OpenAI Evals API
- **URL:** https://developers.openai.com/api/docs/guides/evals
- **Model:** BDD-like approach — describe desired behavior, then test against it
- **Components:**
  - `data_source_config` — JSON schema for test data
  - `testing_criteria` — graders (string_check, model-graded, etc.)
- **Template syntax:** `{{ item.field }}` and `{{ sample.output_text }}` for dynamic references
- **Dashboard + API:** Can configure evals programmatically or in UI
- **JSONL format** for test datasets

#### Promptfoo
- **URL:** https://www.promptfoo.dev
- **Model:** Open-source CLI + library for eval and red-teaming
- **Philosophy:** Test-driven LLM development, declarative test cases
- **Strengths:**
  - Language agnostic (Python, JS, any language)
  - Caching + concurrency for speed
  - Matrix views comparing multiple prompts × inputs
  - CI/CD integration via GitHub Action
  - Red-teaming / pentesting built in
  - Works with any LLM provider
- **Runs completely locally** — no data leaves your machine

#### Anthropic's Approach
- **URL:** https://www.anthropic.com/research/evaluating-ai-systems
- **Key insights on eval challenges:**
  - Multiple-choice evals (MMLU) are fragile — formatting changes cause ~5% accuracy swings
  - Data contamination is real (models may have seen eval questions in training)
  - Inconsistent implementation across labs makes comparison unreliable
  - Bias evaluations (BBQ) took a senior engineer a full week to implement correctly
  - Social bias scoring requires nuanced interpretation beyond simple accuracy
- **Takeaway:** Robust evals are extremely difficult; domain-specific evals are essential

### Scoring Patterns

#### Heuristic / Deterministic Scoring
- **When:** Clear, codifiable rules (format validation, regex, JSON structure, string matching)
- **Pros:** Fast, cheap, reproducible, no LLM cost
- **Examples:**
  - Regex checks (no exposed UUIDs, correct format)
  - JSON schema validation
  - String equality / contains
  - Levenshtein distance
  - SQL syntax validation
- **Best for:** Level 1 "unit test" evals that run on every code change

#### LLM-as-Judge Scoring
- **When:** Subjective quality (tone, helpfulness, creativity, accuracy of open-ended responses)
- **Patterns:**
  - **Single-point scoring:** Rate output 1-5 on criteria X
  - **Pairwise comparison:** Is output A or B better?
  - **Rubric-based:** Explicit rubric with examples for each score level
  - **Chain-of-thought:** Judge explains reasoning before scoring (improves reliability)
  - **Multi-criteria:** Separate scores for different dimensions (accuracy, tone, completeness)
- **Best practices:**
  - Use a stronger model as judge than the model being evaluated
  - Include CoT reasoning to reduce bias
  - Map choices to numeric scores (e.g., A=1.0, B=0.5, C=0.0)
  - Calibrate with human agreement scores
- **Costs:** Each eval requires an LLM call — budget accordingly

#### Rubric Design Best Practices
1. **Be specific:** "Accurate" is vague; "contains the correct price within ±$1" is testable
2. **Include examples:** Show what a 0, 0.5, and 1.0 score looks like
3. **Separate dimensions:** Don't conflate accuracy with tone
4. **Iterate on the rubric:** The rubric itself is a prompt that needs tuning
5. **Anchor to user value:** Score what matters to the end user, not what's easy to measure

### Eval Dataset Construction

- **Start small:** 5-10 hand-crafted examples per feature/scenario (LangSmith recommendation)
- **Synthetic generation:** Use LLMs to generate test inputs from scenario descriptions (Hamel Husain's approach)
- **Production mining:** Log real production traces, identify failures, add to eval dataset
- **Edge case coverage:** Explicitly test boundary conditions, adversarial inputs, ambiguous cases
- **Ground truth labeling:** Human-labeled expected outputs for deterministic comparison
- **Versioning:** Track dataset versions alongside prompt/model versions

### Hamel Husain's Three Levels (from hamel.dev)
- **URL:** https://hamel.dev/blog/posts/evals/
- **Level 1: Unit Tests** — fast assertions on every code change (regex, format checks, deterministic)
- **Level 2: Human & Model Eval** — LLM-as-judge + human review of traces on a cadence
- **Level 3: A/B Testing** — production experiments after significant changes
- **Key insight:** "Eval Systems Unlock Superpowers For Free" — once you have evals, you get fine-tuning data, data synthesis, and debugging capabilities automatically
- **Anti-pattern:** Focusing only on changing the system (prompt eng) without eval → plateau

---

## 2. AI Flywheel Architecture

### The Core Loop

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│   Production  │────▶│   Evaluate    │────▶│   Improve     │
│   (Run Agent) │     │  (Score)      │     │  (Iterate)    │
└──────────────┘     └──────────────┘     └──────────────┘
       ▲                                          │
       └──────────────────────────────────────────┘
```

### Flywheel Components

#### 1. Data Collection Layer
- **Trace logging:** Every LLM call, tool invocation, and final output
- **User feedback:** Thumbs up/down, corrections, escalations
- **Metadata:** Latency, token usage, model version, prompt version
- **Implementation:** Braintrust/LangSmith tracing SDKs, or custom OpenTelemetry-style logging

#### 2. Evaluation Layer
- **Offline evals:** Run on curated datasets during development (CI/CD)
- **Online evals:** Score production traffic automatically
- **Human review:** Sample and annotate production traces periodically
- **Scoring:** Mix of heuristic + LLM-as-judge scorers

#### 3. Improvement Layer

**Prompt Optimization:**
- Analyze low-scoring examples to identify patterns
- A/B test prompt variations against eval suite
- Automated prompt iteration: Generate prompt variants → eval → select best
- Track prompt versions with scores over time

**Fine-tuning Data Generation from Failures:**
- Filter production traces: low scores = training signal
- Human-correct the failures → (input, corrected_output) pairs
- Use high-scoring examples as positive training data
- Generate synthetic variants of failure cases
- **This is the "superpower" Hamel Husain describes** — eval systems give you fine-tuning data for free

**Automated Prompt Iteration:**
- Define a meta-prompt that generates prompt variations
- Run each variation through the eval suite
- Select the top performer, iterate
- Tools like DSPy, TextGrad formalize this

#### 4. Dataset Curation Layer
- Production failures → new eval cases (closes the loop)
- Human annotations feed back into ground truth datasets
- Synthetic data augmentation for underrepresented scenarios
- Dataset versioning and quality tracking

### Braintrust's Continuous Feedback Loop (Reference Implementation)
1. **Develop:** Write prompts + scorers, test with offline experiments
2. **Deploy:** Ship with confidence based on eval results
3. **Monitor:** Online scoring rules auto-evaluate production traffic
4. **Feed back:** Production insights → dataset updates → back to step 1

### Key Architectural Principles
- **Same scorers everywhere:** Use identical scoring functions offline and online
- **Version everything:** Prompts, datasets, scorers, models — all versioned and linked
- **Start with heuristics:** Don't start with LLM-as-judge; start with cheap deterministic checks
- **Human-in-the-loop:** Periodic human review keeps the system calibrated
- **Measure the eval:** Track agreement between automated scores and human judgments

---

## 3. Practical TypeScript Implementations

### SDKs & Tools Comparison

| Tool | Type | TS Support | Key Strength | Cost |
|------|------|-----------|-------------|------|
| **Braintrust** | Platform + SDK | ✅ First-class | End-to-end eval + logging + scoring | Freemium |
| **Promptfoo** | CLI + Library | ✅ Native | Open-source, local, declarative | Free (OSS) |
| **LangSmith** | Platform | ✅ SDK | Tracing + eval + LangChain integration | Freemium |
| **OpenAI Evals API** | API | ✅ via SDK | Native OpenAI integration, dashboard | Per-API-call |
| **Anthropic SDK** | SDK | ✅ First-class | Direct Claude access, streaming | Per-API-call |
| **Vercel AI SDK** | Framework | ✅ Native | Multi-provider, streaming, React hooks | Free (OSS) |

### Braintrust TypeScript Example

```typescript
import { Eval } from "braintrust";
import { Factuality } from "autoevals";

Eval("my-app", {
  data: () => [
    { input: "What is 2+2?", expected: "4" },
    { input: "Capital of France?", expected: "Paris" },
  ],
  task: async (input) => {
    // Your LLM call here
    const response = await callMyAgent(input);
    return response;
  },
  scores: [Factuality],
});
```

### Promptfoo Configuration

```yaml
# promptfooconfig.yaml
prompts:
  - "You are a helpful merchant support agent. {{query}}"
  - "You are an expert e-commerce assistant. {{query}}"

providers:
  - openai:gpt-4o
  - anthropic:messages:claude-sonnet-4-20250514

tests:
  - vars:
      query: "Where is my order #12345?"
    assert:
      - type: contains
        value: "tracking"
      - type: llm-rubric
        value: "Response is helpful and acknowledges the order number"
```

### Custom TypeScript Eval Framework (Minimal)

```typescript
interface EvalCase {
  input: string;
  expected?: string;
  metadata?: Record<string, any>;
}

interface ScoreResult {
  name: string;
  score: number; // 0-1
  metadata?: Record<string, any>;
}

type Scorer = (args: {
  input: string;
  output: string;
  expected?: string;
}) => Promise<ScoreResult>;

// Heuristic scorer
const containsKeyword: Scorer = async ({ output, expected }) => ({
  name: "contains_keyword",
  score: expected && output.toLowerCase().includes(expected.toLowerCase()) ? 1 : 0,
});

// LLM-as-judge scorer
const helpfulness: Scorer = async ({ input, output }) => {
  const judgment = await anthropic.messages.create({
    model: "claude-sonnet-4-20250514",
    messages: [{
      role: "user",
      content: `Rate the helpfulness of this response (0-10):
        Question: ${input}
        Response: ${output}
        Score (just the number):`,
    }],
  });
  const score = parseInt(judgment.content[0].text) / 10;
  return { name: "helpfulness", score };
};

// Run eval
async function runEval(cases: EvalCase[], task: (input: string) => Promise<string>, scorers: Scorer[]) {
  const results = [];
  for (const c of cases) {
    const output = await task(c.input);
    const scores = await Promise.all(scorers.map(s => s({ input: c.input, output, expected: c.expected })));
    results.push({ input: c.input, output, scores });
  }
  return results;
}
```

### Recommended Stack for TypeScript

1. **Anthropic SDK** (`@anthropic-ai/sdk`) — primary LLM provider
2. **Braintrust** (`braintrust` + `autoevals`) — eval framework, logging, scoring
3. **Promptfoo** — CLI for rapid prompt comparison, red-teaming
4. **Zod** — schema validation for structured outputs
5. **Vitest** — test runner for eval suites in CI/CD

---

## 4. Good First Agent Tasks

### Criteria for a Good First Task
- **Bounded scope:** Clear inputs and outputs, limited tool set
- **Observable:** Easy to evaluate success/failure
- **Real value:** Solves an actual problem (not just a demo)
- **Iteratable:** Quick feedback loops, easy to add test cases
- **Gradable:** Mix of deterministic + subjective scoring possible

### Merchant Support / E-commerce Agent — Recommended First Task

**Why it's ideal:**
- Clear taxonomy of request types (order status, returns, product questions)
- Mix of lookup (deterministic) and generation (subjective) tasks
- Easy to build eval datasets from real support tickets
- Natural tool use (order DB, product catalog, policy docs)
- Measurable: resolution rate, accuracy, tone, escalation rate

**Specific scenario: Order Status & Returns Agent**

```
User: "Where is my order #12345?"
Agent should:
  1. Look up order in DB (tool call)
  2. Extract relevant info (status, tracking, ETA)
  3. Respond helpfully with specific details
  4. Handle edge cases (cancelled, delayed, lost)
```

**Eval dimensions:**
| Dimension | Scorer Type | Example |
|-----------|------------|---------|
| Correct order lookup | Heuristic | Did it call the right tool with right order ID? |
| Factual accuracy | Heuristic | Does response match DB data? |
| Policy compliance | LLM-judge | Does it follow return policy correctly? |
| Tone & empathy | LLM-judge | Is it professional and empathetic? |
| Completeness | LLM-judge | Did it address all parts of the question? |
| No hallucination | Heuristic + LLM | Did it invent tracking numbers or dates? |

**Progressive complexity:**
1. **Week 1:** Single-turn order status lookup
2. **Week 2:** Multi-turn conversation with follow-ups
3. **Week 3:** Returns/refunds with policy compliance
4. **Week 4:** Escalation detection and handoff

### Alternative First Tasks
- **Product recommendation agent** — good for testing retrieval + generation
- **FAQ / knowledge base agent** — simplest, mostly retrieval
- **Inventory check agent** — very deterministic, easy to eval
- **Email draft agent** — good for testing tone and format

---

## 5. Recent Innovations (2025-2026)

### GRPO (Group Relative Policy Optimization)
- **Paper:** https://arxiv.org/abs/2402.03300 (DeepSeekMath, Feb 2024)
- **What:** A variant of PPO that's more memory-efficient for RL-based model improvement
- **Relevance to evals:** GRPO uses group-relative rewards — the reward for a response is relative to other responses in the same group. This is essentially an eval-driven training signal.
- **Flywheel connection:** If you have good evals (reward signals), GRPO-style training can improve models directly from eval scores
- **Used by:** DeepSeek-R1, Qwen models, and increasingly in open-source fine-tuning

### Reward Modeling & RLHF Evolution
- **Process Reward Models (PRMs):** Score each step of reasoning, not just final answer
- **Outcome Reward Models (ORMs):** Score only the final output
- **Trend:** PRMs are winning for complex reasoning tasks — they provide denser training signals
- **Connection to evals:** Your eval scorers ARE reward models. Well-designed evals can directly serve as reward signals for RL training.

### Constitutional AI Evals
- **Anthropic's approach:** Define principles ("be helpful, harmless, honest"), train model to self-evaluate against them
- **For product evals:** Define your product's "constitution" (brand voice, policies, boundaries) and eval against it
- **Implementation:** System prompt + LLM-as-judge that checks constitutional compliance

### LLM-as-Judge Improvements
- **Meta-evaluation:** Evaluating the evaluator — measuring agreement between LLM judges and humans
- **Multi-judge panels:** Use multiple LLM judges and aggregate (reduces bias)
- **Calibrated scoring:** Training judges on human-annotated examples first
- **Structured rubrics:** Instead of free-form "rate this", provide explicit criteria with examples

### Online / Real-time Eval
- **Braintrust online scoring:** Auto-evaluate production traffic with same scorers as offline
- **LangSmith online evaluations:** Rules-based triggers on production traces
- **Trend:** Eval is shifting from "offline experiment" to "continuous production monitoring"

### Agent Eval Frameworks
- **Challenge:** Agents have multi-step, non-deterministic execution paths
- **Approaches:**
  - Trajectory evaluation (did it take reasonable steps?)
  - Tool call accuracy (did it call the right tools with right args?)
  - Final outcome evaluation (did it achieve the goal?)
  - Cost/efficiency evaluation (did it do it in reasonable steps/tokens?)

### DSPy & Automated Prompt Optimization
- **DSPy:** Framework for algorithmically optimizing LLM pipelines
- **TextGrad:** Gradient-descent-style prompt optimization using LLM feedback
- **Trend:** Moving from manual prompt engineering to automated optimization guided by evals

---

## 6. Recommended Architecture

### For Our TypeScript Flywheel System

```
┌─────────────────────────────────────────────────────┐
│                    EVAL SUITE                        │
│  ┌──────────┐  ┌──────────────┐  ┌──────────────┐  │
│  │ Heuristic│  │ LLM-as-Judge │  │   Human      │  │
│  │ Scorers  │  │   Scorers    │  │   Review     │  │
│  └──────────┘  └──────────────┘  └──────────────┘  │
└────────────────────────┬────────────────────────────┘
                         │
         ┌───────────────┼───────────────┐
         ▼               ▼               ▼
┌──────────────┐ ┌──────────────┐ ┌──────────────┐
│   Offline     │ │   Online     │ │   CI/CD      │
│   Experiments │ │   Monitoring │ │   Gates      │
│   (Dev)       │ │   (Prod)     │ │   (Deploy)   │
└──────────────┘ └──────────────┘ └──────────────┘
         │               │               │
         └───────────────┼───────────────┘
                         ▼
              ┌──────────────────┐
              │  Results Store    │
              │  (Braintrust or   │
              │   custom DB)      │
              └────────┬─────────┘
                       ▼
              ┌──────────────────┐
              │  Flywheel Engine  │
              │  - Failure mining │
              │  - Dataset growth │
              │  - Prompt optim.  │
              │  - Fine-tune data │
              └──────────────────┘
```

### Recommended Stack

| Layer | Tool | Why |
|-------|------|-----|
| LLM Provider | Anthropic Claude | Best for complex reasoning, TypeScript SDK |
| Eval Framework | Braintrust | TypeScript-first, unified offline/online, good scorers |
| Prompt Testing | Promptfoo | Fast local iteration, matrix comparison |
| Schema Validation | Zod | Structured output validation |
| Test Runner | Vitest | Fast, TypeScript-native, CI/CD friendly |
| Tracing | Braintrust (or OpenTelemetry) | Production observability |

### Implementation Phases

**Phase 1: Foundation (Week 1)**
- Set up TypeScript project with Anthropic SDK + Braintrust
- Build merchant support agent (order status lookup)
- Write 10 eval cases with heuristic scorers
- Run first eval experiment

**Phase 2: Eval Depth (Week 2)**
- Add LLM-as-judge scorers (tone, helpfulness, policy compliance)
- Expand to 50+ eval cases
- Add Promptfoo for prompt comparison
- CI/CD integration (eval on every PR)

**Phase 3: Flywheel (Week 3-4)**
- Add production tracing/logging
- Online scoring of production traffic
- Failure mining: low-scoring traces → new eval cases
- Prompt optimization loop: generate variants → eval → select

**Phase 4: Scale (Month 2+)**
- Multi-turn conversation eval
- Agent trajectory evaluation
- Automated prompt optimization (DSPy-style)
- Fine-tuning data generation from production traces

---

## Key Sources

| Source | URL | Key Takeaway |
|--------|-----|--------------|
| Braintrust Eval Docs | https://www.braintrust.dev/docs/evaluate | Three-part eval anatomy, unified scorer library |
| Braintrust Scorers | https://www.braintrust.dev/docs/evaluate/write-scorers | Autoevals, LLM-as-judge, custom code patterns |
| LangSmith Eval Concepts | https://docs.langchain.com/langsmith/evaluation-concepts | Offline vs online eval, thread-level eval |
| OpenAI Evals Guide | https://developers.openai.com/api/docs/guides/evals | BDD approach, template syntax, graders |
| Promptfoo | https://www.promptfoo.dev | OSS eval CLI, red-teaming, matrix comparison |
| Anthropic Eval Challenges | https://www.anthropic.com/research/evaluating-ai-systems | Eval fragility, implementation difficulty |
| Hamel Husain — "Your AI Product Needs Evals" | https://hamel.dev/blog/posts/evals/ | Three levels of eval, flywheel diagram, case study |
| Braintrust Autoevals (GitHub) | https://github.com/braintrustdata/autoevals | Open-source scorer library |
| GRPO Paper (DeepSeekMath) | https://arxiv.org/abs/2402.03300 | Group Relative Policy Optimization |

---

## TL;DR — What to Build

1. **Start with a merchant support agent** (order status → returns → multi-turn)
2. **Use Braintrust + Promptfoo** for eval (TypeScript-native, complementary strengths)
3. **Layer scorers:** heuristic first, then LLM-as-judge, then human review
4. **Build the flywheel early:** production traces → failure mining → dataset growth → prompt improvement
5. **Same scorers offline and online** — this is the key architectural insight from Braintrust
6. **Version everything** — prompts, datasets, scorers, results
