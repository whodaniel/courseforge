# Chapter 28: Agent Optimizer

## Auto-Refinement from Real Failures

Agent Optimizer automatically clusters real-world failures from your production agent and suggests refined system instructions to improve accuracy — no manual log-diving required.

---

## The Problem It Solves

Without Optimizer:
```
1. Agent goes live
2. Some conversations fail (wrong answers, bad tool calls, safety issues)
3. Someone manually reviews logs (time-consuming)
4. Someone identifies patterns (subjective)
5. Someone updates instructions (trial and error)
6. Repeat
```

With Optimizer:
```
1. Agent goes live
2. Optimizer automatically clusters failures
3. Optimizer suggests specific instruction refinements
4. You review and apply suggestions
5. Re-simulate to validate
6. Deploy with confidence
```

---

## How It Works

```
Production Conversations
         │
         ▼
┌───────────────────┐
│  Failure Clustering │── Groups similar failures
└───────┬───────────┘
        │
        ▼
┌───────────────────┐
│  Pattern Analysis  │── Identifies root causes
└───────┬───────────┘
        │
        ▼
┌───────────────────┐
│  Instruction       │── Suggests specific changes
│  Refinement        │
└───────┬───────────┘
        │
        ▼
  Suggested system instruction updates
  (reviewed by you before applying)
```

---

## Using Agent Optimizer

```python
from google.cloud.agentplatform import AgentOptimizer

# Analyze recent failures
optimization = AgentOptimizer.analyze(
    agent="customer-support-v3",
    time_range="7d",
    min_failure_cluster_size=5,  # Only suggest fixes for patterns, not one-offs
)

# Review suggestions
for suggestion in optimization.suggestions:
    print(f"Failure cluster: {suggestion.cluster_description}")
    print(f"Occurrences: {suggestion.occurrence_count}")
    print(f"Suggested instruction change:")
    print(f"  ADD: {suggestion.instruction_to_add}")
    print(f"  MODIFY: {suggestion.instruction_to_modify}")
    print()

# Apply selected suggestions
for suggestion in selected_suggestions:
    suggestion.apply(agent="customer-support-v3")
```

---

## Example Output

```
Failure cluster: Agent recommends discontinued products
Occurrences: 47 in the last 7 days
Root cause: Agent doesn't check product availability before recommending
Suggested instruction change:
  ADD: "Before recommending any product, verify it is currently 
       in stock and not discontinued using the product_availability tool."

Failure cluster: Agent provides medical advice for health questions
Occurrences: 12 in the last 7 days  
Root cause: No explicit prohibition in system instructions
Suggested instruction change:
  ADD: "Never provide medical advice, diagnosis, or treatment 
       recommendations. For health-related questions, direct 
       users to consult a healthcare professional."
```

---

## The Optimizer → Simulation → Deploy Loop

```
1. Optimizer analyzes production failures
2. Optimizer suggests instruction refinements
3. You review and approve suggestions
4. Re-run Agent Simulation with updated instructions
5. If simulation scores improve → deploy
6. If simulation scores don't improve → iterate on the suggestions
7. Monitor Agent Evaluation scores after deployment
```

This is the **continuous improvement loop** for production agents.

---

## Pro Tips

1. **Run Optimizer weekly.** Don't wait for a major incident. Small, regular improvements compound over time.

2. **Review before applying.** Optimizer's suggestions are good but not infallible. Always review the proposed instruction changes for alignment with your product's intent.

3. **Set a minimum cluster size.** One-off failures are noise, not signal. Only act on patterns that appear 5+ times.

4. **Re-simulate after every optimization.** An instruction change that fixes one failure pattern might break another. Always validate with simulation before deploying.

---
## Workbook: Optimization Cadence

### PLAN: Your Weekly Optimization Workflow

```
Day: ____________ (recommended: Monday)

Optimizer settings:
  Time range: 7d
  Min cluster size: 5 (ignore one-off failures)
  Auto-apply: N (always review before applying)

Review process:
1. Read Optimizer suggestions
2. Classify: valid fix / false positive / needs investigation
3. Apply valid fixes
4. Re-simulate to validate
5. Deploy if simulation scores improve

My optimization log location: my-workbook/ch28-optimization-log.md
```

### ACTION ITEM

- [ ] Set a weekly calendar reminder for Agent Optimizer review
- [ ] Create `my-workbook/ch28-optimization-log.md` as your ongoing optimization journal
