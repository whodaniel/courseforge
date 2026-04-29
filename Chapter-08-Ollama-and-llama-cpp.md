# Chapter 8: Ollama & llama.cpp — Local Model Running

## Run Open Models on Your Machine

Local inference is the foundation of the open-source AI ecosystem. Ollama makes it trivial—`ollama run llama3.1` and you're chatting with Llama 3.1 locally. Under the hood, it uses llama.cpp's GGUF format for efficient CPU and GPU inference across every major platform.

---

## Ollama — The Easiest Way to Run Models Locally

**Install:**
```bash
# macOS
brew install ollama

# Linux
curl -fsSL https://ollama.com/install.sh | sh

# Windows
# Download from https://ollama.com/download/windows
```

**Run a model:**
```bash
ollama run llama3.1           # 8B parameters, Q4_K_M
ollama run deepseek-r1        # DeepSeek R1 distilled
ollama run llama3.1:70b       # 70B parameters
ollama run gemma3:4b          # Gemma 3 4B
ollama run mistral:7b         # Mistral 7B
```

100+ models available from the Ollama library with one command.

---

## GGUF Quantization Formats

GGUF is the file format powering llama.cpp and Ollama. Quantization trades precision for memory/speed:

| Format | Bits/Weight | Quality | Memory (7B model) | Best For |
|--------|------------|---------|-------------------|----------|
| Q8_0 | 8 | Excellent | ~7.7 GB | Max quality, enough RAM |
| Q5_K_M | 5 | Very Good | ~5.1 GB | Best quality/speed balance |
| Q4_K_M | 4 | Good | ~4.4 GB | Default, most popular |
| Q4_0 | 4 | Fair | ~4.0 GB | Fastest, lower quality |
| Q3_K_M | 3 | Acceptable | ~3.5 GB | Low-memory devices |
| Q2_K | 2 | Degraded | ~2.8 GB | Emergency only |

**Rule of thumb**: Q4_K_M is the default for good reason. Step up to Q5_K_M if you have the RAM. Step down to Q3_K_M only on constrained devices.

---

## Ollama Key Commands

```bash
ollama list                    # List downloaded models
ollama pull llama3.1           # Download without running
ollama run llama3.1:70b        # Run specific tag
ollama create mymodel -f Modelfile  # Create custom model
ollama rm llama3.1             # Delete a model
ollama show llama3.1           # Show model details
ollama serve                   # Start API server (port 11434)
```

**API mode (OpenAI-compatible):**
```bash
# Start the server
ollama serve

# Query it
curl http://localhost:11434/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "llama3.1",
    "messages": [{"role": "user", "content": "Hello"}]
  }'
```

---

## Custom Modelfile

Create specialized models with system prompts and parameters:

```dockerfile
# Modelfile
FROM llama3.1

SYSTEM """You are a senior Python engineer. Provide concise, production-ready code. Always include type hints and docstrings."""

PARAMETER temperature 0.3
PARAMETER top_p 0.9
PARAMETER num_ctx 8192
```

```bash
ollama create python-engineer -f Modelfile
ollama run python-engineer
```

---

## llama.cpp — The C++ Foundation

llama.cpp is the engine under Ollama's hood. Use it directly when you need:

- Maximum control over inference parameters
- Server mode with custom hardware configurations
- Python bindings for integration into apps
- Support for non-standard architectures

**Build:**
```bash
git clone https://github.com/ggerganov/llama.cpp
cd llama.cpp
make -j  # CPU only
# Or with CUDA:
make LLAMA_CUDA=1 -j
```

**Server mode:**
```bash
./llama-server \
  -m models/llama-3.1-8b-q4_k_m.gguf \
  --host 0.0.0.0 \
  --port 8080 \
  -ngl 99 \        # GPU layers
  -c 8192          # Context length
```

**Python bindings (llama-cpp-python):**
```bash
pip install llama-cpp-python
# With CUDA:
CMAKE_ARGS="-DGGML_CUDA=on" pip install llama-cpp-python
```

```python
from llama_cpp import Llama

llm = Llama(model_path="llama-3.1-8b-q4_k_m.gguf", n_gpu_layers=-1)
output = llm("Explain quantum computing", max_tokens=256)
```

---

## When to Use Local vs Cloud

| Factor | Local (Ollama) | Cloud (vLLM/API) |
|--------|---------------|-------------------|
| Data privacy | Full control | Data leaves your machine |
| Cost at low volume | Free (after hardware) | Pay per token |
| Cost at high volume | Fixed hardware cost | Scales linearly |
| Model size limit | RAM/GPU constrained | Unlimited |
| Latency | Low (no network) | Network round-trip |
| Availability | Your machine uptime | 99.9% SLA |
| Setup effort | `ollama run` | API key + SDK |
| Concurrent users | 1-5 practical | Thousands |

```
Your use case:
├── Privacy-sensitive data? → Local
├── Need 70B+ models? → Cloud (unless you have 2×A100)
├── Prototyping? → Local (Ollama)
├── Production with many users? → Cloud (vLLM or API)
├── Edge/offline deployment? → Local (llama.cpp)
└── Cost-sensitive at scale? → Self-hosted vLLM
```

---

## Cross-Platform Support

| Platform | Ollama | llama.cpp | GPU Acceleration |
|----------|--------|-----------|-----------------|
| macOS | Native | Native | Metal (Apple Silicon) |
| Linux | Native | Native | CUDA, ROCm, Vulkan |
| Windows | Native | Native | CUDA, DirectML, Vulkan |
| iOS | — | Native | Metal |
| Android | — | Native | OpenCL, Vulkan |

---

## Workbook

### EXERCISE
Install Ollama, pull `llama3.1` and `gemma3:4b`. Run both and compare response quality on the same 5 prompts. Create a custom Modelfile with a system prompt for your domain. Then set up `ollama serve` and call it from a Python script using the OpenAI client library.

### PLAN
Design your local inference strategy: (1) Inventory your available hardware (RAM, GPU VRAM), (2) Calculate max model size: `VRAM × 0.8 / bytes_per_param`, (3) Select GGUF quantization level based on your quality floor, (4) Create custom Modelfiles for each role in your app, (5) Configure API server for local dev integration.

### DECISION
**Ollama vs llama.cpp:**

```
Need local inference?
├── Quick start / prototyping? → Ollama
├── Custom build / exotic hardware? → llama.cpp
├── Need Python integration? → llama-cpp-python or Ollama API
├── Need iOS/Android? → llama.cpp directly
├── Want model customization? → Ollama Modelfile
└── Need max performance tuning? → llama.cpp with manual flags
```

### CHECKLIST
- [ ] Ollama installed and running on your platform
- [ ] At least 2 models downloaded and tested
- [ ] Custom Modelfile created for your use case
- [ ] API server mode tested with external client
- [ ] Memory usage profiled for your target model size
- [ ] Local vs cloud decision documented for your product

### ACTION ITEM
1. Install Ollama and run your target model with Q4_K_M quantization
2. Benchmark tokens/second on your hardware: `ollama run llama3.1 --verbose`
3. Create a Modelfile with your product's system prompt
4. Set up `ollama serve` as your local development inference endpoint
5. Document your local hardware limits and which models fit in memory
