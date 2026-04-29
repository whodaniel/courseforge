# Chapter 40: Cost Optimization & Tier Selection Guide

## Making the Economics Work

The Google AI ecosystem spans free tools to enterprise platforms. This guide helps you pick the right tier for your stage and optimize costs at scale.

---

## Tier Selection by Stage

### Stage 1: Exploration (Cost: $0)
```
Tools:
  ✓ Gemini App (free tier)
  ✓ AI Studio (free tier)
  ✓ Gemini CLI (free quotas via Code Assist)

Best for:
  - Learning the models
  - Testing ideas
  - Personal projects
```

### Stage 2: Prototyping (Cost: $0-$50/month)
```
Tools:
  ✓ AI Studio (free + pay-as-you-go API)
  ✓ Gemini API (per-token pricing)
  ✓ Cloud Run (free tier: 2M requests/month)
  ✓ $300 Google Cloud free credits

Best for:
  - Building MVPs
  - User testing
  - Demo/pitch preparation
```

### Stage 3: Early Production (Cost: $100-$1,000/month)
```
Tools:
  ✓ Gemini API (pay-as-you-go)
  ✓ Cloud Run with GPU
  ✓ BigQuery (on-demand pricing)
  ✓ Firebase (free + spark plan)

Best for:
  - First 1,000 users
  - Validating product-market fit
  - Early revenue generation
```

### Stage 4: Scaling Production (Cost: $1,000-$10,000+/month)
```
Tools:
  ✓ Agent Platform (pay-as-you-go)
  ✓ Agent Runtime + Memory Bank
  ✓ Agent Gateway + Model Armor
  ✓ GKE (for training or high-scale inference)
  ✓ BigQuery (flat-rate for predictable costs)
  ✓ Committed use discounts

Best for:
  - 10,000+ users
  - Multi-agent systems
  - Enterprise customers
```

### Stage 5: Enterprise (Cost: Custom)
```
Tools:
  ✓ Gemini Enterprise (full suite)
  ✓ Dedicated GPU/TPU capacity
  ✓ VPC Service Controls
  ✓ CMEK encryption
  ✓ SLA guarantees
  ✓ Premium support

Best for:
  - Large organizations
  - Regulated industries
  - Global-scale deployments
```

---

## Cost Optimization Checklist

### Model Selection
- [ ] Using Flash instead of Pro where possible (10x cheaper)
- [ ] Fine-tuned Flash instead of generic Pro for narrow tasks
- [ ] Gemma 4 self-hosted for high-volume, narrow tasks
- [ ] Cascading architecture: Flash for 80%, Pro for 20%

### Infrastructure
- [ ] Cloud Run scale-to-zero for dev/staging
- [ ] Min instances = 1 (not more) for production
- [ ] L4 GPU for inference (not A100 or H100)
- [ ] Spot instances for training and batch jobs
- [ ] Committed use discounts for steady-state workloads

### Data Layer
- [ ] BigQuery on-demand for variable workloads
- [ ] BigQuery flat-rate for predictable high-volume
- [ ] Embedding generation in BigQuery (avoids API costs)
- [ ] Vector search in BigQuery/AlloyDB (close to data)

### Agent Operations
- [ ] Agent Evaluation at 10% sample rate (not 100%)
- [ ] Flash model for autorating (not Pro)
- [ ] Agent Simulation in dev only (not continuously in prod)
- [ ] Memory Bank with TTL (don't store stale memories forever)

---

## Quick Cost Calculator

### Simple API-Powered App
```
Users: 1,000/day
Requests per user: 10
Tokens per request: 2,000 input + 500 output
Model: Gemini 3.1 Flash

Daily cost ≈ 1,000 × 10 × (2,000 × $0.00001875 + 500 × $0.000075)
          ≈ 10,000 × ($0.0375 + $0.0375)
          ≈ $750/day

With Flash ≈ $750/day
With Pro ≈ ~$7,500/day (10x more)

Savings: Use Flash = save $6,750/day
```

### Agent System with Memory
```
Users: 10,000/day
Agent Runtime: ~$0.05/conversation
Memory Bank: ~$0.01/user/day
Agent Gateway: ~$0.001/request
Model Armor: ~$0.0005/request
Evaluation (10%): ~$0.10/evaluated conversation

Daily cost ≈ 10,000 × ($0.05 + $0.01 + $0.001×10 + $0.0005×10)
           + 1,000 × $0.10 (evaluation)
          ≈ 10,000 × $0.07 + $100
          ≈ $800/day

Monthly ≈ $24,000
With committed use discounts ≈ $15,000-$18,000
```

---

## Pro Tips

1. **Start free.** You can validate a LOT on the free tier before spending a dollar.

2. **Flash is your default.** Only upgrade to Pro when you've proven Flash is insufficient for your specific task.

3. **Self-hosting Gemma can be cheaper at scale.** If you're running millions of simple inferences, Gemma 4 on your own GPU can be dramatically cheaper per-token than the API.

4. **Monitor costs daily.** AI costs can spike unexpectedly. Set up billing alerts in Google Cloud Console.

5. **Use the pricing calculator before every architecture decision.** https://cloud.google.com/products/calculator

---
## Workbook: Budget & Cost Model

### PLAN: My AI Budget
```
Current stage: Exploration / Prototyping / Early Production / Scaling / Enterprise
Monthly budget for AI infrastructure: $________

Breakdown:
Model API costs: $________/month
Agent Runtime: $________/month
Cloud Run / GKE: $________/month
BigQuery: $________/month
Memory Bank: $________/month
Other: $________/month
Total: $________/month

Optimization strategies I'll implement:
1. ___________________________________
2. ___________________________________
3. ___________________________________

Expected savings from optimization: ____%
Optimized total: $________/month
```

### EXERCISE: Run the Pricing Calculator
Visit https://cloud.google.com/products/calculator and model your architecture:
```
Configuration modeled: _________________________________
Estimated monthly cost: $________
With committed use discounts: $________
With spot instances (where applicable): $________
My target monthly cost: $________
Gap to close: $________
Strategies to close gap: _______________________________
```

### ACTION ITEM
- [ ] Create `my-workbook/ch40-budget-plan.md` with your full cost model
- [ ] Set up billing alerts in Google Cloud Console
- [ ] Review this budget monthly
