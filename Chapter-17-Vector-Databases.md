# Ch 17: Vector Databases

## Subtitle: Choosing the Right Vector Store for Your AI Application

---

### Why Vector Databases

Vector databases store and search embeddings — the numerical representations that power semantic search, RAG, and recommendation systems. Choosing the right one affects query speed, scalability, filtering, and operational complexity.

---

### Vector Database Comparison

| Database | Language | License | Stars | Key Strength | Best For |
|---|---|---|---|---|---|
| **Chroma** | Python/Rust | Apache 2.0 | 27K | Vector + full-text + regex, serverless Cloud, BYOC | Rapid prototyping, hybrid search, enterprise |
| **Qdrant** | Rust | Apache 2.0 | 22K | High performance, rich filtering | Low-latency production search |
| **Milvus** | Go/C++ | Apache 2.0 | 30K+ | Cloud-native, horizontal scale | Billion-vector deployments |
| **pgvector** | C | PostgreSQL | 14K | PostgreSQL extension, SQL queries | Existing Postgres stacks |
| **Weaviate** | Go | BSD-3 | 12K | GraphQL API, multi-modal | Multi-modal search apps |
| **LanceDB** | Rust | Apache 2.0 | 5K+ | Serverless, Lance columnar format | Embedded/edge, analytics |
| **FAISS** | C++/Python | MIT | 35K+ | In-memory, GPU-accelerated | Research, batch processing |

---

### Chroma — The Developer-Friendly Choice

```bash
pip install chromadb
```

```python
import chromadb

client = chromadb.PersistentClient(path="./chroma_db")
collection = client.get_or_create_collection("documents")

collection.add(
    documents=["RAG combines retrieval with generation", "vLLM uses PagedAttention"],
    metadatas=[{"source": "guide"}, {"source": "docs"}],
    ids=["doc1", "doc2"]
)

results = collection.query(
    query_texts=["How does RAG work?"],
    n_results=5,
    where={"source": "guide"},
    where_document={"$contains": "retrieval"}
)
```

| Feature | Chroma | Chroma Cloud | BYOC |
|---|---|---|---|
| Vector search | Yes | Yes | Yes |
| Full-text search | Yes | Yes | Yes |
| Regex filtering | Yes | Yes | Yes |
| Managed | No | Yes | Yes (your VPC) |
| SSO/Audit | No | Yes | Yes |
| Scale | Single node | Auto-scale | Auto-scale |

---

### Qdrant — High-Performance Rust Engine

```python
from qdrant_client import QdrantClient

client = QdrantClient(host="localhost", port=6333)
client.create_collection(collection_name="docs", vectors_config={"size": 768, "distance": "Cosine"})

client.upsert(collection_name="docs", points=[
    {"id": 1, "vector": [0.1, 0.2, ...], "payload": {"text": "RAG overview", "source": "guide"}}
])

results = client.search(collection_name="docs", query_vector=[0.1, 0.2, ...], limit=5)
```

---

### pgvector — PostgreSQL Extension

```sql
CREATE EXTENSION vector;

CREATE TABLE documents (
    id SERIAL PRIMARY KEY,
    content TEXT,
    embedding VECTOR(768)
);

INSERT INTO documents (content, embedding) VALUES ('RAG text', '[0.1, 0.2, ...]');

SELECT content, embedding <=> '[0.1, 0.2, ...]' AS distance
FROM documents ORDER BY distance LIMIT 5;
```

---

### FAISS — Meta's In-Memory Library

```python
import faiss
import numpy as np

index = faiss.IndexFlatIP(768)
vectors = np.random.rand(10000, 768).astype('float32')
index.add(vectors)

distances, indices = index.search(vectors[:1], k=5)
```

---

### Decision Framework

```
Choosing a vector database?
├─ Prototyping / small scale? → Chroma (simplest API)
├─ Existing PostgreSQL? → pgvector (no new infra)
├─ Need sub-ms latency? → Qdrant or FAISS (in-memory)
├─ Billion+ vectors? → Milvus (horizontal scaling)
├─ Multi-modal search? → Weaviate (native multi-modal)
├─ Edge / embedded? → LanceDB (serverless, file-based)
├─ Research / batch? → FAISS (GPU-accelerated)
├─ Need full-text + vector + regex? → Chroma (built-in hybrid)
├─ Enterprise with data sovereignty? → Chroma BYOC or Qdrant on-prem
└─ Need managed service? → Chroma Cloud, Qdrant Cloud, or Milvus (Zilliz)
```

---

### Feature Matrix

| Feature | Chroma | Qdrant | Milvus | pgvector | Weaviate | LanceDB | FAISS |
|---|---|---|---|---|---|---|---|
| Hybrid search | Yes | Yes | Yes | Via SQL | Yes | Limited | No |
| Metadata filtering | Yes | Rich | Rich | SQL | Rich | Limited | No |
| Horizontal scale | Cloud/BYOC | Yes | Yes | Via Citus | Yes | No | No |
| GPU acceleration | No | No | Yes | No | No | No | Yes |
| Persistent storage | Yes | Yes | Yes | Yes | Yes | Yes | No |
| Managed service | Cloud/BYOC | Cloud | Zilliz | Tembo | Cloud | No | No |
| Serverless | Yes | No | No | No | No | Yes | No |

---

## Workbook

### EXERCISE
Set up Chroma locally, create a collection with 50+ documents (use any text source), and run: 1) Pure vector search, 2) Vector search with metadata filtering, 3) Full-text search. Compare result relevance across the three methods.

### PLAN
Map your vector DB requirements: 1) Estimate vector count and dimension, 2) Determine if you need hybrid search (vector + keyword), 3) Check metadata filtering needs, 4) Evaluate scale requirements, 5) Choose between managed vs self-hosted, 6) Implement with your chosen database.

### DECISION
For most AI products: Start with Chroma (free, Apache 2.0, hybrid search built-in). If you already use PostgreSQL, add pgvector for zero-infrastructure overhead. For billion-scale deployments, use Milvus. For latency-critical serving, use Qdrant with in-memory mode. For research/prototyping only, FAISS is sufficient.

### CHECKLIST
- [ ] Vector count and dimension requirements estimated
- [ ] Hybrid search need determined (vector + keyword + filtering)
- [ ] Database selected based on scale and feature requirements
- [ ] Collection created and populated with embeddings
- [ ] Query performance benchmarked (latency, recall@k)
- [ ] Metadata filtering tested with representative queries

### ACTION ITEM
1. Install Chroma and create a collection with your document embeddings
2. Run vector, full-text, and hybrid queries — compare results
3. Benchmark query latency at your expected collection size
4. Evaluate if you need a managed service (Chroma Cloud) or self-hosting
5. Document your database choice and configuration for production
