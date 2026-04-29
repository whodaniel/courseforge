# Chapter 40: Cost Optimization

## Subtitle: Maximizing Value Across Models, Caching, Batch Processing, and Plans

---

## 40.1 Overview

Cost optimization in the Anthropic ecosystem involves strategic model selection, prompt caching, batch processing, plan selection, and token optimization. This chapter provides concrete strategies and calculations for minimizing spend while maximizing value.

## 40.2 Model Selection by Cost Tier

| Model | Input Price | Output Price | Best For |
|-------|------------|-------------|----------|
| Haiku 4.5 | $1/M tokens | $5/M tokens | Classification, extraction, simple Q&A |
| Sonnet 4.6 | $3/M tokens | $15/M tokens | General purpose, balanced cost/performance |
| Opus 4.7 | $5/M tokens | $25/M tokens | Complex reasoning, research, high-stakes |

### Cost Comparison: Same Task, Different Models

| Task (1K input, 500 output) | Haiku | Sonnet | Opus |
|------------------------------|-------|--------|------|
| Simple classification | $0.0035 | $0.0105 | $0.0175 |
| Document summarization | $0.0035 | $0.0105 | $0.0175 |
| Complex analysis | $0.0035 | $0.0105 | $0.0175 |

Haiku is **5x cheaper** than Opus for identical token volumes. The key: use the right model for the right task.

## 40.3 Prompt Caching Savings

| Cache Scenario | Without Caching | With Caching | Savings |
|---------------|----------------|-------------|---------|
| 10K system prompt, 100 requests | $0.30 input | $0.03 input | 90% |
| 5K tool definitions, 200 requests | $0.30 input | $0.03 input | 90% |
| 2K few-shot examples, 500 requests | $0.20 input | $0.02 input | 90% |

### When Caching Helps Most

| Pattern | Cache Benefit | Implementation |
|---------|-------------|----------------|
| Repeated system prompts | Very high | Add `cache_control` to system message |
| Stable tool definitions | Very high | Add `cache_control` to tools array |
| Few-shot examples | High | Cache the examples block |
| Long documents | High | Cache via Files API |
| Unique prompts | None | Don't cache one-off messages |

## 40.4 Batch Processing (50% Off)

| Workload | Standard Cost | Batch Cost | Savings |
|----------|-------------|-----------|---------|
| 1M input tokens (Sonnet) | $3.00 | $1.50 | 50% |
| 1M output tokens (Sonnet) | $15.00 | $7.50 | 50% |
| Daily batch job (10M input, 2M output, Sonnet) | $60.00 | $30.00 | $30/day |

### Batch-Eligible Workloads

| Workload | Batchable? | Rationale |
|----------|-----------|-----------|
| Nightly report generation | Yes | No real-time requirement |
| Bulk document processing | Yes | Can wait hours for results |
| Content moderation queue | Yes | Review next day sufficient |
| Real-time chat responses | No | Users expect instant replies |
| Live customer support | No | SLA requires immediate response |
| Data enrichment pipeline | Yes | Async processing acceptable |

## 40.5 Plan Selection: Subscription vs. API

| Plan | Monthly Cost | Best For | API Access |
|------|-------------|----------|-----------|
| Free | $0 | Personal exploration | Limited |
| Pro | $20/mo | Individual power users | Via claude.ai |
| Max | $100/mo | Heavy individual use | Via claude.ai |
| Team | $25/user/mo | Small teams collaborating | Via claude.ai + API |
| Enterprise | Custom | Organizations with compliance needs | Full API + admin controls |
| API | Pay-per-token | Production applications, programmatic use | Full API |

### Decision Tree: Plan Selection

```
How are you using Claude?
├── Personal use only
│   ├── Light usage → Free
│   ├── Regular usage → Pro ($20/mo)
│   └── Heavy usage → Max ($100/mo)
├── Team collaboration
│   └── Team plan ($25/user/mo)
├── Production application
│   └── API (pay-per-token)
├── Enterprise with compliance
│   └── Enterprise (custom pricing)
└── Both individual + production?
    ├── Subscription for individual work
    └── API for production workloads
```

## 40.6 Token Optimization Strategies

| Strategy | Savings | Effort |
|----------|---------|--------|
| Shorter system prompts | 10–30% | Low |
| Remove redundant instructions | 5–15% | Low |
| Use Haiku for simple tasks | 60–80% | Medium |
| Cache repeated content | Up to 90% | Medium |
| Batch async workloads | 50% | Medium |
| Compress conversation history | 20–40% | High |
| Summarize old turns | 30–50% | High |

## 40.7 Cost Optimization Decision Tree

```
Start: Review your API bill
│
├── High token volume?
│   ├── Using Opus for everything? → Route simple tasks to Haiku/Sonnet
│   └── No caching? → Add prompt caching for system prompts + tools
├── High request volume?
│   ├── Real-time required? → Standard or Priority tier
│   └── Async acceptable? → Move to Batch tier (50% savings)
├── Subscription overlap?
│   ├── Using API for personal tasks? → Consider Pro/Max subscription
│   └── Using subscription for production? → Move to API
└── Still too expensive?
    ├── Compress prompts → Remove redundancy
    ├── Summarize history → Reduce context length
    └── Optimize model routing → Haiku for 70%+ of requests
```

## 40.8 Monthly Cost Estimation Template

| Parameter | Haiku | Sonnet | Opus | Total |
|-----------|-------|--------|------|-------|
| Monthly input tokens (M) | ___ | ___ | ___ | ___ |
| Monthly output tokens (M) | ___ | ___ | ___ | ___ |
| Input cost | $___ | $___ | $___ | $___ |
| Output cost | $___ | $___ | $___ | $___ |
| Caching savings | -$___ | -$___ | -$___ | -$___ |
| Batch savings | -$___ | -$___ | -$___ | -$___ |
| **Net monthly cost** | **$___** | **$___** | **$___** | **$___** |

---

## Workbook

### EXERCISE
Analyze your current API usage. Calculate: (1) What percentage of requests could use Haiku instead of Sonnet/Opus, (2) How much you'd save with prompt caching on your top 3 system prompts, (3) Which workloads are batch-eligible.

### PLAN
Create a cost optimization roadmap. Week 1: Implement model routing. Week 2: Add prompt caching. Week 3: Move batch-eligible workloads. Week 4: Optimize token usage. Track savings weekly.

### DECISION
Your API bill is $10K/month. Analysis shows: 60% of requests are simple (using Sonnet), no caching, and 30% of workloads are batch-eligible. What's your potential monthly savings with full optimization?

### ACTION ITEM
Implement one cost optimization this week. Start with the highest-impact, lowest-effort item: add prompt caching to your system prompt. Measure the before/after cost difference.

### CHECKLIST
- [ ] Current API costs analyzed by model
- [ ] Model routing strategy defined (Haiku/Sonnet/Opus)
- [ ] Prompt caching implemented for system prompts and tools
- [ ] Batch-eligible workloads identified and migrated
- [ ] Plan selection reviewed (subscription vs. API)
- [ ] Monthly cost tracking dashboard configured
