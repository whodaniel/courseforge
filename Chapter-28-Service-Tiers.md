# Chapter 28: Service Tiers

## Subtitle: Priority, Standard, and Batch — Choosing the Right Tier for Your Workload

---

## 28.1 Overview

Anthropic offers three service tiers to match different workload requirements. Choosing the right tier—and combining tiers strategically—optimizes both cost and performance.

## 28.2 Tier Comparison

| Feature | Priority | Standard | Batch |
|---------|----------|----------|-------|
| Best for | Time-sensitive, predictable pricing | Everyday use, scaling | Async workloads |
| Latency | Lowest | Standard | Not applicable (async) |
| Availability | Highest | Standard | High (within batch window) |
| Pricing | Predictable, premium | Pay-per-token | 50% discount |
| Rate limits | Highest | Scale with usage | Highest (within batch quota) |
| Use case | Real-time, production | Piloting, general | Processing, generation |

## 28.3 Priority Tier

| Property | Detail |
|----------|--------|
| When to use | When time, availability, and predictable pricing matter most |
| Pricing | Premium rate for guaranteed capacity |
| Rate limits | Highest allocation |
| Latency | Lowest possible latency |
| Best fit | Production applications, customer-facing features |

## 28.4 Standard Tier

| Property | Detail |
|----------|--------|
| When to use | Default tier for piloting and scaling everyday use cases |
| Pricing | Standard pay-per-token |
| Rate limits | Scale with usage (increase over time) |
| Latency | Standard (varies by model and load) |
| Best fit | Development, internal tools, non-time-sensitive workloads |

## 28.5 Batch Tier

| Property | Detail |
|----------|--------|
| When to use | Asynchronous workloads that can tolerate delay |
| Pricing | 50% savings on input and output tokens |
| Processing time | Results within hours (not instant) |
| Rate limits | Highest within batch quota |
| Best fit | Bulk processing, overnight jobs, non-urgent generation |

### Batch API Workflow

```
Submit batch request
        │
        ▼
Queued for processing
        │
        ▼
Processed within batch window
        │
        ▼
Results available for retrieval
```

## 28.6 Decision Tree: Selecting a Service Tier

```
What are your latency requirements?
├── Real-time (sub-second response needed)
│   └── Priority tier
├── Near real-time (seconds acceptable)
│   ├── Production/SLA-bound? → Priority tier
│   └── Development/internal? → Standard tier
├── Minutes to hours acceptable
│   └── Batch tier (50% savings)
└── Mixed requirements?
    ├── Real-time requests → Priority or Standard
    └── Background processing → Batch
```

## 28.7 Cost Comparison Example

| Workload | Standard Cost | Priority Cost | Batch Cost |
|----------|--------------|---------------|------------|
| 1M input tokens (Sonnet) | $3.00 | Premium | $1.50 |
| 1M output tokens (Sonnet) | $15.00 | Premium | $7.50 |
| 10M input tokens (Haiku) | $10.00 | Premium | $5.00 |
| 10M output tokens (Haiku) | $50.00 | Premium | $25.00 |

## 28.8 Rate Limit Scaling

| Tier | Rate Limit Behavior |
|------|-------------------|
| Standard | Limits scale with usage—higher spend unlocks higher limits |
| Priority | Highest guaranteed limits from day one |
| Batch | Highest limits within batch processing quota |

## 28.9 Multi-Tier Strategy

| Pattern | Description | When to Use |
|---------|-------------|-------------|
| Tier per endpoint | Priority for user-facing, Batch for background | Most production systems |
| Tier per model | Priority for Opus, Standard for Sonnet/Haiku | When Opus handles critical paths |
| Tier per time | Batch for overnight, Standard for business hours | Workload varies by time |
| Full Priority | All requests on Priority tier | SLA-bound, zero-tolerance for latency |

## 28.10 Best Practices

| Practice | Detail |
|----------|--------|
| Start with Standard | Use Standard tier during development and piloting |
| Add Priority for production | Move critical paths to Priority before launch |
| Batch everything async | Identify all non-real-time workloads for Batch |
| Monitor rate limits | Track usage against limits to avoid throttling |
| Plan for spikes | Use Priority tier for predictable capacity during peaks |
| Review monthly | Reassess tier allocation as usage patterns evolve |

---

## Workbook

### EXERCISE
Categorize your current API requests into: (1) Real-time/critical, (2) Standard/everyday, (3) Async/batchable. Estimate the monthly cost for each category on its optimal tier.

### PLAN
Create a tier migration plan. Document: which endpoints move to which tier, when the migration happens, and the expected cost savings from moving batchable workloads to Batch tier.

### DECISION
Your application has 3 components: a real-time chatbot (200 req/min), an internal analysis tool (50 req/min), and a nightly report generator (10K requests). Which tier for each? Calculate total monthly cost.

### CHECKLIST
- [ ] Workloads categorized by latency sensitivity
- [ ] Optimal tier selected for each workload
- [ ] Rate limits verified for expected traffic
- [ ] Batch API configured for async workloads
- [ ] Cost projections calculated per tier
- [ ] Monitoring in place for rate limit utilization
