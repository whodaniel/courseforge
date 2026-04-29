# Chapter 10: Quantization & Optimization

## Compress Models Without Destroying Quality

Quantization reduces model precision from FP32/FP16 to lower bit-widths, slashing memory and increasing throughput with minimal quality loss. Understanding which method to use—and when—is critical for production deployment.

---

## Quantization Methods Overview

| Method | Bits | Format | Creator | Quality Retention | Memory Savings | Speed Impact |
|--------|------|--------|---------|-------------------|---------------|-------------|
| FP16 | 16 | Native | — | 100% (baseline) | 0% | Baseline |
| FP8 | 8 | Native | NVIDIA/AMD | 98-99% | 50% | 1.2-1.5x faster |
| INT8 | 8 | Native | Various | 97-99% | 50% | Faster on Ampere+ |
| GPTQ | 4 | .pt/gguf | IST-DASLab | 95-98% | 75% | Similar or faster |
| AWQ | 4 | .pt | MIT | 96-98% | 75% | 1.1-1.2x faster |
| GGUF Q4_K_M | ~4.5 | .gguf | llama.cpp | 95-97% | ~72% | CPU-optimized |
| GGUF Q5_K_M | ~5.5 | .gguf | llama.cpp | 97-99% | ~65% | CPU-optimized |
| GGUF Q8_0 | 8 | .gguf | llama.cpp | 99%+ | 50% | CPU-optimized |
| INT4 | 4 | Native | Various | 93-96% | 75% | Faster on hardware |

---

## Method Deep Dives

### GGUF (llama.cpp format)

The standard for CPU and edge inference. Multiple quantization levels in one file format:

```bash
# Convert HF model to GGUF
python convert_hf_to_gguf.py meta-llama/Llama-3.1-8B-Instruct --outfile model.gguf

# Quantize to Q4_K_M
./llama-quantize model.gguf model-Q4_K_M.gguf Q4_K_M
```

**When to use GGUF**: Local inference with Ollama/llama.cpp, CPU-only machines, edge devices, maximum portability.

### GPTQ (Grid-Plane-Train Quantization)

Post-training quantization using Hessian-based error correction:

```python
from auto_gptq import AutoGPTQForCausalLM, BaseQuantizeConfig

quantize_config = BaseQuantizeConfig(bits=4, group_size=128, desc_act=True)
model = AutoGPTQForCausalLM.from_pretrained("meta-llama/Llama-3.1-8B", quantize_config)
model.quantize(calibration_data)
model.save_quantized("llama-3.1-8b-gptq-4bit")
```

**When to use GPTQ**: GPU inference with vLLM, when you need a GPU-optimized 4-bit format, when `desc_act=True` quality matters.

### AWQ (Activation-aware Weight Quantization)

Preserves salient weights identified by activation magnitudes:

```python
from awq import AutoAWQForCausalLM

model = AutoAWQForCausalLM.from_pretrained("meta-llama/Llama-3.1-8B")
tokenizer = AutoTokenizer.from_pretrained("meta-llama/Llama-3.1-8B")
model.quantize(tokenizer, quant_config={"zero_point": True, "q_group_size": 128, "w_bit": 4})
model.save_quantized("llama-3.1-8b-awq-4bit")
```

**When to use AWQ**: GPU inference with vLLM (best supported), when you want the best quality/speed ratio at 4-bit.

### FP8 (Float8)

Native hardware-supported 8-bit floating point on H100/MI300X:

```bash
vllm serve meta-llama/Llama-3.1-70B --quantization fp8
```

**When to use FP8**: H100 or MI300X GPUs, when you want 2x memory savings with minimal quality loss, when hardware natively supports it.

### BitsAndBytes

HuggingFace's default quantization for `load_in_4bit` / `load_in_8bit`:

```python
from transformers import AutoModelForCausalLM

model = AutoModelForCausalLM.from_pretrained(
    "meta-llama/Llama-3.1-8B",
    load_in_4bit=True,
    bnb_4bit_quant_type="nf4",
    bnb_4bit_compute_dtype=torch.bfloat16
)
```

**When to use BitsAndBytes**: Quick prototyping in Transformers, fine-tuning with QLoRA, when you need on-the-fly quantization without pre-converted checkpoints.

---

