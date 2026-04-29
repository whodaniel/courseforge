# Chapter 1: The Open Model Landscape — From Tiny to Frontier

## Navigating the Explosion of Open-Weight Models

The open-source AI landscape in 2026 bears no resemblance to 2024. Where once a handful of models competed for attention, now a stratified ecosystem spans from 135M-parameter edge models to 1.1T-parameter frontier systems. Understanding this landscape is the prerequisite for every product decision that follows.

---

## The Capability Tier System

Open models sort into five functional tiers based on parameter count, architecture, and benchmark performance:

| Tier | Active Params | Representative Models | Best For |
|------|--------------|----------------------|----------|
| **Frontier** | 37B–400B+ active | DeepSeek V4 Pro, Kimi K2.6, Llama 4 Maverick, GLM-5.1 | Complex reasoning, agentic workflows, multimodal products |
| **High** | 3B–31B active | Qwen 3.6-35B-A3B, Gemma 4-31B, Qwen 3.6-27B, Mistral Large 3 | Production APIs, fine-tuning targets, function calling |
| **Reasoning** | 14B–671B | DeepSeek R1, QwQ, Phi-4-reasoning, Magistral | Step-by-step logic, math, code, scientific analysis |
| **Edge/Small** | 0.1B–3.8B | Gemma 4 E2B/E4B, SmolLM2, Phi-4-mini, Granite 4 | On-device, embedded, mobile, latency-critical |
| **Specialist** | Varies | Embedding, safety, image, video models | Domain-specific tasks within larger systems |

---

## Architecture Decision: Dense vs MoE

Most frontier and high-tier models now use Mixture-of-Experts (MoE) architecture. This has direct product implications:

| Factor | Dense | MoE |
|--------|-------|-----|
| **Inference cost** | Proportional to total params | Proportional to active params (much lower) |
| **VRAM requirement** | Full model in GPU memory | Full model in memory, but compute on subset |
| **Fine-tuning** | Straightforward | More complex (expert routing) |
| **Latency** | Predictable | Slightly variable based on routing |
| **Quality at same compute** | Lower | Higher — more knowledge, same inference cost |
| **Example** | Qwen 3.6-27B, Phi-4 | DeepSeek V4 Pro, Qwen 3.6-35B-A3B, Llama 4 Maverick |

**Rule of thumb**: If your deployment has enough VRAM to hold the full model weights, MoE gives you frontier quality at high-tier compute cost.

---

## The Open Model Map (April 2026)

### Frontier Tier

| Model | Org | Total Params | Active Params | Context | License | Multimodal |
|-------|-----|-------------|---------------|---------|---------|------------|
| DeepSeek V4 Pro | DeepSeek | 862B MoE | ~37B | 128K | Apache 2.0 | Text |
| DeepSeek V4 Flash | DeepSeek | 158B | 158B | 128K | Apache 2.0 | Text |
| Kimi K2.6 | Moonshot AI | 1.1T MoE | — | 128K | Apache 2.0 | Yes |
| GLM-5.1 | Z-AI/Zhipu | 754B | — | 128K | Apache 2.0 | Yes |
| MiMo V2.5 Pro | Xiaomi | 1T MoE | — | — | — | Yes |
| Llama 4 Maverick | Meta | 128×17B MoE | ~17B active experts | 1M | Llama 4 Community | Yes |

### High Tier

| Model | Params | Context | License | Key Strength |
|-------|--------|---------|---------|-------------|
| Qwen 3.6-35B-A3B | 35B MoE / 3B active | 128K | Apache 2.0 | Best efficiency in class |
| Gemma 4-31B | 31B | 128K | Gemma | Vision + tools + thinking |
| Qwen 3.6-27B | 27B | 128K | Apache 2.0 | Strong general purpose |
| Mistral Large 3 | 123B | 128K | Apache 2.0 | Commercial-grade |
| Mistral Small 4 | 24B | 128K | Apache 2.0 | Function calling |
| Phi-4 | 14B | 16K | MIT | Reasoning at small size |
| Gemma 4-E4B | 4B | 32K | Gemma | Edge efficiency |

---

## Choosing Your Model: A Decision Framework

