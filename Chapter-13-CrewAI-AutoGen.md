# Ch 13: CrewAI & AutoGen

## Subtitle: Multi-Agent Systems — When One Agent Isn't Enough

---

### Why Multi-Agent Frameworks

Complex tasks often require multiple specialized agents working together — a researcher, a writer, a reviewer. CrewAI and AutoGen provide frameworks for orchestrating these collaborations with distinct approaches.

---

### CrewAI — Role-Based Multi-Agent

CrewAI models teams as crews: each agent has a role, goal, and backstory. Tasks flow between agents like a human team.

```bash
pip install crewai crewai-tools
```

| Concept | Description |
|---|---|
| Agent | Role, goal, backstory, tools, LLM |
| Task | Description, expected output, assigned agent |
| Crew | Team of agents, process (sequential/hierarchical) |
| Tool | Functions agents can use (search, code, etc.) |

```python
from crewai import Agent, Task, Crew, Process
from crewai_tools import SerperDevTool, ScrapeWebsiteTool

# Define agents
researcher = Agent(
    role="Senior Research Analyst",
    goal="Uncover cutting-edge developments in AI",
    backstory="You're a veteran researcher with 10 years in AI.",
    tools=[SerperDevTool(), ScrapeWebsiteTool()],
    llm="ollama/llama3.1",
    verbose=True
)

writer = Agent(
    role="Technical Writer",
    goal="Transform research into compelling articles",
    backstory="You're a skilled writer who explains complex topics clearly.",
    llm="ollama/llama3.1",
    verbose=True
)

# Define tasks
research_task = Task(
    description="Research the latest developments in open-source LLMs",
    expected_output="A detailed research report with key findings",
    agent=researcher
)

write_task = Task(
    description="Write a 500-word article based on the research findings",
    expected_output="A polished, publication-ready article",
    agent=writer
)

# Create and run crew
crew = Crew(
    agents=[researcher, writer],
    tasks=[research_task, write_task],
    process=Process.sequential
)

result = crew.kickoff()
```

---

### AutoGen — Microsoft's Conversation Framework

AutoGen models multi-agent interaction as conversations. Agents exchange messages in rounds, enabling flexible collaboration patterns.

```bash
pip install autogen-agentchat autogen-ext
```

| Concept | Description |
|---|---|
| AssistantAgent | LLM-powered agent with tools |
| UserProxyAgent | Represents the human user |
| GroupChat | Multi-agent conversation round-robin |
| GroupChatManager | Orchestrates group conversations |

```python
from autogen_agentchat.agents import AssistantAgent
from autogen_agentchat.teams import RoundRobinGroupChat
from autogen_ext.models.openai import OpenAIChatCompletionClient

# Configure open model
model_client = OpenAIChatCompletionClient(
    model="meta-llama/Llama-3.3-70B-Instruct-Turbo",
    base_url="https://api.together.xyz/v1",
    api_key=os.environ["TOGETHER_API_KEY"]
)

# Define agents
planner = AssistantAgent("planner", model_client=model_client,
    system_message="You plan research strategies.")
researcher = AssistantAgent("researcher", model_client=model_client,
    system_message="You execute research tasks.")
writer = AssistantAgent("writer", model_client=model_client,
    system_message="You write clear summaries.")

# Group chat
team = RoundRobinGroupChat([planner, researcher, writer], max_turns=6)
result = await team.run(task="Research and summarize RAG best practices")
```

---

### Comparison: CrewAI vs AutoGen vs LangGraph

| Feature | CrewAI | AutoGen | LangGraph |
|---|---|---|---|
| Paradigm | Role-based crew | Conversation-based | Graph-based |
| Agent Definition | Role + Goal + Backstory | System message + tools | State + nodes + edges |
| Orchestration | Sequential / Hierarchical | Round-robin / Custom | Custom graph (any topology) |
| State Management | Per-task output | Message history | Persistent graph state |
| Human-in-Loop | Via input tasks | UserProxyAgent | Interrupt nodes |
| Tool Integration | CrewAI Tools ecosystem | Python functions | LangChain tools |
| Best For | Structured team workflows | Flexible conversation | Complex branching logic |
| Open Model Support | Via Ollama/Together/etc. | Via OpenAI-compatible | Via any LangChain LLM |

---

### Decision Tree: Which Multi-Agent Framework?

```
Need multiple agents?
├─ Clear role separation (researcher/writer/reviewer)? → CrewAI
├─ Free-form conversation between agents? → AutoGen
├─ Complex graph workflow with loops/branching? → LangGraph
├─ Need persistent state across steps? → LangGraph
├─ Want simplest setup for 2-3 agents? → CrewAI
└─ Need maximum flexibility? → LangGraph
```

---

### Production Considerations

| Concern | CrewAI | AutoGen | LangGraph |
|---|---|---|---|
| Token Cost | Higher (role backstory in every call) | Medium | Lowest (minimal system prompts) |
| Error Handling | Task-level retry | Message-level retry | Node-level retry + fallback |
| Observability | Basic logging | Basic logging | LangSmith (full tracing) |
| Scaling | Per-crew concurrency | Per-conversation | Graph execution can scale |
| Cost Optimization | Use small models for simple agents | Route by complexity | Model-per-node routing |

```python
# CrewAI: Use different models for different agents
researcher = Agent(..., llm="together/meta-llama/Llama-3.3-70B-Instruct-Turbo")
writer = Agent(..., llm="ollama/llama3.1")  # Cheaper for writing
reviewer = Agent(..., llm="together/meta-llama/Llama-3.3-70B-Instruct-Turbo")  # Quality gate
```

---

## Workbook

### EXERCISE
Build a 3-agent CrewAI crew: Researcher (web search), Writer (drafts article), Reviewer (checks quality and requests revisions). Run it on a topic and observe the agent interactions. Then rebuild the same workflow in LangGraph and compare.

### PLAN
Design your multi-agent system: 1) Identify required agent roles, 2) Map task flow between agents, 3) Choose framework based on workflow topology, 4) Implement with open models, 5) Add observability, 6) Optimize model assignment per agent.

### DECISION
For structured content pipelines (research → write → review): Use CrewAI — the role abstraction matches the workflow. For conversational AI with multiple perspectives: Use AutoGen. For complex workflows with conditional branching, loops, or human approval: Use LangGraph. Always use the smallest model that works for each agent role.

### CHECKLIST
- [ ] Agent roles defined with clear responsibilities
- [ ] Task flow mapped between agents
- [ ] Framework selected based on workflow complexity
- [ ] Open models configured for each agent
- [ ] Observability/logging added
- [ ] Cost per workflow run estimated

### ACTION ITEM
1. Install CrewAI and build a 3-agent crew with sequential process
2. Run the crew on a test task and review the output
3. Rebuild the same workflow in LangGraph using StateGraph
4. Compare: ease of implementation, output quality, token usage, and observability
5. Document your framework choice and rationale in a decision record
