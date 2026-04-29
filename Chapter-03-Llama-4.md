# Chapter 3: Llama 4 — Meta's Multimodal MoE Family

## Meta Bets Big on Mixture-of-Experts and Multimodal

Llama 4 represents Meta's architectural pivot from dense transformers to MoE, and from text-only to native multimodal. The result is a model family that competes directly with DeepSeek V4 Pro and Kimi K2.6 — but under Meta's custom license, not Apache 2.0.

---

## Llama 4 Model Family

| Model | Architecture | Total Params | Active Params | Context | Multimodal | License |
|-------|-------------|-------------|---------------|---------|------------|---------|
| Llama 4 Maverick | 128×17B MoE | ~2.2T total | ~17B active experts | 1M | Yes (native) | Llama 4 Community |
| Llama 4 Scout | 16×17B MoE | ~272B total | ~17B active | 1M | Yes (native) | Llama 4 Community |

### Llama 4 Maverick — The Flagship

| Spec | Detail |
|------|--------|
| **Expert Count** | 128 experts, 17B params each |
| **Active Experts** | Subset activated per token (MoE routing) |
| **Context Window** | 1M tokens (via RoPE scaling + attention optimizations) |
| **Multimodal** | Native vision — images interleaved with text |
| **Tool Use** | Native function calling, tool use, and code execution |
| **Training** | 30T+ tokens (text, code, images, multilingual) |
| **License** | Llama 4 Community License |

### Llama 4 Scout — The Efficient Variant

Scout uses 16 experts instead of 128, making it significantly cheaper to deploy while retaining MoE efficiency and multimodal capabilities. It targets the same use cases as Maverick where hardware is more constrained.

---

## Llama 4 Community License — What You Need to Know

| Aspect | Terms |
|--------|-------|
| **Commercial use** | Allowed |
| **Modification** | Allowed |
| **Redistribution** | Allowed with attribution ("Built with Llama 4") |
| **Competitive use** | Restricted — cannot use to train competing foundation models |
| **Monthly active users cap** | 700M MAU — above this, negotiate with Meta |
| **Attribution** | Required in product documentation |
| **Disclaimer** | "Built with Llama 4" in about/docs |

**Key difference from Apache 2.0**: The Llama license restricts using the model outputs to train a competing foundation model and imposes a MAU cap. For most products, this is fine. For a competitor to Meta's core business, it's a blocker.

---

## When Llama 4 Wins Over Alternatives

| Scenario | Llama 4 Advantage | Caveat |
|----------|-------------------|--------|
| Multimodal products (image+text) | Native multimodal, not bolted on | DeepSeek V4 Pro is text-only |
| Long-context applications | 1M token context window | DeepSeek caps at 128K |
| Tool-use / agentic workflows | Native function calling | Qwen 3.6 and Mistral Small 4 also strong |
| Meta ecosystem integration | Works with Meta's AI infra stack | Vendor lock-in risk |
| Need Meta's brand/trust | Most-deployed open model family | License restrictions apply |

### When to Choose Alternatives

| Scenario | Better Choice | Why |
|----------|--------------|-----|
| Need Apache 2.0 (no restrictions) | DeepSeek V4 Pro / Qwen 3.6 | No competitive use or MAU limits |
| On-device / edge deployment | Qwen 3 (0.6B–235B range) | Llama 4 has no small variants |
| Reasoning tasks | DeepSeek R1 | Specialized for chain-of-thought |
| Enterprise requiring indemnification | Gemma 4 (Google) | Google offers enterprise support |

---

## Serving Llama 4

### vLLM (Production)

```bash
# Llama 4 Maverick — multi-GPU serving
vllm serve meta-llama/Llama-4-Maverick \
  --tensor-parallel-size 4 \
  --max-model-len 131072 \
  --gpu-memory-utilization 0.9 \
  --trust-remote-code \
  --port 8000

# Llama 4 Scout — more accessible hardware
vllm serve meta-llama/Llama-4-Scout \
  --tensor-parallel-size 2 \
  --max-model-len 131072 \
  --gpu-memory-utilization 0.9 \
  --trust-remote-code \
  --port 8000
```

### Ollama (Local Development)

```bash
# Pull and run Llama 4 Scout (more practical locally)
ollama pull llama4-scout
ollama run llama4-scout

# Multimodal query with image
ollama run llama4-scout "Describe what's in this image: /path/to/image.jpg"
```

### HuggingFace Transformers

