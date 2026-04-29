# Ch 34: Recipe — Prototype to Production RAG System

## Subtitle: Scaling Up — From Working Demo to Reliable Production System

---

### Overview

Moving from prototype to production means replacing local-only tools with scalable infrastructure, adding evaluation, handling errors, and deploying reliably. This recipe transforms the Ch 33 prototype into a production-grade RAG system.

---

### Architecture Evolution

| Component | Prototype (Ch 33) | Production | Why |
|---|---|---|---|
| Inference | Ollama (local) | vLLM (dedicated) | Throughput, concurrency, reliability |
| Embeddings | Ollama (local) | Dedicated embedding service or API | Batch throughput, consistent latency |
| Vector DB | Chroma (local file) | Chroma Cloud / pgvector / Qdrant | Scalability, persistence, backups |
| Orchestration | LangChain LCEL | LangChain + LangGraph | Error handling, state, retries |
| Evaluation | None | LangSmith + Ragas | Quality tracking, regression detection |
| Deployment | Gradio share link | Docker + Kubernetes | Reliability, scaling, monitoring |
| Monitoring | None | LangSmith + OpenTelemetry | Observability, alerting |

---

### Step 1: Migrate Inference to vLLM

```bash
# Deploy vLLM on a GPU instance
docker run --runtime nvidia --gpus all \
  -p 8000:8000 \
  -v ~/.cache/huggingface:/root/.cache/huggingface \
  vllm/vllm-openai:latest \
  --model meta-llama/Llama-3.1-8B-Instruct \
  --host 0.0.0.0 --port 8000 \
  --max-model-len 8192 \
  --enable-prefix-caching
```

```python
# Update LangChain to use vLLM
from langchain_openai import ChatOpenAI

llm = ChatOpenAI(
    model="meta-llama/Llama-3.1-8B-Instruct",
    base_url="http://your-vllm-server:8000/v1",
    api_key="empty"
)
```

---

### Step 2: Migrate Vector Database

**Option A: Chroma Cloud**
```python
import chromadb

client = chromadb.CloudClient(
    tenant="my-tenant",
    database="my-database",
    api_key="your-chroma-api-key"
)
collection = client.get_or_create_collection("production-docs")
```

**Option B: pgvector (existing PostgreSQL)**
```python
from langchain_community.vectorstores import PGVector
from langchain_community.embeddings import HuggingFaceEmbeddings

vectorstore = PGVector.from_documents(
    documents=chunks,
    embedding=HuggingFaceEmbeddings(model_name="nomic-ai/nomic-embed-text-v1.5"),
    connection_string="postgresql://user:pass@host:5432/vectordb",
    collection_name="production_docs"
)
```

---

### Step 3: Add Evaluation Pipeline

```python
import os
os.environ["LANGSMITH_API_KEY"] = "lsv2_..."
os.environ["LANGSMITH_TRACING"] = "true"
os.environ["LANGSMITH_PROJECT"] = "production-rag"

# Create evaluation dataset
from langsmith import Client
client = Client()
dataset = client.create_dataset("rag-production-eval")
client.create_examples(
    dataset_id=dataset.id,
    inputs=[
        {"question": "What is the refund policy?"},
        {"question": "How do I reset my password?"},
    ],
    outputs=[
        {"answer": "Refunds are available within 30 days..."},
        {"answer": "Go to Settings > Security > Reset Password..."},
    ]
)
```

```python
# Ragas evaluation
from ragas import evaluate
from ragas.metrics import faithfulness, answer_relevancy, context_precision

scores = evaluate(
    dataset=eval_dataset,
    metrics=[faithfulness, answer_relevancy, context_precision]
)
print(scores)
```

---

### Step 4: Add Reranking and Hybrid Search