```
START: What is your primary use case?
│
├─ Complex reasoning / agentic workflows
│  ├─ Budget for large GPU? → DeepSeek V4 Pro (Apache 2.0, best quality)
│  ├─ Need multimodal? → Kimi K2.6 or Llama 4 Maverick
│  └─ Cost-constrained? → DeepSeek R1 671B (reasoning specialist)
│
├─ Production API / general purpose
│  ├─ Need maximum efficiency? → Qwen 3.6-35B-A3B (3B active, Apache 2.0)
│  ├─ Need vision+tools? → Gemma 4-31B
│  └─ Want simple deployment? → Qwen 3.6-27B or Mistral Small 4
│
├─ On-device / edge / mobile
│  ├─ Need function calling? → Phi-4-mini (3.8B, MIT)
│  ├─ Apple Silicon? → Gemma 4 E2B via MLX
│  └─ Smallest possible? → SmolLM2-1.7B or Granite 4-3B
│
├─ Embeddings / search / RAG
│  └─ → See Chapter 18 (Embedding Models)
│
└─ Safety / moderation
   └─ → Llama Guard 3 or ShieldGemma (See Chapter 21)
```

---

## How to Access Open Models

Every model in this chapter is accessible through at least one of these paths:

| Method | Best For | Speed | Cost |
|--------|----------|-------|------|
| **HuggingFace Hub** | Download weights, model cards, research | Download time | Free (self-host) |
| **Ollama** | Local development, prototyping | Instant pull | Free (local) |
| **vLLM** | Production serving, high throughput | GPU-bound | GPU cost |
| **Cloud APIs** | Zero-infrastructure deployment | Network-bound | Per-token |

### Quick-Start: Running Your First Open Model

```python
# Option 1: HuggingFace Transformers (research/development)
from transformers import AutoModelForCausalLM, AutoTokenizer

model_name = "deepseek-ai/DeepSeek-V4-Flash"
tokenizer = AutoTokenizer.from_pretrained(model_name)
model = AutoModelForCausalLM.from_pretrained(
    model_name, torch_dtype="auto", device_map="auto"
)
inputs = tokenizer("Explain MoE architecture:", return_tensors="pt").to(model.device)
outputs = model.generate(**inputs, max_new_tokens=256)
print(tokenizer.decode(outputs[0], skip_special_tokens=True))
```

```bash
# Option 2: Ollama (local, fastest start)
ollama pull qwen3.6:27b
ollama run qwen3.6:27b "Explain MoE architecture"

# Option 3: vLLM (production serving)
pip install vllm
vllm serve deepseek-ai/DeepSeek-V4-Flash --port 8000
# Then: curl http://localhost:8000/v1/chat/completions ...

# Option 4: Cloud API (zero infrastructure)
# Together AI: https://api.together.xyz/v1/chat/completions
# Groq: https://api.groq.com/openai/v1/chat/completions
```

---

## Key Licensing Overview

| License | Commercial Use | Redistribution | Modification | Models |
|---------|---------------|----------------|-------------|--------|
| Apache 2.0 | Yes | Yes | Yes | DeepSeek, Qwen, Mistral |
| MIT | Yes | Yes | Yes | Phi-4, DeepSeek R1 (some sizes) |
| Llama 4 Community | Yes (with limits) | Yes (with attribution) | Yes | Llama 4 family |
| Gemma | Yes (with terms) | Yes (with terms) | Yes | Gemma 4 family |
| NVIDIA | Yes (with EULA) | Limited | Limited | Nemotron |

**Critical**: Apache 2.0 and MIT impose the fewest restrictions. Llama 4 and Gemma licenses add terms around use attribution and competitive benchmarking. See Chapter 23 for full legal analysis.

---

## Workbook

### EXERCISE
Run three models of different tiers locally using Ollama: (1) an edge model (Phi-4-mini, 3.8B), (2) a high-tier model (Qwen 3.6-27B), and (3) a reasoning model (QwQ-32B). Ask each the same three questions: a factual query, a coding task, and a multi-step reasoning problem. Log the quality and latency of each response.

### PLAN
Map your product's primary use case to a model tier. Document:

| Product Need | Required Tier | Candidate Models | Estimated Cost/1K tokens |
|-------------|--------------|-----------------|--------------------------|
| | | | |

### DECISION
**Dense vs MoE**: Will your product benefit more from a dense model (simpler fine-tuning, predictable latency) or a MoE model (better quality per compute dollar)? Document your choice and the three reasons behind it.

### CHECKLIST
- [ ] I can articulate the difference between frontier, high, and edge tiers
- [ ] I understand MoE vs dense architecture and its deployment implications
- [ ] I know the licensing terms for my top 3 candidate models
- [ ] I have run at least one open model locally via Ollama
- [ ] I have identified my product's minimum viable model tier

### ACTION ITEM
1. Install Ollama and pull your top 2 candidate models
2. Create a `model-eval/` directory with a standardized test prompt set (≥10 prompts covering your product's key tasks)
3. Run each candidate model against your test set and record quality + latency
4. Document your model selection decision with rationale in `model-eval/DECISION.md`
