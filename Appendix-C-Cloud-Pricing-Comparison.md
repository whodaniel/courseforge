# Appendix C: Cloud Provider Pricing Comparison

## Inference Cost Reference — Self-Hosted and Cloud

---

### Self-Hosted GPU Rental Costs

| Provider | GPU | VRAM | $/hour | $/month (24/7) | Spot/Interruptible |
|---|---|---|---|---|---|
| **Lambda Labs** | A100 (80GB) | 80GB | $1.29 | ~$940 | N/A |
| **Lambda Labs** | H100 (80GB) | 80GB | $2.49 | ~$1,814 | N/A |
| **RunPod** | A100 (80GB) | 80GB | $1.64 | ~$1,195 | ~$1.14/hr |
| **RunPod** | H100 (80GB) | 80GB | $2.89 | ~$2,105 | ~$2.09/hr |
| **AWS (p4d.24xl)** | 4×A100 (40GB) | 160GB | $32.77 | ~$23,880 | ~$10.33/hr |
| **AWS (p5.48xl)** | 8×H100 (80GB) | 640GB | $98.32 | ~$71,640 | ~$30.16/hr |
| **GCP (a2-highgpu)** | A100 (40GB) | 40GB | $2.93 | ~$2,136 | ~$0.88/hr spot |
| **GCP (a2-ultragpu)** | A100 (80GB) | 80GB | $4.86 | ~$3,540 | ~$1.46/hr spot |
| **Azure (NDm A100 v4)** | A100 (80GB) | 80GB | $3.27 | ~$2,383 | N/A |
| **Azure (ND H100 v5)** | H100 (80GB) | 80GB | $5.14 | ~$3,745 | N/A |

---

### Cloud Inference API Costs

#### Per-Million-Token Pricing

| Provider | Model | Input ($/1M tokens) | Output ($/1M tokens) |
|---|---|---|---|
| **Groq** | Llama-3.3-70B | $0.59 | $0.79 |
| **Groq** | Llama-3.1-8B | $0.05 | $0.08 |
| **Groq** | Mixtral-8x7B | $0.27 | $0.27 |
| **Together AI** | Llama-3.3-70B-Instruct-Turbo | $0.88 | $0.88 |
| **Together AI** | Llama-3.1-8B | $0.10 | $0.10 |
| **Together AI** | Qwen2.5-72B | $0.88 | $0.88 |
| **Together AI** | Qwen2.5-Coder-32B | $0.80 | $0.80 |
| **Cerebras** | Llama-3.3-70B | $0.85 | $0.85 |
| **Cerebras** | Llama-3.1-8B | $0.06 | $0.06 |
| **Fireworks AI** | Llama-3.3-70B | $0.90 | $0.90 |
| **Fireworks AI** | Llama-3.1-8B | $0.20 | $0.20 |
| **SambaNova** | Llama-3.3-70B | $0.80 | $0.80 |
| **SambaNova** | Llama-3.1-8B | $0.15 | $0.15 |
| **Novita AI** | Llama-3.3-70B | $0.55 | $0.55 |
| **Novita AI** | Llama-3.1-8B | $0.08 | $0.08 |
| **Nscale** | Llama-3.3-70B | $0.85 | $0.85 |
| **Replicate** | Llama-3.3-70B | ~$0.30/sec compute | ~$0.30/sec compute |
| **HF Inference** | Llama-3.1-8B | Free (limited) / PRO $9/mo | — |
| **HF Endpoints** | Dedicated (T4) | $0.06/hr | — |
| **HF Endpoints** | Dedicated (A100) | $4.00/hr | — |

---

### Closed Model API Pricing (Reference)

| Provider | Model | Input ($/1M tokens) | Output ($/1M tokens) |
|---|---|---|---|
| **OpenAI** | GPT-4o | $2.50 | $10.00 |
| **OpenAI** | GPT-4o mini | $0.15 | $0.60 |
| **OpenAI** | o3 | $2.00 | $8.00 |
| **Anthropic** | Claude Opus 4 | $15.00 | $75.00 |
| **Anthropic** | Claude Sonnet 4 | $3.00 | $15.00 |
| **Anthropic** | Claude Haiku 3.5 | $0.80 | $4.00 |
| **Google** | Gemini 1.5 Pro | $1.25 | $5.00 |
| **Google** | Gemini 1.5 Flash | $0.075 | $0.30 |

---

### Monthly Cost Calculator

| Daily Requests | Avg Input Tokens | Avg Output Tokens | Open Model (Together 70B) | Closed Model (GPT-4o) | Savings |
|---|---|---|---|---|---|
| 1K | 500 | 250 | $17/mo | $41/mo | 59% |
| 10K | 500 | 250 | $173/mo | $413/mo | 58% |
| 100K | 500 | 250 | $1,733/mo | $4,125/mo | 58% |
| 1M | 500 | 250 | $17,325/mo | $41,250/mo | 58% |

| Daily Requests | Avg Input Tokens | Avg Output Tokens | Self-Hosted (2×A100) | Cloud API (Together 70B) | Savings |
|---|---|---|---|---|---|
| 10K | 500 | 250 | $2,400/mo | $173/mo | Cloud cheaper |
| 50K | 500 | 250 | $2,400/mo | $866/mo | Cloud cheaper |
| 100K | 500 | 250 | $2,400/mo | $1,733/mo | Cloud slightly cheaper |
| 500K | 500 | 250 | $2,400/mo | $8,663/mo | Self-host 72% cheaper |
| 1M | 500 | 250 | $3,600/mo (4×A100) | $17,325/mo | Self-host 79% cheaper |

---

### Cost Optimization Summary

| Strategy | Typical Savings | Implementation Effort |
|---|---|---|
| Switch from closed to open API | 50-80% | Low (change base_url) |
| Self-host at high volume | 60-85% | Medium (vLLM deployment) |
| Model routing (8B vs 70B) | 50-70% | Medium (routing logic) |
| Quantization (FP16 → AWQ) | 50% memory, 10-20% cost | Low (vLLM flag) |
| Prefix caching | 30-50% on repeated prompts | Low (vLLM flag) |
| Spot/preemptible GPUs | 50-70% | Medium (need fallback) |
| Batch processing | 20-30% | Low (group requests) |

> All prices are approximate as of early 2026 and subject to change. Check provider websites for current rates.
