# Ch 33: Recipe — Idea to Prototype with Open Models

## Subtitle: The 8-Hour Sprint — From Zero to Working Demo

---

### Overview

This recipe takes you from idea to working prototype in a single 8-hour sprint using entirely open-source tools. The result is a demo you can share, test with real users, and use to validate your concept before investing in production infrastructure.

---

### Sprint Timeline

| Hours | Phase | Output |
|---|---|---|
| 0-1 | Setup & model selection | Local inference running |
| 1-2 | Data preparation | Documents loaded and chunked |
| 2-4 | RAG pipeline | Working retrieval + generation |
| 4-5 | Orchestration | LangChain chain or agent |
| 5-6 | UI / demo | Gradio or Streamlit interface |
| 6-7 | Testing & refinement | Working end-to-end demo |
| 7-8 | Deployment | HF Space or local demo link |

---

### Step 1: Setup & Model Selection (Hour 1)

```bash
# Install tools
pip install ollama langchain chromadb gradio
ollama pull llama3.1
ollama pull nomic-embed-text
```

| Use Case | Model (Ollama) | Why |
|---|---|---|
| General chat/Q&A | llama3.1 | Best general-purpose 8B |
| Code generation | codellama | Code-specialized |
| Reasoning | deepseek-r1 | Chain-of-thought |
| Fast/cheap tasks | gemma3:4b | Smaller, faster |

---

### Step 2: Data Preparation (Hour 2)

```python
from langchain_community.document_loaders import DirectoryLoader, TextLoader
from langchain_text_splitters import RecursiveCharacterTextSplitter

loader = DirectoryLoader("./data", glob="**/*.md", loader_cls=TextLoader)
documents = loader.load()

splitter = RecursiveCharacterTextSplitter(chunk_size=512, chunk_overlap=50)
chunks = splitter.split_documents(documents)
print(f"Loaded {len(documents)} documents, {len(chunks)} chunks")
```

| Data Type | Loader | Chunk Strategy |
|---|---|---|
| Markdown/text | DirectoryLoader | RecursiveCharacter (512) |
| PDF | PyPDFLoader | RecursiveCharacter (512) |
| Code | DirectoryLoader (py, js) | Language-specific splitter |
| CSV | CSVLoader | Row-per-document |
| Web | WebBaseLoader | RecursiveCharacter (512) |

---

### Step 3: RAG Pipeline (Hours 2-4)

```python
from langchain_community.embeddings import OllamaEmbeddings
from langchain_community.vectorstores import Chroma
from langchain_community.llms import Ollama
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.output_parsers import StrOutputParser

embeddings = OllamaEmbeddings(model="nomic-embed-text")
vectorstore = Chroma.from_documents(chunks, embeddings, persist_directory="./chroma_db")
retriever = vectorstore.as_retriever(search_kwargs={"k": 5})

llm = Ollama(model="llama3.1")

template = """Answer based on the following context:

Context: {context}

Question: {question}

Answer:"""

prompt = ChatPromptTemplate.from_template(template)

def format_docs(docs):
    return "\n\n".join(doc.page_content for doc in docs)

rag_chain = (
    {"context": retriever | format_docs, "question": RunnablePassthrough()}
    | prompt
    | llm
    | StrOutputParser()
)

result = rag_chain.invoke("What are the key findings?")
```

---

### Step 4: Orchestration (Hours 4-5)

```python
# Add a simple agent with tools
from langchain.agents import create_react_agent, AgentExecutor
from langchain_core.tools import tool

@tool
def search_docs(query: str) -> str:
    """Search the document knowledge base."""
    docs = retriever.invoke(query)
    return format_docs(docs)

@tool
def calculate(expression: str) -> str:
    """Evaluate a math expression."""
    return str(eval(expression))

agent = create_react_agent(llm, [search_docs, calculate], prompt_template)
agent_executor = AgentExecutor(agent=agent, tools=[search_docs, calculate], verbose=True)
```

---

### Step 5: UI / Demo (Hours 5-6)

```python
import gradio as gr

def answer_question(question):
    return rag_chain.invoke(question)

demo = gr.Interface(
    fn=answer_question,
    inputs=gr.Textbox(label="Ask a question", placeholder="What is...?"),
    outputs=gr.Textbox(label="Answer"),
    title="My AI Prototype",
    description="Ask questions about your documents",
    examples=["What are the key findings?", "Summarize the main points"]
)

demo.launch(share=True)
```

---

### Step 6: Deploy to HF Spaces (Hours 7-8)

```bash
# Create HF Space
huggingface-cli repo create my-ai-demo --type space --sdk gradio
cd my-ai-demo

# Create requirements.txt
echo "langchain\nchromadb\ngradio\nollama" > requirements.txt

# Push app.py and data
git add . && git commit -m "Initial prototype" && git push
```

**Alternative: Share local demo**
```bash
# Gradio share link (temporary, 72 hours)
demo.launch(share=True)  # Returns public URL
```

---

### Sprint Checklist

| Item | Done? |
|---|---|
| Ollama running with target model | [ ] |
| Documents loaded and chunked | [ ] |
| Vector store created with embeddings | [ ] |
| RAG chain working end-to-end | [ ] |
| Gradio/Streamlit UI functional | [ ] |
| Tested with 10+ queries | [ ] |
| Demo deployed (HF Space or share link) | [ ] |

---

## Workbook

### EXERCISE
Complete the 8-hour sprint: 1) Set up Ollama + LangChain + Chroma, 2) Load your own documents, 3) Build the RAG pipeline, 4) Create a Gradio interface, 5) Deploy to HF Spaces or generate a share link. Test with 10 real questions.

### PLAN
Schedule your sprint: 1) Block an 8-hour day, 2) Prepare your data (documents, API keys), 3) Follow the timeline above, 4) Take a 15-minute break every 2 hours, 5) Demo to 3 people at the end of the sprint, 6) Collect feedback for next iteration.

### DECISION
For prototypes: Use Ollama locally (fastest setup, no API keys needed). For demos that need to be shared: Deploy to HF Spaces with a Gradio app. For team demos: Use Gradio `share=True` for a temporary public link. Don't over-engineer the prototype — get something working first.

### CHECKLIST
- [ ] Sprint day scheduled and blocked
- [ ] Data prepared before sprint starts
- [ ] All tools installed and working
- [ ] RAG pipeline functional
- [ ] UI created and tested
- [ ] Demo shared with at least 3 people

### ACTION ITEM
1. Schedule an 8-hour sprint day this week
2. Prepare your data (gather documents, clean text)
3. Follow the sprint timeline step by step
4. Create a working demo with Gradio
5. Share the demo with 3 people and collect feedback
