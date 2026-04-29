# Chapter 1: The Model Lineup — What Each Claude Model Does & When to Use It

The Anthropic model family is organized into tiers of capability, speed, and cost. Choosing the right model is the single highest-leverage decision you'll make — it determines your product's intelligence ceiling, response latency, and per-query economics. This chapter gives you the full landscape in one place.

---

## The Complete Model Comparison

| Model | API ID | Context In | Context Out | Specialty | Cost Tier | Thinking Support |
|---|---|---|---|---|---|---|
| Claude Opus 4.7 | `claude-opus-4-7` | 1M | 128K | Most capable: coding, agents, vision, complex reasoning | $5/$25 | Adaptive only |
| Claude Opus 4.6 | `claude-opus-4-6` | 1M | 128K | Previous frontier, high-complexity tasks | $5/$25 | Adaptive + Extended |
| Claude Sonnet 4.6 | `claude-sonnet-4-6` | 1M | 64K | Balanced quality/speed, general-purpose workhorse | $3/$15 | Adaptive + Extended |
| Claude Haiku 4.5 | `claude-haiku-4-5` | 200K | 64K | Fast, cost-efficient, classification & extraction | $1/$5 | Extended only |
| Claude Mythos Preview | Invitation-only | — | — | Defensive cybersecurity (Project Glasswing) | — | Adaptive (default) |
| Claude Opus 4.5 | `claude-opus-4-5` | 200K | 32K | Legacy frontier — use Opus 4.7 instead | $15/$75 | Extended |
| Claude Opus 4.1 | `claude-opus-4-1` | 200K | 32K | Legacy — migrating users to 4.6+ | $15/$75 | Extended |
| Claude Sonnet 4.5 | `claude-sonnet-4-5` | 200K | 64K | Legacy balanced — use Sonnet 4.6 instead | $3/$15 | Extended |
| Claude Sonnet 4 | `claude-sonnet-4` | 200K | 64K | **Deprecated** — retires June 15, 2026 | $3/$15 | Extended |
| Claude Opus 4 | `claude-opus-4` | 200K | 32K | **Deprecated** — use Opus 4.7 | $15/$75 | Extended |

> **Pricing format:** Input tokens / Output tokens per million. E.g., Opus 4.7 = $5 per 1M input tokens, $25 per 1M output tokens.

---

## Decision Flowchart: What Are You Building?

```
START: What are you building?
│
├─► A complex agent system (multi-step, tool use, autonomous)
│   └─► Need maximum intelligence?
│       ├─► Yes → Claude Opus 4.7 (Ch.2)
│       └─► No, cost matters → Claude Sonnet 4.6 (Ch.3)
│
├─► A coding tool or code review system
│   └─► Production-grade code generation?
│       ├─► Yes → Claude Opus 4.7 (Ch.2)
│       └─► No, assisted coding → Claude Sonnet 4.6 (Ch.3)
│
├─► A high-volume pipeline (classification, extraction, routing)
│   └─► Need nuanced understanding?
│       ├─► Yes → Claude Sonnet 4.6 (Ch.3)
│       └─► No, speed & cost priority → Claude Haiku 4.5 (Ch.4)
│
├─► A customer-facing chatbot with <2s latency target
│   └─► Complex queries expected?
│       ├─► Yes → Claude Sonnet 4.6 with thinking disabled (Ch.3)
│       └─► No → Claude Haiku 4.5 (Ch.4)
│
├─► A security analysis or vulnerability assessment tool
│   └─► Have Mythos access?
│       ├─► Yes → Claude Mythos Preview (Ch.5)
│       └─► No → Claude Opus 4.7 (Ch.2)
│
├─► A document Q&A system over large corpora
│   └─► Need deep reasoning over documents?
│       ├─► Yes → Claude Opus 4.7 with 1M context (Ch.2)
│       └─► No → Claude Sonnet 4.6 (Ch.3)
│
└─► A prototype or proof-of-concept
    └─► Budget-conscious?
        ├─► Yes → Claude Sonnet 4.6 (Ch.3)
        └─► No → Claude Opus 4.7 (Ch.2) for best results
```

