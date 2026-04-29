# Ch 37: Recipe — Migrating from Closed to Open Models

## Subtitle: Step-by-Step Migration Plan — From GPT/Claude to Open Models

---

### Why Migrate

| Reason | Impact | Timeline |
|---|---|---|
| Cost reduction | 5-10x cheaper at scale | Immediate savings |
| Data privacy | Data stays in your infrastructure | Compliance requirement |
| Vendor independence | No lock-in, price control | Strategic advantage |
| Customization | Fine-tune for your domain | Quality improvement |
| Rate limit removal | Self-hosted = no limits | Scaling enabler |

---

### Migration Framework

```
Phase 1: Evaluate (Week 1-2)
    → Benchmark open alternatives on your tasks
Phase 2: Hybrid (Week 3-4)
    → Route easy tasks to open, hard to closed
Phase 3: Expand (Week 5-8)
    → Move more tasks to open as quality allows
Phase 4: Full Migration (Week 9-12)
    → Open models for 95%+ of tasks
```

---

### Step 1: Evaluate Open Alternatives

| Closed Model | Open Alternative | Quality Gap | Cost Savings |
|---|---|---|---|
| GPT-4o | Llama-3.3-70B | 5-15% on hard tasks | 5-10x |
| GPT-4o-mini | Llama-3.1-8B | 10-20% on hard tasks | 10-50x |
| Claude Sonnet | Llama-3.3-70B | 5-15% on hard tasks | 5-10x |
| Claude Haiku | Gemma-3-4B | 10-20% on hard tasks | 20-50x |
| text-embedding-3-large | BGE-M3 / nomic-embed-text | 5-10% | 10-20x |
| text-embedding-3-small | mxbai-embed-large | 5-15% | 10-20x |

```python
# Benchmark script: compare closed vs open on your tasks
import json

test_cases = [
    {"input": "Summarize this document...", "category": "summarization"},
    {"input": "Analyze the risks in...", "category": "analysis"},
    {"input": "Generate code to...", "category": "code"},
    {"input": "Classify this as...", "category": "classification"},
]

results = {"closed": [], "open": []}

for case in test_cases:
    closed_output = closed_model.invoke(case["input"])
    open_output = open_model.invoke(case["input"])
    
    score = human_evaluator.score(closed_output, open_output, case)
    results["closed"].append(score.closed_score)
    results["open"].append(score.open_score)

print(f"Closed avg: {sum(results['closed'])/len(results['closed']):.2f}")
print(f"Open avg: {sum(results['open'])/len(results['open']):.2f}")
```

---

### Step 2: A/B Testing Closed vs Open

```python
import random

class ABRouter:
    def __init__(self, open_client, closed_client, open_percentage=0.2):
        self.open_client = open_client
        self.closed_client = closed_client
        self.open_percentage = open_percentage

    def route(self, request):
        use_open = random.random() < self.open_percentage
        if use_open:
            model = self.open_client
            variant = "open"
        else:
            model = self.closed_client
            variant = "closed"
        
        response = model.chat.completions.create(
            model=request.model,
            messages=request.messages
        )
        
        log_ab_test(
            variant=variant,
            request_id=request.id,
            quality_score=None,  # Collected from user feedback
            latency_ms=response.latency_ms,
            cost=response.cost
        )
        return response
```

| A/B Metric | How to Measure | Success Criteria |
|---|---|---|
| Quality | User thumbs up/down | Open ≥ 90% of closed |
| Latency | Time to first token | Open ≤ 1.5x closed |
| Cost | Tokens × price | Open < 50% of closed |
| Error rate | Failed requests | Open ≤ closed |
| User preference | Blind comparison | Open ≥ 40% preference |

---

### Step 3: Handle Quality Gaps

| Gap Type | Strategy | Implementation |
|---|---|---|
| Minor (5-10%) | Prompt engineering | Better system prompts, few-shot examples |
| Moderate (10-20%) | Fine-tuning | LoRA on domain data (Ch 20) |
| Significant (20-30%) | RAG augmentation | Add retrieval for grounding (Ch 19) |
| Severe (>30%) | Keep closed for this task | Hybrid routing, revisit quarterly |

```python
# Quality gap mitigation
class QualityGapHandler:
    def improve_output(self, open_output: str, task_type: str) -> str:
        if task_type == "reasoning":
            return self.add_chain_of_thought(open_output)
        elif task_type == "factual":
            return self.add_rag_grounding(open_output)
        elif task_type == "code":
            return self.add_test_execution(open_output)
        return open_output
```

---

### Step 4: Hybrid Approach

```python
class HybridRouter:
    def __init__(self, open_model, closed_model):
        self.open = open_model
        self.closed = closed_model
        self.complex_keywords = ["analyze", "reason", "evaluate",
                                  "compare", "decide", "synthesize"]

    def route(self, prompt: str):
        if self.is_complex(prompt):
            return self.closed, "closed"
        return self.open, "open"

    def is_complex(self, prompt: str) -> bool:
        prompt_lower = prompt.lower()
        complexity_signals = sum(1 for kw in self.complex_keywords
                                if kw in prompt_lower)
        return complexity_signals >= 2 or len(prompt) > 2000

    def handle_with_fallback(self, prompt: str):
        model, variant = self.route(prompt)
        try:
            result = model.invoke(prompt)
            log_result(variant, success=True)
            return result
        except Exception:
            if variant == "open":
                result = self.closed.invoke(prompt)
                log_result("closed_fallback", success=True)
                return result
            raise
```

---

### Migration Timeline

| Week | Action | Open % | Closed % |
|---|---|---|---|
| 1-2 | Benchmark open models on domain tasks | 0% | 100% |
| 3-4 | A/B test: route 20% traffic to open | 20% | 80% |
| 5-6 | Analyze A/B results, fix quality gaps | 20% | 80% |
| 7-8 | Increase to 50% if quality acceptable | 50% | 50% |
| 9-10 | Increase to 80% with hybrid routing | 80% | 20% |
| 11-12 | 95%+ on open, closed only for edge cases | 95%+ | <5% |

---

## Workbook

### EXERCISE
Run a migration pilot: 1) Select 20 representative tasks from your product, 2) Run them through both your current closed model and an open alternative, 3) Score quality blind (don't know which is which), 4) Calculate cost savings, 5) Decide which tasks can migrate now vs later.

### PLAN
Plan your migration: 1) Inventory all model usage in your product, 2) Categorize by task type and complexity, 3) Benchmark open alternatives for each category, 4) Set up A/B testing with 20% open traffic, 5) Measure quality, cost, and latency for 2 weeks, 6) Increase open percentage based on results.

### DECISION
Start with the easiest tasks: classification, summarization, formatting — open models match closed quality here. Keep closed models for complex reasoning until the quality gap closes. Use hybrid routing during migration. Expect to save 60-80% on inference costs with 95%+ migration to open models within 8-12 weeks.

### CHECKLIST
- [ ] All model usage inventoried and categorized
- [ ] Open alternatives benchmarked on domain tasks
- [ ] Quality gap assessed per task category
- [ ] A/B testing framework implemented
- [ ] Migration timeline set with weekly checkpoints
- [ ] Fallback to closed model configured for quality issues

### ACTION ITEM
1. Select 20 representative tasks and benchmark open vs closed
2. Score outputs blind — record quality gaps per category
3. Implement A/B routing with 20% open traffic
4. Monitor quality, cost, and latency for 2 weeks
5. Create a migration timeline based on your results
