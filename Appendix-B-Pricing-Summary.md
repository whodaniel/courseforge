# Appendix B: Pricing Summary

## Subtitle: Complete Pricing Reference for API, Subscriptions, and Features

---

## B.1 API Pricing (Per Million Tokens)

| Model | Input | Output | Cached Input | Batch Input | Batch Output |
|-------|-------|--------|-------------|------------|-------------|
| Haiku 4.5 | $1.00 | $5.00 | $0.10 | $0.50 | $2.50 |
| Sonnet 4.6 | $3.00 | $15.00 | $0.30 | $1.50 | $7.50 |
| Opus 4.7 | $5.00 | $25.00 | $0.50 | $2.50 | $12.50 |

## B.2 Prompt Caching Pricing

| Model | Cached Read (per M tokens) | Cache Write (per M tokens) |
|-------|--------------------------|---------------------------|
| Haiku 4.5 | $0.10 | $1.25 |
| Sonnet 4.6 | $0.30 | $3.75 |
| Opus 4.7 | $0.50 | $6.25 |

Cache write is 1.25x standard input price. Cache read is 90% discount from standard input.

## B.3 Batch Processing Pricing

| Model | Batch Input (per M) | Batch Output (per M) | Savings vs. Standard |
|-------|--------------------|---------------------|---------------------|
| Haiku 4.5 | $0.50 | $2.50 | 50% |
| Sonnet 4.6 | $1.50 | $7.50 | 50% |
| Opus 4.7 | $2.50 | $12.50 | 50% |

## B.4 US-Only Inference Pricing

| Model | Standard Input | US-Only Input | Standard Output | US-Only Output |
|-------|---------------|---------------|----------------|----------------|
| Haiku 4.5 | $1.00/M | $1.10/M | $5.00/M | $5.50/M |
| Sonnet 4.6 | $3.00/M | $3.30/M | $15.00/M | $16.50/M |
| Opus 4.7 | $5.00/M | $5.50/M | $25.00/M | $27.50/M |

All US-only pricing: 1.1x multiplier on input and output token rates.

## B.5 Feature Pricing

| Feature | Pricing | Notes |
|---------|---------|-------|
| Web search | $10 per 1,000 searches | Plus input/output token costs |
| Code execution | 50 hrs/day free, then $0.05/hr | Per organization |
| Files API | Included in API usage | Storage + retrieval via token costs |
| Citations | Included in output tokens | No additional fee |
| Managed agents (Cowork) | Included in subscription | Team/Enterprise plans |

## B.6 Subscription Plan Comparison

| Plan | Monthly Price | Key Features | API Access |
|------|-------------|-------------|-----------|
| Free | $0 | Basic usage, limited messages | No |
| Pro | $20 | Higher limits, priority access | Via claude.ai |
| Max | $100 | Maximum usage, early features | Via claude.ai |
| Team | $25/user | Collaboration, admin controls | Via claude.ai + API |
| Enterprise | Custom | Full compliance, SSO, audit | Full API access |

## B.7 Free Tier Limits

| Resource | Limit |
|----------|-------|
| Daily messages | Varies (dynamic) |
| Code execution | 50 hrs/day per org |
| Web search | Pay-per-use (no free tier) |
| API rate limits | Usage-based scaling |

## B.8 Cost Calculator: Common Workloads

| Workload | Model | Monthly Volume | Monthly Cost |
|----------|-------|---------------|-------------|
| Chatbot (1K users, 10 msg/day) | Sonnet | ~300M in + 150M out | ~$3,150 |
| Document processing (10K docs) | Sonnet | ~50M in + 10M out | ~$300 |
| Classification (100K items) | Haiku | ~10M in + 5M out | ~$35 |
| Research reports (1K reports) | Opus | ~20M in + 10M out | ~$350 |
| Batch enrichment (1M records) | Haiku (batch) | ~100M in + 50M out | ~$175 |

## B.9 Savings Quick Reference

| Optimization | Savings | Effort |
|-------------|---------|--------|
| Use Haiku instead of Opus | 80% | Route simple tasks |
| Prompt caching | Up to 90% on cached tokens | Add cache_control |
| Batch processing | 50% | Move async workloads |
| US-only inference | -10% (costs more) | Only for compliance needs |
| Token optimization | 10–30% | Shorter prompts |
| Model routing | 60–80% | Intelligent dispatch |

## B.10 Service Tier Pricing

| Tier | Cost Modifier | Best For | Latency |
|------|-------------|----------|---------|
| Priority | Premium | Production, real-time | Lowest |
| Standard | Base price | Development, general use | Standard |
| Batch | 50% discount | Async workloads | N/A (hours) |

## B.11 Partner Platform Pricing

| Platform | Model Pricing | Additional Costs | Procurement |
|----------|-------------|-----------------|-------------|
| Direct API | Standard (see B.1) | None | Anthropic directly |
| Amazon Bedrock | Same as standard | AWS data transfer | AWS Marketplace / EDP |
| Google Vertex AI | Same as standard | GCP data transfer | GCP Marketplace / CUD |
| Microsoft Foundry | Same as standard | Azure data transfer | Azure Marketplace / EA |

## B.12 Cost Estimation Worksheet

Fill in your projected volumes to estimate monthly cost:

| Parameter | Value | Calculation | Cost |
|-----------|-------|-------------|------|
| Model | _______ | — | — |
| Monthly input tokens (M) | _______ | × input price | $_______ |
| Monthly output tokens (M) | _______ | × output price | $_______ |
| Cached input tokens (M) | _______ | × cached read price | $_______ |
| Batch input tokens (M) | _______ | × batch input price | $_______ |
| Batch output tokens (M) | _______ | × batch output price | $_______ |
| Web searches (thousands) | _______ | × $10/K searches | $_______ |
| Code execution hrs (beyond free) | _______ | × $0.05/hr | $_______ |
| US-only multiplier | _______ | × 1.1 (if enabled) | +10% |
| **Estimated monthly total** | | | **$_______** |

---

## Workbook

### EXERCISE
Calculate your estimated monthly cost using the pricing tables above. Use your actual or projected token volumes. Compare: (1) All on Opus, (2) Optimal model routing, (3) Optimal routing + caching + batch.

### PLAN
Create a pricing decision guide for your team. Document: when to use each model, when to enable caching, when to use batch, and how to estimate costs for new features before building them.

### ACTION ITEM
Use the cost calculator to estimate 3 workloads you're considering. Present cost projections to stakeholders with optimization scenarios.
