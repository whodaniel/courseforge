# Chapter 4: Qwen 3.5/3.6 — Alibaba's Model Zoo

## The Most Complete Open Model Family in the World

No organization has published more open-weight models across more size ranges than Alibaba's Qwen team. From 0.6B edge models to 235B behemoths, from dense to MoE, from text-only to full multimodal — Qwen covers every deployment scenario. And almost all of it is Apache 2.0.

---

## The Qwen Family Tree (April 2026)

### Qwen 3.6 — Current Generation

| Model | Architecture | Total Params | Active Params | Context | Multimodal | License |
|-------|-------------|-------------|---------------|---------|------------|---------|
| Qwen 3.6-35B-A3B | MoE | 35B | 3B | 128K | Yes | Apache 2.0 |
| Qwen 3.6-27B | Dense | 27B | 27B | 128K | Yes | Apache 2.0 |
| Qwen 3.6-72B | Dense | 72B | 72B | 128K | Yes | Apache 2.0 |

### Qwen 3.5 — Full-Range Multimodal Family

| Model Size | Params | Context | Thinking | License |
|-----------|--------|---------|----------|---------|
| Qwen 3.5-0.8B | 0.8B | 32K | No | Apache 2.0 |
| Qwen 3.5-7B | 7B | 128K | Yes | Apache 2.0 |
| Qwen 3.5-14B | 14B | 128K | Yes | Apache 2.0 |
| Qwen 3.5-32B | 32B | 128K | Yes | Apache 2.0 |
| Qwen 3.5-72B | 72B | 128K | Yes | Apache 2.0 |
| Qwen 3.5-122B | 122B | 128K | Yes | Apache 2.0 |

### Qwen 3 — Base Generation (Full Size Range)

| Sizes Available | Context | License |
|----------------|---------|---------|
| 0.6B, 1.8B, 4B, 8B, 14B, 32B, 72B, 235B | Up to 128K | Apache 2.0 |

### Specialist Qwen Models

| Model | Purpose | Params | License |
|-------|---------|--------|---------|
| QwQ-32B | Reasoning | 32B | Apache 2.0 |
| Qwen3-embedding | Embeddings | Various | Apache 2.0 |
| Qwen-Coder | Code generation | Various | Apache 2.0 |
| Qwen-Math | Mathematical reasoning | Various | Apache 2.0 |

---

## Qwen 3.6-35B-A3B — The Efficiency King

This is the single most cost-effective open model for production use. At 35B total parameters with only 3B active per forward pass, it delivers quality that punches far above its weight class.

| Metric | Value |
|--------|-------|
| **Total params** | 35B MoE |
| **Active params per token** | 3B |
| **VRAM (INT4)** | ~18GB — fits on single consumer GPU |
| **Throughput** | ~2× a 7B dense model at better quality |
| **Context** | 128K tokens |
| **Multimodal** | Yes (vision) |
| **License** | Apache 2.0 |

**Product implication**: You can run a model that outperforms many 14B dense models on a single RTX 4090. This changes the economics of self-hosting.

---

## Qwen 3.6-27B — The Dense Generalist

For teams that prefer dense models (easier fine-tuning, predictable latency), the 27B variant is Qwen's answer to Gemma 4-31B and Mistral Small 4.

| Metric | Qwen 3.6-27B | Gemma 4-31B | Mistral Small 4 |
|--------|-------------|-------------|-----------------|
| **Params** | 27B | 31B | 24B |
| **Context** | 128K | 128K | 128K |
| **License** | Apache 2.0 | Gemma | Apache 2.0 |
| **Multimodal** | Yes | Yes | No |
| **Thinking mode** | No | Yes | No |
| **VRAM (INT4)** | ~14GB | ~16GB | ~12GB |
| **Best at** | General purpose, multilingual | Vision+tools+thinking | Function calling |

---

## Serving Qwen Models

### vLLM

```bash
# Qwen 3.6-35B-A3B — the efficiency play
vllm serve Qwen/Qwen3.6-35B-A3B \
  --max-model-len 32768 \
  --gpu-memory-utilization 0.9 \
  --port 8000

# Qwen 3.6-27B — dense, reliable
vllm serve Qwen/Qwen3.6-27B \
  --max-model-len 65536 \
  --gpu-memory-utilization 0.9 \
  --port 8000
```

### Ollama

```bash
# Pull Qwen models
ollama pull qwen3.6:35b-a3b
ollama pull qwen3.6:27b
ollama pull qwen3.5:7b
ollama pull qwq:32b

# Run with thinking enabled (Qwen 3.5+)
ollama run qwen3.5:32b "Prove that sqrt(2) is irrational"
# The model will use <think>...</think> tags for reasoning
```

### HuggingFace Transformers

```python
from transformers import AutoModelForCausalLM, AutoTokenizer

model_name = "Qwen/Qwen3.6-35B-A3B"
tokenizer = AutoTokenizer.from_pretrained(model_name)
model = AutoModelForCausalLM.from_pretrained(
    model_name,
    torch_dtype="auto",
    device_map="auto",
)

messages = [
    {"role": "system", "content": "You are a helpful assistant."},
    {"role": "user", "content": "Write a Python function to merge k sorted lists efficiently."},
]
text = tokenizer.apply_chat_template(messages, tokenize=False, add_generation_prompt=True)
inputs = tokenizer(text, return_tensors="pt").to(model.device)
out = model.generate(**inputs, max_new_tokens=1024)
print(tokenizer.decode(out[0], skip_special_tokens=True))
```

