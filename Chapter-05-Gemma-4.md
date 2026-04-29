# Chapter 5: Gemma 4 — Google's Open Models

## Google's Best Open Models, With Strings Attached

Gemma 4 is Google's answer to the open-weight movement: competitive performance with frontier features (vision, tool use, chain-of-thought thinking), but under Google's custom license rather than Apache 2.0. The result is a model family that punches above its weight — particularly the 31B variant, which competes with models twice its size.

---

## The Gemma 4 Family

| Model | Params | Context | Vision | Tools | Thinking | License | Best For |
|-------|--------|---------|--------|-------|----------|---------|----------|
| Gemma 4-31B | 31B | 128K | Yes | Yes | Yes | Gemma | Full-featured production API |
| Gemma 4-E4B | 4B | 32K | Yes | Limited | No | Gemma | Edge/on-device with vision |
| Gemma 4-E2B | 2B | 16K | Limited | No | No | Gemma | Minimal edge deployment |

### What Makes Gemma 4 Different

Gemma 4 combines three capabilities rarely found together in open models:

1. **Native vision** — Process images alongside text, not as a bolted-on adapter
2. **Tool/function calling** — Structured tool use with reliable JSON output
3. **Thinking mode** — Chain-of-thought reasoning (like R1/QwQ) in a general-purpose model

This triple capability means Gemma 4-31B can serve as a **single model** for products that would otherwise need separate vision, reasoning, and function-calling models.

---

## Gemma 4-31B — The Triple-Threat Model

| Spec | Detail |
|------|--------|
| **Parameters** | 31B dense |
| **Context** | 128K tokens |
| **Vision** | Native image understanding (any resolution) |
| **Tool Use** | Native function calling with structured outputs |
| **Thinking** | Optional chain-of-thought (`<think>` tags) |
| **Training** | 12T+ tokens (text, code, images, multilingual) |
| **License** | Gemma Terms of Use |
| **HuggingFace ID** | `google/gemma-4-31b` |
| **VRAM (INT4)** | ~16GB — single RTX 4090 or A10G |

### Benchmark Comparison (31B Class)

| Benchmark | Gemma 4-31B | Qwen 3.6-27B | Mistral Small 4 |
|-----------|-------------|-------------|-----------------|
| MMLU | 85.4 | 84.1 | 82.3 |
| HumanEval | 84.2 | 82.6 | 85.1 |
| MATH-500 | 78.9 | 76.3 | 72.1 |
| MMMU (vision) | 62.1 | 58.4 | N/A |
| Tool-calling accuracy | 91.3% | 87.6% | 93.2% |
| Thinking MATH | 92.4 | 90.1 (QwQ) | N/A |

**Key insight**: Gemma 4-31B doesn't win every benchmark, but it's the only model in this class that does vision + tools + thinking in one package.

---

## Gemma License — The Trade-Off

| Aspect | Terms |
|--------|-------|
| **Commercial use** | Allowed |
| **Modification** | Allowed |
| **Redistribution** | Allowed with terms |
| **Attribution** | Required ("Built with Gemma") |
| **Restriction** | Cannot use to harm, exploit, or surveil individuals |
| **Competitive use** | No explicit restriction (unlike Llama) |
| **Acceptable use policy** | Google's AUP applies — no malicious/deceptive use |
| **Indemnification** | Google offers limited IP indemnification for Gemma |

**vs. Apache 2.0**: The Gemma license is more restrictive than Apache 2.0 but less restrictive than Llama 4 on competitive use. Google's IP indemnification is a unique advantage for enterprise adopters.

---

## Serving Gemma 4

### vLLM

```bash
# Gemma 4-31B — production serving
vllm serve google/gemma-4-31b \
  --max-model-len 65536 \
  --gpu-memory-utilization 0.9 \
  --port 8000

# Gemma 4-E4B — edge serving (single GPU, low VRAM)
vllm serve google/gemma-4-e4b \
  --max-model-len 16384 \
  --port 8001
```

### Ollama

```bash
# Full Gemma 4 family available
ollama pull gemma4:31b
ollama pull gemma4:e4b
ollama pull gemma4:e2b

# Run with vision
ollama run gemma4:31b "What's in this image? /path/to/image.jpg"
```

### MLX (Apple Silicon)

```python
# Optimized for Apple Silicon — best local experience on Mac
pip install mlx-lm
# Gemma 4 models available in MLX format on HuggingFace
# Search: mlx-community/gemma-4-31b-4bit
from mlx_lm import load, generate

model, tokenizer = load("mlx-community/gemma-4-31b-4bit")
response = generate(model, tokenizer, "Explain transformers in simple terms", max_tokens=512)
print(response)
```

### HuggingFace Transformers

```python
from transformers import AutoModelForCausalLM, AutoTokenizer

model_id = "google/gemma-4-31b"
tokenizer = AutoTokenizer.from_pretrained(model_id)
model = AutoModelForCausalLM.from_pretrained(
    model_id, torch_dtype="auto", device_map="auto"
)

# Standard chat
messages = [{"role": "user", "content": "Design a REST API for a todo app"}]
inputs = tokenizer.apply_chat_template(messages, return_tensors="pt").to(model.device)
out = model.generate(inputs, max_new_tokens=1024)
print(tokenizer.decode(out[0], skip_special_tokens=True))

# With thinking enabled
messages = [{"role": "user", "content": "Prove there are infinitely many primes"}]
inputs = tokenizer.apply_chat_template(
    messages, return_tensors="pt", add_generation_prompt=True,
    thinking=True  # Enable chain-of-thought
).to(model.device)
out = model.generate(inputs, max_new_tokens=2048)
```

