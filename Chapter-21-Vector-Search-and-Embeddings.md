# Chapter 21: Vector Search & Embeddings

## Similarity at Scale

Google's vector search infrastructure spans BigQuery, AlloyDB, Spanner, and Agent Platform — all powered by **ScaNN**, the same search algorithm used by Google Search.

---

## Where Vector Search Lives

| Service | Best For |
|---|---|
| **BigQuery Vector Search** | Analytics-scale similarity search on structured data |
| **AlloyDB AI** | Operational database with vector search for real-time apps |
| **Spanner** | Global-scale, mission-critical vector search |
| **Agent Platform Vector Search** | Dedicated vector search service for AI applications |

---

## The Embedding → Search Pipeline

```
┌─────────────┐    ┌──────────────┐    ┌─────────────┐
│  Your Data   │───►│  Embedding    │───►│  Vector      │
│  (text, etc) │    │  Generation   │    │  Search      │
└─────────────┘    └──────────────┘    └─────────────┘
                          │                     │
                    ┌─────┴─────┐         ┌─────┴─────┐
                    │  Models   │         │  ScaNN     │
                    │  (Gemini  │         │  Index     │
                    │  Embedding│         │  (same as  │
                    │  API)     │         │  Google    │
                    └───────────┘         │  Search)   │
                                          └───────────┘
```

---

## Generating Embeddings

### Via BigQuery SQL
```sql
-- Generate embeddings directly in BigQuery
SELECT 
  product_id,
  ML.GENERATE_EMBEDDING(
    MODEL `my-project.my_dataset.text-embedding-005`,
    product_description
  ) AS embedding
FROM product_catalog;
```

### Via API
```python
from google import genai

client = genai.Client()

result = client.models.embed_content(
    model="text-embedding-005",
    contents=["premium wireless headphones with noise cancellation"],
)

embedding = result.embeddings[0].values
```

### Via AlloyDB
```sql
-- Generate embeddings in AlloyDB using the AI integration
SELECT generate_embedding('text-embedding-005', product_description) 
FROM products;
```

---

## Performing Vector Search

### In BigQuery
```sql
SELECT 
  query.product_id,
  result.product_id AS similar_product,
  result.distance
FROM VECTOR_SEARCH(
  TABLE my_dataset.product_embeddings,
  'embedding',
  (SELECT embedding FROM my_dataset.query_embeddings WHERE query_id = 'q1'),
  top_k => 10,
  distance_type => 'COSINE'
);
```

### In AlloyDB
```sql
-- Real-time similarity search in your operational database
SELECT product_id, product_name
FROM products
WHERE embedding <=> (
  SELECT generate_embedding('text-embedding-005', 'noise canceling headphones')
) < 0.3
ORDER BY embedding <=> (
  SELECT generate_embedding('text-embedding-005', 'noise canceling headphones')
)
LIMIT 10;
```

---

## Key Design Decisions

| Decision | Options | Recommendation |
|---|---|---|
| **Distance metric** | Cosine, Euclidean, Dot product | Cosine for text; Euclidean for image |
| **Index type** | ScaNN (default), IVF, Brute force | ScaNN for production (best quality/speed tradeoff) |
| **Embedding model** | text-embedding-005, custom | Start with 005; fine-tune for domain specificity |
| **Where to store** | BigQuery (analytics), AlloyDB (operational) | Match the store to the access pattern |

---

## Pro Tips

1. **Use ScaNN.** It's the same algorithm that powers Google Search at billions of queries per day. Don't reinvent this wheel.

2. **Keep embeddings close to the data.** Generate and store embeddings where the data lives (BigQuery for analytics, AlloyDB for operations) to minimize latency and cost.

3. **Re-embed when your model updates.** If you switch embedding models, you must re-embed your entire corpus. Plan for this.

4. **Hybrid search > pure vector search.** Combine keyword matching with vector similarity for best results. Most production systems use hybrid approaches.

---
## Workbook: Vector Search Implementation

### PLAN: Embedding + Search Architecture
```
What I'm embedding: _______________________________
Embedding model: _______________________________
Storage: BigQuery / AlloyDB / Agent Platform
Distance metric: cosine / euclidean
Index type: ScaNN (recommended)
Hybrid search needed? Y / N → Combine keyword + vector: _______________
```

### EXERCISE: Test Vector Search
Generate embeddings for 5 sample items and test similarity search:
```
Items embedded: ___________________________________
Query: ____________________________________________
Top 3 results: ____________________________________
Relevance of results (1-5): ____
```

### ACTION ITEM
- [ ] Document your vector search configuration in `my-workbook/ch21-vector-search-plan.md`
