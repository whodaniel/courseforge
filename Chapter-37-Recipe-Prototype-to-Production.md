# Chapter 37: Recipe — Prototype → Production

## Subtitle: Hardening Your Agent System for Real-World Traffic

---

## 37.1 Overview

Moving from prototype to production requires systematic improvements across model selection, tool integration, memory, caching, evaluation, and monitoring. This recipe provides the roadmap.

## 37.2 Production Readiness Checklist

| Dimension | Prototype | Production |
|-----------|-----------|-----------|
| Model | Whatever worked in demo | Intentionally selected for cost/performance |
| Tool use | Basic, no error handling | Robust with retries, fallbacks, validation |
| Memory | In-context only | Persistent storage, conversation history |
| Caching | None | Prompt caching for cost reduction |
| Evaluation | Manual testing | Automated evals + regression tests |
| Service tier | Standard | Priority for critical paths, Batch for async |
| Monitoring | Console logs | OpenTelemetry, alerts, dashboards |
| Error handling | Crashes | Graceful degradation, retry logic |

## 37.3 Model Selection

| Use Case | Recommended Model | Rationale |
|----------|------------------|-----------|
| Real-time chat, simple Q&A | Haiku 4.5 | Speed + lowest cost |
| General purpose, balanced | Sonnet 4.6 | Best cost/performance ratio |
| Complex reasoning, research | Opus 4.7 | Highest capability |
| Mixed workloads | Route by complexity | Haiku for simple, Opus for complex |

### Model Routing Decision Tree

```
Incoming request complexity?
├── Simple (classification, extraction)
│   └── Route to Haiku ($1/$5 per M tokens)
├── Medium (summarization, standard generation)
│   └── Route to Sonnet ($3/$15 per M tokens)
├── Complex (multi-step reasoning, research)
│   └── Route to Opus ($5/$25 per M tokens)
└── Unknown
    └── Default to Sonnet, escalate if needed
```

## 37.4 Add Tool Use

| Improvement | Implementation |
|-------------|---------------|
| Schema validation | Validate all tool inputs against JSON schema |
| Error handling | Try/catch with retry logic for transient failures |
| Timeout configuration | Set per-tool timeouts to prevent hanging |
| Permission scoping | Each tool has minimum required permissions |
| Tool selection | Explicit tool_choice when only one tool is needed |

## 37.5 Add Memory

| Memory Layer | Implementation | Persistence |
|-------------|---------------|-------------|
| Conversation context | Message history in API calls | Session-scoped |
| User preferences | External store (DB, Redis) | Cross-session |
| Organizational knowledge | Files API + vector search | Permanent |

## 37.6 Add Prompt Caching

| Strategy | Savings | When to Use |
|----------|---------|-------------|
| Cache system prompt | Up to 90% on system tokens | Every production deployment |
| Cache few-shot examples | Up to 90% on example tokens | Consistent prompt patterns |
| Cache tool definitions | Up to 90% on tool tokens | Stable tool schemas |

### Caching Implementation

```python
# Mark cacheable content with cache_control
message = client.messages.create(
    model="claude-sonnet-4-6",
    system=[{
        "type": "text",
        "text": system_prompt,  # Large, reusable
        "cache_control": {"type": "ephemeral"}
    }],
    messages=[...],
    tools=[{
        "name": "my_tool",
        # ... tool definition ...
        "cache_control": {"type": "ephemeral"}
    }]
)
```

## 37.7 Evaluation in Console

| Step | Action |
|------|--------|
| 1 | Create evaluation dataset (see Chapter 27) |
| 2 | Define success metrics and thresholds |
| 3 | Run automated evaluations in Claude Console |
| 4 | Identify failure patterns |
| 5 | Iterate on prompts and tool definitions |
| 6 | Run regression tests before each deployment |

## 37.8 Service Tier Selection

| Workload Type | Recommended Tier | Rationale |
|---------------|-----------------|-----------|
| User-facing API | Priority | Lowest latency, guaranteed capacity |
| Internal tools | Standard | Cost-effective for non-critical workloads |
| Batch processing | Batch | 50% savings for async work |
| Mixed | Multi-tier | Route each request to appropriate tier |

## 37.9 Monitoring and Observability

| Signal | What to Monitor | Alert Threshold |
|--------|----------------|-----------------|
| Latency | p50, p95, p99 response times | p95 > 5s |
| Error rate | 4xx and 5xx response percentages | > 1% |
| Token usage | Input/output tokens per request | > 2x baseline |
| Cost | Daily spend | > 110% of forecast |
| Tool success | Tool call success rate | < 95% |
| Cache hit rate | Prompt caching effectiveness | < 50% |

---

## Workbook

### EXERCISE
Audit your prototype against the Production Readiness Checklist. For each dimension, rate: Not Started, In Progress, or Complete. Identify the 3 biggest gaps and plan how to address them.

### PLAN
Create a production migration timeline. Week 1: Model selection + tool hardening. Week 2: Memory + caching. Week 3: Evaluation + monitoring. Week 4: Service tier configuration + load testing.

### DECISION
Your prototype uses Opus 4.7 for everything. Analysis shows 70% of requests are simple lookups. Should you: (A) Keep Opus for consistency, (B) Route simple requests to Haiku, (C) Route simple to Sonnet as a middle ground? Calculate monthly savings for each.

### CHECKLIST
- [ ] Model selection finalized per workload type
- [ ] Tool use hardened with error handling and validation
- [ ] Memory strategy implemented (session + persistent)
- [ ] Prompt caching configured for system prompts and tools
- [ ] Evaluation dataset created and automated tests passing
- [ ] Service tier selected per workload criticality
- [ ] Monitoring and alerting configured
