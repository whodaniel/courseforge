# Chapter 33: Amazon Bedrock

## Subtitle: Deploying Claude on AWS with Regional Endpoints and Enterprise Procurement

---

## 33.1 Overview

Amazon Bedrock provides fully managed access to Claude models through AWS infrastructure, offering both global and regional endpoints, enterprise procurement via AWS Marketplace, and integration with the broader AWS ecosystem.

## 33.2 Available Models

| Model | Bedrock Model ID | Context Window | Best For |
|-------|-----------------|----------------|----------|
| Claude Opus 4.7 | anthropic.claude-opus-4-7 | 200K tokens | Complex reasoning, research |
| Claude Sonnet 4.6 | anthropic.claude-sonnet-4-6 | 200K tokens | Balanced performance, general use |
| Claude Haiku 4.5 | anthropic.claude-haiku-4-5 | 200K tokens | Speed, cost efficiency |

## 33.3 Endpoint Types

| Endpoint Type | Data Routing | Use Case | Pricing |
|---------------|-------------|----------|---------|
| Global endpoints | Dynamic routing across regions | Low latency, cost optimization | Standard |
| Regional endpoints | Guaranteed data routing within region | Compliance, data residency | Standard |

## 33.4 Messages API on Bedrock

| Property | Detail |
|----------|--------|
| Endpoint | Messages-API Bedrock endpoint for Opus 4.7 |
| Compatibility | Same API shape as direct Anthropic API |
| Authentication | AWS IAM (SigV4) |
| SDK | AWS SDK (boto3) or Anthropic SDK with Bedrock base URL |

### Example: Invoking Claude via Bedrock

```python
import boto3

client = boto3.client("bedrock-runtime", region_name="us-east-1")

response = client.invoke_model(
    modelId="anthropic.claude-sonnet-4-6",
    body=json.dumps({
        "anthropic_version": "bedrock-2023-05-31",
        "max_tokens": 1024,
        "messages": [
            {"role": "user", "content": "Hello, Claude!"}
        ]
    })
)
```

## 33.5 Regional Endpoint Availability

| Region | Endpoint ID | Data Residency |
|--------|-----------|----------------|
| US East (N. Virginia) | us-east-1 | US |
| US West (Oregon) | us-west-2 | US |
| EU (Ireland) | eu-west-1 | EU |
| EU (Frankfurt) | eu-central-1 | EU |
| Asia Pacific (Tokyo) | ap-northeast-1 | Japan |
| Asia Pacific (Sydney) | ap-southeast-2 | Australia |

## 33.6 Decision Tree: Bedrock vs. Direct API

```
Should you use Bedrock?
├── Existing AWS infrastructure?
│   ├── YES → Bedrock likely better
│   │   ├── Need data residency? → Regional endpoints
│   │   └── No residency needs? → Global endpoints
│   └── NO → Compare with direct API
├── Enterprise procurement via AWS?
│   └── YES → Bedrock + AWS Marketplace
├── Need AWS ecosystem integration?
│   ├── Lambda, Step Functions, etc. → Bedrock
│   └── Standalone application → Either works
└── Cost comparison
    ├── AWS committed spend? → Bedrock counts toward commitment
    └── No AWS commitment → Compare direct API pricing
```

## 33.7 AWS Marketplace Procurement

| Feature | Detail |
|---------|--------|
| Availability | Enterprise agreements through AWS Marketplace |
| Benefits | Counts toward AWS committed spend |
| Process | Subscribe through AWS Marketplace, then use Bedrock API |
| Pricing | Same as Bedrock standard pricing |

## 33.8 Bedrock Feature Comparison

| Feature | Bedrock | Direct API |
|---------|---------|-----------|
| Model access | All Claude models | All Claude models |
| Prompt caching | Supported | Supported |
| Batch processing | Supported | Supported |
| Tool use | Supported | Supported |
| Extended thinking | Supported | Supported |
| IAM authentication | Yes | No (API key) |
| VPC endpoints | Yes | No |
| AWS CloudTrail logging | Yes | No |
| Data residency | Regional endpoints | US-only flag |
| Procurement | AWS Marketplace | Anthropic directly |

## 33.9 Integration with AWS Services

| AWS Service | Integration Pattern |
|-------------|-------------------|
| Lambda | Serverless Claude invocation |
| Step Functions | Multi-step AI workflows |
| S3 | Document storage + processing |
| CloudWatch | Monitoring and alerting |
| VPC | Private connectivity |
| IAM | Fine-grained access control |
| CloudTrail | API audit logging |

---

## Workbook

### EXERCISE
Set up a Bedrock invocation using the AWS SDK. Call Claude Sonnet 4.6 with a simple prompt. Document: setup steps, authentication method, latency, and response format.

### PLAN
Design your AWS-based Claude architecture. Define: (1) Which region(s) to deploy in, (2) Global vs. regional endpoints, (3) IAM policies for access control, (4) Integration with existing AWS services.

### DECISION
Your company has a $500K/year AWS Enterprise Discount Program commitment. Should you use Bedrock or the direct Anthropic API for your Claude workloads? Calculate the financial impact of each option.

### CHECKLIST
- [ ] AWS account with Bedrock access enabled
- [ ] Model access requested for required Claude models
- [ ] Regional vs. global endpoint decision made
- [ ] IAM policies configured with least-privilege access
- [ ] VPC endpoint configured if required
- [ ] CloudTrail logging enabled for audit
