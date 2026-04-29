# Chapter 27: Agent Evaluation & Observability

## Production Monitoring

Once your agent is live, you need continuous visibility into how it's performing. Agent Evaluation scores agents against live traffic, and Agent Observability gives you a real-time "glass box" into agent reasoning loops.

---

## Agent Evaluation

Continuous scoring of your agent against real production conversations using multi-turn autoraters.

### What Gets Evaluated

| Metric | Detail |
|---|---|
| **Task completion** | Did the agent accomplish the user's goal? |
| **Conversation quality** | Was the response helpful, accurate, and clear? |
| **Safety compliance** | Did the agent stay within safety guardrails? |
| **Tool use accuracy** | Were the right tools called with the right parameters? |
| **Instruction adherence** | Did the agent follow its system instructions? |

### Key Feature: Multi-Turn Autoraters
Evaluation doesn't just score individual responses — it evaluates **entire conversations**, understanding that the quality of a multi-turn interaction is more than the sum of its turns.

---

## Agent Observability

A real-time, glass-box view into your agent's reasoning and execution.

### What You Can See

| View | Detail |
|---|---|
| **Reasoning traces** | Step-by-step chain of thought for each response |
| **Tool calls** | Which tools were called, with what parameters, and what results |
| **Decision points** | Where the agent chose one path over another |
| **Latency breakdown** | Time spent in reasoning, tool calls, and model inference |
| **Error traces** | Full context when the agent encounters failures |
| **Memory retrieval** | Which memories were retrieved and how they influenced the response |

### Dashboard

```
┌─────────────────────────────────────────────┐
│  AGENT OBSERVABILITY DASHBOARD              │
├─────────────────────────────────────────────┤
│                                              │
│  Active conversations: 847                   │
│  Avg response time: 1.2s                     │
│  Tool call success rate: 98.3%               │
│  Safety violations (24h): 2                  │
│                                              │
│  Recent Traces:                              │
│  ┌─ User: "Check my order status"            │
│  │  ├─ Reasoning: User wants order status    │
│  │  ├─ Tool call: get_order(user_id, recent) │
│  │  ├─ Result: Order #1234, shipped, ETA 2d  │
│  │  └─ Response: "Your order #1234..."       │
│  │                                           │
│  ┌─ User: "Cancel my subscription"           │
│  │  ├─ Reasoning: User wants to cancel       │
│  │  ├─ Tool call: check_cancellation_policy  │
│  │  ├─ Policy: 30-day notice required        │
│  │  ├─ Tool call: initiate_cancellation      │
│  │  └─ Response: "I've started the..."       │
│                                              │
└─────────────────────────────────────────────┘
```

---

## Setting Up Observability

```python
# Deploy with observability enabled
agent = Agent(
    name="production-agent",
    model="gemini-3.1-pro-preview",
    observability=ObservabilityConfig(
        enabled=True,
        trace_level="full",        # "full" | "decisions_only" | "off"
        log_tool_calls=True,
        log_reasoning=True,
        log_memory_retrieval=True,
    ),
    evaluation=EvaluationConfig(
        enabled=True,
        sample_rate=0.1,           # Score 10% of live conversations
        autorater_model="gemini-3.1-flash",  # Fast model for evaluation
    ),
)
```

---

## Production Debugging Workflow

```
1. Observability alert: Agent gave a poor response
2. Pull the full reasoning trace from the dashboard
3. Identify where the reasoning went wrong:
   - Was the wrong tool called?
   - Was the wrong memory retrieved?
   - Was the reasoning itself flawed?
4. Update system instructions or tool configuration
5. Re-simulate (Chapter 26)
6. Deploy the fix
7. Monitor evaluation scores for improvement
```

---

## Pro Tips

1. **Enable evaluation at 10% sample rate.** Scoring every conversation is expensive. 10% gives you statistical significance at a fraction of the cost.

2. **Use Flash for autorating.** You don't need Pro-level reasoning to evaluate a response. Flash is fast and cheap — perfect for the autorater.

3. **Set up alerts on safety violations.** Any safety violation in production should trigger an immediate investigation.

4. **Review traces weekly.** Even when things are going well, reviewing traces helps you understand how your agent is actually behaving — which often differs from how you think it's behaving.

---
## Workbook: Monitoring Strategy

### PLAN: Evaluation & Observability Configuration

```
Evaluation:
  Sample rate: ___% (10% recommended for production)
  Autorater model: ________________ (Flash recommended)
  Metrics to track: _______________________________

Observability:
  Trace level: full / decisions_only
  Log tool calls: Y / N
  Log reasoning: Y / N
  Log memory retrieval: Y / N

Alerting:
  Safety violation → Alert to: _______________
  Quality degradation → Alert to: _____________
  Anomaly detected → Alert to: _______________
```

### CHECKLIST: Monitoring Readiness

- [ ] Agent Evaluation enabled with appropriate sample rate
- [ ] Agent Observability tracing enabled
- [ ] Alert routing configured for safety violations
- [ ] Dashboard accessible to my team
- [ ] Weekly review cadence established

### ACTION ITEM

- [ ] Document your monitoring configuration in `my-workbook/ch27-monitoring-plan.md`