---

## Tool Calling with Gemma 4

Gemma 4's native tool calling is one of its strongest differentiators:

```python
from openai import OpenAI

client = OpenAI(base_url="http://localhost:8000/v1", api_key="unused")

tools = [
    {
        "type": "function",
        "function": {
            "name": "search_products",
            "description": "Search product catalog",
            "parameters": {
                "type": "object",
                "properties": {
                    "query": {"type": "string"},
                    "category": {"type": "string", "enum": ["electronics", "clothing", "food"]},
                    "max_price": {"type": "number"}
                },
                "required": ["query"]
            }
        }
    },
    {
        "type": "function",
        "function": {
            "name": "check_order_status",
            "description": "Get order tracking info",
            "parameters": {
                "type": "object",
                "properties": {
                    "order_id": {"type": "string"}
                },
                "required": ["order_id"]
            }
        }
    }
]

response = client.chat.completions.create(
    model="google/gemma-4-31b",
    messages=[
        {"role": "system", "content": "You are a shopping assistant."},
        {"role": "user", "content": "I need wireless headphones under $100 and want to check my order ORD-7823"}
    ],
    tools=tools,
    tool_choice="auto",
)

for tool_call in response.choices[0].message.tool_calls:
    print(f"Function: {tool_call.function.name}")
    print(f"Args: {tool_call.function.arguments}")
```

---

## Gemma 4 vs The Competition

| Factor | Gemma 4-31B | Qwen 3.6-27B | Llama 4 Scout | Mistral Small 4 |
|--------|-------------|-------------|---------------|-----------------|
| **Vision** | Native | Yes | Native | No |
| **Tool calling** | 91.3% | 87.6% | 89.1% | 93.2% |
| **Thinking/reasoning** | Yes | No (use QwQ) | No | No |
| **License** | Gemma | Apache 2.0 | Llama 4 | Apache 2.0 |
| **IP indemnification** | Yes (Google) | No | No | No |
| **VRAM (INT4)** | 16GB | 14GB | ~68GB | 12GB |
| **Self-host cost** | Low | Low | High | Low |

**When Gemma 4 wins**: You need vision + tools + reasoning in one model, and/or you value Google's IP indemnification.

**When alternatives win**: You need Apache 2.0 freedom, MoE efficiency, or lower VRAM (Mistral Small 4).

---

## Gemma 4 via Cloud Inference

| Provider | Models | Latency | Price/1M tokens |
|----------|--------|---------|----------------|
| Google (Vertex AI) | 31B, E4B, E2B | ~0.4s | $0.35/$1.05 (31B) |
| Together AI | 31B, E4B | ~0.6s | $0.30/$0.90 |
| Fireworks AI | 31B | ~0.4s | $0.25/$0.75 |
| Groq | E4B, E2B | ~0.1s | $0.10/$0.10 |
| HF Inference API | 31B, E4B | ~1.2s | Pro subscription |

---

## Edge Deployment: Gemma 4-E4B and E2B

For on-device and mobile deployments, Gemma 4's edge variants are among the best options:

| Model | VRAM | Speed (tokens/s) | Use Case |
|-------|------|------------------|----------|
| E4B (INT4) | ~2.5GB | 25-40 | Mobile apps, IoT devices, embedded systems |
| E2B (INT4) | ~1.2GB | 40-60 | Ultra-constrained devices, wearables |

### Mobile Deployment with MLX / Core ML

```bash
# Convert Gemma 4-E4B for Apple platforms
pip install coremltools mlx-lm
# Use HuggingFace's export tools for Core ML conversion
# Or run directly via MLX on macOS
mlx_lm.generate --model mlx-community/gemma-4-e4b-4bit --prompt "Quick summary of RAG"
```

---

## Workbook

### EXERCISE
Deploy Gemma 4-31B locally and test all three capabilities: (1) vision — analyze a product screenshot, (2) tool calling — define 3 custom tools and test multi-tool orchestration, (3) thinking — solve a math problem with thinking enabled vs. disabled. Compare quality and token usage for each.

### PLAN
Evaluate if Gemma 4's triple capability can consolidate your model stack:

| Current Model Stack | Single Gemma 4 Replacement? | Trade-offs |
|-------------------|---------------------------|------------|
| Vision model: ___ | | |
| Function-calling model: ___ | | |
| Reasoning model: ___ | | |

### DECISION
**Gemma license vs Apache 2.0**: Does Google's IP indemnification and the triple-capability model outweigh the license restrictions compared to Apache 2.0 alternatives (Qwen, DeepSeek)? Consider your product's risk profile, enterprise customer requirements, and legal review capacity.

### CHECKLIST
- [ ] I have tested Gemma 4's vision capabilities with my product's image types
- [ ] I have verified tool-calling accuracy on my product's tool definitions
- [ ] I understand the Gemma license terms and acceptable use policy
- [ ] I have compared Gemma 4-31B's thinking mode against DeepSeek R1/QwQ
- [ ] I have evaluated E4B/E2B for any edge deployment needs

### ACTION ITEM
1. Deploy Gemma 4-31B and run the triple-capability test (vision + tools + thinking)
2. Compare tool-calling accuracy against Mistral Small 4 (the benchmark leader)
3. If targeting enterprise customers, evaluate Google's IP indemnification value with legal
4. Test E4B on your target edge device (if applicable) and measure latency
5. Create a side-by-side comparison: Gemma 4 vs Qwen 3.6 vs Llama 4 for your product
