# Appendix A: Open Model Comparison Matrix

## Comprehensive Model Reference

---

### Frontier Models (Highest Quality)

| Model | Params | Context | License | Best For | Hosting Cost Tier |
|---|---|---|---|---|---|
| Llama-4-Maverick-17B-128E | 17B MoE (128 experts) | 1M | Llama Community | General purpose, long context | High |
| DeepSeek-R1 | 671B MoE | 128K | MIT | Complex reasoning, math | Very High |
| Llama-3.3-70B | 70B | 128K | Llama Community | High-quality generation | High |
| Qwen3-235B-A22B | 235B MoE | 128K | Apache 2.0 | Multi-lingual, reasoning | Very High |
| Command R+ | 104B | 128K | CC-BY-NC-4.0 | RAG-optimized | Very High |

---

### High-Quality Models (Strong Performance)

| Model | Params | Context | License | Best For | Hosting Cost Tier |
|---|---|---|---|---|---|
| Llama-3.1-70B | 70B | 128K | Llama Community | General purpose, fine-tuning | High |
| Qwen2.5-72B | 72B | 128K | Apache 2.0 | Multi-lingual, coding | High |
| Mixtral-8x22B | 141B MoE | 64K | Apache 2.0 | Efficient MoE inference | High |
| Llama-3.1-8B | 8B | 128K | Llama Community | General purpose, fine-tuning | Medium |
| Qwen2.5-32B | 32B | 128K | Apache 2.0 | Balanced quality/cost | Medium |

---

### Medium Models (Good Balance)

| Model | Params | Context | License | Best For | Hosting Cost Tier |
|---|---|---|---|---|---|
| Qwen2.5-14B | 14B | 128K | Apache 2.0 | Quality + speed balance | Medium |
| Mistral-Small-24B | 24B | 32K | Apache 2.0 | Fast, capable | Medium |
| Gemma-3-12B | 12B | 128K | Gemma Terms | Lightweight, multi-modal | Low |
| Phi-4 | 14B | 16K | MIT | Small but capable | Low |
| Llama-3.2-3B | 3B | 128K | Llama Community | Edge, mobile | Low |

---

### Small Models (Fast and Efficient)

| Model | Params | Context | License | Best For | Hosting Cost Tier |
|---|---|---|---|---|---|
| Gemma-3-4B | 4B | 128K | Gemma Terms | Edge, fast inference | Low |
| Qwen2.5-3B | 3B | 32K | Apache 2.0 | Classification, extraction | Low |
| Phi-4-mini | 3.8B | 128K | MIT | Reasoning in small package | Low |
| Llama-3.2-1B | 1B | 128K | Llama Community | Ultra-fast, simple tasks | Very Low |
| Qwen2.5-0.5B | 0.5B | 128K | Apache 2.0 | Embedding, classification | Very Low |

---

### Embedding Models

| Model | Params | Dimensions | Context | License | Best For | Hosting Cost Tier |
|---|---|---|---|---|---|---|
| Qwen3-embedding-8B | 8B | 4096 | 32K | Apache 2.0 | Maximum quality | Medium |
| BGE-M3 | 568M | 1024 | 8K | MIT | Multi-lingual, multi-function | Low |
| Qwen3-embedding-0.6B | 600M | 1024 | 32K | Apache 2.0 | Long context, cost-effective | Low |
| nomic-embed-text-v1.5 | 137M | 768 | 8K | Apache 2.0 | General purpose | Very Low |
| snowflake-arctic-embed | 334M | 768 | 512 | Apache 2.0 | Enterprise | Low |
| mxbai-embed-large-v1 | 334M | 1024 | 512 | Apache 2.0 | General purpose | Low |
| EmbeddingGemma | 300M | 768 | 8K | Gemma Terms | Lightweight | Low |

---

### Code Models

| Model | Params | Context | License | Best For | Hosting Cost Tier |
|---|---|---|---|---|---|
| Qwen2.5-Coder-32B | 32B | 128K | Apache 2.0 | Complex code generation | Medium |
| Qwen2.5-Coder-7B | 7B | 128K | Apache 2.0 | General code assistance | Low |
| CodeLlama-34B | 34B | 16K | Llama Community | Code completion, infilling | Medium |
| DeepSeek-Coder-V2 | 236B MoE | 128K | MIT | Complex code reasoning | Very High |

---

### Safety Models

| Model | Params | Purpose | License | Use Case |
|---|---|---|---|---|
| Llama Guard 3 8B | 8B | Content safety classification | Llama Community | Production output filtering |
| Llama Guard 3 1B | 1B | Fast safety screening | Llama Community | Input filtering, low-latency |
| ShieldGemma 9B | 9B | Safety evaluation | Gemma Terms | Safety evaluation |
| ShieldGemma 2B | 2B | Fast safety screening | Gemma Terms | Quick safety checks |

---

### Hosting Cost Tier Definitions

| Tier | GPU Required | Monthly Cost (Rental) | Monthly Cost (Purchase, Amortized) |
|---|---|---|---|
| Very Low | CPU or 1×T4 | $0-50 | $0-20 |
| Low | 1×T4 or 1×A10G | $50-400 | $20-200 |
| Medium | 1-2×A100 | $400-2,000 | $200-800 |
| High | 2-4×A100 | $2,000-8,000 | $800-3,000 |
| Very High | 4-8×A100 or H100 | $8,000-30,000 | $3,000-12,000 |

---

## Quick Selection Guide

```
What do you need?
├─ Best quality regardless of cost → Llama-4-Maverick or DeepSeek-R1
├─ Best quality/cost ratio → Llama-3.3-70B or Qwen2.5-72B
├─ Best 8B model → Llama-3.1-8B
├─ Best small model → Gemma-3-4B or Phi-4-mini
├─ Best embedding → Qwen3-embedding-8B or BGE-M3
├─ Best code model → Qwen2.5-Coder-32B
├─ Apache 2.0 only → Qwen2.5 family, BGE-M3, nomic-embed-text
├─ Cheapest production → Llama-3.1-8B with AWQ on 1×A10G
└─ Edge/mobile → Llama-3.2-1B or Qwen2.5-0.5B
```