```python
from transformers import AutoModelForCausalLM, AutoTokenizer, AutoProcessor
from PIL import Image

model_id = "meta-llama/Llama-4-Scout"
tokenizer = AutoTokenizer.from_pretrained(model_id)
model = AutoModelForCausalLM.from_pretrained(
    model_id, torch_dtype="auto", device_map="auto"
)

# Text-only
inputs = tokenizer("Explain the MoE routing in Llama 4:", return_tensors="pt").to(model.device)
out = model.generate(**inputs, max_new_tokens=512)
print(tokenizer.decode(out[0], skip_special_tokens=True))

# Multimodal (with processor)
processor = AutoProcessor.from_pretrained(model_id)
image = Image.open("product-screenshot.png")
inputs = processor(text="What UI elements are in this screenshot?", images=image, return_tensors="pt").to(model.device)
out = model.generate(**inputs, max_new_tokens=512)
print(processor.decode(out[0], skip_special_tokens=True))
```

---

## Llama 4 via Cloud Inference

| Provider | Models Available | Latency | Price/1M tokens |
|----------|-----------------|---------|----------------|
| Together AI | Maverick, Scout | ~0.8s | $1.20/$3.60 (Mav), $0.30/$0.90 (Scout) |
| Fireworks AI | Maverick, Scout | ~0.5s | $1.00/$3.00 (Mav), $0.25/$0.75 (Scout) |
| Groq | Scout | ~0.15s | $0.30/$0.60 |
| Novita AI | Maverick, Scout | ~1.0s | $0.90/$2.70 (Mav) |
| Replicate | Scout | ~1.2s | $0.35/$1.05 |

---

## Multimodal Capabilities in Depth

Llama 4's native multimodal support enables product patterns that text-only models cannot:

| Product Pattern | How Llama 4 Enables It |
|----------------|----------------------|
| Document understanding | Process page images + text together |
| Screenshot analysis | Describe UI, identify bugs, suggest improvements |
| E-commerce visual search | Match product images to text descriptions |
| Medical imaging QA | Analyze medical images with clinical context |
| Content moderation | Analyze both image and text in posts |

### Function Calling with Llama 4

```python
from openai import OpenAI

client = OpenAI(base_url="http://localhost:8000/v1", api_key="unused")

tools = [
    {
        "type": "function",
        "function": {
            "name": "get_inventory",
            "description": "Check product inventory levels",
            "parameters": {
                "type": "object",
                "properties": {
                    "product_id": {"type": "string", "description": "Product SKU"},
                    "warehouse": {"type": "string", "enum": ["east", "west", "central"]}
                },
                "required": ["product_id"]
            }
        }
    }
]

response = client.chat.completions.create(
    model="meta-llama/Llama-4-Scout",
    messages=[{"role": "user", "content": "Check inventory for SKU-1234 at all warehouses"}],
    tools=tools,
    tool_choice="auto",
)
print(response.choices[0].message.tool_calls)
```

---

## Hardware Requirements

| Model | Quantization | VRAM | GPU Config | Monthly Cloud Cost (est.) |
|-------|-------------|------|------------|--------------------------|
| Maverick | FP16 | ~4.4TB | 8×H200 80GB | $15K+ |
| Maverick | INT4 | ~1.1TB | 4×H200 80GB | $8K+ |
| Scout | FP16 | ~544GB | 2×H200 80GB | $3K+ |
| Scout | INT4 | ~136GB | 1×H200 or 2×A100 | $1.5K+ |

**Recommendation**: Scout at INT4 is the practical self-hosting target. Maverick is best served via cloud APIs unless you have significant GPU infrastructure.

---

## Workbook

### EXERCISE
Deploy Llama 4 Scout via Ollama or vLLM. Test three multimodal queries: (1) describe an image, (2) extract text from a screenshot, (3) compare two images. Then test function calling with a custom tool definition. Document quality and latency for each.

### PLAN
Map Llama 4's multimodal capabilities to your product:

| Product Feature | Uses Multimodal? | Uses Tool Calling? | Uses Long Context? |
|----------------|-------------------|-------------------|-------------------|
| | | | |

### DECISION
**Llama 4 vs DeepSeek**: Given your product's needs, does Llama 4's multimodal + 1M context justify the Llama Community License restrictions, or would Apache 2.0 models (DeepSeek, Qwen) be better? Document your choice.

### CHECKLIST
- [ ] I understand the Llama 4 Community License restrictions (MAU cap, competitive use)
- [ ] I have tested Llama 4's multimodal capabilities with my product's image types
- [ ] I can articulate when Llama 4's 1M context window matters vs. 128K alternatives
- [ ] I have compared self-hosting Scout vs. cloud API pricing for my projected volume
- [ ] I have verified my product falls under the 700M MAU license cap

### ACTION ITEM
1. Request access to Llama 4 weights on HuggingFace (if not already approved)
2. Deploy Scout locally and run your product's multimodal test suite
3. Compare function calling quality against Mistral Small 4 and Qwen 3.6
4. If using Llama 4, add "Built with Llama 4" attribution to your product docs
5. Document the license compliance checklist in your project's legal review
