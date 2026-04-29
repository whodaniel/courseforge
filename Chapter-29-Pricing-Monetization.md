# Ch 29: Pricing & Monetization

## Subtitle: Making Money with Open Source AI — Business Models and Pricing Design

---

### Business Models

| Model | Revenue Source | Margin | Examples | Best For |
|---|---|---|---|---|
| **API-as-a-Service** | Per-token or per-request pricing | 60-80% | Together AI, Fireworks, Groq | Horizontal inference |
| **Fine-tuning-as-a-Service** | Charge for training + serving | 50-70% | Together AI, Unsloth Cloud | Vertical customization |
| **On-Premise License** | Annual license fee | 80-90% | SambaNova, enterprise AI | Data-sensitive orgs |
| **Hybrid** | Cloud API + on-prem option | 65-85% | Most enterprise AI | Mixed requirements |
| **Open Core** | Free core + paid enterprise features | 70-85% | Chroma, Qdrant | Developer tools |
| **Managed Service** | Fully managed deployment | 60-75% | HF Inference Endpoints | Hands-off customers |

---

### Cost Structures

| Cost Category | Self-Hosted | Cloud Inference | Hybrid |
|---|---|---|---|
| GPU hardware | $2-8K/GPU (purchase) or $0.50-3.00/hr (rental) | Included in per-token cost | Mix |
| Electricity/cooling | $0.10-0.30/GPU/hr | Included | Self-hosted portion |
| Engineering time | High (MLOps, infra) | Low (API integration) | Medium |
| Scaling | Manual or Kubernetes | Automatic | Hybrid |
| Maintenance | Security patches, upgrades | Handled by provider | Self-hosted portion |
| Total hourly cost (1×A100) | $1.50-4.00/hr | $2.00-5.00/hr equivalent | Variable |

---

### Usage-Based Pricing Design

| Model | Pricing Structure | Typical Rate | When to Use |
|---|---|---|---|
| Per-token | $X per 1M tokens (input/output) | $0.10-2.00/1M tokens | Standard API |
| Per-request | $X per API call | $0.001-0.10/call | Fixed-size outputs |
| Per-second | $X per second of compute | $0.001-0.01/sec | Variable-length processing |
| Tiered | Price decreases at volume | Volume discounts at thresholds | Enterprise customers |
| Flat rate | $X/month for unlimited | $99-999/month | Predictable usage |

```python
# Pricing calculation example
class PricingCalculator:
    def __init__(self, input_price_per_m: float, output_price_per_m: float):
        self.input_price = input_price_per_m
        self.output_price = output_price_per_m

    def calculate_monthly_cost(self, daily_requests: int,
                                avg_input_tokens: int = 500,
                                avg_output_tokens: int = 250) -> float:
        monthly_requests = daily_requests * 30
        input_cost = (daily_requests * avg_input_tokens * self.input_price / 1_000_000) * 30
        output_cost = (daily_requests * avg_output_tokens * self.output_price / 1_000_000) * 30
        return input_cost + output_cost
```

---

### Pricing Comparison: Your Service vs Competition

| Your Cost Element | Self-Hosted (Llama 70B) | Cloud API (OpenAI GPT-4o) |
|---|---|---|
| 1M input tokens | $0.88 (Together) or $0.10 (self-hosted) | $2.50 |
| 1M output tokens | $0.88 (Together) or $0.10 (self-hosted) | $10.00 |
| 1000 requests/day (avg 500in/250out) | $26/mo (self-hosted) or $173/mo (Together) | $413/mo |
| 10,000 requests/day | $52/mo (self-hosted) or $1,733/mo (Together) | $4,125/mo |
| 100,000 requests/day | $260/mo (2×A100) or $17,330/mo (Together) | $41,250/mo |

**Key insight**: Self-hosting wins at scale. Cloud APIs win at low volume. The crossover is typically around 10K-50K requests/day depending on model size.

---

### Freemium Strategies

| Tier | Price | Features | Conversion Goal |
|---|---|---|---|
| Free | $0 | 100 requests/day, rate-limited, community support | User acquisition |
| Developer | $29/mo | 10K requests/day, faster inference, email support | Individual developers |
| Professional | $199/mo | 100K requests/day, priority inference, Slack support | Small teams |
| Enterprise | Custom | Unlimited, on-prem option, SSO, SLA, dedicated support | Large organizations |

| Free Tier Limit | Effect | Best For |
|---|---|---|
| Requests/day | Easy to understand | Most products |
| Tokens/month | Directly tied to cost | API services |
| Model access | Tier by model size/quality | Multi-model platforms |
| Features | Gate advanced features | Developer tools |

---

### Enterprise Licensing

| Term | Typical Range | Notes |
|---|---|---|
| Annual contract | $50K-500K+ | Based on volume and SLA |
| License model | Per-seat, per-token, or flat annual | Per-seat common for SaaS |
| SLA guarantee | 99.5-99.99% uptime | Higher SLA = higher price |
| Support level | Dedicated CSM, 24/7 on-call | Premium pricing justified |
| On-prem surcharge | 2-5x cloud price | Covers deployment overhead |
| Data processing agreement | Required | GDPR/CCPA compliance |

---

## Workbook

### EXERCISE
Design a pricing model for your AI product: 1) Calculate your cost per 1M tokens (include GPU/hosting + engineering overhead), 2) Set pricing at 3-5x cost for target margin, 3) Design a 4-tier freemium structure, 4) Model revenue at 100, 1K, 10K, and 100K daily requests.

### PLAN
Build your monetization strategy: 1) Calculate unit economics (cost per request/token), 2) Choose business model based on your market, 3) Set pricing with 3-5x markup, 4) Design free tier for user acquisition, 5) Create enterprise package, 6) Plan pricing experiments.

### DECISION
For API products: Usage-based pricing (per 1M tokens) with a free tier for adoption. For enterprise: Annual license + per-token overage. For developer tools: Open core with paid enterprise features. Always price at 3-5x your cost. Self-hosting gives you the margin to compete with closed API pricing.

### CHECKLIST
- [ ] Unit economics calculated (cost per request/token)
- [ ] Business model selected based on target market
- [ ] Pricing tiers designed (free, dev, pro, enterprise)
- [ ] Revenue modeled at multiple scale points
- [ ] Competitor pricing analyzed
- [ ] Enterprise licensing terms drafted

### ACTION ITEM
1. Calculate your cost per 1M tokens (including all overhead)
2. Set pricing at 3-5x cost and model monthly revenue at 4 volume levels
3. Design your free tier: what to give away vs what to gate
4. Create a pricing page with clear value per tier
5. Plan A/B test for pricing after launch
