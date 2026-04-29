# Chapter 39: Recipe — Building a Multi-Agent Workflow

## Orchestrating Specialized Agents

Most real-world products need more than one agent. This recipe shows you how to design, build, and deploy a multi-agent system using ADK's graph-based orchestration.

---

## When You Need Multi-Agent

```
You need multi-agent when:
  ✓ A single agent can't handle all user intents effectively
  ✓ Different tasks require different models (e.g., Pro for reasoning, Flash for simple queries)
  ✓ Some tasks need strict compliance flows while others need creative flexibility
  ✓ You want to isolate tool access (agent A can access payments, agent B cannot)
  ✓ Your workflow has distinct phases (research → analysis → action)
```

---

## Design Pattern: Router + Specialists

This is the most common and recommended pattern for multi-agent systems.

```
                    ┌───────────┐
                    │   Router   │
                    │  Agent     │
                    │(Gemini 3.1 │
                    │ Flash)     │
                    └─────┬─────┘
                          │
            ┌─────────────┼──────────────┐
            │             │              │
       ┌────▼────┐  ┌────▼────┐  ┌─────▼────┐
       │ Support  │  │ Sales   │  │Technical │
       │ Agent    │  │ Agent   │  │Agent     │
       │(Pro +    │  │(Pro +   │  │(Pro +    │
       │ CRM tool)│  │Catalog) │  │Code tool)│
       └─────────┘  └─────────┘  └──────────┘
```

### Implementation

```python
from google.cloud.agentplatform import Agent, Graph, Tool

# Define tools
crm_tool = Tool.from_connector("salesforce")
catalog_tool = Tool.from_connector("product_catalog")
code_tool = Tool.from_function(name="execute_code", function=run_python)

# Router agent (fast, cheap — classifies intent and delegates)
router = Agent(
    name="router",
    model="gemini-3.1-flash",
    instruction="""Classify the user's intent and delegate to the appropriate specialist:
    - Support: billing issues, account problems, complaints, refunds
    - Sales: product recommendations, pricing, comparisons
    - Technical: code help, API questions, integration support
    
    Respond with ONLY the specialist name.""",
)

# Specialist agents
support_agent = Agent(
    name="support",
    model="gemini-3.1-pro-preview",
    instruction="You handle customer support. Be empathetic and thorough. "
                "Always check the CRM for customer history before responding.",
    tools=[crm_tool],
    memory_bank=MemoryBankConfig(enabled=True, profile_type="per_user"),
)

sales_agent = Agent(
    name="sales",
    model="gemini-3.1-pro-preview",
    instruction="You help customers find the right product. Ask about their needs, "
                "then search the catalog for matches. Provide comparisons when relevant.",
    tools=[catalog_tool],
)

tech_agent = Agent(
    name="technical",
    model="gemini-3.1-pro-preview",
    instruction="You provide technical support. Help with code, APIs, and integrations. "
                "Execute code when needed to demonstrate solutions.",
    tools=[code_tool],
    sandbox=SandboxConfig(enabled=True),
)

# Build the graph
workflow = Graph()
workflow.add_node("classify", router)
workflow.add_node("support", support_agent, condition="support")
workflow.add_node("sales", sales_agent, condition="sales")
workflow.add_node("technical", tech_agent, condition="technical")

# Main agent
main_agent = Agent(
    name="customer_assistant",
    graph=workflow,
    model="gemini-3.1-pro-preview",
)
```

---

## Design Pattern: Pipeline

For sequential processing workflows.

```python
# Research → Analysis → Report pipeline
research = Agent(
    name="researcher",
    model="gemini-3.1-pro-preview",
    instruction="Research the topic thoroughly. Gather all relevant information.",
    tools=[search_tool, docai_tool],
)

analyst = Agent(
    name="analyst",
    model="gemini-3.1-pro-preview",
    instruction="Analyze the research findings. Identify key insights and patterns.",
    tools=[code_tool],
    sandbox=SandboxConfig(enabled=True),
)

writer = Agent(
    name="writer",
    model="gemini-3.1-pro-preview",
    instruction="Write a clear, actionable report based on the analysis.",
)

pipeline = Graph()
pipeline.add_edge("research", "analyze")
pipeline.add_edge("analyze", "write")
```

---

## Design Pattern: Parallel + Merge

For independent tasks that need to be synthesized.

```python
# Parallel research + merge
financial = Agent(name="financial_research", instruction="Research financial data...")
market = Agent(name="market_research", instruction="Research market trends...")
competitive = Agent(name="competitive_research", instruction="Research competitors...")

synthesizer = Agent(
    name="synthesizer",
    model="gemini-3.1-pro-preview",
    instruction="Merge all research findings into a unified strategy brief.",
)

graph = Graph()
graph.add_parallel(["financial", "market", "competitive"], "synthesizer")
```

---

## Production Checklist

- [ ] Each agent has its own Agent Identity
- [ ] All agents registered in Agent Registry
- [ ] Tool access scoped per agent (principle of least privilege)
- [ ] Router uses Flash (cost-efficient for classification)
- [ ] Specialists use Pro (high-quality for complex tasks)
- [ ] Memory Bank enabled for user-facing agents
- [ ] Agent Sandbox enabled for code-executing agents
- [ ] All traffic routed through Agent Gateway
- [ ] Model Armor enabled for all external inputs
- [ ] Agent Simulation covers all routing paths
- [ ] Agent Evaluation monitors each specialist independently

---

## Pro Tips

1. **Use Flash for the router.** Classification doesn't need Pro-level reasoning. Save Pro for the specialists.

2. **Scope tools tightly.** The support agent doesn't need code execution. The tech agent doesn't need payment access. Each agent gets only the tools it needs.

3. **Test routing accuracy.** The most common failure in multi-agent systems is misrouting. Simulate thousands of conversations and measure routing accuracy.

4. **Monitor per-agent metrics.** Don't aggregate all agents into one evaluation score. Track each specialist's performance independently.

---
## Workbook: Multi-Agent System Design

### EXERCISE: Design Your Multi-Agent Architecture
```
Pattern chosen: Router + Specialists / Pipeline / Parallel + Merge / Custom

Agents in my system:
1. Name: ________________ Model: ____________ Role: ________________
   Tools: _______________________ Memory: Y/N Sandbox: Y/N

2. Name: ________________ Model: ____________ Role: ________________
   Tools: _______________________ Memory: Y/N Sandbox: Y/N

3. Name: ________________ Model: ____________ Role: ________________
   Tools: _______________________ Memory: Y/N Sandbox: Y/N

Routing logic:
If _____________ → Agent 1
If _____________ → Agent 2
If _____________ → Agent 3
Else _____________ → Agent ____
```

### CHECKLIST: Multi-Agent Production Readiness
- [ ] Each agent has a clear single responsibility
- [ ] Router uses Flash (cost-efficient)
- [ ] Specialists use Pro (high-quality)
- [ ] Tool access scoped per agent (least privilege)
- [ ] All agents registered with Identity
- [ ] Simulation covers all routing paths
- [ ] Each agent evaluated independently

### ACTION ITEM
- [ ] Draw your multi-agent architecture diagram
- [ ] Document it in `my-workbook/ch39-multi-agent-design.md`
