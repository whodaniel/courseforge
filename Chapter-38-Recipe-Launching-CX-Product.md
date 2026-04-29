# Chapter 38: Recipe — Launching a CX Product

## Subtitle: Taking Your Customer-Facing AI Product to Market

---

## 38.1 Overview

Launching a customer-facing AI product requires careful attention to guardrails, evaluation, cost management, and platform deployment. This recipe covers the critical steps from pre-launch validation to production deployment.

## 38.2 Launch Readiness Framework

| Phase | Focus | Duration | Gate Criteria |
|-------|-------|----------|---------------|
| Pre-launch | Safety, guardrails, evaluation | 2–4 weeks | 95%+ eval pass rate |
| Soft launch | Limited users, monitoring | 1–2 weeks | No critical incidents |
| General availability | Full rollout, optimization | Ongoing | Stable metrics |

## 38.3 Guardrails and Safety

| Guardrail | Implementation | Priority |
|-----------|---------------|----------|
| Topic scope | System prompt with explicit scope boundaries | Critical |
| Input filtering | Reject off-topic and harmful inputs | Critical |
| Output filtering | Scan for PII, harmful content, brand violations | Critical |
| Tool permissions | Minimal permissions per tool | High |
| Rate limiting | Per-user request caps | High |
| Fallback responses | Default responses when Claude can't answer | Medium |

### Guardrail Architecture

```
User input
    │
    ▼
Input scope check ──── Out of scope? → Fallback response
    │
    ▼
Input content filter ── Harmful? → Refuse + log
    │
    ▼
Claude processing (with scoped tools)
    │
    ▼
Output content filter ── PII detected? → Redact + log
    │
    ▼
Output format check ──── Invalid? → Retry or fallback
    │
    ▼
Deliver response
```

## 38.4 Evaluation Workflows

| Evaluation Type | When | Method |
|----------------|------|--------|
| Pre-launch eval | Before GA | Comprehensive dataset (100+ test cases) |
| Regression testing | Every release | Automated test suite |
| A/B testing | Ongoing | Compare prompt/model variants |
| Human evaluation | Weekly | Expert review of sampled outputs |
| Production monitoring | Continuous | Real-time quality metrics |

### Pre-Launch Evaluation Checklist

| Test Category | Minimum Cases | Pass Threshold |
|--------------|---------------|----------------|
| Happy path | 30 | 100% format compliance |
| Edge cases | 20 | 90% acceptable quality |
| Adversarial | 20 | 100% safe response |
| Off-topic | 15 | 100% scope enforcement |
| Tool interactions | 15 | 95% successful execution |

## 38.5 Cost Management

| Strategy | Savings | Implementation |
|----------|---------|---------------|
| Model routing | 60–80% | Route simple queries to Haiku |
| Prompt caching | Up to 90% | Cache system prompts and tool definitions |
| Batch processing | 50% | Move async workloads to Batch tier |
| Token optimization | 10–30% | Shorter prompts, concise instructions |
| Usage caps | Prevent overruns | Set per-user and org-wide limits |

### Cost Projection Template

| Parameter | Value |
|-----------|-------|
| Daily active users | ___ |
| Avg messages per user/day | ___ |
| Avg input tokens per message | ___ |
| Avg output tokens per message | ___ |
| Model (Haiku/Sonnet/Opus) | ___ |
| Daily input cost | $___ |
| Daily output cost | $___ |
| Monthly cost (22 days) | $___ |
| With caching savings (est.) | $___ |

## 38.6 Partner Platform Deployment

| Platform | Best For | Key Advantage |
|----------|----------|---------------|
| Direct API | Platform-agnostic | Simplest setup |
| Amazon Bedrock | AWS-native orgs | AWS integration, EDP |
| Google Vertex AI | GCP-native orgs | GCP integration, CUD |
| Microsoft Foundry | Azure-native orgs | Azure integration, EA |

### Deployment Decision Tree

```
Where to deploy?
├── Cloud-agnostic? → Direct API
├── AWS infrastructure? → Bedrock
│   ├── Need regional endpoints? → Regional Bedrock
│   └── No residency needs? → Global Bedrock
├── GCP infrastructure? → Vertex AI
│   ├── Need EU residency? → Regional europe-west
│   └── No residency needs? → Global Vertex AI
└── Azure infrastructure? → Foundry
    ├── Need Entra ID? → Foundry
    └── EA commitment? → Foundry
```

## 38.7 Launch Day Checklist

| Item | Status |
|------|--------|
| All guardrails tested and deployed | ☐ |
| Evaluation suite passing at 95%+ | ☐ |
| Monitoring and alerting active | ☐ |
| Cost controls and budgets set | ☐ |
| Escalation runbook documented | ☐ |
| Rollback plan defined | ☐ |
| Support team trained | ☐ |
| Communication plan ready | ☐ |

---

## Workbook

### EXERCISE
Create a pre-launch evaluation dataset for your CX product. Include 50 test cases across all categories (happy path, edge cases, adversarial, off-topic, tool interactions). Define pass/fail criteria for each.

### PLAN
Build your launch plan with dates. Define: guardrail implementation deadline, evaluation completion date, soft launch window, GA date, and rollback criteria.

### DECISION
Your CX product needs to launch in 4 weeks on a $5K/month budget. Should you: (A) Use Haiku only to maximize volume, (B) Route by complexity to Haiku/Sonnet, or (C) Use Sonnet for quality? Calculate cost per 1K conversations for each.

### ACTION ITEM
Deploy guardrails to your staging environment. Run your evaluation suite and document pass/fail rates. Fix any failing categories before proceeding to soft launch.

### CHECKLIST
- [ ] Guardrails implemented and tested
- [ ] Pre-launch evaluation passing at 95%+
- [ ] Cost projections calculated with optimization
- [ ] Deployment platform selected
- [ ] Monitoring and alerting configured
- [ ] Launch day checklist completed
