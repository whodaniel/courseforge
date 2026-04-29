# Chapter 18: Batch Processing

## Asynchronous Work at 50% Off

The Message Batches API processes requests asynchronously at half the standard price. If you can wait up to 24 hours for results, Batch is the most cost-effective way to use Claude at scale.

---

## 18.1 How Batch Works

```
1. Submit a batch of requests
2. Anthropic queues them for processing
3. Results available within 24 hours (often much sooner)
4. Retrieve results via API poll or webhook
```

No streaming. No real-time interaction. Just bulk processing at 50% off.

---

## 18.2 Pricing Comparison

| Method | Price vs. Standard | Use Case |
|--------|-------------------|----------|
| Standard API | 1.0× | Real-time responses |
| Streaming API | 1.0× | Real-time with low TTFB |
| Priority Tier | 1.0× (priority queue) | Lowest latency |
| **Batch API** | **0.5×** | Async, non-interactive |

**Example (Sonnet, $3/MTok input, $15/MTok output):**

| Method | 1K Requests (2K in + 1K out each) | Cost |
|--------|-----------------------------------|------|
| Standard | 1K × (2K × $3 + 1K × $15) / 1M | $21.00 |
| Batch | Same × 0.5 | **$10.50** |

At 100K requests, that's $2,100 vs. $1,050 — a $1,050/month saving.

---

## 18.3 The Message Batches API

### Submit a Batch

```python
batch = client.messages.batches.create(
    requests=[
        {
            "custom_id": "eval-001",
            "params": {
                "model": "claude-sonnet-4-20250514",
                "max_tokens": 1024,
                "messages": [
                    {"role": "user", "content": "Classify: 'The screen went blank'"}
                ]
            }
        },
        {
            "custom_id": "eval-002",
            "params": {
                "model": "claude-sonnet-4-20250514",
                "max_tokens": 1024,
                "messages": [
                    {"role": "user", "content": "Classify: 'Billing charge is wrong'"}
                ]
            }
        }
    ]
)

print(f"Batch ID: {batch.id}")
print(f"Status: {batch.processing_status}")
```

### Poll for Results

```python
batch = client.messages.batches.retrieve(batch.id)

if batch.processing_status == "completed":
    for result in client.messages.batches.results(batch.id):
        print(f"ID: {result.custom_id}")
        print(f"Result: {result.result}")
```

---

## 18.4 High-Output Batches (300K Tokens)

Standard output limit is 8,192 tokens. For long-form generation, enable the 300K output beta:

```python
batch = client.messages.batches.create(
    requests=[...],
    betas=["output-300k-2025-02-19"]
)
```

**Supported models for 300K output:**

| Model | Max Output (Standard) | Max Output (300K Beta) |
|-------|----------------------|----------------------|
| Opus 4.7 | 32K | 300K |
| Opus 4.6 | 32K | 300K |
| Sonnet 4.6 | 8K | 300K |

Use cases: full document generation, detailed reports, long-form translation, comprehensive code generation.

---

## 18.5 Batch Use Cases

| Use Case | Batch Size | Typical Turnaround | Savings vs. Standard |
|----------|-----------|-------------------|---------------------|
| Prompt evaluation | 100–10K | Minutes to hours | 50% |
| Text classification | 1K–100K | Hours | 50% |
| Translation (document batch) | 100–10K | Hours | 50% |
| Summarization at scale | 1K–50K | Hours | 50% |
| Data extraction | 1K–100K | Hours | 50% |
| Report generation | 10–1K | Hours | 50% |
| Red-teaming / safety eval | 1K–100K | Hours | 50% |

---

## 18.6 Best Practices

| Practice | Why |
|----------|-----|
| Set `custom_id` on every request | Match results to inputs |
| Use consistent model + params | Simpler result processing |
| Batch related tasks together | Easier to manage and debug |
| Don't mix urgent + non-urgent | Urgent requests belong in Standard/Priority |
| Set reasonable `max_tokens` | Unused output tokens are still billed |
| Use prompt caching in batch requests | Stack 90% cache savings on top of 50% batch savings |

