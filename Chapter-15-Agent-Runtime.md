# Chapter 15: Agent Runtime

## Execution, Scaling, & Long-Running Workflows

Agent Runtime is the execution engine that runs your agents in production. The April 2026 upgrade delivers **sub-second cold starts**, **multi-day workflows**, and **agent-to-agent orchestration**.

---

## Key Capabilities

| Capability | Detail |
|---|---|
| **Sub-second cold starts** | New agents provision in seconds, not minutes |
| **Multi-day workflows** | Agents maintain state for up to 7 days autonomously |
| **Agent-to-agent orchestration** | Agents delegate tasks to other agents |
| **Deterministic + generative paths** | Mix strict compliance flows with flexible AI reasoning |
| **WebSocket bidirectional streaming** | Real-time audio/video for live interactions |

---

## Multi-Day Workflows

This is the game-changer. Agents can now run **autonomously for days**, managing complex workflows that require extended persistence:

```
Example: Sales Prospecting Sequence (5-day workflow)

Day 1: Agent researches 200 target companies
Day 2: Agent drafts personalized outreach for top 50
Day 3: Agent sends emails and logs in CRM
Day 4: Agent monitors replies and categorizes responses
Day 5: Agent follows up with warm leads, escalates hot leads
```

The agent maintains state, context, and progress across the entire lifecycle — no manual checkpointing required.

---

## Agent-to-Agent Orchestration

Agents can seamlessly delegate tasks to one another:

```python
# Conceptual pattern
main_agent.delegate(
    task="Analyze this financial report",
    target=analyst_agent,
    context=current_context,
    callback=on_analysis_complete,
)
```

### Orchestration Patterns

| Pattern | Description | Use Case |
|---|---|---|
| **Sequential** | Agent A → Agent B → Agent C | Pipeline processing |
| **Conditional** | If X, route to Agent A; else Agent B | Intent-based routing |
| **Parallel** | Agent A and Agent B run simultaneously | Independent research tasks |
| **Merge** | Combine outputs from parallel agents | Synthesis and reporting |
| **Deterministic** | Fixed path for compliance-critical flows | Regulatory processes |
| **Generative** | Agent decides the path based on reasoning | Open-ended problem solving |

---

## WebSocket Bidirectional Streaming

For real-time customer/employee interactions:

```
Client ←──WebSocket──→ Agent Runtime ←──→ Model

- Audio streams in real-time (no buffering)
- Video frames processed live
- Model responds with audio + text simultaneously
- <200ms latency for spoken interactions
```

---

## Scaling Patterns

| Pattern | When to Use |
|---|---|
| **Auto-scaling** | Variable traffic (customer-facing agents) |
| **Reserved capacity** | Predictable load (internal processing agents) |
| **Batch processing** | Background tasks (data analysis, content evaluation) |
| **Event-driven** | Triggered by Pub/Sub events (workflow automation) |

---

## Provisioning

```bash
# Deploy an agent to Agent Runtime
gcloud agent-platform runtime deploy \
  --agent=my-agent \
  --model=gemini-3.1-pro-preview \
  --memory-bank=enabled \
  --max-runtime=7d \
  --scaling=auto
```

---

## Pro Tips

1. **Use long-running agents for complex business processes.** Don't try to cram a multi-day workflow into a single API call. Let Agent Runtime manage the state.

2. **Mix deterministic and generative paths.** For compliance flows, enforce deterministic routes. For creative/research tasks, let agents reason freely.

3. **Monitor with Agent Observability.** Always enable tracing on production agents. You need to see the reasoning loop, not just the final output.

4. **Set max-runtime appropriately.** 7-day workflows are powerful but expensive. Set runtime limits that match your actual task duration.

---
## Workbook: Runtime Configuration Planning

### PLAN: Your Agent's Runtime Needs

```
Expected concurrent users: _________
Peak QPS (queries per second): _________
Average conversation length: _________ turns / _________ minutes

Does my agent need:
  Long-running workflows (multi-day)? Y / N → Max runtime: ___d
  Real-time streaming?                Y / N
  Auto-scaling?                       Y / N → Min: ___ Max: ___
  Batch processing?                   Y / N

My runtime configuration:
  Model: ________________
  Memory Bank: Y / N
  Agent Sandbox: Y / N
  Scaling: auto / reserved
```

### EXERCISE: Estimate Your Runtime Costs

```
Conversations/day: _________
Avg tokens per conversation: _________
Model: ________________

Daily cost estimate: $________
Monthly cost estimate: $________

With auto-scaling (scale-to-zero off-hours):
  Estimated savings: ____%
```

### ACTION ITEM
- [ ] Document your runtime configuration in `my-workbook/ch15-runtime-config.md`
- [ ] Estimate your monthly Agent Runtime costs
