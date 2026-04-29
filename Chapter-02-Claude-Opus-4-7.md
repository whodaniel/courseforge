# Chapter 2: Claude Opus 4.7 — The Frontier

Claude Opus 4.7 is the most capable model in the Anthropic lineup as of April 2026. Released April 16, 2026, it represents a step-change in agentic coding, complex reasoning, and vision understanding. If your product needs the best intelligence available, this is your model.

---

## Specifications

| Attribute | Value |
|---|---|
| **API ID** | `claude-opus-4-7` |
| **Context Window** | 1,000,000 tokens (input) |
| **Max Output** | 128,000 tokens |
| **Pricing** | $5/M input, $25/M output |
| **Knowledge Cutoff** | January 2026 |
| **Thinking Support** | Adaptive thinking only |
| **Prompt Caching** | Yes (5-min and 1-hour TTL) |
| **Batch Processing** | Yes (50% savings) |
| **Tool Use** | Client + Server tools |
| **Vision** | Yes |
| **Code Execution** | Server tool available |
| **MCP Connector** | Yes |
| **Structured Outputs** | Yes (strict tool use) |

---

## What's New vs. Opus 4.6

| Area | Opus 4.6 | Opus 4.7 |
|---|---|---|
| **Agentic coding** | Strong | Step-change improvement: better multi-file edits, longer agentic runs, fewer dead-ends |
| **Thinking** | Adaptive + Extended (manual `budget_tokens`) | **Adaptive only** — no manual `budget_tokens` on this model |
| **Tokenizer** | Previous generation | New tokenizer — more efficient encoding for code and structured data |
| **Context** | 1M | 1M (same) |
| **Output** | 128K | 128K (same) |
| **Pricing** | $5/$25 | $5/$25 (same) |

**Key insight:** Opus 4.7 drops manual extended thinking (`budget_tokens`) in favor of adaptive thinking exclusively. This is intentional — the model's internal reasoning calibration is now good enough that manual budget control is unnecessary and can actually degrade performance. If you need manual thinking control, use Opus 4.6 or Sonnet 4.6.

---

## When to Use Opus vs. Sonnet: A Decision Framework

```
Is the task one that Sonnet 4.6 handles well in your tests?
│
├─► YES → Use Sonnet 4.6 (save 40% on input, 40% on output)
│
└─► NO → Does the task involve any of the following?
    │
    ├─► Multi-step autonomous agent loops (>5 tool calls)
    ├─► Complex code generation across multiple files
    ├─► Nuanced visual reasoning (diagrams, charts, UI screenshots)
    ├─► Long-form analytical writing requiring deep consistency
    ├─► Tasks where a single wrong step cascades into failure
    │
    └─► YES to any → Use Opus 4.7
        NO to all → Try Sonnet 4.6 first, escalate if quality is insufficient
```

**The 80/20 rule:** Sonnet 4.6 clears the quality bar for ~80% of production tasks. Opus 4.7 is for the remaining 20% — and for products where the cost of failure is high enough that the 2.5× output price premium is justified.

---

## Adaptive Thinking on Opus 4.7

Adaptive thinking is Opus 4.7's only reasoning mode. The model autonomously decides how much thinking to invest based on prompt complexity.

### API Shape

```python
import anthropic

client = anthropic.Anthropic()

response = client.messages.create(
    model="claude-opus-4-7",
    max_tokens=16000,
    thinking={
        "type": "adaptive",
        "effort": "high"  # "low" | "medium" | "high"
    },
    messages=[
        {
            "role": "user",
            "content": "Design a distributed rate limiter that handles 100K req/s with sub-10ms latency."
        }
    ]
)

# Thinking is returned in the response
for block in response.content:
    if block.type == "thinking":
        print(f"Model thought for {block.duration_ms}ms")
    elif block.type == "text":
        print(block.text)
```

### Effort Parameter