### Combining Batch + Prompt Caching

```python
batch = client.messages.batches.create(
    requests=[
        {
            "custom_id": "req-001",
            "params": {
                "model": "claude-sonnet-4-20250514",
                "max_tokens": 1024,
                "system": [{
                    "type": "text",
                    "text": shared_system_prompt,
                    "cache_control": {"type": "ephemeral"}
                }],
                "messages": [{"role": "user", "content": "..."}]
            }
        }
        # ... more requests with same system prompt
    ]
)
# Result: 50% batch discount + ~90% cache discount on shared prefix
```

---

## 18.7 Decision Tree: Batch vs. Real-Time

```
Need results now?
├── Yes, user is waiting → Standard or Streaming API
├── No, results needed within 24h → Batch API (50% off)
│   ├── Output > 8K tokens? → Batch + output-300k beta
│   └── Shared prefix across requests? → Batch + Prompt Caching
└── Mixed urgency → Split: urgent → Standard, rest → Batch
```

---

## 18.8 Monitoring Batch Jobs

| Metric | How to Check |
|--------|-------------|
| Status | `client.messages.batches.retrieve(id).processing_status` |
| Progress | `request_counts` field (succeeded, errored, in_progress) |
| Results | `client.messages.batches.results(id)` iterator |
| Errors | Per-request `error` field in results |

Status values: `in_progress`, `completed`, `failed`, `expired`.

---

# Workbook

## EXERCISE

1. Submit a batch of 10 classification requests. Poll until completion. Verify each result matches its `custom_id`.
2. Submit a batch with the `output-300k` beta header. Request a long-form output (>8K tokens). Verify it completes.
3. Combine Batch + Prompt Caching: submit 20 requests with a shared cached system prompt. Compare cost to 20 individual Standard API calls.
4. Intentionally submit one request with invalid params. Verify the error appears in per-request results without failing the entire batch.

## PLAN

Map your workloads to processing methods:

| Task | Volume | Urgency | Method | Est. Monthly Savings |
|------|--------|---------|--------|---------------------|
| Ticket classification | 50K/month | < 1hr | Batch | ~$750 |
| User chat responses | 100K/month | Real-time | Streaming | $0 |
| Nightly report generation | 30/month | Next morning | Batch + 300K | ~$300 |
| Prompt evaluation runs | 10K/run | Hours | Batch + Caching | ~$1,200 |

## DECISION

Your team runs weekly prompt evaluations: 5,000 test cases per run, each with a 3K-token shared system prompt and ~500-token unique input. You need results by the next morning.

**Optimal configuration:**

| Setting | Value | Why |
|---------|-------|-----|
| API | Message Batches | 50% savings, results within 24h |
| Caching | Yes, on system prompt | 3K tokens × 5K requests = massive savings |
| Output beta | Not needed | Evaluation outputs are short |
| `custom_id` | `eval-{test_case_id}` | Match results to ground truth |
| Model | claude-sonnet-4-20250514 | Cost-effective for classification |

**Estimated cost per run**: ~$11.25 (vs. $22.50 standard) — 50% savings.

## CHECKLIST

- [ ] First batch submitted and results retrieved
- [ ] `custom_id` used on every request for result matching
- [ ] Batch + Prompt Caching tested together
- [ ] 300K output beta tested for long-form generation (if needed)
- [ ] Error handling verified (single bad request doesn't fail the batch)
- [ ] Cost comparison calculated: Batch vs. Standard for production volume
- [ ] Batch monitoring integrated into workflow (polling or webhook)
- [ ] At least one recurring workload migrated from Standard to Batch

## ACTION ITEM

**This week**: Identify your highest-volume, lowest-urgency API workload. Submit it as a Message Batch. Compare the cost and result quality to your current Standard API approach. If the 50% savings hold with acceptable latency, migrate that workload permanently to Batch.
