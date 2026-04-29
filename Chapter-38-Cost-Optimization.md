# Ch 38: Cost Optimization — Self-Hosted vs Cloud vs Hybrid

## Subtitle: Total Cost of Ownership — Making the Economics Work

---

### The Three Deployment Models

| Model | How It Works | Best For | Risk |
|---|---|---|---|
| **Self-hosted** | Own/rent GPU hardware, run vLLM | High volume, privacy needs | Upfront cost, maintenance |
| **Cloud inference** | Pay per token to API providers | Low volume, fast launch | Cost scales linearly |
| **Hybrid** | Self-host for baseline, cloud for peaks | Medium-high volume | Architecture complexity |

---

### Total Cost of Ownership: Self-Hosted GPU

| Cost Component | Monthly Cost | Notes |
|---|---|---|
| GPU rental (2×A100) | $2,400-4,800 | Lambda, RunPod, AWS |
| GPU purchase (2×A100) | $20,000-40,000 | Amortized over 36 months: $556-1,111/mo |
| Electricity + cooling | $200-600 | $0.10-0.30/kWh, depends on location |
| Engineering (MLOps) | $15,000-25,000 | 0.5-1 FTE for inference infra |
| Monitoring + observability | $500-2,000 | LangSmith, Grafana, etc. |
| Security + compliance | $1,000-5,000 | VPN, encryption, audit |
| **Total (rental)** | **$4,100-8,400/mo** | For 2×A100 serving 70B |
| **Total (purchase)** | **$17,256-28,711/mo** | Mostly engineering labor |

---

### Total Cost of Ownership: Cloud Inference API

| Volume | Together AI (Llama-70B) | OpenAI (GPT-4o) | Anthropic (Sonnet) |
|---|---|---|---|
| 10K req/day (500in/250out) | $173/mo | $413/mo | $1,238/mo |
| 50K req/day | $866/mo | $2,063/mo | $6,188/mo |
| 100K req/day | $1,733/mo | $4,125/mo | $12,375/mo |
| 500K req/day | $8,663/mo | $20,625/mo | $61,875/mo |
| 1M req/day | $17,325/mo | $41,250/mo | $123,750/mo |

---

### Decision Framework by Scale

```
Daily request volume?
├─ < 1K req/day → Cloud API (cheapest, zero ops)
├─ 1K-10K req/day → Cloud API or small self-hosted (8B model)
├─ 10K-50K req/day → Compare: self-hosted starts winning for 70B
│   ├── Using 8B model? → Cloud API still cheaper
│   └── Using 70B model? → Self-hosted (2×A100) breaks even
├─ 50K-500K req/day → Self-hosted for most models
│   └── Cloud only for burst capacity
└─ > 500K req/day → Self-hosted mandatory (cloud is too expensive)
    └── Add cloud for burst/overflow only
```

---

### GPU Rental Costs Comparison

| Provider | GPU | $/hour | $/month (24/7) | Notes |
|---|---|---|---|---|
| Lambda Labs | A100 (80GB) | $1.29 | ~$940 | Good availability |
| RunPod | A100 (80GB) | $1.64 | ~$1,195 | Community cloud |
| AWS (p4d) | A100 (80GB) | $3.21 | ~$2,340 | Enterprise SLA |
| GCP (a2) | A100 (40GB) | $2.93 | ~$2,136 | Spot: ~$0.88/hr |
| Azure | A100 (80GB) | $3.27 | ~$2,383 | Enterprise SLA |
| Lambda Labs | H100 (80GB) | $2.49 | ~$1,814 | Best performance |
| RunPod | H100 (80GB) | $2.89 | ~$2,105 | Community cloud |
| AWS (p5) | H100 (80GB) | $5.14 | ~$3,745 | Enterprise SLA |

---

### Prompt Caching Equivalent Strategies

Closed API providers offer prompt caching (automatic discounts on repeated prompt prefixes). With open models, implement your own:

| Strategy | Implementation | Savings |
|---|---|---|
| **Prefix caching** (vLLM) | `--enable-prefix-caching` | Repeated system prompts: 30-50% |
| **KV cache reuse** | Cache KV states for common prefixes | Same session: 40-60% |
| **Batch processing** | Group similar requests | Batch: 20-30% |
| **Model routing** | Route to smallest capable model | Simple tasks: 50-80% |
| **Quantization** | Use AWQ/FP8 instead of FP16 | All requests: 50-75% memory |

