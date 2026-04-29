# Chapter 6: The Long Tail — Mistral, Phi, Granite, GLM & Emerging Models

## Specialist Models, Enterprise Picks, and the Next Wave

The frontier and high tiers dominate headlines, but real products often need something more specific: a model that's great at function calling, one that fits on a phone, or one built for enterprise compliance. This chapter covers the models that fill those gaps — and the emerging contenders that could reshape the landscape.

---

## Mistral — The European Contender

Mistral has carved a distinct niche: Apache 2.0 models with production-grade reliability and the best function calling in open AI.

### Current Mistral Lineup

| Model | Params | Context | License | Key Feature |
|-------|--------|---------|---------|-------------|
| Mistral Large 3 | 123B | 128K | Apache 2.0 | Commercial-grade general model |
| Mistral Small 4 | 24B | 128K | Apache 2.0 | Best-in-class function calling |
| Magistral | 24B | 128K | Apache 2.0 | Small reasoning model |
| Mistral Nemo | 12B | 128K | Apache 2.0 | Efficient mid-size model |
| Mistral 7B v0.3 | 7B | 32K | Apache 2.0 | Classic small model |

### Mistral Small 4 — The Function Calling Champion

| Spec | Detail |
|------|--------|
| **Params** | 24B dense |
| **Context** | 128K |
| **License** | Apache 2.0 |
| **Function calling accuracy** | 93.2% (best in class for open models) |
| **VRAM (INT4)** | ~12GB — single RTX 4090 |
| **HuggingFace ID** | `mistralai/Mistral-Small-4` |

```python
from openai import OpenAI

client = OpenAI(base_url="http://localhost:8000/v1", api_key="unused")

tools = [
    {
        "type": "function",
        "function": {
            "name": "create_ticket",
            "description": "Create a support ticket",
            "parameters": {
                "type": "object",
                "properties": {
                    "title": {"type": "string"},
                    "priority": {"type": "string", "enum": ["low", "medium", "high", "critical"]},
                    "description": {"type": "string"},
                    "assignee": {"type": "string"}
                },
                "required": ["title", "priority"]
            }
        }
    }
]

response = client.chat.completions.create(
    model="mistralai/Mistral-Small-4",
    messages=[
        {"role": "user", "content": "The production database is down! Create a critical ticket for the on-call engineer."}
    ],
    tools=tools,
    tool_choice="auto",
)
print(response.choices[0].message.tool_calls[0].function.arguments)
# Reliable structured JSON output — Mistral Small 4's core strength
```

### When to Choose Mistral

| Scenario | Best Mistral Model | Why |
|----------|-------------------|-----|
| Tool/API-heavy product | Mistral Small 4 | 93.2% function calling accuracy |
| Need large general model | Mistral Large 3 | Apache 2.0, 123B params |
| Reasoning without R1 overhead | Magistral | 24B reasoning model, Apache 2.0 |
| Lightweight API backend | Mistral Nemo (12B) | Efficient, Apache 2.0 |

---

## Phi-4 — Microsoft's Small Model Powerhouse

Microsoft's Phi series consistently punches above its weight class. Phi-4 (14B) outperforms many 30B+ models on reasoning tasks.

| Model | Params | License | Key Feature | VRAM (INT4) |
|-------|--------|---------|-------------|-------------|
| Phi-4 | 14B | MIT | Reasoning at small size | ~7GB |
| Phi-4-reasoning | 14B | MIT | Specialized reasoning model | ~7GB |
| Phi-4-mini | 3.8B | MIT | Function calling + small | ~2GB |

### Phi-4's Unique Value: MIT License + Small Size + Strong Reasoning

Phi-4 is the most permissively licensed capable model available. MIT license means zero restrictions — no attribution requirements, no MAU caps, no competitive use clauses. This matters for:

- **White-label products** where you don't want to display "Built with X"
- **Embedded systems** where license text display is impractical
- **Competitive products** where Llama's license would block you

```bash
# Quick start with Phi-4
ollama pull phi4:14b
ollama run phi4:14b "Debug this Python function: def add(a, b): return a - b"

# Phi-4-mini for edge/mobile
ollama pull phi4:mini
ollama run phi4:mini "What's the weather function signature for get_forecast(city, days)?"
```

---

## Granite 4 — IBM's Enterprise Play

IBM's Granite models target enterprise deployments with a focus on tool calling, compliance, and IBM ecosystem integration.

| Model | Params | License | Key Feature |
|-------|--------|---------|-------------|
| Granite 4-3B | 3B | Apache 2.0 | Enterprise tool calling |
| Granite 4-1B | 1B | Apache 2.0 | Lightweight enterprise |
| Granite 4-350M | 350M | Apache 2.0 | Ultra-small for embedded |

### When Granite Wins

- **IBM Cloud deployments** — native integration with watsonx.ai
- **Regulated industries** — IBM's compliance certifications
- **Constrained environments** — 350M to 3B params fits almost anywhere
- **Enterprise tool calling at the edge** — Granite 4-3B handles structured tool use well at small size

---

## GLM-5.1 — Zhipu's Frontier Entry

| Spec | Detail |
|------|--------|
| **Org** | Z-AI / Zhipu AI |
| **Params** | 754B |
| **Context** | 128K |
| **Multimodal** | Yes |
| **License** | Apache 2.0 |
| **HuggingFace ID** | `ZhipuAI/GLM-5.1` |

