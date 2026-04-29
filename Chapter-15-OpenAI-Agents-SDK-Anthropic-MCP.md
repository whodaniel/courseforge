# Ch 15: OpenAI Agents SDK & Anthropic MCP

## Subtitle: Bridging Closed and Open — When to Use Whose SDK

---

### The Two SDKs

The OpenAI Agents SDK and Anthropic MCP SDK represent two approaches to building AI agents: one from the dominant closed-model provider, one from the company pushing the open protocol for tool integration. Understanding both is essential for navigating the open-source AI ecosystem.

---

### OpenAI Agents SDK

OpenAI's open-source agent framework provides structured agent building with guardrails, tracing, and handoffs.

```bash
pip install openai-agents
```

| Component | Purpose |
|---|---|
| Agent | LLM with instructions, tools, handoffs |
| Handoff | Transfer control between agents |
| Guardrails | Input/output validation rules |
| Tracing | Built-in observability |
| Runners | Execute agent loops |

```python
from agents import Agent, Runner, Guardrail, RunContext

# Define an agent
research_agent = Agent(
    name="Research Agent",
    instructions="You research topics thoroughly using available tools.",
    tools=[search_tool, read_tool],
    model="gpt-4o"
)

writer_agent = Agent(
    name="Writer Agent",
    instructions="You write clear, engaging content based on research.",
    model="gpt-4o"
)

# Handoff: research → writer
research_agent.handoffs = [writer_agent]

# Run
result = await Runner.run(research_agent, "Research and write about RAG patterns")
```

---

### Anthropic MCP SDK

Anthropic's MCP SDK focuses on building MCP servers that connect Claude (and any MCP client) to external tools and data.

```bash
# Python
pip install fastmcp

# TypeScript
npm install @modelcontextprotocol/sdk
```

| Component | Purpose |
|---|---|
| MCP Server | Exposes tools, resources, prompts |
| Tools | Callable functions for the model |
| Resources | Readable data for the model |
| Prompts | Reusable prompt templates |
| Transports | stdio (local) or HTTP+SSE (remote) |

```python
from fastmcp import FastMCP

mcp = FastMCP("product-tools")

@mcp.tool()
def search_knowledge_base(query: str) -> str:
    """Search the product knowledge base."""
    return kb.search(query)

@mcp.tool()
def create_ticket(title: str, description: str, priority: str = "medium") -> str:
    """Create a support ticket."""
    return ticket_system.create(title, description, priority)

mcp.run()
```

---

### Bridging Closed and Open Ecosystems

| Aspect | OpenAI Agents SDK | Anthropic MCP SDK |
|---|---|---|
| Focus | Agent orchestration | Tool/data connectivity |
| Model Support | OpenAI models (primary) | Any model via MCP client |
| Agent Pattern | Handoffs, guardrails, runners | Tool exposure, resources |
| Protocol | OpenAI API | Open MCP protocol |
| Open Source | Yes (Apache 2.0) | Yes |
| Best For | Building multi-step agents | Connecting AI to tools/data |

---

### Using Open Models with Closed SDKs

```python
# OpenAI Agents SDK with open models (via OpenAI-compatible endpoints)
from agents import Agent, Runner

agent = Agent(
    name="My Agent",
    instructions="You are a helpful assistant.",
    model="openai/llama3.1",  # Via vLLM or Together AI
    model_settings={"base_url": "https://api.together.xyz/v1"}
)

# Or configure globally
from agents import ModelSettings
ModelSettings.default_base_url = "http://localhost:11434/v1"  # Ollama
```

```python
# MCP server works with any model — it's protocol-level
# Claude, Cursor, Windsurf all consume MCP servers
# But vLLM/Ollama don't natively support MCP... yet
```

---

### Decision Tree: Closed APIs vs Open Models in Agents

```
Building an agent system?
├─ Need best-in-class reasoning? → Closed API (GPT-4o, Claude)
│  └─ But: vendor lock-in, higher cost, data leaves your infra
├─ Need cost control / data privacy? → Open models (Llama, Qwen)
│  └─ But: may need more prompt engineering, quality gap
├─ Mixed requirements? → Hybrid approach:
│  ├─ Use closed API for complex reasoning steps
│  ├─ Use open models for simple/parallel tasks
│  └─ Route by task complexity
├─ Need tool integration? → MCP SDK (works with any model)
└─ Need agent orchestration? → OpenAI Agents SDK or LangGraph
```

---

### Hybrid Architecture Pattern

```python
# Route tasks by complexity
class ModelRouter:
    def __init__(self):
        self.frontier = OpenAIChatCompletionClient(model="gpt-4o")
        self.open = OpenAIChatCompletionClient(
            model="meta-llama/Llama-3.3-70B-Instruct-Turbo",
            base_url="https://api.together.xyz/v1"
        )

    def route(self, task: str) -> str:
        if self.is_complex(task):
            return self.frontier  # Hard tasks → closed model
        return self.open  # Easy tasks → open model

    def is_complex(self, task: str) -> bool:
        return any(kw in task.lower() for kw in
                   ["analyze", "reason", "complex", "evaluate", "decide"])
```

---

### Cost Comparison: Closed vs Open (per 1M tokens)

| Task Type | GPT-4o | Claude Sonnet | Llama-3.3-70B (Together) | Llama-3.1-8B (self-hosted) |
|---|---|---|---|---|
| Simple classification | $2.50 | $3.00 | $0.88 | $0.10 (GPU cost) |
| Complex reasoning | $10.00 | $15.00 | $0.88 | Quality gap |
| Code generation | $10.00 | $15.00 | $0.88 | Varies |
| Summarization | $2.50 | $3.00 | $0.88 | $0.10 |

---

## Workbook

### EXERCISE
Build the same simple agent (a research assistant with web search) using: 1) OpenAI Agents SDK, 2) LangGraph with an open model. Compare setup complexity, output quality, and cost for 10 queries.

### PLAN
Design your hybrid agent strategy: 1) Inventory agent tasks by complexity, 2) Classify each as "needs frontier" or "open model sufficient", 3) Implement routing logic, 4) Build MCP servers for shared tools, 5) Set up fallback from closed → open on error, 6) Monitor cost and quality.

### DECISION
For early-stage products: Start with closed APIs for speed, then migrate simple tasks to open models as you scale. For data-sensitive products: Use open models exclusively with MCP for tool integration. For cost optimization: Route 80% of tasks to open models, 20% to frontier closed models — this typically cuts cost by 60-70%.

### CHECKLIST
- [ ] Agent tasks inventoried and classified by complexity
- [ ] Model routing logic implemented
- [ ] MCP servers built for shared tools
- [ ] Fallback from closed → open configured
- [ ] Cost per task type measured
- [ ] Quality gap assessed for open model tasks

### ACTION ITEM
1. Build a simple agent with OpenAI Agents SDK — note setup steps and cost
2. Rebuild the same agent with LangGraph + an open model (Together AI or Ollama)
3. Run 10 identical queries through both — compare quality and cost
4. Implement a ModelRouter that sends complex tasks to closed, simple to open
5. Calculate your projected monthly savings from the hybrid approach