---

## Key Principles for Model Selection

1. **Start with Sonnet, escalate to Opus.** Sonnet 4.6 handles ~80% of production workloads. Only reach for Opus when you hit a quality ceiling Sonnet can't clear.

2. **Use Haiku for high-volume, low-complexity tasks.** At $1/$5 per million tokens, Haiku is 5× cheaper than Sonnet on input and 3× cheaper on output. For classification, extraction, and routing at scale, Haiku is the right choice.

3. **Adaptive thinking is the new default.** On Opus 4.7, adaptive thinking replaces manual `budget_tokens`. The model decides how much reasoning to invest. Use it unless you have a specific reason to control thinking manually (in which case, use Sonnet 4.6 or Opus 4.6).

4. **Context window is a cost multiplier.** A 1M context window is powerful, but filling it means paying for 1M input tokens. Use prompt caching (Ch.17) to keep costs down on repeated long-context queries.

5. **Legacy models are migration targets, not starting points.** If you're building something new, use the latest generation. If you're on a deprecated model, plan your migration now — Sonnet 4 retires June 15, 2026.

6. **Mix models in a single product.** A customer support agent might use Haiku for intent classification, Sonnet for response drafting, and Opus for complex escalation. Tiered model use is a core cost optimization strategy (Ch.40).

---

## Cross-Reference

| If you want to learn about... | Go to |
|---|---|
| Opus 4.7 deep dive, adaptive thinking, agentic coding | Chapter 2 |
| Sonnet 4.6 deep dive, balanced workloads, tool use | Chapter 3 |
| Haiku 4.5 deep dive, high-volume pipelines, cost optimization | Chapter 4 |
| Mythos Preview, Project Glasswing, defensive cybersecurity | Chapter 5 |
| Adaptive vs. extended thinking, migration guide, streaming | Chapter 6 |

---

## Workbook

### EXERCISE: Model Speed Dating

Using claude.ai or the Console at platform.claude.com, run the same three prompts against at least two different models. Record the differences.

| Prompt | Model Used | Quality (1-5) | Speed | Notes |
|---|---|---|---|---|
| **Creative:** "Write a 200-word product launch email for an AI-powered garden planner." | | | | |
| **Analytical:** "Analyze the trade-offs of microservices vs. monolith for a 10-person startup." | | | | |
| **Coding:** "Write a Python function that finds the longest increasing subsequence in O(n log n) time." | | | | |

**Goal:** Feel the difference in quality, tone, and speed between models with your own eyes.

---

### DECISION: Your Product's Model Map

For each feature in your product, decide which model to use:

| Feature | Expected Volume | Complexity | Recommended Model | Rationale |
|---|---|---|---|---|
| | | | | |
| | | | | |
| | | | | |
| | | | | |

**Rule of thumb:** If the feature needs >3 tool calls or deep multi-step reasoning, consider Opus. Otherwise, start with Sonnet.

---

### PLAN: Model Cost Estimate

Using Appendix B pricing, estimate your monthly token spend:

| Feature | Model | Est. Requests/Day | Avg Input Tokens | Avg Output Tokens | Daily Input Cost | Daily Output Cost | Monthly Cost |
|---|---|---|---|---|---|---|---|
| | | | | | | | |
| | | | | | | | |
| **Total** | | | | | | | **$____** |

**Don't forget:** Prompt caching can reduce input costs by up to 90% (Ch.17). Batch processing cuts costs by 50% (Ch.18).

---

### ACTION ITEM

- [ ] Create a `my-workbook/ch01-model-map.md` file with your product's model selection plan
- [ ] Run the Model Speed Dating exercise and record results
- [ ] Estimate your first-month API costs using the cost table above
- [ ] Identify at least one feature where Haiku is sufficient — this is your biggest cost savings opportunity
