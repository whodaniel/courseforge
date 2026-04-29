# Chapter 11: LangChain & LangGraph

## Build Agents and Orchestrated Workflows

LangChain (135K+ GitHub stars) is the dominant open-source framework for building LLM applications. LangGraph extends it with graph-based, stateful agent orchestration. Together, they provide the scaffolding for everything from simple chains to complex multi-agent systems.

---

## LangChain Core

**Install:**
```bash
pip install langchain
pip install langchain-openai langchain-anthropic langchain-community
```

**Unified model interface:**
```python
from langchain.chat_models import init_chat_model

model = init_chat_model("openai:gpt-5.4", temperature=0.7)
response = model.invoke("Explain RAG in one paragraph")
```

**Key abstraction layers:**

| Layer | Component | Purpose |
|-------|-----------|---------|
| Models | ChatModel, LLM | Unified model interface |
| Prompts | ChatPromptTemplate | Template + variable binding |
| Output | StrOutputParser, Pydantic | Structured extraction |
| Tools | @tool decorator | Function-calling interface |
| Chains | LCEL (`model \| parser`) | Composable pipelines |
| Agents | create_react_agent | Tool-using agents |
| Memory | ConversationBufferMemory | Chat history |

---

## LangChain Expression Language (LCEL)

LCEL chains components with the `|` operator:

```python
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.output_parsers import StrOutputParser

chain = (
    ChatPromptTemplate.from_template("Explain {topic} in {words} words")
    | model
    | StrOutputParser()
)

result = chain.invoke({"topic": "quantization", "words": 50})
```

**LCEL benefits**: Async support, batch support, streaming, tracing (automatic LangSmith integration).

---

## Tool-Using Agents

```python
from langchain_core.tools import tool
from langchain.agents import create_react_agent

@tool
def search_database(query: str) -> str:
    """Search the product database for information."""
    return f"Results for: {query}"

@tool
def calculate(expression: str) -> float:
    """Evaluate a math expression."""
    return eval(expression)

tools = [search_database, calculate]
agent = create_react_agent(model, tools)
```

---

## LangGraph — Stateful Agent Orchestration

LangGraph models agent workflows as directed graphs with persistent state:

```python
from langgraph.graph import StateGraph, START, END
from typing import TypedDict

class AgentState(TypedDict):
    messages: list
    next_action: str

def researcher(state: AgentState) -> AgentState:
    return {"messages": state["messages"] + ["Research complete"]}

def writer(state: AgentState) -> AgentState:
    return {"messages": state["messages"] + ["Draft written"]}

def reviewer(state: AgentState) -> AgentState:
    return {"next_action": "end"}

graph = StateGraph(AgentState)
graph.add_node("researcher", researcher)
graph.add_node("writer", writer)
graph.add_node("reviewer", reviewer)

graph.add_edge(START, "researcher")
graph.add_edge("researcher", "writer")
graph.add_edge("writer", "reviewer")
graph.add_conditional_edges("reviewer", lambda s: s["next_action"], {"end": END, "revise": "writer"})

app = graph.compile()
```

---

## Deep Agents

LangGraph supports complex agent patterns:

| Pattern | Description | Use Case |
|---------|-------------|----------|
| Planner-Executor | Plan steps, then execute sequentially | Multi-step research |
| Subagents | Agent spawns child agents | Task delegation |
| File System Agent | Read/write files as actions | Code generation |
| Human-in-the-loop | Pause for human approval | High-stakes decisions |
| Multi-agent | Multiple agents with shared state | Complex workflows |

```python
from langgraph.prebuilt import create_react_agent

agent = create_react_agent(model, tools, checkpointer=memory)
config = {"configurable": {"thread_id": "session-1"}}
result = agent.invoke({"messages": [("user", "Research AI safety")]}, config)
```

---

## Integrations

| Category | Count | Examples |
|----------|-------|---------|
| Model providers | 100+ | OpenAI, Anthropic, Ollama, vLLM, Together |
| Vector stores | 50+ | Chroma, Qdrant, Pinecone, Weaviate, pgvector |
| Tools | 50+ | SerpAPI, SQL, Python REPL, Tavily |
| Document loaders | 100+ | PDF, CSV, Notion, GitHub, S3 |

---

## LangSmith — Observability & Evaluation

```python
import os
os.environ["LANGSMITH_API_KEY"] = "lsv2_..."
os.environ["LANGSMITH_TRACING"] = "true"
os.environ["LANGSMITH_PROJECT"] = "my-project"
```

**Features:**
- Trace visualization: Every step of every chain/agent run
- Evaluation datasets: Test cases with automated scoring
- Prompt management: Version, test, and deploy prompts
- Feedback collection: Human + automated feedback loops

---

## Workbook

### EXERCISE
Build a 3-node LangGraph workflow: (1) Researcher node that searches for information, (2) Writer node that drafts a response, (3) Reviewer node that checks quality and routes back to Writer or to END. Add a tool (e.g., web search or database query) to the Researcher. Test with 5 inputs.

### PLAN
Design your agent architecture: (1) List the distinct roles/tasks in your workflow, (2) Map each role to a LangGraph node, (3) Define state schema (what passes between nodes), (4) Design edges: sequential, conditional, and cycles, (5) Add tools to nodes that need external access, (6) Set up LangSmith tracing for debugging.

### DECISION
**LangChain vs LangGraph vs alternatives:**

```
Building an LLM app?
├── Simple chain (prompt → model → output)? → LangChain LCEL
├── Need tool-using agent? → LangChain create_react_agent
├── Multi-step workflow with state? → LangGraph
├── Multi-agent collaboration? → LangGraph or CrewAI (Ch 13)
├── RAG-focused? → LlamaIndex (Ch 12)
├── Prompt optimization needed? → DSPy (Ch 16)
└── Need maximum control? → Custom graph in LangGraph
```

### CHECKLIST
- [ ] LangChain installed with relevant provider packages
- [ ] LCEL chain built and tested for basic use case
- [ ] LangGraph workflow designed with state schema
- [ ] Tools defined and connected to agent nodes
- [ ] LangSmith tracing enabled for debugging
- [ ] Conditional edges handle error cases and cycles

### ACTION ITEM
1. Define your agent's state schema and node functions
2. Build the graph with edges matching your workflow
3. Add at least one tool to a node
4. Enable LangSmith tracing and run test inputs
5. Iterate on conditional edge logic based on trace output
