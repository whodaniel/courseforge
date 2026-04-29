# Chapter 4: Claude Haiku 4.5 — The Speed Runner

Claude Haiku 4.5 is the fastest, most cost-efficient model in the Claude lineup. It delivers near-frontier intelligence at a fraction of the cost — $1/M input and $5/M output. For high-volume, latency-sensitive, or budget-constrained workloads, Haiku is the answer.

---

## Specifications

| Attribute | Value |
|---|---|
| **API ID** | `claude-haiku-4-5` |
| **Context Window** | 200,000 tokens (input) |
| **Max Output** | 64,000 tokens |
| **Pricing** | $1/M input, $5/M output |
| **Knowledge Cutoff** | January 2026 |
| **Thinking Support** | Extended thinking only (manual `budget_tokens`) |
| **Adaptive Thinking** | **Not supported** |
| **Prompt Caching** | Yes (5-min and 1-hour TTL) |
| **Batch Processing** | Yes (50% savings → effective $0.50/$2.50) |
| **Tool Use** | Client + Server tools |
| **Vision** | Yes |
| **Structured Outputs** | Yes (strict tool use) |

---

## Positioning: Fast, Cheap, and Surprisingly Smart

Haiku's intelligence-to-cost ratio is extraordinary. It's not "dumb Sonnet" — it's a different tool for a different job:

| Dimension | Sonnet 4.6 | **Haiku 4.5** | Ratio |
|---|---|---|---|
| **Input cost** | $3/M | $1/M | Haiku is 3× cheaper |
| **Output cost** | $15/M | $5/M | Haiku is 3× cheaper |
| **Speed (TTFT)** | Fast | **Fastest** | Haiku ~2× faster |
| **Context window** | 1M | 200K | Sonnet is 5× larger |
| **Thinking modes** | Adaptive + Extended | Extended only | Sonnet is more flexible |
| **Reasoning depth** | Deeper | Good for structured tasks | Sonnet for novel problems |

**The critical difference:** Haiku does not support adaptive thinking. It supports extended thinking with manual `budget_tokens` only. If you want the model to auto-calibrate reasoning, you need Sonnet or Opus.

---

## Primary Use Cases

Haiku excels at tasks where the structure is known and the volume is high:

### Classification
```python
response = client.messages.create(
    model="claude-haiku-4-5",
    max_tokens=100,
    tools=[{
        "name": "classify_intent",
        "description": "Classify the user's intent",
        "input_schema": {
            "type": "object",
            "properties": {
                "intent": {
                    "type": "string",
                    "enum": ["billing", "technical_support", "sales", "complaint", "other"]
                },
                "confidence": {"type": "number"},
                "language": {"type": "string"}
            },
            "required": ["intent", "confidence"]
        }
    }],
    tool_choice={"name": "classify_intent"},
    messages=[{"role": "user", "content": "I was charged twice for last month's subscription"}]
)

for block in response.content:
    if block.type == "tool_use" and block.name == "classify_intent":
        print(f"Intent: {block.input['intent']} (confidence: {block.input['confidence']})")
```

### Extraction
```python
response = client.messages.create(
    model="claude-haiku-4-5",
    max_tokens=2048,
    tools=[{
        "name": "extract_entities",
        "description": "Extract named entities from text",
        "input_schema": {
            "type": "object",
            "properties": {
                "people": {"type": "array", "items": {"type": "string"}},
                "organizations": {"type": "array", "items": {"type": "string"}},
                "dates": {"type": "array", "items": {"type": "string"}},
                "amounts": {"type": "array", "items": {"type": "string"}}
            },
            "required": ["people", "organizations", "dates", "amounts"]
        }
    }],
    tool_choice={"name": "extract_entities"},
    messages=[{"role": "user", "content": "On March 15, Acme Corp CEO Jane Smith announced a $2.3B acquisition of Beta Labs."}]
)
```

### Routing & Summarization
- **Routing:** Classify incoming requests → route to the right handler/model
- **Summarization:** Condense long documents, meeting transcripts, support tickets
- **Transformation:** Format conversion, data normalization, translation

---

## Cost Comparison: Haiku vs. Sonnet for High-Volume Tasks

