# Chapter 19: BigQuery AI

## ML & AI Inside Your Data Warehouse

BigQuery AI brings machine learning and AI capabilities directly into BigQuery — train, evaluate, and run models using familiar SQL commands, with built-in AI functions, vector search, and agent development tools.

---

## Key Capabilities

| Feature | Detail |
|---|---|
| **BigQuery ML (BQML)** | Train and evaluate ML models with SQL |
| **Native AI functions** | Text summarization, sentiment analysis, entity extraction in SQL |
| **Vector search** | Similarity search using ScaNN index (same as Google Search) |
| **Embedding generation** | Generate embeddings from your data using built-in SQL functions |
| **Notebooks integration** | Colab Enterprise + Workbench for the full data-to-AI lifecycle |
| **Built-in agents** | AI agents that automate analytics workflows |

---

## SQL-Native AI Functions

```sql
-- Summarize text
SELECT AI.GENERATE_TEXT(
  MODEL `my-project.my_dataset.gemini_model`,
  CONCAT('Summarize this customer review: ', review_text)
) AS summary
FROM customer_reviews;

-- Sentiment analysis
SELECT 
  review_id,
  AI.GENERATE_TEXT(
    MODEL `my-project.my_dataset.gemini_model`,
    CONCAT('Classify the sentiment of this review as positive, negative, or neutral: ', review_text)
  ) AS sentiment
FROM customer_reviews;

-- Entity extraction
SELECT AI.GENERATE_TEXT(
    MODEL `my-project.my_dataset.gemini_model`,
    CONCAT('Extract product names, prices, and brands from this text as JSON: ', product_description)
) AS entities
FROM product_catalog;
```

---

## Vector Search in BigQuery

```sql
-- Generate embeddings
CREATE OR REPLACE TABLE my_dataset.product_embeddings AS
SELECT 
  product_id,
  product_name,
  ML.GENERATE_EMBEDDING(
    MODEL `my-project.my_dataset.embedding_model`,
    product_description
  ) AS embedding
FROM product_catalog;

-- Search for similar products
SELECT query.product_id, query.product_name, result.product_id, result.similarity
FROM VECTOR_SEARCH(
  TABLE my_dataset.product_embeddings,
  'embedding',
  (SELECT embedding FROM my_dataset.product_embeddings WHERE product_id = 'SKU-12345'),
  top_k => 10
);
```

---

## Training ML Models with SQL

```sql
-- Train a classification model
CREATE OR REPLACE MODEL my_dataset.customer_churn_model
OPTIONS(
  model_type='BOOSTED_TREE_CLASSIFIER',
  input_label_cols=['churned'],
  max_iterations=50
) AS
SELECT *
FROM customer_features
WHERE training_data = TRUE;

-- Evaluate the model
SELECT * FROM ML.EVALUATE(MODEL my_dataset.customer_churn_model);

-- Make predictions
SELECT * FROM ML.PREDICT(
  MODEL my_dataset.customer_churn_model,
  (SELECT * FROM customer_features WHERE prediction_data = TRUE)
);
```

---

## BigQuery + Agent Platform Integration

BigQuery is natively integrated with Agent Platform:

```
BigQuery ←→ Colab Enterprise (exploration & prototyping)
    ↕
Agent Platform (model training, evaluation, deployment)
    ↕
Agent Runtime (agents querying BigQuery in real-time)
    ↕
Model Registry (manage models across BigQuery and Agent Platform)
```

---

## Product Design Patterns

### Pattern 1: RAG with BigQuery Vector Search
```
1. Store product docs in BigQuery
2. Generate embeddings with SQL functions
3. Agent queries vector search for relevant context
4. Agent generates grounded responses
```

### Pattern 2: Analytics Agent
```
1. Agent receives natural language question
2. Agent generates BigQuery SQL
3. Agent executes query and interprets results
4. Agent presents insights with visualizations
```

### Pattern 3: Real-Time Personalization
```
1. User interaction data streams into BigQuery
2. BQML model scores user preferences in real-time
3. Agent retrieves scores and personalizes responses
4. Continuous model retraining on new data
```

---

## Pro Tips

1. **Keep computation close to the data.** Running AI functions in BigQuery avoids the cost and latency of exporting data to external services.

2. **Use vector search for product recommendations.** It's the same ScaNN algorithm that powers Google Search — production-proven at scale.

3. **Register BigQuery models in Model Registry.** This gives you centralized model management across BigQuery and Agent Platform.

4. **Colab Enterprise is your analytics IDE.** Use it for the full data-to-AI lifecycle — from exploration to prototype to production — without leaving BigQuery.

---
## Workbook: Data Strategy for AI

### DECISION: Do You Need BigQuery AI?
```
My product has:
Structured data to analyze?      Y / N
Documents to search?              Y / N
Need for real-time embeddings?    Y / N
SQL-native ML needed?            Y / N

If any YES → Plan BigQuery integration
```

### PLAN: Data Architecture
```
My data sources:
1. _______________ → Store in: ____________
2. _______________ → Store in: ____________
3. _______________ → Store in: ____________

Embedding strategy:
What to embed: _______________________________
Model: text-embedding-005 / custom
Update frequency: real-time / daily / weekly

Vector search needs:
Data source: _______________
Query volume: ___/day
Latency requirement: ___ms
```

### ACTION ITEM
- [ ] Document your data architecture in `my-workbook/ch19-data-architecture.md`
- [ ] If using BigQuery: set up your first dataset and test vector search