| Effort | Behavior | When to Use |
|---|---|---|
| `low` | Minimal thinking — fast, cheap, less reasoning | Simple queries, formatting, known-pattern tasks |
| `medium` | Moderate thinking — balanced | Default. Most production workloads |
| `high` | Maximum thinking — deepest reasoning | Complex multi-step problems, novel architectures, difficult math |

> **Important:** On Opus 4.7, `budget_tokens` is **not supported**. If you pass `thinking: {type: "extended", budget_tokens: ...}`, the API will return an error. Use the `effort` parameter instead.

---

## Prompt Caching Savings for Opus

With a $5/M input cost, caching matters more for Opus than any other model:

| Scenario | Without Caching | With 5-min Cache | With 1-hour Cache |
|---|---|---|---|
| 100K-token system prompt, 1K user message | $0.50/request | $0.055/request (89% savings) | $0.03/request (94% savings) |
| Repeated tool definitions (20K tokens) | $0.10/request | $0.011/request | $0.006/request |

**Rule:** If your Opus requests share a system prompt or tool definitions, use prompt caching. It's not optional — it's the difference between a viable and non-viable unit economics model. See Chapter 17 for full implementation details.

---

## Opus 4.7 in the Product Stack

| Product Layer | Opus Role |
|---|---|
| **Customer-facing agent** | Handles complex escalations that Sonnet routes up |
| **Code generation** | Full-file and multi-file generation, refactoring, debugging |
| **Research & analysis** | Deep document analysis, synthesis over large corpora |
| **Vision** | Chart interpretation, UI analysis, diagram reasoning |
| **Agent orchestration** | Planner/ Orchestrator model in multi-agent systems |

---

## Workbook

### EXERCISE: Test Opus on Three Prompt Types

Run each prompt with `effort: "high"` and `effort: "low"`. Compare results.

| Prompt | Effort | Quality (1-5) | Thinking Duration | Notes |
|---|---|---|---|---|
| **Creative:** "Write a 300-word investor update for an AI startup that missed its Q1 target but landed a key partnership." | high | | | |
| | low | | | |
| **Analytical:** "Compare the total cost of ownership of running Claude on API vs. Bedrock vs. Vertex AI for 10M requests/month." | high | | | |
| | low | | | |
| **Coding:** "Implement a concurrent task scheduler in Rust that supports priorities, cancellation, and retry with exponential backoff." | high | | | |
| | low | | | |

**Goal:** Build intuition for when `effort: "high"` meaningfully improves output vs. when `effort: "low"` is sufficient.

---

### PLAN: Map Opus Use Cases for Your Product

| Feature | Current Model | Could Opus Improve It? | Justification | Cost Impact |
|---|---|---|---|---|
| | | Yes / No / Maybe | | |
| | | Yes / No / Maybe | | |
| | | Yes / No / Maybe | | |

**Test:** For each "Maybe," run 10 real inputs through both Sonnet and Opus. If Opus wins on ≥7/10, upgrade.

---

### DECISION: Opus vs. Sonnet for Each Feature

For every feature in your product, mark your decision:

| Feature | Model Choice | Effort Level | Caching? | Rationale |
|---|---|---|---|---|
| | Opus / Sonnet | low / med / high | Yes / No | |
| | Opus / Sonnet | low / med / high | Yes / No | |
| | Opus / Sonnet | low / med / high | Yes / No | |

**Budget check:** Calculate the total monthly Opus spend. If it exceeds 60% of your AI budget, re-evaluate which features truly need Opus.

---

### ACTION ITEM

- [ ] Run the three-prompt exercise with both effort levels
- [ ] Identify 1-2 features in your product that would benefit from Opus 4.7
- [ ] Set up prompt caching for any Opus endpoint that uses a shared system prompt
- [ ] Document your Opus vs. Sonnet decision for each feature in `my-workbook/ch02-opus-plan.md`
- [ ] If migrating from Opus 4.6, update `budget_tokens` calls to use `effort` parameter
