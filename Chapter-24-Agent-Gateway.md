# Chapter 24: Agent Gateway

## The Air Traffic Control

Agent Gateway is the unified control point for all agent connectivity — providing secure access between agents, tools, and external services while enforcing consistent security policies and Model Armor protections.

---

## What Agent Gateway Does

```
                    ┌─────────────────────────┐
                    │     AGENT GATEWAY        │
                    │                          │
  Users ──────────►│  Authentication          │
                    │  Authorization           │
  Agents ─────────►│  Rate limiting           │
                    │  Model Armor             │
  Tools ──────────►│  Prompt injection defense │
                    │  Data leakage prevention  │
  External APIs ──►│  Traffic routing          │
                    │  Load balancing           │
                    │  Audit logging            │
                    └─────────────────────────┘
                              │
                    ┌─────────┴──────────┐
                    │  YOUR AGENT FLEET   │
                    │  (Agent Runtime)    │
                    └────────────────────┘
```

---

## Key Features

| Feature | Detail |
|---|---|
| **Unified connectivity** | Single entry point for all agent interactions |
| **Security policy enforcement** | Consistent policies across all agents and tools |
| **Model Armor integration** | Prompt injection and data leakage protection at the gateway level |
| **Rate limiting** | Prevent runaway agents from overwhelming downstream services |
| **Traffic routing** | Route requests to the right agent/version |
| **Load balancing** | Distribute load across agent instances |
| **Audit logging** | Full request/response logging for compliance |

---

## Model Armor at the Gateway

Model Armor is your first line of defense against adversarial attacks:

| Threat | How Model Armor Defends |
|---|---|
| **Prompt injection** | Detects and blocks malicious instructions embedded in user input |
| **Data exfiltration** | Prevents agents from leaking sensitive data in responses |
| **Jailbreak attempts** | Blocks attempts to bypass safety guardrails |
| **Toxic content** | Filters harmful, offensive, or inappropriate outputs |

**Key advantage:** Model Armor runs at the gateway level, protecting all agents regardless of their individual configurations.

---

## Gateway Configuration

```yaml
# Example Agent Gateway configuration
apiVersion: agentplatform/v1
kind: AgentGateway
metadata:
  name: production-gateway
spec:
  routes:
    - path: /api/v1/support
      agent: customer-support-v3
      rateLimit: 1000/min
      
    - path: /api/v1/analysis
      agent: data-analyst-v2
      rateLimit: 100/min
      requiresAuth: true
      
  modelArmor:
    promptInjectionDefense: ENABLED
    dataLeakagePrevention: ENABLED
    contentFiltering: STRICT
    
  logging:
    auditLog: ENABLED
    requestLogging: HEADERS_ONLY  # Don't log full request bodies for privacy
```

---

## Architecture Patterns

### Pattern 1: Single Gateway for All Agents
```
All traffic → Agent Gateway → Agent Fleet
```
Simplest to manage. Consistent security across all agents.

### Pattern 2: Segmented Gateways
```
External traffic → External Gateway → Customer-facing agents
Internal traffic → Internal Gateway → Internal agents
```
Separate security policies for external vs. internal agents.

### Pattern 3: Multi-Tenant Gateway
```
Tenant A → Gateway (tenant A policies) → Tenant A agents
Tenant B → Gateway (tenant B policies) → Tenant B agents
```
For multi-tenant SaaS products serving different organizations.

---

## Pro Tips

1. **Route all traffic through the Gateway.** No direct agent access. Every request should pass through Gateway for security, logging, and routing.

2. **Enable Model Armor from day one.** Don't wait until you have a prompt injection incident. Prevention is cheaper than remediation.

3. **Use rate limiting aggressively.** Agents can generate enormous volumes of requests. Protect your downstream services.

4. **Log at the gateway, not just in agents.** Gateway-level logging gives you a complete picture of all traffic, even to agents that might not have their own logging.

---
## Workbook: Gateway Configuration

### PLAN: Your Gateway Architecture
```
Gateway pattern:
□ Single gateway for all agents
□ Segmented (external + internal)
□ Multi-tenant

Routes to define:
1. _______________ → Agent: _______________ → Rate limit: ___/min
2. _______________ → Agent: _______________ → Rate limit: ___/min
3. _______________ → Agent: _______________ → Rate limit: ___/min

Model Armor:
Prompt injection defense: ENABLED / LOGGED
Data leakage prevention: ENABLED / LOGGED
Content filtering: STRICT / MODERATE
```

### CHECKLIST: Gateway Security
- [ ] All agent traffic routes through Gateway
- [ ] Model Armor enabled on all external-facing routes
- [ ] Rate limiting configured per route
- [ ] Audit logging enabled
- [ ] Authentication required for sensitive routes

### ACTION ITEM
- [ ] Document your gateway configuration in `my-workbook/ch24-gateway-config.md`
