# Appendix D: Glossary

## Key Terms in the Open Source AI Ecosystem

---

### Model Architecture Terms

| Term | Definition |
|---|---|
| **MoE (Mixture of Experts)** | Architecture where only a subset of model parameters are active per token. Reduces compute while maintaining quality. Example: Llama-4-Maverick uses 17B active params from 128 experts. |
| **LoRA (Low-Rank Adaptation)** | Fine-tuning technique that trains small adapter matrices instead of full model weights. Reduces trainable parameters to 0.1-1% of total. |
| **QLoRA** | LoRA fine-tuning applied to a 4-bit quantized base model. Dramatically reduces memory requirements for fine-tuning. |
| **PagedAttention** | vLLM's key innovation that manages KV cache like virtual memory, eliminating GPU memory fragmentation. |
| **Continuous Batching** | vLLM's scheduling strategy where new requests join the batch as slots free up, maximizing GPU utilization. |
| **KV Cache** | Key-Value cache storing attention states for previously processed tokens, enabling efficient autoregressive generation. |
| **Tensor Parallelism (TP)** | Splitting model layers across multiple GPUs in the same machine for inference. |
| **Pipeline Parallelism (PP)** | Splitting model layers across multiple GPUs sequentially, each processing a portion of the model. |
| **Speculative Decoding** | Using a small draft model to predict tokens, verified by the large model in parallel. Can achieve 2-3x speedup. |
| **Prefix Caching** | Caching KV states for common prompt prefixes (e.g., system prompts) to skip re-computation. |

---

### Quantization Terms

| Term | Definition |
|---|---|
| **GGUF** | File format for llama.cpp, supporting multiple quantization levels in a single binary. The standard for CPU/edge inference. |
| **GPTQ** | Post-training quantization method using Hessian-based error correction. Produces 4-bit GPU-optimized models. |
| **AWQ (Activation-aware Weight Quantization)** | Quantization method that preserves salient weights identified by activation magnitudes. Best vLLM support for 4-bit. |
| **FP8** | 8-bit floating point format natively supported by H100 and MI300X GPUs. Near-lossless quality at 2x memory savings. |
| **INT8/INT4** | Integer quantization to 8-bit or 4-bit. INT4 offers 4x memory savings with moderate quality loss. |
| **Q4_K_M** | A GGUF quantization level: 4-bit with K-quantization medium. The most popular default for local inference. |
| **Q5_K_M** | GGUF quantization: 5-bit with K-quantization medium. Better quality than Q4_K_M, slightly more memory. |
| **Q8_0** | GGUF quantization: 8-bit. Near-lossless quality, 2x memory savings vs FP16. |
| **NF4 (NormalFloat4)** | 4-bit quantization used in QLoRA. Optimized for normally-distributed weights. |
| **Calibration Data** | Dataset used during quantization to measure activation statistics and minimize quality loss. |

---

### RAG and Search Terms

| Term | Definition |
|---|---|
| **RAG (Retrieval-Augmented Generation)** | Architecture that retrieves relevant documents and includes them as context for LLM generation. |
| **Embedding** | Dense vector representation of text that captures semantic meaning. Used for similarity search. |
| **Vector Database** | Database optimized for storing and searching high-dimensional vectors (embeddings). Examples: Chroma, Qdrant, Milvus. |
| **Semantic Search** | Search based on meaning (embeddings) rather than exact keyword match. |
| **Hybrid Search** | Combining vector search (semantic) with keyword search (BM25/TF-IDF) for better recall. |
| **Reranking** | Applying a cross-encoder model to re-score retrieved documents for higher precision. |
| **Context Rot** | Degradation in generation quality caused by including tangentially relevant but unhelpful context. Identified by Chroma research. |
| **Chunking** | Splitting documents into smaller pieces for embedding and retrieval. Common sizes: 256-1024 tokens. |
| **HyDE (Hypothetical Document Embedding)** | RAG technique that generates a hypothetical answer to the query, then embeds that for retrieval. |
| **Top-K** | Number of documents retrieved from the vector store. Typical values: 3-10. |
| **MTEB (Massive Text Embedding Benchmark)** | Standard benchmark for evaluating embedding models across 7 tasks. |

---

### Agent and Orchestration Terms

| Term | Definition |
|---|---|
| **Agent** | LLM system that can use tools, plan, and take actions autonomously. |
| **MCP (Model Context Protocol)** | Open protocol for connecting AI models to tools and data sources. Created by Anthropic. |
| **Tool Calling** | Ability of an LLM to invoke external functions/APIs. Standardized in OpenAI API and MCP. |
| **LangGraph** | Framework for building stateful, graph-based agent workflows. Extension of LangChain. |
| **CrewAI** | Multi-agent framework where agents have roles, goals, and backstories. |
| **Teleprompter** | DSPy's automatic prompt optimizer. Generates few-shot examples and optimizes instructions. |
| **Signature** | DSPy's declarative input/output type definition for prompt programming. |
| **LCEL (LangChain Expression Language)** | LangChain's composable pipeline syntax using the pipe operator. |

---

### Infrastructure Terms

| Term | Definition |
|---|---|
| **vLLM** | Open-source inference engine with PagedAttention and continuous batching. Production-grade LLM serving. |
| **Ollama** | Tool for running LLMs locally with one command. Uses GGUF format via llama.cpp. |
| **llama.cpp** | C++ library for LLM inference. Foundation for Ollama and GGUF ecosystem. |
| **Unsloth** | Fine-tuning library that provides 2x faster LoRA training with custom CUDA kernels. |
| **PEFT** | Parameter-Efficient Fine-Tuning. HuggingFace library for LoRA, QLoRA, and adapter methods. |
| **DeepSpeed** | Microsoft's distributed training library with ZeRO optimization stages. |
| **TRL** | HuggingFace's Transformer Reinforcement Learning library for RLHF and DPO. |
| **Axolotl** | Fine-tuning framework with YAML configuration for various training methods. |

---

### Safety and Evaluation Terms

| Term | Definition |
|---|---|
| **Llama Guard** | Meta's content safety classification model. Identifies 14 hazard categories. |
| **ShieldGemma** | Google's safety evaluation model. Covers violence, hate, sexual, and harassment categories. |
| **Hallucination** | When an LLM generates plausible but factually incorrect information. |
| **Faithfulness** | RAG metric measuring whether the generated answer is grounded in the retrieved context. |
| **Red Teaming** | Systematic adversarial testing of AI systems to identify vulnerabilities and safety issues. |
| **Model Card** | Documentation describing a model's capabilities, limitations, and ethical considerations. |
