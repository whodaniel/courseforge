# Chapter 11: Claude Platform Overview

## Architecture & API

platform.claude.com is the developer gateway to Claude. Direct API access, prompt engineering tools, evaluation infrastructure, and cookbooks — everything you need to build production AI systems.

---

## 11.1 Platform Architecture

```
Your Application
    ├── Messages API (sync)
    ├── Streaming API (real-time tokens)
    ├── Message Batches API (async, 50% off)
    └── Managed Agents (orchestration)
         │
         ▼
    Anthropic API (api.anthropic.com)
         │
         ├── Built-in Tools
         │   ├── Web Search ($10/1K searches)
         │   ├── Code Execution (50 free hrs/day, then $0.05/hr)
         │   ├── MCP Connector
         │   ├── Files API
         │   ├── Citations
         │   ├── Memory
         │   ├── Context Editing
         │   ├── Skills
         │   └── Structured Outputs
         │
         └── Service Tiers
             ├── Priority (lowest latency)
             ├── Standard (default)
             └── Batch (50% savings, async)
```

---

## 11.2 Console

The Console at platform.claude.com provides:

| Tool | Purpose |
|------|---------|
| Prompt Playground | Iterate on prompts with live model responses |
| Evaluation Suite | A/B test prompts, measure quality at scale |
| Cookbooks | Copy-paste recipe templates for common patterns |
| Usage Dashboard | Track spend, token consumption, rate limits |
| API Key Management | Create, rotate, and scope keys |

---

## 11.3 API Endpoints

### Messages API (Synchronous)

```python
import anthropic

client = anthropic.Anthropic()
message = client.messages.create(
    model="claude-sonnet-4-20250514",
    max_tokens=1024,
    messages=[{"role": "user", "content": "Explain quantization"}]
)
```

### Streaming API

```python
with client.messages.stream(
    model="claude-sonnet-4-20250514",
    max_tokens=1024,
    messages=[{"role": "user", "content": "Explain quantization"}]
) as stream:
    for text in stream.text_stream:
        print(text, end="", flush=True)
```

### Message Batches API

```python
batch = client.messages.batches.create(
    requests=[
        {"custom_id": "req-1", "params": {
            "model": "claude-sonnet-4-20250514",
            "max_tokens": 1024,
            "messages": [{"role": "user", "content": "Summarize: ..."}]
        }}
    ]
)
```

---

## 11.4 Built-in Tools Reference

| Tool | Pricing | Use Case |
|------|---------|----------|
| Web Search | $10/1K searches | Live information retrieval |
| Code Execution | 50 free hrs/day, then $0.05/hr | Run Python in sandbox |
| MCP Connector | No extra charge | Connect to remote MCP servers |
| Files API | Standard token rates | Upload & reference files |
| Citations | Standard token rates | Source attribution in responses |
| Memory | Standard token rates | Persistent user/session context |
| Context Editing | Standard token rates | Modify conversation mid-turn |
| Skills | Standard token rates | Load specialized instructions |
| Structured Outputs | Standard token rates | Enforce JSON schema on responses |

---

## 11.5 Service Tiers

| Tier | Latency | Cost | Use Case |
|------|---------|------|----------|
| Priority | Lowest | Base price | Real-time user-facing apps |
| Standard | Moderate | Base price | General purpose |
| Batch | Higher | 50% off | Offline processing, evals |

---

## 11.6 Partner Platforms

Claude is available through major cloud providers:

| Platform | Service | Benefit |
|----------|---------|---------|
| Amazon Bedrock | Claude via AWS | AWS IAM, VPC, CloudWatch integration |
| Google Cloud Vertex AI | Claude via GCP | GCP IAM, VPC-SC, BigQuery integration |
| Microsoft Foundry | Claude via Azure | Azure AD, Defender, Purview integration |

Use partner platforms when your organization mandates a specific cloud provider for compliance or procurement reasons.

---

## 11.7 Regional Compliance

| Option | Pricing Impact | When to Use |
|--------|---------------|-------------|
| Default (global inference) | 1.0× | No data residency requirements |
| US-only inference | 1.1× | Data must stay in US data centers |

Enable US-only inference via the `anthropic-region` header or Console settings.

---

## 11.8 Decision Tree: Direct API vs. Partner Platform

```
Building with Claude API?
├── No cloud provider mandate → Direct API (platform.claude.com)
├── Must use AWS → Amazon Bedrock
├── Must use GCP → Google Cloud Vertex AI
├── Must use Azure → Microsoft Foundry
└── US-only data residency → Direct API + US-only inference flag
```

---

# Workbook

## EXERCISE

1. Create an API key at platform.claude.com. Make your first Messages API call with `curl`.
2. Use the Streaming API to stream a response and measure time-to-first-token.
3. Submit a Message Batch with 5 requests. Poll until results are ready.
4. In the Console, A/B test two prompt variants and compare quality scores.

## PLAN

Architect your API integration:

| Component | Choice | Rationale |
|-----------|--------|-----------|
| API Style | Streaming | Real-time UX requirement |
| Service Tier | Priority | User-facing, low-latency |
| Built-in Tools | Web Search + Code Execution | Research + data analysis |
| Data Residency | US-only | Compliance requirement |
| Hosting | Direct API | No cloud mandate |

## DECISION

You're building a customer support chatbot. It needs web search for live KB articles, US-only inference for compliance, and sub-2s response times.

**Configuration:**

| Setting | Value | Why |
|---------|-------|-----|
| Model | claude-sonnet-4-20250514 | Cost-effective, fast |
| Tier | Priority | Sub-2s requirement |
| Web Search | Enabled | Live KB retrieval |
| Region | US-only (1.1×) | Compliance |
| Streaming | Yes | Perceived latency reduction |

## CHECKLIST

- [ ] API key created and stored securely (not in code)
- [ ] First synchronous Messages API call successful
- [ ] Streaming API tested and time-to-first-token measured
- [ ] Message Batches API tested with at least 5 requests
- [ ] Console Evaluation Suite used for prompt comparison
- [ ] Service tier selected based on latency requirements
- [ ] Regional compliance setting configured if needed
- [ ] SDK installed (`pip install anthropic` or `npm install @anthropic-ai/sdk`)

## ACTION ITEM

**This week**: Sign up at platform.claude.com, create an API key, and make your first API call. Set up the Streaming API for one real use case. If you have compliance requirements, configure US-only inference. Bookmark the Cookbooks section for pattern reference.
