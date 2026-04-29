# Chapter 7: vLLM — Production Inference at Scale

## Serving Open Models at Production Throughput

vLLM is the de facto open-source inference engine for LLMs, delivering near-optimal GPU utilization through PagedAttention and continuous batching. It powers production deployments at scale with an OpenAI-compatible API, making it the fastest path from model weights to production API.

---

## PagedAttention: The Core Innovation

Traditional LLM serving allocates contiguous GPU memory for each request's KV cache, leading to severe fragmentation. PagedAttention borrows from OS virtual memory:

| Concept | OS Virtual Memory | PagedAttention |
|---------|------------------|----------------|
| Unit | Page | KV block (e.g., 16 tokens) |
| Mapping | Page table | Block table per sequence |
| Fragmentation | External fragmentation | Eliminated |
| Sharing | Copy-on-write | KV cache sharing for prefixes |

**Result**: GPU memory utilization jumps from ~20-40% (static batching) to >90%.

---

## Continuous Batching

Unlike static batching (wait for all sequences in a batch to complete), continuous batching:

1. New requests join the batch as slots free up
2. Completed sequences release slots immediately
3. Iteration-level scheduling, not request-level

```
Static:   [====A====][====B====]         [==C==]  → idle gaps
Continuous: [===A===][===B===][=C=]      → constant throughput
```

This delivers 2-4x throughput improvement in real-world workloads.

---

## Installation

**pip (recommended with uv):**
```bash
uv pip install vllm --torch-backend auto
```

**Docker:**
```bash
docker run --runtime nvidia --gpus all \
  -v ~/.cache/huggingface:/root/.cache/huggingface \
  -p 8000:8000 \
  vllm/vllm-openai:latest \
  --model meta-llama/Llama-4-Maverick-17B-128E
```

**From source:**
```bash
git clone https://github.com/vllm-project/vllm.git
cd vllm && pip install -e .
```

---

## Hardware Support Matrix

| Hardware | Backend | Status | Notes |
|----------|---------|--------|-------|
| NVIDIA GPU | CUDA | Production | Full feature support |
| AMD GPU | ROCm | Production | MI250, MI300X |
| Intel GPU | XPU | Stable | Arc, Data Center Max |
| CPU | CPU | Experimental | Slow, dev only |
| Google TPU | TPU | Stable | TPU v5e, v5p |
| Huawei Ascend | Ascend | Community | A910B |
| Apple Silicon | MPS | Experimental | M1/M2/M3/M4 |

---

## Launching a Model

**Basic serve:**
```bash
vllm serve meta-llama/Llama-4-Maverick-17B-128E
```

**With options:**
```bash
vllm serve meta-llama/Llama-4-Maverick-17B-128E \
  --host 0.0.0.0 \
  --port 8000 \
  --tensor-parallel-size 4 \
  --max-model-len 8192 \
  --gpu-memory-utilization 0.95 \
  --quantization awq
```

**OpenAI-compatible API (automatic):**
```python
from openai import OpenAI

client = OpenAI(base_url="http://localhost:8000/v1", api_key="empty")
response = client.chat.completions.create(
    model="meta-llama/Llama-4-Maverick-17B-128E",
    messages=[{"role": "user", "content": "Explain PagedAttention"}],
    max_tokens=256
)
```

---

## Quantization Support

| Method | Bits | Memory Reduction | Quality Loss | Speed Impact | Command Flag |
|--------|------|-----------------|--------------|-------------|-------------|
| FP8 | 8 | 2x | Minimal | 1.2-1.5x faster | `--quantization fp8` |
| AWQ | 4 | 4x | Low | 1.1x faster | `--quantization awq` |
| GPTQ | 4 | 4x | Low-Medium | Similar | `--quantization gptq` |
| INT8 | 8 | 2x | Minimal | Faster on Ampere+ | `--quantization int8` |
| BITSANDBYTES | 4/8 | 2-4x | Varies | Slower | `--quantization bitsandbytes` |

---

## Performance Benchmarks (Single A100, Llama-3.1-70B)

| Configuration | Throughput (tok/s) | Latency P50 (ms) | Latency P99 (ms) |
|--------------|-------------------|------------------|------------------|
| FP16, TP=2 | 2,100 | 85 | 320 |
| AWQ, TP=1 | 1,800 | 95 | 380 |
| FP8, TP=1 | 2,400 | 70 | 280 |

---

## Ecosystem Tools

| Tool | Purpose | Integration |
|------|---------|-------------|
| AIBrix | Production orchestration | Kubernetes + vLLM |
| GuideLLM | Benchmarking & evaluation | Automates load tests |
| LLM Compressor | Model compression | Produces quantized checkpoints |
| Production Stack | Full serving stack | vLLM + routing + monitoring |
| Semantic Router | Request routing | Routes to right model/instance |
| Speculators | Speculative decoding | 2-3x latency reduction |

---

## Key Configuration Parameters

```bash
--max-model-len 32768        # Max sequence length
--gpu-memory-utilization 0.95 # GPU memory fraction (default 0.9)
--max-num-seqs 256           # Max concurrent sequences
--tensor-parallel-size 4     # Number of GPUs for TP
--pipeline-parallel-size 2   # Number of GPUs for PP
--swap-space 4               # CPU swap space (GB)
--enable-prefix-caching      # Automatic prefix caching
--enable-chunked-prefill     # Overlap prefill & decode
```

---

## Workbook

### EXERCISE
Deploy a quantized Llama model with vLLM. Start with `vllm serve` on a local GPU or cloud instance. Test with the OpenAI-compatible endpoint using `curl` and the Python client. Compare throughput between FP16 and AWQ quantization using 10 concurrent requests.

### PLAN
Map your production inference requirements: (1) List your target models and their parameter counts, (2) Calculate GPU memory needs using `model_params × bytes_per_param / gpu_count`, (3) Choose quantization strategy based on quality tolerance, (4) Set tensor-parallel size to fill your GPU cluster, (5) Configure `--max-num-seqs` based on expected concurrency.

### DECISION
**When to use vLLM vs alternatives:**

```
Need production serving?
├── Yes → vLLM
│   ├── Need OpenAI-compat API? → vLLM serve (built-in)
│   ├── Need speculative decoding? → vLLM + Speculators
│   └── Need Kubernetes orchestration? → AIBrix + vLLM
├── Local dev only? → Ollama (Ch 8)
└── Need ultra-low latency? → Groq/TensorRT-LLM
```

### CHECKLIST
- [ ] vLLM installed and serving a model on target hardware
- [ ] OpenAI-compatible endpoint tested with Python client
- [ ] Quantization method selected based on quality/speed trade-off
- [ ] `--gpu-memory-utilization` tuned for your GPU
- [ ] Prefix caching enabled for repeated prompt patterns
- [ ] Health check endpoint (`/health`) monitored
- [ ] Concurrent request benchmark completed

### ACTION ITEM
1. Deploy vLLM with your chosen model and quantization
2. Run a baseline benchmark: `python -m vllm.entrypoints.openai.api_server` + load test
3. Document your throughput (tok/s) and P99 latency under expected concurrency
4. Configure `--enable-prefix-caching` if you have repeated system prompts
5. Set up monitoring on `/health` and `/metrics` endpoints