## vLLM Quantization Support

| Method | vLLM Flag | Pre-quantized Model Required | GPU Only |
|--------|-----------|------------------------------|---------|
| AWQ | `--quantization awq` | Yes (search HF Hub) | Yes |
| GPTQ | `--quantization gptq` | Yes | Yes |
| FP8 | `--quantization fp8` | Optional (can auto-quant) | Yes (H100/MI300X) |
| INT8 | `--quantization int8` | No | Yes |
| BitsAndBytes | `--quantization bitsandbytes` | No | Yes |

---

## Quality vs Speed vs Memory Trade-offs

**Memory calculation:**
```
Model memory (GB) ≈ params × bytes_per_weight / 1e9

FP16: 7B model = 14 GB
AWQ-4bit: 7B model = ~4 GB
FP8: 7B model = ~7 GB
GGUF-Q4_K_M: 7B model = ~4.4 GB
```

**Decision matrix by priority:**

| Priority | Method | Why |
|----------|--------|-----|
| Max quality | FP16 or FP8 | Minimal precision loss |
| Best quality at 4-bit | AWQ | Activation-aware preserves salient weights |
| Best compatibility | GGUF Q4_K_M | Runs everywhere (CPU, GPU, edge) |
| Fastest GPU inference | AWQ or FP8 | Hardware-accelerated dequant |
| Quick prototyping | BitsAndBytes | No pre-converted model needed |
| Fine-tuning (QLoRA) | BitsAndBytes NF4 | Standard for QLoRA training |

---

## Quantization Quality Benchmarks (Llama-3.1-70B)

| Quantization | MMLU | HumanEval | GSM8K | Memory (GB) |
|-------------|------|-----------|-------|-------------|
| FP16 | 82.0 | 81.7 | 88.4 | 140 |
| FP8 | 81.7 | 81.2 | 87.9 | 70 |
| AWQ-4bit | 80.9 | 79.5 | 86.2 | 36 |
| GPTQ-4bit | 80.5 | 78.8 | 85.6 | 36 |
| GGUF-Q4_K_M | 80.1 | 78.1 | 85.0 | 38 |

> Figures are representative; actual results vary by calibration data and implementation.

---

## Workbook

### EXERCISE
Take a model (e.g., Llama-3.1-8B) and compare at least 2 quantization levels. Run the same 10 evaluation prompts through FP16, Q4_K_M (via Ollama), and AWQ-4bit (via vLLM). Score quality on a 1-5 scale and record memory usage and tokens/second.

### PLAN
Build your quantization plan: (1) List your deployment targets (GPU type, CPU-only, edge), (2) Determine your quality floor (acceptable quality loss %), (3) Calculate memory budget per instance, (4) Select quantization method per deployment target, (5) Source or create quantized checkpoints, (6) Run quality benchmarks before deploying.

### DECISION
**Which quantization for your use case:**

```
Quantization needed?
├── Running locally (CPU/Mac)? → GGUF via Ollama
│   ├── Enough RAM for Q5? → Q5_K_M (best quality)
│   └── Tight on RAM? → Q4_K_M (default)
├── GPU inference with vLLM?
│   ├── Have H100/MI300X? → FP8 (best speed/quality)
│   ├── Need 4-bit for memory? → AWQ (best vLLM support)
│   └── Only GPTQ available? → GPTQ (slightly lower quality)
├── Fine-tuning? → BitsAndBytes NF4 (QLoRA standard)
└── No GPU, need on-the-fly? → BitsAndBytes load_in_4bit
```

### CHECKLIST
- [ ] Quantization method selected for each deployment target
- [ ] Memory budget calculated for each quantization level
- [ ] Quality benchmarks run on your specific use-case prompts
- [ ] Pre-quantized models sourced from HF Hub or created
- [ ] vLLM or Ollama configured with correct quantization flag
- [ ] Throughput benchmarked at target quantization

### ACTION ITEM
1. Calculate your memory budget: `available_gpu_memory × 0.9 / bytes_per_weight`
2. Find pre-quantized models on HF Hub (search `awq` or `gptq` tags)
3. Benchmark quality on 20 domain-specific prompts at each quantization level
4. Choose the lowest quantization that meets your quality floor
5. Document the quality vs memory trade-off for your team