```python
from langchain.retrievers import EnsembleRetriever
from langchain_community.retrievers import BM25Retriever

vector_retriever = vectorstore.as_retriever(search_kwargs={"k": 10})
keyword_retriever = BM25Retriever.from_documents(chunks, k=10)

hybrid_retriever = EnsembleRetriever(
    retrievers=[vector_retriever, keyword_retriever],
    weights=[0.7, 0.3]
)
```

---

### Step 5: Add Error Handling and Retries

```python
from langchain_core.runnables import RunnableConfig
from tenacity import retry, stop_after_attempt, wait_exponential

@retry(stop=stop_after_attempt(3), wait=wait_exponential(min=1, max=10))
def rag_query_with_retry(question: str) -> str:
    try:
        return rag_chain.invoke(question)
    except Exception as e:
        logger.error("rag_query_failed", question=question, error=str(e))
        raise

# Fallback: if RAG fails, return generic response
def rag_query_with_fallback(question: str) -> str:
    try:
        return rag_query_with_retry(question)
    except Exception:
        return "I'm sorry, I couldn't find specific information. Please try rephrasing your question."
```

---

### Step 6: Deploy to Production

```yaml
# docker-compose.yml
version: '3.8'
services:
  vllm:
    image: vllm/vllm-openai:latest
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: 2
              capabilities: [gpu]
    command: >
      --model meta-llama/Llama-3.1-8B-Instruct
      --host 0.0.0.0 --port 8000
      --enable-prefix-caching
    ports: ["8000:8000"]

  app:
    build: .
    ports: ["8080:8080"]
    depends_on: [vllm, chroma]
    environment:
      - VLLM_URL=http://vllm:8000/v1

  chroma:
    image: chromadb/chroma:latest
    ports: ["8001:8000"]
    volumes: ["./chroma_data:/chroma/chroma"]
```

---

### Production Checklist

| Category | Item | Status |
|---|---|---|
| Inference | vLLM deployed with prefix caching | [ ] |
| Vector DB | Cloud or managed service with backups | [ ] |
| Reranking | Cross-encoder reranker on retrieval results | [ ] |
| Evaluation | Ragas/LangSmith evaluation pipeline | [ ] |
| Monitoring | LangSmith tracing + OpenTelemetry metrics | [ ] |
| Error handling | Retries + fallbacks + logging | [ ] |
| Deployment | Docker + Kubernetes with health checks | [ ] |
| Security | Input guardrails + output guardrails | [ ] |
| Scaling | Auto-scaling configuration | [ ] |

---

## Workbook

### EXERCISE
Migrate the Ch 33 prototype to production: 1) Deploy vLLM on a cloud GPU, 2) Migrate Chroma to Chroma Cloud or pgvector, 3) Add hybrid search + reranking, 4) Set up LangSmith evaluation with 20 test cases, 5) Deploy with Docker Compose.

### PLAN
Plan your production migration: 1) List all components that need upgrading, 2) Estimate cost of production infrastructure, 3) Set up staging environment first, 4) Migrate one component at a time, 5) Run evaluation after each migration, 6) Deploy to production with monitoring.

### DECISION
Migrate incrementally — one component at a time with evaluation at each step. Start with inference (Ollama → vLLM), then vector DB (local → cloud), then add reranking and monitoring. Each step should pass evaluation before moving to the next. Budget 2-4 weeks for the full migration.

### CHECKLIST
- [ ] vLLM deployed and tested with production load
- [ ] Vector DB migrated to scalable backend
- [ ] Hybrid search + reranking implemented
- [ ] Evaluation pipeline running with 20+ test cases
- [ ] LangSmith tracing enabled
- [ ] Docker Compose or Kubernetes deployment working

### ACTION ITEM
1. Deploy vLLM on a cloud GPU instance and test with your RAG chain
2. Migrate your vector store to Chroma Cloud or pgvector
3. Add a cross-encoder reranker to your retrieval pipeline
4. Set up Ragas evaluation with 20 test cases and run baseline
5. Create a Docker Compose file for your full production stack