| Task | Volume | Avg Tokens/Request | Sonnet Monthly Cost | Haiku Monthly Cost | Savings |
|---|---|---|---|---|---|
| Intent classification | 1M req/mo | 500 in + 50 out | $1,575 | $525 | $1,050 (67%) |
| Entity extraction | 500K req/mo | 2K in + 200 out | $1,800 | $600 | $1,200 (67%) |
| Document summarization | 100K req/mo | 10K in + 500 out | $825 | $275 | $550 (67%) |
| Content moderation | 5M req/mo | 300 in + 20 out | $4,800 | $1,600 | $3,200 (67%) |

**The math:** For structured-output tasks where Haiku's quality is sufficient, you save ~67% compared to Sonnet. With batch processing, Haiku drops to $0.50/$2.50 — an additional 50% savings.

---

## When Haiku Is (and Isn't) Sufficient

| Task Type | Haiku Sufficient? | Notes |
|---|---|---|
| Intent classification | ✅ Yes | Structured output, known categories |
| Named entity extraction | ✅ Yes | Well-defined schema |
| Content summarization | ✅ Yes | Even long documents within 200K |
| Translation | ✅ Yes | High quality for major languages |
| Content moderation | ✅ Yes | Binary/classification decisions |
| Simple Q&A | ✅ Yes | Factual, single-turn queries |
| Complex reasoning | ❌ No | Use Sonnet or Opus |
| Multi-step agent loops | ❌ No | Use Sonnet or Opus |
| Creative writing | ⚠️ Maybe | Good for drafts; Opus for final polish |
| Code generation | ⚠️ Maybe | Simple functions yes; complex systems no |

---

## Batch Classification with Haiku

```python
import anthropic
import asyncio

client = anthropic.Anthropic()

categories = ["billing", "technical_support", "sales", "complaint", "other"]

async def classify_batch(texts: list[str]) -> list[dict]:
    results = []
    for text in texts:
        response = client.messages.create(
            model="claude-haiku-4-5",
            max_tokens=50,
            system=f"Classify the following message into one of: {', '.join(categories)}. Respond with only the category name.",
            messages=[{"role": "user", "content": text}]
        )
        results.append({
            "text": text[:50],
            "category": response.content[0].text.strip()
        })
    return results

# For maximum savings, use batch API instead:
# client.messages.batches.create() — see Ch.18
```

---

## Workbook

### EXERCISE: Haiku Bulk Processing Test

Create a CSV with 20 short support messages. Process them with Haiku for classification.

| Metric | Value |
|---|---|
| Total messages | 20 |
| Total input tokens | |
| Total output tokens | |
| Total cost (at $1/$5) | |
| Total cost if Sonnet ($3/$15) | |
| Accuracy (manually verify) | ___/20 |
| Savings vs. Sonnet | |

**Goal:** Validate that Haiku's quality is sufficient for your classification task before committing to it in production.

---

### DECISION: When Is Haiku Sufficient?

For each pipeline in your product, answer:

| Pipeline | Task Type | Volume | Is Haiku Sufficient? | Model Choice | Estimated Monthly Savings vs. Sonnet |
|---|---|---|---|---|---|
| | | | Yes / No / Test First | | |
| | | | Yes / No / Test First | | |
| | | | Yes / No / Test First | | |

**Decision rule:** If accuracy on 50 real samples is ≥95% of Sonnet's accuracy, use Haiku. Otherwise, use Sonnet.

---

### PLAN: Haiku Cost Savings Estimate

| Current Pipeline | Current Model | Monthly Cost | Haiku Monthly Cost | Net Savings | Action |
|---|---|---|---|---|---|
| | | $ | $ | $ | Migrate / Test / Keep current |
| | | $ | $ | $ | Migrate / Test / Keep current |
| | | $ | $ | $ | Migrate / Test / Keep current |
| **Total** | | **$** | **$** | **$** | |

**Don't forget batch processing:** Add another 50% savings for any pipeline that can tolerate async (5-24 hour turnaround).

---

### ACTION ITEM

- [ ] Run the 20-message classification exercise with Haiku
- [ ] Compare accuracy against Sonnet on the same 20 messages
- [ ] Identify all high-volume pipelines in your product that could use Haiku
- [ ] Calculate projected monthly savings from Haiku migration
- [ ] Create a migration plan for at least one pipeline → `my-workbook/ch04-haiku-migration.md`
- [ ] Test Haiku with extended thinking (`budget_tokens: 2000`) to see if reasoning improves accuracy for edge cases
