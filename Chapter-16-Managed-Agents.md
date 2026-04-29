# Chapter 16: Managed Agents

## Deploying Agents at Scale

Managed Agents is Anthropic's suite of composable APIs for building and deploying production AI agents. It provides the infrastructure layer so you focus on agent logic, not orchestration plumbing.

---

## 16.1 What Are Managed Agents?

Managed Agents handle the hard parts of agent deployment:

- Session lifecycle management
- Tool orchestration and execution
- Memory persistence across turns
- Agentic loop execution
- Concurrency and scaling

You define the agent's tools, instructions, and memory. Anthropic runs the loop.

---

## 16.2 Pricing

| Component | Cost |
|-----------|------|
| Token usage | Standard model rates (input + output) |
| Active runtime | $0.08/session-hour |

You pay standard token rates for every request, plus $0.08 for each hour a session is actively processing. Idle time between user messages is not billed.

**Example**: An agent that runs for 30 active minutes across a 2-hour wall-clock session costs $0.04 in runtime + standard token fees.

---

## 16.3 Architecture

```
Your Application
    │
    ▼
Managed Agent API
    │
    ├── Agent Definition
    │   ├── System prompt + instructions
    │   ├── Tool definitions (client + server)
    │   ├── Memory configuration
    │   └── Sub-agent delegation
    │
    ├── Session Management
    │   ├── Create session
    │   ├── Send message → agentic loop runs
    │   ├── Receive streamed response
    │   └── Session persists across turns
    │
    └── Infrastructure
        ├── Auto-scaling
        ├── Tool execution (server tools)
        ├── Client tool proxy
        └── Observability hooks
```

---

## 16.4 Building a Managed Agent

### Step 1: Define the Agent

```python
agent = client.agents.create(
    name="support-agent",
    model="claude-sonnet-4-20250514",
    instructions="You are a customer support agent. Triage issues,
                  search the knowledge base, and draft responses.
                  Escalate to a human when confidence < 80%.",
    tools=[
        {"type": "web_search"},
        {"type": "mcp_connector", "server_name": "zendesk"},
        {"name": "escalate", "description": "Escalate to human agent",
         "input_schema": {"type": "object",
                          "properties": {"reason": {"type": "string"},
                                         "ticket_id": {"type": "string"}},
                          "required": ["reason", "ticket_id"]}}
    ],
    memory={"enabled": True}
)
```

### Step 2: Create a Session

```python
session = client.agents.sessions.create(agent_id=agent.id)
```

### Step 3: Interact

```python
response = client.agents.sessions.messages.create(
    session_id=session.id,
    content="My order hasn't arrived after 10 days. Order #ORD-4521."
)
# Agent runs the agentic loop: searches KB, queries Zendesk,
# drafts response — all automatically
print(response.content)
```

---

## 16.5 Memory in Managed Agents

| Memory Type | Scope | Use Case |
|-------------|-------|----------|
| Session memory | Single session | Context within one conversation |
| Agent memory | All sessions for this agent | Shared knowledge across users |
| User memory | All sessions for this user | Personalized behavior |

Enable with `memory={"enabled": True}` in agent creation.

---

## 16.6 Sub-Agent Delegation

Managed Agents can delegate to sub-agents:

```python
agent = client.agents.create(
    name="orchestrator",
    model="claude-sonnet-4-20250514",
    instructions="Route requests to the appropriate specialist.",
    sub_agents=[
        {"agent_id": "billing-agent-id", "trigger": "billing questions"},
        {"agent_id": "technical-agent-id", "trigger": "technical issues"},
    ]
)
```

The orchestrator decides which sub-agent to invoke. Sub-agents run in parallel when independent.

---

## 16.7 Scaling Considerations

| Concern | Mitigation |
|---------|-----------|
| Concurrency | Managed Agents auto-scale; no capacity planning needed |
| Cost control | Set `max_runtime_hours` per session; use spend controls |
| Latency | Use Priority tier for user-facing agents; Batch for background |
| Tool timeouts | Set `tool_timeout` per tool definition (default 30s) |
| Session cleanup | Set `ttl` on sessions; auto-expire idle sessions |

---

## 16.8 Decision Tree: Managed Agents vs. Custom Agent Loop

```
Building an agent?
├── Need production scaling & reliability → Managed Agents
├── Need session persistence & memory → Managed Agents
├── Simple single-turn tool use → Messages API + manual tool loop
├── Full control over agentic loop → Custom loop (Messages API)
├── Need sub-agent orchestration → Managed Agents
└── Prototyping / experimenting → Custom loop first, migrate to Managed Agents
```

---

## 16.9 Observability

Managed Agents emit structured events for monitoring:

| Event | What It Tracks |
|-------|---------------|
| `session.started` | New session created |
| `tool.invoked` | Tool call initiated |
| `tool.completed` | Tool result returned |
| `agent.thinking` | Extended thinking output |
| `session.completed` | Session ended |

Integrate with OpenTelemetry for full observability dashboards.

---

# Workbook

## EXERCISE

1. Create a Managed Agent with one client tool and one server tool. Start a session and send a message that triggers both tools.
2. Enable memory on your agent. Send two messages in sequence and verify the agent remembers context from the first.
3. Configure a sub-agent delegation. Create a simple "router" agent that delegates to two specialist agents based on topic.
4. Set `max_runtime_hours` and `ttl` on a session. Verify the session auto-expires after idle time.

## PLAN

Design your production agent architecture:

| Agent | Model | Tools | Memory | Sub-Agents |
|-------|-------|-------|--------|------------|
| Orchestrator | claude-sonnet-4 | web_search, escalate | Agent-level | billing, technical |
| Billing Agent | claude-sonnet-4 | mcp:stripe, mcp:salesforce | Session-level | — |
| Technical Agent | claude-sonnet-4 | mcp:zendesk, code_execution | Session-level | — |

## DECISION

You're deploying a customer support agent that handles 10K sessions/day. It needs web search, Zendesk access, and sub-agent routing. Average session is 5 active minutes.

**Cost estimate:**

| Component | Calculation | Daily Cost |
|-----------|-----------|------------|
| Runtime | 10,000 × 5/60 hrs × $0.08 | $66.67 |
| Tokens | ~2K input + 1K output per session × standard rates | Varies by model |
| Web search | ~0.5 searches/session × $10/1K | $50.00 |

## CHECKLIST

- [ ] Managed Agent created with tools and instructions
- [ ] Session started and multi-turn interaction tested
- [ ] Memory enabled and verified across turns
- [ ] Sub-agent delegation configured and tested
- [ ] Runtime and TTL limits set on sessions
- [ ] Cost estimated for production load
- [ ] Observability events captured (at least tool.invoked)
- [ ] Failover / error handling tested (invalid tool result)

## ACTION ITEM

**This week**: Create a Managed Agent for your most common automated workflow. Start with one server tool and one client tool. Enable memory. Run a multi-turn session and verify the agentic loop executes correctly. Estimate production costs based on your expected session volume.
