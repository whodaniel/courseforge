# Ch 36: Recipe — Multi-Agent System with Open Models

## Subtitle: Orchestrate Multiple Agents Using Open-Source Models

---

### Overview

Multi-agent systems delegate tasks to specialized agents that collaborate. This recipe builds a multi-agent system using CrewAI for orchestration and open models for inference, with task routing by complexity to optimize cost and quality.

---

### Architecture

```
User Request
    ↓
[Router Agent] → Determines complexity and type
    ↓
┌─────────────┬─────────────┬─────────────┐
│ Researcher  │   Writer    │   Reviewer  │
│ (70B model) │  (8B model) │  (70B model)│
└─────────────┴─────────────┴─────────────┘
    ↓               ↓               ↓
[Tool: Search]  [Tool: None]   [Tool: Scoring]
    ↓               ↓               ↓
         ┌─────────────────┐
         │  Final Response  │
         └─────────────────┘
```

---

### Step 1: Define Agent Roles

| Agent | Role | Model | Tools | Why This Model |
|---|---|---|---|---|
| Router | Classify request, delegate | 8B (fast) | None | Simple classification, speed matters |
| Researcher | Search and gather information | 70B (accurate) | Web search, DB query | Needs reasoning for search strategy |
| Writer | Draft responses | 8B (sufficient) | None | Writing is easier than reasoning |
| Reviewer | Quality check, approve/reject | 70B (thorough) | Scoring rubric | Needs judgment for quality assessment |
| Specialist | Domain-specific tasks | 70B (varies) | Domain tools | Complex domain reasoning |

---

### Step 2: Implement with CrewAI

```python
from crewai import Agent, Task, Crew, Process
from crewai_tools import SerperDevTool, ScrapeWebsiteTool

researcher = Agent(
    role="Senior Research Analyst",
    goal="Find accurate, comprehensive information on the topic",
    backstory="You are a meticulous researcher with 15 years of experience.",
    tools=[SerperDevTool(), ScrapeWebsiteTool()],
    llm="together/meta-llama/Llama-3.3-70B-Instruct-Turbo",
    verbose=True
)

writer = Agent(
    role="Technical Writer",
    goal="Create clear, accurate, well-structured content",
    backstory="You are a skilled writer who makes complex topics accessible.",
    llm="ollama/llama3.1",
    verbose=True
)

reviewer = Agent(
    role="Quality Reviewer",
    goal="Ensure accuracy, completeness, and quality of all outputs",
    backstory="You are a strict editor who catches every error.",
    llm="together/meta-llama/Llama-3.3-70B-Instruct-Turbo",
    verbose=True
)
```

---

### Step 3: Define Tasks and Workflow

```python
research_task = Task(
    description="""Research the following topic thoroughly:
    {topic}
    
    Find at least 3 authoritative sources. Focus on:
    - Key facts and statistics
    - Recent developments
    - Expert opinions""",
    expected_output="A structured research report with cited sources",
    agent=researcher
)

write_task = Task(
    description="""Based on the research findings, write a comprehensive article:
    
    Requirements:
    - 500-800 words
    - Clear structure with headers
    - Cite all sources
    - Written for a technical audience""",
    expected_output="A polished article with citations",
    agent=writer
)

review_task = Task(
    description="""Review the article for:
    - Factual accuracy (check against research)
    - Completeness (all key points covered)
    - Clarity and readability
    - Source citations present
    
    If issues are found, describe exactly what needs to be fixed.""",
    expected_output="Approved article OR specific revision requests",
    agent=reviewer
)

crew = Crew(
    agents=[researcher, writer, reviewer],
    tasks=[research_task, write_task, review_task],
    process=Process.sequential,
    verbose=True
)

result = crew.kickoff(inputs={"topic": "Open-source LLM deployment strategies"})
```

---

### Step 4: Implement Task Routing

```python
from langchain_community.llms import Ollama
from langchain_openai import ChatOpenAI

class ModelRouter:
    def __init__(self):
        self.fast_model = Ollama(model="llama3.1")
        self.smart_model = ChatOpenAI(
            model="meta-llama/Llama-3.3-70B-Instruct-Turbo",
            base_url="https://api.together.xyz/v1",
            api_key=os.environ["TOGETHER_API_KEY"]
        )

    def route(self, task: str) -> object:
        classification = self.fast_model.invoke(
            f"Classify this task as 'simple' or 'complex': {task}"
        )
        if "complex" in classification.lower():
            return self.smart_model
        return self.fast_model

    def estimate_cost(self, task: str, model: str) -> float:
        if model == "fast":
            return 0.0  # Local model
        return 0.001  # ~$0.001 per request for 70B
```

---

### Step 5: Add Observability

```python
import os
os.environ["LANGSMITH_TRACING"] = "true"
os.environ["LANGSMITH_PROJECT"] = "multi-agent-system"

# Track agent interactions
def run_with_tracking(crew, topic: str):
    with tracer.start_as_current_span("multi_agent_run") as span:
        span.set_attribute("topic", topic)
        span.set_attribute("agents", len(crew.agents))
        
        result = crew.kickoff(inputs={"topic": topic})
        
        span.set_attribute("tokens_used", estimate_tokens(result))
        return result
```

---

### Cost Optimization by Complexity

| Task Type | Model | Cost/Request | Quality | Latency |
|---|---|---|---|---|
| Classification/routing | 8B local | $0.00 | Sufficient | <1s |
| Simple writing | 8B local | $0.00 | Good | ~3s |
| Complex research | 70B cloud | $0.01-0.05 | Excellent | ~10s |
| Quality review | 70B cloud | $0.01-0.03 | Excellent | ~5s |
| Full pipeline (avg) | Mixed | $0.02-0.08 | Excellent | ~20s |

---

## Workbook

### EXERCISE
Build a 3-agent CrewAI crew: 1) Researcher with web search (70B), 2) Writer (8B local), 3) Reviewer (70B). Run on 5 topics. Track: quality (1-5), cost per run, and total latency. Compare against a single-agent approach.

### PLAN
Design your multi-agent system: 1) Define 3-5 agent roles for your product, 2) Assign models based on task complexity (8B for simple, 70B for hard), 3) Implement with CrewAI or LangGraph, 4) Add task routing, 5) Enable LangSmith tracing, 6) Benchmark cost and quality vs single-agent.

### DECISION
For content pipelines: Use CrewAI (role-based, sequential process). For complex workflows with branching: Use LangGraph (graph-based, conditional edges). Always route by complexity — use 8B models for 80% of tasks, 70B for 20%. This cuts cost by 60-80% vs using 70B for everything.

### CHECKLIST
- [ ] Agent roles defined with clear responsibilities
- [ ] Model assignment per agent (fast vs smart)
- [ ] Task routing implemented
- [ ] LangSmith tracing enabled
- [ ] Cost per pipeline run measured
- [ ] Quality compared vs single-agent baseline

### ACTION ITEM
1. Define 3 agent roles for your product
2. Implement with CrewAI, assigning models by task complexity
3. Run 5 test topics and measure quality, cost, and latency
4. Compare against a single 70B agent on the same tasks
5. Optimize model routing to minimize cost while maintaining quality
