# Chapter 34: Google Cloud Vertex AI

## Subtitle: Claude on GCP with Global, Multi-Region, and Regional Endpoints

---

## 34.1 Overview

Google Cloud Vertex AI provides managed access to Claude models with flexible endpoint options—global, multi-region, and regional—enabling organizations to balance latency, compliance, and cost within their GCP infrastructure.

## 34.2 Available Models

| Model | Vertex AI Model ID | Context Window | Best For |
|-------|-------------------|----------------|----------|
| Claude Opus 4.7 | claude-opus-4-7 | 200K tokens | Complex reasoning, research |
| Claude Sonnet 4.6 | claude-sonnet-4-6 | 200K tokens | Balanced performance |
| Claude Haiku 4.5 | claude-haiku-4-5@20251001 | 200K tokens | Speed, cost efficiency |

Note: Model IDs on Vertex AI include version snapshots (e.g., `@20251001`) for reproducibility.

## 34.3 Endpoint Types

| Endpoint Type | Data Routing | Use Case | Availability |
|---------------|-------------|----------|-------------|
| Global | Dynamic routing across all regions | Lowest latency (automatic) | Default |
| Multi-region | Routing within a multi-region zone | Regional preference + flexibility | Selected zones |
| Regional | Guaranteed within a specific region | Strict data residency | Specific regions |

## 34.4 Regional Endpoint Availability

| Region | Endpoint | Data Residency |
|--------|----------|----------------|
| us-east1 | South Carolina | US |
| us-central1 | Iowa | US |
| us-west1 | Oregon | US |
| europe-west1 | Belgium | EU |
| europe-west4 | Netherlands | EU |
| asia-east1 | Taiwan | Asia Pacific |
| asia-southeast1 | Singapore | Asia Pacific |

## 34.5 Vertex AI Authentication

| Method | Use Case |
|--------|----------|
| Service account | Application/workload authentication |
| Workload Identity | GKE, Cloud Run, Cloud Functions |
| ADC (Application Default Credentials) | Local development |
| API key | Simple testing (not recommended for production) |

### Example: Invoking Claude via Vertex AI

```python
from anthropic import AnthropicVertex

client = AnthropicVertex(
    region="us-east1",
    project_id="your-project-id"
)

message = client.messages.create(
    model="claude-sonnet-4-6",
    max_tokens=1024,
    messages=[
        {"role": "user", "content": "Hello, Claude!"}
    ]
)
```

## 34.6 Decision Tree: Vertex AI vs. Direct API

```
Should you use Vertex AI?
├── Existing GCP infrastructure?
│   ├── YES → Vertex AI likely better
│   │   ├── Need EU data residency? → Regional europe-west1/4
│   │   ├── Need US data residency? → Regional us-east1/central1
│   │   └── No residency needs? → Global endpoint
│   └── NO → Compare with direct API
├── GCP committed spend?
│   └── YES → Vertex AI counts toward commitment
├── Need GCP ecosystem integration?
│   ├── Cloud Run, GKE, BigQuery → Vertex AI
│   └── Standalone → Either works
└── Model version pinning needed?
    └── YES → Vertex AI snapshot IDs
```

## 34.7 Vertex AI vs. Bedrock vs. Direct API

| Feature | Vertex AI | Bedrock | Direct API |
|---------|-----------|---------|-----------|
| Authentication | Google IAM | AWS IAM | API key |
| Global endpoint | Yes | Yes | Yes (US-only flag) |
| Regional endpoints | Yes | Yes | US-only (1.1x) |
| Model snapshots | Yes (@date) | Yes | No |
| Prompt caching | Supported | Supported | Supported |
| Batch processing | Supported | Supported | Supported |
| Cloud integration | GCP native | AWS native | Platform-agnostic |
| Procurement | GCP Marketplace | AWS Marketplace | Anthropic directly |
| VPC/peering | Private Service Connect | VPC endpoints | N/A |

## 34.8 Integration with GCP Services

| GCP Service | Integration Pattern |
|-------------|-------------------|
| Cloud Run | Serverless Claude invocation |
| GKE | Containerized AI services |
| Cloud Functions | Event-driven Claude calls |
| BigQuery | Data analysis with Claude |
| Cloud Storage | Document processing pipeline |
| Cloud Logging | Monitoring and observability |
| Cloud Monitoring | Metrics and alerting |
| Secret Manager | API key and credential management |

## 34.9 Best Practices

| Practice | Detail |
|----------|--------|
| Pin model versions | Use snapshot IDs for production reproducibility |
| Use regional endpoints for compliance | Route data within required jurisdictions |
| Leverage ADC | Simplify authentication in GCP environments |
| Monitor with Cloud Logging | Capture usage, latency, and errors |
| Set quotas | Prevent unexpected cost spikes |
| Use Private Service Connect | Secure connectivity without public internet |

---

## Workbook

### EXERCISE
Set up a Vertex AI invocation using the Anthropic Vertex SDK. Call Claude Sonnet 4.6 from both a global and regional endpoint. Compare: setup steps, latency, and response format.

### PLAN
Design your GCP-based Claude architecture. Define: (1) Project and region configuration, (2) Authentication method for each workload, (3) Endpoint type per use case, (4) Integration with existing GCP services.

### DECISION
Your EU-based company must keep all inference data within the EU. Compare using Vertex AI regional endpoints (europe-west1) vs. Bedrock regional endpoints (eu-west-1). Which better fits your existing cloud infrastructure?

### CHECKLIST
- [ ] GCP project with Vertex AI API enabled
- [ ] Claude model access configured
- [ ] Service account with appropriate IAM roles
- [ ] Endpoint type selected (global/multi-region/regional)
- [ ] Model version pinned for production workloads
- [ ] Cloud Logging and Monitoring configured