GLM-5.1 is a frontier-class model from China that's less known in Western markets but competitive with DeepSeek V4 Pro and Llama 4 Maverick. Its Apache 2.0 license and multimodal capabilities make it a viable alternative when you want frontier quality without Llama's license restrictions.

---

## Nemotron 3 — NVIDIA's MoE Offering

| Spec | Detail |
|------|--------|
| **Org** | NVIDIA |
| **Architecture** | MoE |
| **License** | NVIDIA Open Model License |
| **Key Feature** | Reasoning-optimized MoE models |
| **Best For** | NVIDIA GPU deployments, TensorRT-LLM integration |

Nemotron is optimized for NVIDIA's inference stack (TensorRT-LLM, NVIDIA NIM). If you're running on NVIDIA infrastructure and want maximum GPU utilization, Nemotron + TensorRT-LLM is a tight integration. The NVIDIA license is more restrictive than Apache 2.0.

---

## Emerging Models to Watch (2026)

| Model | Org | Why It Matters |
|-------|-----|---------------|
| MiMo V2.5 Pro | Xiaomi | 1T MoE frontier model from hardware company |
| LFM2 | Liquid | On-device hybrid models (new architecture) |
| SmolLM2 | HuggingFace | Smallest viable models (135M-1.7B), Apache 2.0 |

---

## Specialist Models Quick Reference

### Embedding Models (see Chapter 18)

| Model | License | Best For |
|-------|---------|----------|
| nomic-embed-text | Apache 2.0 | General purpose, 8K context |
| BGE-M3 | Apache 2.0 | Multilingual, multi-function |
| snowflake-arctic-embed | Apache 2.0 | Enterprise search |
| mxbai-embed-large | Apache 2.0 | High quality at size |
| Qwen3-embedding | Apache 2.0 | Qwen ecosystem integration |
| EmbeddingGemma | Gemma | Google ecosystem |

### Safety Models (see Chapter 21)

| Model | License | Purpose |
|-------|---------|---------|
| Llama Guard 3 | Llama License | Content safety classification |
| ShieldGemma | Gemma | Safety evaluation |

### Image Generation

| Model | License | Best For |
|-------|---------|----------|
| Stable Diffusion 3.5 | Stability Community | General image generation |
| FLUX | Various | High-quality generation |
| SDXL | OpenRAIL | Established ecosystem |

### Video Generation

| Model | License | Best For |
|-------|---------|----------|
| LTX-2.3 | Lightricks License | Short-form video generation |
| CogVideoX | Apache 2.0 | Open video generation |

---

## The Model Selection Decision Matrix

| Your Priority | Best Model | Runner-Up | Edge Case |
|--------------|-----------|-----------|-----------|
| Best quality, no restrictions | DeepSeek V4 Pro | GLM-5.1 | Kimi K2.6 |
| Best efficiency (quality/$) | Qwen 3.6-35B-A3B | Phi-4 | Granite 4-3B |
| Best function calling | Mistral Small 4 | Gemma 4-31B | Phi-4-mini |
| Best reasoning (open) | DeepSeek R1-671B | QwQ-32B | Phi-4-reasoning |
| Best multimodal | Llama 4 Maverick | Gemma 4-31B | Kimi K2.6 |
| Best license (MIT) | Phi-4 | DeepSeek R1 (small sizes) | — |
| Best for Apple Silicon | Gemma 4 via MLX | Qwen via MLX | Phi-4 via MLX |
| Best for enterprise/compliance | Granite 4 | Gemma 4 (indemnification) | Mistral Large 3 |
| Smallest viable model | SmolLM2-1.7B | Granite 4-350M | Gemma 4-E2B |
| On-device function calling | Phi-4-mini (3.8B) | Granite 4-3B | Gemma 4-E4B |

---

## Workbook

### EXERCISE
Test three specialist models for your product's most critical task: (1) Mistral Small 4 for function calling, (2) Phi-4 for reasoning at small size, (3) one edge model (Phi-4-mini or Granite 4-3B). Define a realistic task for each and compare output quality, latency, and VRAM usage.

### PLAN
Fill in your complete model stack — often, products need multiple models:

| Component | Model | Size | License | Cost/Month |
|-----------|-------|------|---------|------------|
| Primary chat/routing | | | | |
| Function calling | | | | |
| Reasoning (when needed) | | | | |
| Embeddings | | | | |
| Safety/moderation | | | | |
| Edge/on-device (if any) | | | | |

### DECISION
**Single model vs multi-model stack**: Should your product use one general model (like Gemma 4-31B for everything) or specialized models for each task (Mistral Small 4 for tools, R1 for reasoning, etc.)? Consider: latency, cost, maintenance complexity, and output quality.

### CHECKLIST
- [ ] I have evaluated Mistral Small 4's function calling for my product's tool definitions
- [ ] I understand Phi-4's MIT license advantage and when it matters
- [ ] I have considered Granite 4 for any enterprise/compliance requirements
- [ ] I have identified any specialist models (embedding, safety, image) my product needs
- [ ] I have a complete model stack plan with license compatibility verified

### ACTION ITEM
1. Test Mistral Small 4's function calling accuracy with your product's tool schema
2. Benchmark Phi-4 vs Qwen 3.6-27B on reasoning tasks at your quality threshold
3. If considering edge deployment, test Phi-4-mini and Granite 4-3B on target hardware
4. Create a `model-stack.md` document mapping every model in your planned architecture
5. Verify license compatibility across all models in your stack (especially if mixing Apache 2.0, MIT, Gemma, and Llama licenses)
