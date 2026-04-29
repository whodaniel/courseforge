# Chapter 25: Regional Compliance

## Subtitle: Data Residency, Sovereignty, and Regional Endpoint Configuration

---

## 25.1 Overview

Regional compliance features let organizations ensure their data is processed within specific geographic boundaries. Anthropic provides US-only inference at a modest premium, plus partner platform options for additional data residency guarantees.

## 25.2 US-Only Inference

| Property | Detail |
|----------|--------|
| Pricing | 1.1x standard input/output token pricing |
| Availability | All models |
| Data guarantee | All inference processed within US |
| Platforms | Direct API, Bedrock, Vertex AI, Foundry |

### US-Only Pricing Examples

| Model | Standard Input | US-Only Input | Standard Output | US-Only Output |
|-------|---------------|---------------|----------------|----------------|
| Haiku 4.5 | $1/M | $1.10/M | $5/M | $5.50/M |
| Sonnet 4.6 | $3/M | $3.30/M | $15/M | $16.50/M |
| Opus 4.7 | $5/M | $5.50/M | $25/M | $27.50/M |

## 25.3 Partner Platform Endpoints

### Amazon Bedrock

| Endpoint Type | Data Routing | Use Case |
|---------------|-------------|----------|
| Global endpoints | Dynamic routing across regions | Cost optimization, low latency |
| Regional endpoints | Guaranteed data routing within region | Compliance requirements |

### Google Cloud Vertex AI

| Endpoint Type | Data Routing | Use Case |
|---------------|-------------|----------|
| Global | Dynamic routing | Default, optimal performance |
| Multi-region | Routing within multi-region zone | Regional preference |
| Regional endpoints | Guaranteed within specific region | Strict data residency |

### Microsoft Foundry

| Endpoint Type | Data Routing | Use Case |
|---------------|-------------|----------|
| Default | Standard routing | General use |
| Regional | Azure region-specific | Enterprise compliance |

## 25.4 Decision Tree: Choosing Your Endpoint

```
Data residency requirements?
├── No restrictions
│   └── Use standard API (lowest cost)
├── US-only required
│   ├── Direct API → Enable US-only flag (1.1x pricing)
│   ├── Bedrock → Regional US endpoint
│   ├── Vertex AI → us-east1 or us-central1 regional endpoint
│   └── Foundry → Azure US region
├── EU-only required
│   ├── Bedrock → eu-west-1 or eu-central-1 regional endpoint
│   ├── Vertex AI → europe-west1 or europe-west4 regional endpoint
│   └── Foundry → Azure EU region
└── Country-specific required
    ├── Check partner platform regional endpoint availability
    └── Contact Anthropic for custom arrangements
```

## 25.5 Comparison: Direct API vs. Partner Platforms for Compliance

| Feature | Direct API + US-only | Bedrock | Vertex AI | Foundry |
|---------|---------------------|---------|-----------|---------|
| US-only inference | 1.1x pricing | Regional endpoints | Regional endpoints | Regional endpoints |
| EU data residency | Not available | Regional endpoints | Regional endpoints | Regional endpoints |
| Enterprise procurement | Anthropic directly | AWS Marketplace | Google Cloud | Azure |
| Existing cloud spend | New vendor | Count toward AWS | Count toward GCP | Count toward Azure |
| Compliance certifications | SOC 2, HIPAA | AWS compliance + SOC 2 | GCP compliance + SOC 2 | Azure compliance + SOC 2 |

## 25.6 Regional Endpoint Configuration

| Platform | Configuration Method | Documentation |
|----------|---------------------|---------------|
| Direct API | Set `us_only` flag in request | API docs |
| Bedrock | Select regional endpoint ARN | AWS Bedrock docs |
| Vertex AI | Specify regional endpoint in request | Vertex AI docs |
| Foundry | Configure Azure region in deployment | Foundry docs |

## 25.7 Best Practices

| Practice | Detail |
|----------|--------|
| Match endpoints to requirements | Don't over-pay for residency you don't need |
| Test regional latency | Regional endpoints may have different latency profiles |
| Plan for failover | Regional endpoints have more limited failover options |
| Document compliance choices | Maintain records of endpoint selections for audits |
| Review quarterly | Compliance requirements may change; reassess endpoints |
| Combine with Trust Center | Use Trust Center docs alongside platform compliance |

---

## Workbook

### EXERCISE
Calculate the monthly cost difference for your workload between standard inference and US-only inference. Use your actual or estimated monthly token volumes across each model tier.

### PLAN
Document your organization's data residency requirements. Map each requirement to the appropriate endpoint configuration on each platform. Create a compliance matrix: Requirement → Platform → Endpoint → Cost Impact.

### DECISION
Your EU-based company must keep all data within the EU. Which platform and endpoint configuration should you use? Compare Bedrock, Vertex AI, and Foundry options including cost, latency, and compliance coverage.

### CHECKLIST
- [ ] Data residency requirements documented
- [ ] Regional endpoints evaluated for each platform
- [ ] Cost impact calculated (1.1x premium or partner pricing)
- [ ] Latency tested for regional endpoints
- [ ] Compliance choices documented for audit
- [ ] Failover plan defined for regional endpoints
