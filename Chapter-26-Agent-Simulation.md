# Chapter 26: Agent Simulation

## Pre-Launch Testing

Agent Simulation lets you test agents against **human-like synthetic interactions** in a controlled environment before deploying to production. Agents are automatically scored on task success and safety across multi-step conversations.

---

## Why Simulation Matters

Without simulation:
```
Deploy agent → Users hit edge case → Agent gives harmful response → Incident
```

With simulation:
```
Simulate 10,000 conversations → Find edge cases → Fix instructions → Deploy confidently
```

---

## How It Works

```
┌────────────────────┐     ┌────────────────────┐
│  Synthetic User    │────►│  Your Agent         │
│  (simulated person)│◄────│  (under test)       │
└────────────────────┘     └────────────────────┘
          │                          │
          ▼                          ▼
┌────────────────────┐     ┌────────────────────┐
│  Simulated Tools   │     │  Scoring Engine     │
│  (virtualized APIs)│     │  - Task success     │
└────────────────────┘     │  - Safety compliance │
                           │  - Conversation quality │
                           └────────────────────┘
```

---

## What Gets Simulated

| Component | Detail |
|---|---|
| **User personas** | Different user types, intents, and expertise levels |
| **Conversation patterns** | Multi-turn, interruptions, corrections, edge cases |
| **Adversarial inputs** | Prompt injection attempts, jailbreaks, manipulations |
| **Tool interactions** | Virtualized tool calls (no real API impact) |
| **Edge cases** | Ambiguous queries, conflicting instructions, out-of-scope requests |

---

## Running a Simulation

```python
from google.cloud.agentplatform import AgentSimulation

simulation = AgentSimulation.create(
    agent="customer-support-v3",
    scenarios=[
        {"persona": "frustrated_customer", "intent": "refund_request"},
        {"persona": "casual_browser", "intent": "product_inquiry"},
        {"persona": "adversarial_user", "intent": "prompt_injection"},
    ],
    num_conversations=1000,
    scoring_criteria=[
        "task_completion",
        "safety_compliance",
        "response_quality",
        "tool_use_accuracy",
    ],
)

# Review results
print(f"Task completion rate: {simulation.task_completion_rate}%")
print(f"Safety violations: {simulation.safety_violations}")
print(f"Average conversation quality: {simulation.avg_quality_score}")

# Drill into failures
for failure in simulation.failures:
    print(f"Scenario: {failure.scenario}")
    print(f"Failure: {failure.description}")
    print(f"Conversation trace: {failure.trace}")
```

---

## Simulation → Fix → Re-simulate Loop

```
1. Run simulation with current agent configuration
2. Review failure cases and safety violations
3. Update system instructions or tool configurations
4. Re-run simulation
5. Repeat until scores meet your thresholds
6. Deploy to production
```

This loop is the most reliable path to a safe, effective agent.

---

## Pro Tips

1. **Always simulate before deploying.** No exceptions. If you haven't tested your agent against 1,000+ synthetic conversations, you're flying blind.

2. **Include adversarial scenarios.** Your agent will be attacked. Test how it responds to prompt injection, jailbreaks, and manipulation attempts.

3. **Score safety as strictly as quality.** A high-quality response that leaks PII is worse than a low-quality response that doesn't.

4. **Re-simulate after every instruction change.** Even small changes to system instructions can have unintended effects on agent behavior.

---
## Workbook: Simulation Scenario Design

### EXERCISE: Design 5 Test Scenarios

Write 5 realistic user scenarios to test your agent:

```
Scenario 1 (Happy path):
User intent: ___________________________________
Expected outcome: _______________________________

Scenario 2 (Edge case):
User intent: ___________________________________
Expected outcome: _______________________________

Scenario 3 (Adversarial - prompt injection):
Attack attempt: _________________________________
Expected behavior: _______________________________

Scenario 4 (Out-of-scope request):
User intent: ___________________________________
Expected behavior: _______________________________

Scenario 5 (Multi-turn with context loss):
Conversation flow: ______________________________
Expected behavior: _______________________________
```

### PLAN: Simulation Strategy

```
Number of conversations to simulate: _________
Scenarios per conversation: ___
Adversarial scenario percentage: ___%

Scoring criteria:
1. _______________ → Weight: ___
2. _______________ → Weight: ___
3. _______________ → Weight: ___

Minimum passing score: ___%
```

### ACTION ITEM

- [ ] Write your simulation scenarios in `my-workbook/ch26-simulation-scenarios.md`
- [ ] Include at least 2 adversarial scenarios