---

## Qwen's Multimodal & Thinking Capabilities

### Vision

```python
from transformers import Qwen2_5_VLForConditionalGeneration, AutoProcessor

model = Qwen2_5_VLForConditionalGeneration.from_pretrained(
    "Qwen/Qwen3.6-35B-A3B", torch_dtype="auto", device_map="auto"
)
processor = AutoProcessor.from_pretrained("Qwen/Qwen3.6-35B-A3B")

from PIL import Image
image = Image.open("chart.png")
inputs = processor(
    text="What trends does this chart show?",
    images=image,
    return_tensors="pt"
).to(model.device)
out = model.generate(**inputs, max_new_tokens=512)
print(processor.decode(out[0], skip_special_tokens=True))
```

### Thinking Mode (Qwen 3.5)

Qwen 3.5 models support a thinking mode similar to DeepSeek R1's chain-of-thought:

```python
messages = [
    {"role": "user", "content": "If it takes 5 machines 5 minutes to make 5 widgets, how long for 100 machines to make 100 widgets?"}
]
# The model will emit <think>reasoning steps</think> before the answer
# Enable via: tokenizer.apply_chat_template(messages, enable_thinking=True, ...)
```

---

## QwQ-32B — Qwen's Reasoning Challenger

| Spec | Detail |
|------|--------|
| **Params** | 32B dense |
| **Context** | 128K |
| **License** | Apache 2.0 |
| **Competitor** | DeepSeek R1-32B, Phi-4-reasoning |
| **Strength** | Strong math, logic, and scientific reasoning |
| **VRAM (INT4)** | ~16GB — single GPU |

### QwQ vs DeepSeek R1 vs Phi-4-reasoning (32B class)

| Metric | QwQ-32B | R1-32B | Phi-4-reasoning (14B) |
|--------|---------|--------|----------------------|
| **Params** | 32B | 32B | 14B |
| **License** | Apache 2.0 | MIT | MIT |
| **Math (MATH-500)** | 95.2 | 94.8 | 93.1 |
| **Code (HumanEval)** | 89.6 | 88.2 | 86.5 |
| **VRAM (INT4)** | 16GB | 16GB | 8GB |
| **Best for** | Balanced reasoning | Deep reasoning chain | Small/efficient reasoning |

---

## Cloud Inference for Qwen

| Provider | Models | Latency | Price/1M tokens |
|----------|--------|---------|----------------|
| Together AI | Full Qwen range | ~0.6s | $0.15/$0.45 (35B-A3B) |
| Fireworks AI | 35B-A3B, 27B, QwQ | ~0.4s | $0.15/$0.45 |
| Groq | Qwen 3.5-72B, QwQ-32B | ~0.2s | $0.30/$0.60 |
| Novita AI | Full range | ~0.8s | $0.12/$0.36 |

---

## Decision Framework: Choosing Within the Qwen Family

```
START: What matters most?
│
├─ Maximum efficiency (compute/quality ratio)
│  └─ → Qwen 3.6-35B-A3B (3B active, Apache 2.0, best value)
│
├─ Dense model for fine-tuning
│  ├─ Under 16GB VRAM? → Qwen 3.6-27B or Qwen 3.5-14B
│  └─ More VRAM available? → Qwen 3.5-72B
│
├─ Reasoning tasks
│  ├─ Need best quality? → QwQ-32B (Apache 2.0)
│  └─ Need smallest model? → Qwen 3.5-7B with thinking
│
├─ Edge / on-device
│  ├─ Mobile? → Qwen 3-1.8B or 3-4B
│  └─ Embedded? → Qwen 3-0.6B
│
└─ Embeddings
   └─ → Qwen3-embedding (see Chapter 18)
```

---

## Workbook

### EXERCISE
Deploy Qwen 3.6-35B-A3B locally. Compare its output quality and throughput against a similarly-sized dense model (Qwen 3.6-27B or Qwen 3.5-32B) on: (1) a summarization task, (2) a code generation task, (3) a multilingual query (Chinese + English). Measure tokens/second and quality.

### PLAN
Identify where Qwen fits in your stack:

| Product Component | Current Model | Could Qwen Replace It? | Which Qwen Variant? |
|------------------|--------------|----------------------|---------------------|
| | | | |

### DECISION
**MoE efficiency vs dense simplicity**: Qwen 3.6-35B-A3B gives you 3B-active inference with 35B-quality outputs. But MoE models have quirks (variable latency, harder to fine-tune). Do the efficiency gains outweigh the complexity for your product? Document your analysis.

### CHECKLIST
- [ ] I understand the full Qwen model range and which sizes fit my hardware
- [ ] I have tested Qwen 3.6-35B-A3B's MoE inference speed vs. a dense equivalent
- [ ] I know the difference between Qwen 3.5 (thinking support) and Qwen 3.6 (latest MoE)
- [ ] I have evaluated QwQ-32B for reasoning tasks relevant to my product
- [ ] I have confirmed Apache 2.0 licensing works for my commercial use case

### ACTION ITEM
1. Deploy Qwen 3.6-35B-A3B and run your standardized test prompt set
2. Benchmark throughput (tokens/sec) and compare against your current model
3. If considering fine-tuning, test LoRA adapters on Qwen 3.6-27B (dense, easier)
4. For multilingual products, test Qwen's Chinese/English quality on domain-specific queries
5. Document Qwen evaluation results alongside DeepSeek and Llama results for comparison
