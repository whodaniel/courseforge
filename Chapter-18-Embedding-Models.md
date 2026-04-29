# Ch 18: Embedding Models

## Subtitle: The Foundation of Semantic Search — Choosing the Right Embedding Model

---

### Why Embedding Models Matter

Embedding models convert text into dense vectors that capture semantic meaning. The quality of your embeddings directly determines RAG retrieval quality, search relevance, and clustering accuracy. A better embedding model often improves downstream results more than a better LLM.

---

### Open Source Embedding Models

| Model | Params | Dimensions | Context | License | MTEB Rank | Best For |
|---|---|---|---|---|---|---|
| **nomic-embed-text-v1.5** | 137M | 768 | 8192 | Apache 2.0 | Top 10 | General purpose, long context |
| **BGE-M3** | 568M | 1024 | 8192 | MIT | Top 5 | Multi-lingual, multi-function |
| **snowflake-arctic-embed** | 334M | 768 | 512 | Apache 2.0 | Top 10 | Enterprise, high accuracy |
| **mxbai-embed-large-v1** | 334M | 1024 | 512 | Apache 2.0 | Top 10 | General purpose |
| **Qwen3-embedding-0.6B** | 600M | 1024 | 32768 | Apache 2.0 | Top 5 | Long context, cost-effective |
| **Qwen3-embedding-8B** | 8B | 4096 | 32768 | Apache 2.0 | Top 3 | Maximum quality |
| **EmbeddingGemma** | 300M | 768 | 8192 | Gemma Terms | Top 15 | Lightweight, Gemma ecosystem |

---

### Using Embedding Models

```python
from sentence_transformers import SentenceTransformer

model = SentenceTransformer("nomic-ai/nomic-embed-text-v1.5")
embeddings = model.encode(["RAG combines retrieval and generation",
                            "Vector databases store embeddings"])

print(embeddings.shape)  # (2, 768)
```

```python
# With HuggingFace
from transformers import AutoModel, AutoTokenizer
import torch

tokenizer = AutoTokenizer.from_pretrained("BAAI/bge-m3")
model = AutoModel.from_pretrained("BAAI/bge-m3")

inputs = tokenizer(["What is RAG?"], padding=True, truncation=True, return_tensors="pt")
with torch.no_grad():
    embeddings = model(**inputs).last_hidden_state[:, 0, :]
```

---

### MTEB Leaderboard

The Massive Text Embedding Benchmark (MTEB) ranks models across 7 tasks:

| Task | Description | Key Metric |
|---|---|---|
| Classification | Topic/sentiment classification | Accuracy |
| Clustering | Group similar texts | V-measure |
| Pair Classification | Paraphrase/similarity detection | AP |
| Reranking | Re-order by relevance | MAP |
| Retrieval | Document search | NDCG@10 |
| Semantic Textual Similarity | Sentence similarity | Spearman |
| Summarization | Summary quality | Spearman |

**Check the leaderboard**: `https://huggingface.co/spaces/mteb/leaderboard`

---

### Model Selection Decision Tree

```
Choosing an embedding model?
├─ Need long context (>8K)? → Qwen3-embedding-0.6B (32K context)
├─ Need multi-lingual? → BGE-M3 (100+ languages)
├─ Need maximum quality? → Qwen3-embedding-8B (top MTEB)
├─ Need small and fast? → EmbeddingGemma (300M) or nomic-embed-text
├─ Need Apache 2.0 license? → nomic-embed-text, BGE-M3, snowflake-arctic
├─ Budget constrained? → nomic-embed-text (768d, efficient)
└─ Enterprise compliance? → snowflake-arctic-embed (Apache 2.0, tested)
```

---

### Dimension vs Quality vs Speed Trade-offs

| Dimension | Storage per 1M docs | Query Latency | Quality |
|---|---|---|---|
| 384 | ~1.5 GB | Fastest | Lower |
| 768 | ~3 GB | Fast | Good |
| 1024 | ~4 GB | Medium | Better |
| 4096 | ~16 GB | Slow | Best |

```python
# Matryoshka embeddings: truncate to smaller dimensions
from sentence_transformers import SentenceTransformer

model = SentenceTransformer("nomic-ai/nomic-embed-text-v1.5")
full_embedding = model.encode(["query text"])
reduced_embedding = full_embedding[:, :256]  # Truncate to 256d
```

---

### Embedding Cost Analysis

| Model | Tokens/sec (CPU) | Tokens/sec (GPU) | Cost per 1M tokens (cloud) |
|---|---|---|---|
| nomic-embed-text | 5,000 | 50,000 | ~$0.01 |
| BGE-M3 | 3,000 | 30,000 | ~$0.02 |
| Qwen3-embedding-8B | 500 | 10,000 | ~$0.05 |
| OpenAI text-embedding-3-small | — | — | $0.02 |
| OpenAI text-embedding-3-large | — | — | $0.13 |

---

### Best Practices

1. **Always prefix queries**: Many models expect different prefixes for queries vs documents
2. **Batch encoding**: Encode in batches of 64-256 for GPU efficiency
3. **Normalize embeddings**: Use cosine similarity (normalize to unit length)
4. **Benchmark on your data**: MTEB rankings may not reflect your domain
5. **Version your embeddings**: Re-encode when switching models

```python
# nomic-embed-text requires task prefixes
model.encode(["search_query: What is RAG?"])
model.encode(["search_document: RAG combines retrieval with generation..."])
```

---

## Workbook

### EXERCISE
Download 3 embedding models (nomic-embed-text, BGE-M3, mxbai-embed-large). Embed 50 documents and 10 queries. For each model, compute retrieval accuracy (how often the correct document is in the top 5 results). Compare quality, speed, and memory usage.

### PLAN
Design your embedding strategy: 1) Determine your text types (queries, documents, code), 2) Choose models based on language, context, and license needs, 3) Benchmark 3+ models on your domain-specific data, 4) Select based on quality/cost/speed trade-off, 5) Implement with batching and caching, 6) Set up re-embedding pipeline for model upgrades.

### DECISION
For most applications: Use nomic-embed-text-v1.5 (Apache 2.0, 8K context, top MTEB, small). For multi-lingual: Use BGE-M3. For maximum quality regardless of cost: Use Qwen3-embedding-8B. For long documents (>8K): Use Qwen3-embedding-0.6B with 32K context.

### CHECKLIST
- [ ] 3+ embedding models benchmarked on domain data
- [ ] Query prefix requirements documented for chosen model
- [ ] Batch encoding implemented for throughput
- [ ] Embedding dimensions and storage requirements calculated
- [ ] Cosine similarity normalization applied
- [ ] Re-embedding pipeline planned for model upgrades

### ACTION ITEM
1. Install sentence-transformers and download 3 candidate models
2. Embed 50+ documents and 10 test queries with each model
3. Compute top-5 retrieval accuracy for each model on your data
4. Select the model with the best quality/cost trade-off
5. Implement production embedding pipeline with batching and caching
