# Chapter 2: DeepSeek V4 & R1 — China's Open-Weight Champions

## The Models That Redefined What "Open" Means at the Frontier

DeepSeek's release strategy has been the most disruptive force in open AI. By publishing frontier-class model weights under Apache 2.0, they've forced the entire industry to reckon with a simple question: if the best open model rivals the best closed model, why pay per token?

---

## DeepSeek V4 Pro — The Frontier Standard

| Spec | Detail |
|------|--------|
| **Architecture** | Mixture-of-Experts (MoE) |
| **Total Parameters** | 862B |
| **Active Parameters** | ~37B per forward pass |
| **Context Length** | 128K tokens |
| **Training Data** | 14.8T tokens (multilingual, code-heavy) |
| **License** | Apache 2.0 |
| **HuggingFace ID** | `deepseek-ai/DeepSeek-V4-Pro` |
| **Key Benchmark** | Rivals Claude Opus / Gemini Pro on MMLU, HumanEval, MATH |

### Why V4 Pro Matters for Product Builders

- **Zero per-token cost** when self-hosted — your inference cost is GPU time only
- **Apache 2.0** means no restrictions on commercial use, modification, or redistribution
- **MoE efficiency**: 862B total knowledge, but you only pay compute for ~37B active tokens
- **Strong multilingual**: Particularly Chinese, English, and code — ideal for global products

### Hardware Requirements for Self-Hosting

| Quantization | VRAM Needed | GPU Config | Approx. Hardware Cost |
|-------------|-------------|------------|----------------------|
| FP16 (full) | ~1.7TB | 8×H200 80GB | $200K+ |
| INT8 | ~860GB | 4×H200 80GB | $100K+ |
| INT4 (GPTQ/AWQ) | ~430GB | 2×H200 80GB or 8×A100 40GB | $40K–80K |
| GGUF Q4_K_M | ~430GB | 2×H200 or CPU+GPU hybrid | Varies |

**Practical reality**: Most teams serve V4 Pro via cloud inference APIs (Together, Fireworks) rather than self-hosting. Self-hosting makes sense at >$5K/month in API spend.

---

## DeepSeek V4 Flash — The Production Workhorse

| Spec | Detail |
|------|--------|
| **Architecture** | Dense Transformer |
| **Total Parameters** | 158B |
| **Context Length** | 128K tokens |
| **License** | Apache 2.0 |
| **HuggingFace ID** | `deepseek-ai/DeepSeek-V4-Flash` |
| **VRAM (INT4)** | ~80GB (1×H200 or 2×A100) |

V4 Flash is the practical choice for most production deployments. It delivers strong general performance at a fraction of V4 Pro's hardware cost, and a single H200 can serve it at INT4 quantization.

---

## DeepSeek R1 — Open Reasoning at Every Scale

DeepSeek R1 is not a single model — it's a **family** of reasoning models from 1.5B to 671B parameters, all trained with reinforcement learning to produce step-by-step chain-of-thought reasoning.

| Size | Active Params | License | Best For |
|------|-------------|---------|----------|
| R1-1.5B | 1.5B | MIT | Edge reasoning, embedded devices |
| R1-7B | 7B | MIT | On-device reasoning tasks |
| R1-14B | 14B | MIT | Mobile/local reasoning |
| R1-32B | 32B | MIT | Local development, small servers |
| R1-70B | 70B | MIT | Production reasoning API |
| R1-671B | 671B (MoE, ~37B active) | Apache 2.0 | O3-level reasoning quality |

### R1's Reasoning Pattern

```python
from transformers import AutoModelForCausalLM, AutoTokenizer

model_name = "deepseek-ai/DeepSeek-R1-32B"
tokenizer = AutoTokenizer.from_pretrained(model_name)
model = AutoModelForCausalLM.from_pretrained(
    model_name, torch_dtype="auto", device_map="auto"
)

prompt = """Solve: A restaurant has 23 tables. Each table seats 4 people.
At 7pm, 18 tables are full and 3 tables are half full. How many people are dining?"""

inputs = tokenizer(prompt, return_tensors="pt").to(model.device)
outputs = model.generate(**inputs, max_new_tokens=2048)
response = tokenizer.decode(outputs[0], skip_special_tokens=True)
# R1 will produce <think>...</think> chain-of-thought before the answer
```

### When to Use R1 vs V4

| Scenario | Choose | Why |
|----------|--------|-----|
| Math, logic, code debugging | R1 | Explicit chain-of-thought reduces errors |
| Creative writing, summarization | V4 Flash/Pro | Faster, more natural prose |
| Multi-step agent planning | R1 | Reasoning traces are auditable |
| High-throughput chat | V4 Flash | Lower latency per token |
| Scientific analysis | R1 671B | Best reasoning quality available open-source |

