# Chapter 9: Cloud Inference APIs

## Managed Inference for Open Models

Cloud inference APIs let you serve open models without managing infrastructure. They range from ultra-fast specialized silicon (Groq, Cerebras) to flexible multi-model platforms (Together AI, Fireworks) to free tiers (HF Inference API). Choose based on latency needs, model coverage, and cost.

---

## Provider Comparison

### Groq — Ultra-Fast LPU Inference

Groq's Language Processing Unit (LPU) chips deliver deterministic, sub-100ms inference:

```python
from groq import Groq

client = Groq(api_key="gsk_...")
response = client.chat.completions.create(
    model="llama-3.3-70b-versatile",
    messages=[{"role": "user", "content": "Explain transformers"}],
    max_tokens=512
)
```

- **Speed**: 500-800 tokens/sec output (5-10x faster than GPU)
- **Models**: Llama 3.3 70B, Llama 3.1 8B, Gemma 2 9B, Mixtral 8x7B
- **Best for**: Real-time apps, streaming chat, low-latency requirements
- **Limitation**: Smaller model selection, no fine-tuned variants

### Together AI — 100+ Open Models

```python
from together import Together

client = Together(api_key="...")
response = client.chat.completions.create(
    model="meta-llama/Llama-3.3-70B-Instruct-Turbo",
    messages=[{"role": "user", "content": "Write a function"}]
)
```

- **Models**: 100+ open models including fine-tuned variants
- **Serverless endpoints**: Deploy any model, scale to zero
- **Fine-tuning**: Built-in fine-tuning on Together's infra
- **Best for**: Model variety, fine-tuning, serverless deployment

### Cerebras — Wafer-Scale Batch Inference

- **Chip**: CS-3 wafer-scale engine (4 trillion transistors)
- **Speed**: Competitive with Groq on throughput
- **Best for**: High-throughput batch processing, bulk inference
- **API**: OpenAI-compatible

### SambaNova — SN40L Streaming

- **Chip**: SN40L reconfigurable dataflow architecture
- **Strength**: Long context, streaming inference
- **Best for**: Long-document processing, RAG pipelines
- **API**: OpenAI-compatible

### Additional Providers

| Provider | Differentiator | Models | Pricing Tier |
|----------|---------------|--------|-------------|
| Novita AI | Cost-effective, wide model selection | 100+ | Low |
| Nscale | European sovereign compute | 50+ | Medium |
| Fireworks AI | Fast, fine-tuning, LoRA serving | 100+ | Medium |
| Replicate | One-click model deployment, versioning | 1000+ | Medium |

---

## HuggingFace Inference API

HF offers two tiers for model inference:

**Free tier:**
```python
from huggingface_hub import InferenceClient

client = InferenceClient(token="hf_...")
response = client.chat_completion(
    model="meta-llama/Llama-3.1-8B-Instruct",
    messages=[{"role": "user", "content": "Hello"}],
    max_tokens=256
)
```

- Rate-limited, good for prototyping
- Many models available

**PRO tier ($9/month):**
- Higher rate limits
- Priority access
- More models available

**Inference Endpoints (dedicated):**
- Full GPU instances, auto-scaling
- $0.06/hour (T4) to $4.00+/hour (A100)
- Best for: Production workloads on HF models

---

## Pricing Comparison

| Provider | Model | Input (per 1M tokens) | Output (per 1M tokens) | Speed |
|----------|-------|----------------------|------------------------|-------|
| Groq | Llama 3.3 70B | $0.59 | $0.79 | 500+ tok/s |
| Together | Llama 3.3 70B | $0.88 | $0.88 | 150+ tok/s |
| Together | Llama 3.1 8B | $0.10 | $0.10 | 300+ tok/s |
| Cerebras | Llama 3.3 70B | $0.85 | $0.85 | 400+ tok/s |
| Fireworks | Llama 3.3 70B | $0.90 | $0.90 | 200+ tok/s |
| Novita AI | Llama 3.3 70B | $0.55 | $0.55 | 150+ tok/s |
| SambaNova | Llama 3.3 70B | $0.80 | $0.80 | 300+ tok/s |
| HF Inference | Llama 3.1 8B | Free (limited) / PRO | — | Variable |
| Replicate | Llama 3.3 70B | ~$0.30/rep-second | — | 100+ tok/s |

> Prices are approximate and subject to change. Check provider websites for current rates.

---

## Decision Framework

```
Need cloud inference?
├── Latency-critical (< 100ms TTFT)? → Groq
├── Need 100+ model choices? → Together AI
├── European data sovereignty? → Nscale
├── Budget-constrained? → Novita AI
├── Need fine-tuning + serving? → Together or Fireworks
├── Just prototyping? → HF Inference API (free)
├── Bulk batch processing? → Cerebras
├── Long context + streaming? → SambaNova
└── Want to deploy custom models? → Replicate or Fireworks
```

---

## Multi-Provider Strategy

Production systems often use multiple providers for resilience and cost optimization:

```python
import os
from openai import OpenAI

providers = {
    "groq": OpenAI(base_url="https://api.groq.com/openai/v1", api_key=os.environ["GROQ_KEY"]),
    "together": OpenAI(base_url="https://api.together.xyz/v1", api_key=os.environ["TOGETHER_KEY"]),
    "fireworks": OpenAI(base_url="https://api.fireworks.ai/inference/v1", api_key=os.environ["FW_KEY"]),
}

def call_model(provider: str, model: str, messages: list, **kwargs):
    return providers[provider].chat.completions.create(
        model=model, messages=messages, **kwargs
    )
```

**Fallback pattern**: Primary → Secondary → Tertiary, with automatic failover on rate limits or errors.

---

## Workbook

### EXERCISE
Sign up for at least 2 cloud inference providers. Send the same 5 prompts to the same model (e.g., Llama 3.3 70B) across providers. Measure time-to-first-token and tokens/second. Calculate cost per 1,000 requests for your typical prompt length.

### PLAN
Map your inference needs to providers: (1) List your latency requirements, (2) Identify which models you need, (3) Check provider availability for each model, (4) Compare pricing for your expected token volume, (5) Set up API keys and test endpoints, (6) Implement fallback routing.

### DECISION
**Single provider vs multi-provider:**

```
Production inference?
├── Internal tool, low traffic? → Single provider (cheapest)
├── Customer-facing? → Multi-provider with fallback
├── Need specific model? → Check availability matrix, then choose
├── Cost-optimizing? → Route by token volume per provider
└── SLA-critical? → Multi-provider + circuit breaker pattern
```

### CHECKLIST
- [ ] At least 2 provider API keys obtained and tested
- [ ] Latency benchmarks recorded for your target model
- [ ] Cost per 1K requests calculated for each provider
- [ ] Fallback routing implemented or planned
- [ ] Rate limits documented for each provider
- [ ] OpenAI-compatible client configured for each endpoint

### ACTION ITEM
1. Create accounts on 2+ providers and generate API keys
2. Run identical benchmarks across providers for your target model
3. Build a simple router that tries primary → fallback on failure
4. Calculate monthly cost at your projected token volume
5. Store API keys securely (env vars, not code)
