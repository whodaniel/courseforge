# Ch 19: RAG Architecture

## Subtitle: From Basic Retrieval to Production RAG Systems

---

### The RAG Pipeline

RAG (Retrieval-Augmented Generation) connects LLMs to external knowledge. The core pipeline:

```
Query → Retrieve → Augment → Generate
         ↑
  Load → Chunk → Embed → Index
```

---

### Basic RAG Implementation

```python
from llama_index.core import VectorStoreIndex, SimpleDirectoryReader, Settings
from llama_index.core.node_parser import SentenceSplitter

documents = SimpleDirectoryReader("./data").load_data()
nodes = SentenceSplitter(chunk_size=512, chunk_overlap=50).get_nodes_from_documents(documents)
index = VectorStoreIndex(nodes)
query_engine = index.as_query_engine(similarity_top_k=5)
response = query_engine.query("What are the key findings?")
```

| Step | Component | Options |
|---|---|---|
| Load | Document loader | SimpleDirectoryReader, LlamaHub (160+) |
| Chunk | Node parser | Sentence, Token, Semantic, Markdown |
| Embed | Embedding model | nomic-embed-text, BGE-M3, etc. (Ch 18) |
| Index | Vector store | Chroma, Qdrant, pgvector (Ch 17) |
| Retrieve | Retriever | Vector, Keyword, Hybrid |
| Generate | LLM + context | Llama, Qwen, Gemma via vLLM/Ollama |

---

### Advanced RAG: Reranking

Reranking applies a cross-encoder to re-score retrieved documents, dramatically improving relevance:

```python
from llama_index.postprocessor.cohere_rerank import CohereRerank
from llama_index.postprocessor.sentence_transformers import SentenceTransformerRerank

query_engine = index.as_query_engine(
    similarity_top_k=20,
    node_postprocessors=[SentenceTransformerRerank(
        model="cross-encoder/ms-marco-MiniLM-L-2-v2", top_n=5
    )]
)
```

| Reranker | Latency Added | Quality Gain | Cost |
|---|---|---|---|
| Cohere Rerank | ~50ms | 15-25% | $0.002/search |
| Cross-encoder (local) | ~20ms | 10-20% | Free (GPU needed) |
| ColBERT | ~30ms | 15-25% | Free (GPU needed) |
| LLM-as-judge | ~2s | 20-30% | Token cost |

---

### Advanced RAG: Hybrid Search

Combine vector search (semantic) with keyword search (exact match):

```python
from llama_index.core.retrievers import QueryFusionRetriever

vector_retriever = index.as_retriever(similarity_top_k=10)
keyword_retriever = index.as_retriever(similarity_top_k=10, mode="keyword")

hybrid = QueryFusionRetriever(
    [vector_retriever, keyword_retriever],
    num_queries=1,
    mode="reciprocal_rerank"
)
```

---

### Advanced RAG: Query Transformation

Transform user queries to improve retrieval:

| Technique | How It Works | When to Use |
|---|---|---|
| HyDE | Generate hypothetical answer, embed that | Short, vague queries |
| Query decomposition | Break complex query into sub-queries | Multi-part questions |
| Query expansion | Add synonyms/related terms | Domain-specific terminology |
| Step-back prompting | Abstract to broader question | Specific queries missing context |
| Rewrite-Retrieve-Read | LLM rewrites query first | Conversational, ambiguous queries |

```python
# HyDE implementation
hyde_prompt = "Write a passage that answers: {query}"
hypothetical_doc = llm.predict(hyde_prompt.format(query=user_query))
embedding = embed_model.encode(hypothetical_doc)
results = vector_store.search(embedding, top_k=5)
```

---

### Context Engineering

Managing the context window is critical for RAG quality:

| Technique | Purpose | Implementation |
|---|---|---|
| Context window budget | Limit total context size | `max_context_tokens - response_tokens` |
| Relevance scoring | Rank by relevance, keep top-N | Reranking or LLM scoring |
| Deduplication | Remove redundant passages | Embedding similarity threshold |
| Recency weighting | Prefer recent documents | Boost by recency in metadata |
| Source attribution | Cite sources in response | Require model to reference [1], [2] |

---

### Context Rot (Chroma Research)

Context rot occurs when retrieved documents are tangentially related but not truly relevant, degrading generation quality:

| Symptoms | Cause | Solution |
|---|---|---|
| Irrelevant details in response | Too many low-relevance chunks | Reduce top_k, add reranking |
| Contradictory information | Multiple sources disagree | Source verification, confidence scoring |
| Hallucinated connections | Model bridges unrelated chunks | Stricter relevance threshold |
| Response bloat | Model uses all retrieved context | Context compression, summarization |

```python
# Mitigate context rot
query_engine = index.as_query_engine(
    similarity_top_k=5,           # Fewer, more relevant chunks
    node_postprocessors=[
        reranker,                  # Re-score for relevance
        SimilarityPostprocessor(similarity_cutoff=0.7)  # Hard threshold
    ]
)
```

---

### Production RAG Patterns

| Pattern | Architecture | Use Case |
|---|---|---|
| Simple RAG | Query → Vector search → Generate | FAQs, documentation |
| RAG + Reranking | Query → Search → Rerank → Generate | High-accuracy requirements |
| Hybrid RAG | Query → Vector + Keyword → Fuse → Generate | Mixed query types |
| Multi-index RAG | Query → Route → Search correct index → Generate | Multiple data domains |
| Agentic RAG | Query → Agent decides search strategy → Iterate | Complex research tasks |
| Graph RAG | Query → Knowledge graph traversal → Generate | Relationship-heavy data |

---

## Workbook

### EXERCISE
Build 3 RAG variants over the same dataset: 1) Basic (vector search only), 2) Hybrid (vector + keyword), 3) Hybrid + Reranking. Test each with 10 queries and score answer quality 1-5. Measure retrieval precision and generation faithfulness.

### PLAN
Design your production RAG architecture: 1) Start with basic vector search, 2) Add keyword search if queries contain exact terms (names, IDs), 3) Add reranking if basic retrieval has >20% irrelevant results, 4) Add query transformation if users submit vague queries, 5) Implement context budget to prevent context rot, 6) Set up evaluation pipeline.

### DECISION
Start simple: Basic vector search with top-5 retrieval. Add complexity only when evaluation shows a gap: poor exact-match recall → add keyword search (hybrid). Low relevance in top results → add reranking. Vague user queries → add query transformation. Multiple data domains → add index routing. Always measure before and after each addition.

### CHECKLIST
- [ ] Basic RAG pipeline working with vector search
- [ ] Reranking added and improvement measured
- [ ] Hybrid search tested if exact-match queries exist
- [ ] Context budget implemented (max tokens in context)
- [ ] Context rot mitigation (similarity cutoff, dedup)
- [ ] Evaluation pipeline established for A/B testing

### ACTION ITEM
1. Build a basic RAG pipeline with your chosen vector store and embedding model
2. Evaluate on 10 test queries — record baseline quality scores
3. Add reranking and re-evaluate — measure improvement
4. Add hybrid search if needed and re-evaluate
5. Implement context rot prevention (similarity cutoff, context budget)
