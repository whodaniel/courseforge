# Chapter 23: Agent Identity & Registry

## Who Are Your Agents?

As agent fleets grow, you need a **single source of truth** for who your agents are, what they can do, and what they're allowed to access. Agent Identity and Agent Registry provide this foundation.

---

## Agent Identity

Every agent receives a **unique cryptographic ID** — creating a clear, auditable trail for every action an agent takes.

### What Agent Identity Provides

| Capability | Detail |
|---|---|
| **Unique identity** | Every agent gets a verifiable cryptographic ID |
| **Authorization policies** | Define what each agent is allowed to do |
| **Audit trail** | Every action mapped back to a specific agent identity |
| **Agent-to-agent auth** | Agents authenticate to other agents and services |

### Why This Matters

Without identity:
```
"Who approved this $50K payment?" → "An AI agent" → "Which one?" → ???
```

With identity:
```
"Who approved this $50K payment?" → "Agent: accounts-payable-prod-v2 (ID: agt-7x9k2m)" 
→ "Authorized by: policy finance-approval-tier-2"
```

---

## Agent Registry

Agent Registry is the **central directory** of every agent, tool, and skill in your enterprise.

### What's Registered

| Asset | What's Tracked |
|---|---|
| **Agents** | Name, version, model, owner, status, endpoint |
| **Tools** | Name, description, access level, API spec |
| **Skills** | Name, description, agent compatibility |
| **Models** | Name, version, endpoint, fine-tuning status |

### Benefits

- **Discoverability** — Find existing agents and tools instead of rebuilding
- **Governance** — Only registered, approved assets are available to users
- **Version management** — Track which version of each agent is running
- **Dependency mapping** — Understand which agents use which tools

---

## Configuration

```python
# Register an agent
from google.cloud.agentplatform import AgentRegistry

registry = AgentRegistry()

registration = registry.register(
    agent=Agent(
        name="invoice-processor",
        version="2.1.0",
        model="gemini-3.1-pro-preview",
        owner="finance-team",
        tools=["docai", "erp-connector", "email-sender"],
        authorization_policy="finance-approval-tier-2",
    ),
)

# Agent is now discoverable and governable
print(f"Agent ID: {registration.agent_id}")
print(f"Identity: {registration.cryptographic_id}")
```

---

## Authorization Policies

```yaml
# Example authorization policy
apiVersion: agentplatform/v1
kind: AgentAuthorizationPolicy
metadata:
  name: finance-approval-tier-2
spec:
  agent: invoice-processor
  allowedActions:
    - read_invoices
    - approve_payments_up_to_10k
    - send_notifications
  deniedActions:
    - approve_payments_over_10k
    - delete_records
    - modify_erp_config
  requiresHumanApproval:
    - payments_between_5k_and_10k
```

---

## Pro Tips

1. **Register every agent.** No shadow agents. If it's running in your environment, it should be in the Registry.

2. **Set authorization policies before deploying.** Don't give agents unrestricted access and then try to lock it down later.

3. **Use cryptographic IDs for cross-system audit.** Map agent IDs to your SIEM, logging, and compliance systems for unified audit trails.

4. **Version your agents.** When you update an agent's instructions or model, register it as a new version. This lets you roll back and compare behavior.

---
## Workbook: Agent Governance Foundation

### PLAN: Register Your Agents
For each agent in your system:

| Agent Name | Role | Authorization Level | Tools Access | Data Access |
|---|---|---|---|---|
| | | | | |
| | | | | |
| | | | | |

### EXERCISE: Write an Authorization Policy
Draft an authorization policy for your most critical agent:
```
Agent: ________________

Allowed actions:
1. _______________
2. _______________
3. _______________

Denied actions:
1. _______________
2. _______________

Requires human approval for:
1. _______________
2. _______________
```

### CHECKLIST: Governance Readiness
- [ ] All agents will be registered in Agent Registry
- [ ] Each agent has a cryptographic identity
- [ ] Authorization policies defined per agent
- [ ] Tool access follows least-privilege principle
- [ ] Audit trail covers all agent actions

### ACTION ITEM
- [ ] Create your agent registry in `my-workbook/ch23-agent-registry.md`
- [ ] Draft authorization policies for each agent