---

## Serving DeepSeek Models with vLLM

```bash
# DeepSeek V4 Flash — production serving
pip install vllm
vllm serve deepseek-ai/DeepSeek-V4-Flash \
  --tensor-parallel-size 2 \
  --max-model-len 32768 \
  --gpu-memory-utilization 0.9 \
  --port 8000

# DeepSeek R1-32B — reasoning model serving
vllm serve deepseek-ai/DeepSeek-R1-32B \
  --max-model-len 16384 \
  --gpu-memory-utilization 0.9 \
  --port 8001
```

```python
# OpenAI-compatible client (works with any vLLM server)
from openai import OpenAI

client = OpenAI(base_url="http://localhost:8000/v1", api_key="unused")
response = client.chat.completions.create(
    model="deepseek-ai/DeepSeek-V4-Flash",
    messages=[{"role": "user", "content": "Explain transformer attention mechanisms"}],
    max_tokens=1024,
    temperature=0.7,
)
print(response.choices[0].message.content)
```

---

## DeepSeek via Cloud Inference APIs

| Provider | Model Available | Latency (TTFT) | Price/1M tokens (input/output) |
|----------|----------------|----------------|-------------------------------|
| Together AI | V4 Pro, V4 Flash, R1 | ~0.8s | $0.80/$2.40 (Pro), $0.20/$0.60 (Flash) |
| Fireworks AI | V4 Flash, R1 | ~0.5s | $0.20/$0.60 (Flash) |
| Groq | V4 Flash | ~0.2s | $0.24/$0.24 |
| Novita AI | V4 Pro, R1 | ~1.0s | $0.60/$1.80 (Pro) |
| HF Inference API | V4 Flash, R1-32B | ~1.5s | Per-proton pricing |

---

## Decision Tree: Which DeepSeek Model?

```
START: What is your primary need?
│
├─ Maximum reasoning quality
│  ├─ Can self-host 671B? → R1-671B (Apache 2.0, O3-level)
│  ├─ Need cloud API? → R1-671B via Together/Fireworks
│  └─ Cost-constrained? → R1-32B (local on 1-2 GPUs)
│
├─ General production API
│  ├─ Have H200/8×A100? → V4 Pro (best quality)
│  ├─ Have 1-2 GPUs? → V4 Flash (best cost/quality)
│  └─ Zero infra? → V4 Flash via Groq (fastest) or Together
│
├─ On-device / edge reasoning
│  ├─ Mobile app? → R1-7B or R1-14B (MIT, GGUF via Ollama)
│  └─ Embedded system? → R1-1.5B (MIT, 1.5B params)
│
└─ Fine-tuning on domain data
   ├─ Full fine-tune budget? → V4 Flash (dense, easier)
   └─ LoRA on budget? → R1-32B (reasoning + your domain)
```

---

## Workbook

### EXERCISE
Set up DeepSeek R1-32B locally via Ollama or vLLM. Test it with three reasoning tasks: (1) a word problem requiring multi-step arithmetic, (2) a code debugging task with a deliberate bug, and (3) a logic puzzle. Compare the quality of outputs with and without the `<think>` reasoning trace visible.

### PLAN
Build a DeepSeek deployment plan:

| Component | Choice | Rationale |
|-----------|--------|-----------|
| Model (V4 Pro/Flash/R1) | | |
| Serving (vLLM/Ollama/Cloud) | | |
| Quantization level | | |
| GPU configuration | | |
| Estimated monthly cost | | |

### DECISION
**Self-host vs Cloud API for DeepSeek**: At what monthly inference volume does self-hosting V4 Flash become cheaper than Together AI? Calculate your break-even point given:
- Together AI: $0.20/$0.60 per 1M input/output tokens
- Self-host: 2×A100 80GB at ~$2.50/hr on-demand

### CHECKLIST
- [ ] I understand the difference between V4 Pro (MoE frontier) and V4 Flash (dense, efficient)
- [ ] I know which R1 size fits my hardware constraints
- [ ] I can articulate when R1's reasoning traces add value vs. overhead
- [ ] I have compared at least one cloud inference provider's pricing
- [ ] I understand Apache 2.0 licensing implications for my product

### ACTION ITEM
1. Deploy R1-32B locally and run your product's representative query set
2. Benchmark latency and quality against your current model (if any)
3. Calculate your 12-month TCO for self-hosted V4 Flash vs. cloud API
4. Document findings in `deepseek-eval/README.md` with recommendation
