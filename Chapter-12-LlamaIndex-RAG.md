# Ch 12: LlamaIndex — RAG & Data-Augmented Apps

## Subtitle: Connect Your Models to Your Data — The RAG Framework

---

### Why LlamaIndex

LlamaIndex is the leading framework for building retrieval-augmented generation (RAG) applications. It provides data connectors, index structures, and query engines that turn any data source into LLM-ready context.

---

### Core Architecture

| Component | Purpose | Key Abstractions |
|---|---|---|
| Data Connectors | Load from any source | `SimpleDirectoryReader`, LlamaHub (160+ loaders) |
| Documents/Nodes | Normalized data format | `Document`, `TextNode`, `NodeWithScore` |
| Indexes | Structure data for retrieval | `VectorStoreIndex`, `SummaryIndex`, `PropertyGraphIndex` |
| Retrievers | Fetch relevant context | `VectorIndexRetriever`, `KeywordRetriever` |
| Query Engines | End-to-end RAG pipeline | `RetrieverQueryEngine`, `CitationQueryEngine` |
| Response Synthesizers | Combine context into answer | `Refine`, `Compact`, `TreeSummarize` |

```bash
pip install llama-index llama-index-core llama-index-llms-ollama
```

---

### Building a Basic RAG Pipeline

```python
from llama_index.core import VectorStoreIndex, SimpleDirectoryReader, Settings
from llama_index.core.node_parser import SentenceSplitter
from llama_index.embeddings.huggingface import HuggingFaceEmbedding
from llama_index.llms.ollama import Ollama

Settings.llm = Ollama(model="llama3.1", request_timeout=120)
Settings.embed_model = HuggingFaceEmbedding("nomic-ai/nomic-embed-text-v1.5")

documents = SimpleDirectoryReader("./data").load_data()
parser = SentenceSplitter(chunk_size=512, chunk_overlap=50)
nodes = parser.get_nodes_from_documents(documents)
index = VectorStoreIndex(nodes)

query_engine = index.as_query_engine(similarity_top_k=5)
response = query_engine.query("What are the key findings?")
print(response)
```

---

### Data Connectors (LlamaHub — 160+)

| Source | Loader | Use Case |
|---|---|---|
| PDF | `PDFReader` | Reports, papers |
| Web | `SimpleWebPageReader` | Documentation, articles |
| Notion | `NotionPageReader` | Team knowledge bases |
| SQL | `DatabaseReader` | Structured data |
| Slack | `SlackReader` | Conversation history |
| GitHub | `GithubRepositoryReader` | Code documentation |
| S3 | `S3Reader` | Cloud file storage |
| YouTube | `YoutubeTranscriptReader` | Video content |

---

### Chunking Strategies

| Strategy | Chunk Size | Overlap | Best For |
|---|---|---|---|
| Sentence Splitter | 512-1024 | 50-100 | General documents |
| Token Splitter | Fixed tokens | Configurable | Consistent sizing |
| Semantic Splitter | Variable | Semantic boundaries | Topic-coherent chunks |
| Markdown Splitter | By headers | Header-aware | Structured docs |
| Code Splitter | By functions/classes | AST-aware | Source code |

---

### Advanced RAG Patterns

```python
from llama_index.core.retrievers import QueryFusionRetriever
from llama_index.postprocessor.cohere_rerank import CohereRerank

vector_retriever = index.as_retriever(similarity_top_k=5)
keyword_retriever = index.as_retriever(similarity_top_k=5, mode="keyword")
hybrid = QueryFusionRetriever(
    [vector_retriever, keyword_retriever],
    num_queries=1, mode="reciprocal_rerank"
)

query_engine = index.as_query_engine(
    similarity_top_k=10,
    node_postprocessors=[CohereRerank(top_n=5)]
)
```

---

### Composable RAG Pipelines

```python
from llama_index.core.query_engine import RouterQueryEngine
from llama_index.core.selectors import LLMSingleSelector

tool1 = QueryEngineTool.from_defaults(query_engine=sql_engine, description="SQL data")
tool2 = QueryEngineTool.from_defaults(query_engine=doc_engine, description="documents")

router = RouterQueryEngine(
    selector=LLMSingleSelector.from_defaults(),
    query_engine_tools=[tool1, tool2]
)
```

---

### Decision Tree: LlamaIndex vs Alternatives

```
Building a RAG application?
├─ Need rich data connectors? → LlamaIndex (160+ loaders)
├─ Need composable pipelines? → LlamaIndex (RouterQueryEngine)
├─ Simple RAG only? → LangChain (fewer abstractions)
├─ Agent-first architecture? → LangGraph (graph-based control)
└─ Need prompt optimization? → DSPy (declarative)
```

---

## Workbook

### EXERCISE
Build a RAG pipeline over a directory of 5+ PDF documents: 1) Load with `SimpleDirectoryReader`, 2) Chunk with `SentenceSplitter(chunk_size=512)`, 3) Index with `VectorStoreIndex`, 4) Query with and without reranking — compare answer quality.

### PLAN
Design your RAG system: 1) Identify data sources and connectors, 2) Choose chunking strategy based on document type, 3) Select embedding model and vector store, 4) Build retrieval pipeline with reranking, 5) Add query transformation if needed, 6) Evaluate with test queries.

### DECISION
For document-heavy RAG: Use LlamaIndex with `VectorStoreIndex`, sentence splitting (512 tokens), and cross-encoder reranking. For structured + unstructured data: Use `RouterQueryEngine` to route between SQL and vector indexes. For simple prototypes: Use `VectorStoreIndex` with defaults — upgrade to hybrid search + reranking in production.

### CHECKLIST
- [ ] Data sources identified and connectors selected
- [ ] Chunking strategy defined and implemented
- [ ] Embedding model chosen and tested
- [ ] Vector store configured
- [ ] Retrieval quality evaluated with test queries
- [ ] Reranking added and improvement measured

### ACTION ITEM
1. Install LlamaIndex and load 5+ documents with `SimpleDirectoryReader`
2. Build a `VectorStoreIndex` and query it with 5 test questions
3. Add a reranking postprocessor and compare answer quality
4. Try a different chunk size (256 vs 512 vs 1024) and measure retrieval relevance
5. Document your optimal RAG configuration (chunk size, top-k, reranker settings)
