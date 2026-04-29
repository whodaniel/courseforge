# Chapter 12: Agent Development Kit (ADK)

## Code-First Agent Building

The Agent Development Kit (ADK) is Google's code-first framework for building production-grade AI agents. The April 2026 upgrade introduced a **graph-based architecture** for orchestrating multi-agent systems with clear, reliable logic.

---

## Key Concepts

### Agents as Graphs
ADK models agent workflows as **directed graphs**:
- **Nodes** are agents (or sub-agents)
- **Edges** are transitions with conditions
- **State** flows through the graph via shared context

This replaces linear prompt-chaining with structured, inspectable, debuggable orchestration.

### Sub-Agent Networks
Agents can contain sub-agents, forming hierarchical systems:
```
MainAgent (Router)
├── ResearchSubAgent
│   ├── WebSearchTool
│   └── DocumentQATool
├── AnalysisSubAgent
│   ├── CodeExecutionTool
│   └── DataQueryTool
└── ResponseSubAgent
    └── FormattingTool
```

### Built-in Tool Use
ADK agents natively support:
- Function calling
- Code execution (in Agent Sandbox)
- Web search
- BigQuery queries
- Any tool connected via MCP

---

## Basic Agent Definition

```python
from google.cloud.agentplatform import Agent, Tool, Graph

# Define tools
search_tool = Tool.from_function(
    name="web_search",
    description="Search the web for information",
    function=search_web,
)

code_tool = Tool.from_function(
    name="execute_code",
    description="Execute Python code in a sandbox",
    function=execute_python,
)

# Define agents
research_agent = Agent(
    name="researcher",
    model="gemini-3.1-pro-preview",
    instruction="You research topics thoroughly using web search.",
    tools=[search_tool],
)

analyst_agent = Agent(
    name="analyst",
    model="gemini-3.1-pro-preview",
    instruction="You analyze data and produce insights.",
    tools=[code_tool],
)

writer_agent = Agent(
    name="writer",
    model="gemini-3.1-pro-preview",
    instruction="You write clear, concise reports from research and analysis.",
)

# Define graph
workflow = Graph()
workflow.add_node("research", research_agent)
workflow.add_node("analyze", analyst_agent)
workflow.add_node("write", writer_agent)
workflow.add_edge("research", "analyze")
workflow.add_edge("analyze", "write")

# Main agent
main_agent = Agent(
    name="research_pipeline",
    graph=workflow,
)
```

---

## Key ADK Features (April 2026)

### Workspaces (Secure-by-Design)
Agents run in hardened, sandboxed environments to execute bash commands and manage files — isolated from your core systems.

### Multimodal Streaming
Live audio and video support for real-time human-like interactions via WebSocket bidirectional streaming.

### Native Ecosystem Integrations
Plug-and-play connectors to internal data and tools without custom coding:
- BigQuery
- Pub/Sub
- Cloud Storage
- Internal APIs

### Batch & Event-Driven Agents
Activate data in BigQuery and Pub/Sub for:
- Massive asynchronous background tasks
- Content evaluation pipelines
- Data analysis at scale

### AI-Driven Development
A programmatic interface for agents to build, evaluate, and deploy other agents — agents building agents.

---

## ADK → Agent Studio Pipeline

```
Agent Studio (low-code prototype)
    ↓ Export logic to ADK
ADK (full code control)
    ↓ Deploy to Agent Runtime
Agent Runtime (production)
```

Start in Agent Studio to validate the concept, then export to ADK for production customization.

---

## Real-World Patterns

### Pattern 1: Router + Specialists
```python
# Router agent classifies intent → delegates to specialist
router = Agent(name="router", instruction="Classify and delegate")
billing_agent = Agent(name="billing", instruction="Handle billing queries")
tech_agent = Agent(name="tech_support", instruction="Handle technical issues")

router_graph = Graph()
router_graph.add_node("classify", router)
router_graph.add_node("billing", billing_agent, condition="billing_intent")
router_graph.add_node("tech", tech_agent, condition="tech_intent")
```

### Pattern 2: Pipeline
```python
# Sequential pipeline: ingest → process → output
ingest = Agent(name="ingest", instruction="Extract and structure input")
process = Agent(name="process", instruction="Analyze and transform")
output = Agent(name="output", instruction="Format and deliver results")

pipeline = Graph()
pipeline.add_edge("ingest", "process")
pipeline.add_edge("process", "output")
```

### Pattern 3: Parallel + Merge
```python
# Multiple agents work in parallel, results merged
research_a = Agent(name="research_financial", ...)
research_b = Agent(name="research_market", ...)
synthesizer = Agent(name="synthesizer", instruction="Merge findings")

graph = Graph()
graph.add_parallel(["research_financial", "research_market"], "synthesizer")
```

---

## Pro Tips

1. **Start with Agent Studio, graduate to ADK.** Validate your agent's behavior visually first, then export for full control.

2. **Use graph-based orchestration for production.** Linear chains break under edge cases. Graphs give you conditional routing, error handling, and observability.

3. **Memory Bank is not optional.** For any agent that interacts with users, enable Memory Bank. Stateless agents frustrate users who expect continuity.

4. **Test with Agent Simulation before deploying.** Don't ship an agent you haven't tested against realistic synthetic interactions (see Chapter 26).

---
## Workbook: Design Your Agent Architecture

### EXERCISE: Draw Your Agent Graph

On paper or in a diagram tool, sketch your product's agent architecture:

```
Main Agent: ________________
│
├── Sub-agent 1: ________________
│   Tools: ________________
│   Model: ________________
│
├── Sub-agent 2: ________________
│   Tools: ________________
│   Model: ________________
│
└── Sub-agent 3: ________________
    Tools: ________________
    Model: ________________

Routing logic:
  If _____________ → delegate to sub-agent 1
  If _____________ → delegate to sub-agent 2
  If _____________ → delegate to sub-agent 3
```

### PLAN: Agent Definition Worksheet

For each agent in your system:

| Field | Main Agent | Sub-agent 1 | Sub-agent 2 |
|---|---|---|---|
| Name | | | |
| Model | | | |
| System instruction (1-liner) | | | |
| Tools needed | | | |
| Needs Memory Bank? | | | |
| Needs Sandbox? | | | |
| Max runtime | | | |

### CHECKLIST: ADK Readiness

- [ ] I've identified all agents my product needs
- [ ] Each agent has a clear, single responsibility
- [ ] Tools are scoped per agent (least privilege)
- [ ] I've chosen the right model for each agent
- [ ] I've defined routing conditions between agents

### ACTION ITEM

- [ ] Write your agent graph definition in `my-workbook/ch12-agent-architecture.md`
- [ ] Include the system instruction draft for each agent