```bash
# Enable prefix caching in vLLM (automatic prompt caching)
vllm serve meta-llama/Llama-3.1-8B --enable-prefix-caching

# This caches KV states for common prefixes (system prompts)
# Subsequent requests with the same prefix skip prefill
```

---

### Model Routing to Minimize Cost

```python
class CostOptimizedRouter:
    def __init__(self):
        self.models = {
            "tiny": {"model": "gemma3:4b", "cost_per_1m": 0.0, "min_task": "simple"},
            "small": {"model": "llama3.1:8b", "cost_per_1m": 0.0, "min_task": "moderate"},
            "medium": {"model": "llama3.1:70b", "cost_per_1m": 0.88, "min_task": "complex"},
            "large": {"model": "gpt-4o", "cost_per_1m": 5.00, "min_task": "frontier"},
        }

    def route(self, task: str, complexity: str) -> str:
        for tier, config in self.models.items():
            if config["min_task"] == complexity:
                return config["model"]
        return self.models["small"]["model"]

    def estimate_monthly_cost(self, requests_per_day: int, complexity_dist: dict) -> float:
        cost = 0
        for complexity, percentage in complexity_dist.items():
            model = self.route("", complexity)
            daily_tokens = requests_per_day * 750 * (percentage / 100)
            monthly_cost = (daily_tokens / 1_000_000) * self.get_cost(model) * 30
            cost += monthly_cost
        return cost
```

| Task Distribution | Model Mix | Monthly Cost (100K req/day) |
|---|---|---|
| All to 70B cloud | 100% Llama-70B (Together) | $1,733 |
| Smart routing | 60% local 8B, 30% 70B cloud, 10% GPT-4o | $700 |
| Max optimization | 80% local 8B, 15% 70B cloud, 5% GPT-4o | $400 |

---

### Hybrid Architecture: Best of Both Worlds

```python
# Hybrid: self-hosted baseline + cloud burst
class HybridInference:
    def __init__(self):
        self.self_hosted = vLLMClient("http://my-gpu-server:8000/v1")
        self.cloud = TogetherClient(api_key=os.environ["TOGETHER_KEY"])

    def infer(self, request):
        try:
            if self.self_hosted.is_healthy() and self.self_hosted.queue_depth() < 100:
                return self.self_hosted.chat(request)
        except (ConnectionError, TimeoutError):
            pass
        
        return self.cloud.chat(request)  # Fallback to cloud

    def infer_batch(self, requests):
        simple = [r for r in requests if self.is_simple(r)]
        complex = [r for r in requests if not self.is_simple(r)]
        
        results = self.self_hosted.batch(simple)  # Cheaper for simple
        results += self.cloud.batch(complex)  # Cloud for complex
        return results
```

---

## Workbook

### EXERCISE
Calculate your total cost of ownership: 1) Estimate daily request volume, 2) Calculate monthly cost for self-hosted (2×A100 rental), 3) Calculate monthly cost for cloud API (Together, OpenAI), 4) Find your break-even point, 5) Design a hybrid architecture with model routing.

### PLAN
Optimize your inference costs: 1) Profile current usage (volume, task types, complexity), 2) Calculate TCO for each deployment model, 3) Choose the model with best cost/quality trade-off, 4) Implement model routing (80% small, 20% large), 5) Enable prefix caching on vLLM, 6) Set up burst-to-cloud for traffic spikes.

### DECISION
Under 10K req/day: Use cloud APIs (cheapest, zero ops). 10K-50K req/day: Self-host 8B model, cloud for 70B+. Over 50K req/day: Self-host with GPU rental, cloud for burst only. Always implement model routing — it saves 50-70% vs single-model deployment. Always enable prefix caching — it saves 30-50% on repeated system prompts.

### CHECKLIST
- [ ] Current request volume and task distribution profiled
- [ ] TCO calculated for self-hosted, cloud, and hybrid
- [ ] Break-even point identified
- [ ] Model routing implemented (small for easy, large for hard)
- [ ] Prefix caching enabled on vLLM
- [ ] Burst-to-cloud fallback configured

### ACTION ITEM
1. Calculate your monthly inference cost under 3 deployment models
2. Identify your break-even volume for self-hosting
3. Implement model routing: 8B for simple tasks, 70B for complex
4. Enable `--enable-prefix-caching` on your vLLM deployment
5. Set up cloud API fallback for traffic spikes
