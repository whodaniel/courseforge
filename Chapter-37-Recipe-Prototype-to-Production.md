# Chapter 37: Recipe — Prototype → Production Agent System

## The 2-Week Graduation

You've validated your idea with a vibe-coded prototype (Chapter 36). Now it's time to rebuild it as a production-grade agent system on Agent Platform.

---

## Week 1: Architecture & Core Agent

### Day 1-2: Architecture Design

```
1. Map your prototype's features to agent capabilities:
   - Which features need AI reasoning? → Agent responsibilities
   - Which features are deterministic? → API/service layer
   - Which features need tools? → Tool definitions
   - Which features need memory? → Memory Bank decisions

2. Design your agent graph:
   - Main agent (router/classifier)
   - Sub-agents for specialized tasks
   - Tool assignments per agent
   - Data flow between agents

3. Define your data layer:
   - BigQuery for analytics
   - Firestore/AlloyDB for operational data
   - Cloud Storage for media assets
   - Vector search index for semantic retrieval
```

### Day 3-4: Build in ADK

```
1. Start from Agent Studio prototype (export to ADK)
   OR start fresh in ADK with your architecture

2. Implement agents:
   - Main router agent
   - Specialist sub-agents
   - Tool integrations

3. Configure:
   - Memory Bank (per-user profiles)
   - Agent Sandbox (for code execution)
   - Agent Sessions (with custom IDs for CRM mapping)
```

### Day 5: Data & Intelligence Layer

```
1. Set up BigQuery:
   - Import relevant datasets
   - Create embedding tables
   - Set up vector search index

2. Configure Agent Search:
   - Index your product/content catalog
   - Enable grounded responses
   - Connect to your agent as a tool

3. Connect Document AI (if needed):
   - Set up processors for your document types
   - Configure extraction pipelines
```

---

## Week 2: Governance, Testing & Deployment

### Day 6-7: Security & Governance

```
1. Register all agents in Agent Registry
2. Assign Agent Identity (cryptographic IDs)
3. Define authorization policies per agent
4. Configure Agent Gateway:
   - Route definitions
   - Model Armor (prompt injection + data leakage defense)
   - Rate limiting
   - Audit logging
5. Set up VPC Service Controls (if required)
```

### Day 8-9: Testing

```
1. Agent Simulation:
   - Define user personas and scenarios
   - Run 1,000+ simulated conversations
   - Include adversarial scenarios (prompt injection, jailbreaks)
   - Review failure cases and fix

2. Integration testing:
   - Test all tool integrations
   - Test error handling and fallbacks
   - Test memory persistence across sessions
   - Test with realistic data volumes

3. Security testing:
   - Attempt prompt injection
   - Test data leakage scenarios
   - Verify authorization policies
   - Test rate limiting
```

### Day 10: Production Deployment

```
1. Deploy to Agent Runtime:
   - Enable auto-scaling
   - Set min instances for baseline traffic
   - Configure multi-day workflows if needed

2. Configure monitoring:
   - Agent Evaluation (10% sample rate)
   - Agent Observability (full tracing)
   - Anomaly Detection (start in LOGGED mode)
   - Threat Detection (ENABLED from day one)

3. Set up alerting:
   - Safety violation alerts → PagerDuty/Slack
   - Anomaly alerts → Security Command Center
   - Performance degradation alerts → Cloud Monitoring
```

### Day 11-12: Gradual Rollout

```
1. Internal beta (your team)
   → Fix issues found in real usage
   → Run Agent Optimizer on failure patterns

2. Limited external beta (10% of traffic)
   → Compare agent vs. prototype metrics
   → Monitor evaluation scores
   → Collect user feedback

3. Full rollout (100% of traffic)
   → Monitor closely for 48 hours
   → Run Optimizer after 7 days
   → Plan next iteration
```

---

## Checklist: Prototype vs. Production

| Capability | Prototype (AI Studio) | Production (Agent Platform) |
|---|---|---|
| **Agent logic** | Single prompt | Multi-agent graph (ADK) |
| **Memory** | Session-only | Memory Bank (persistent) |
| **Security** | None | Model Armor + Agent Gateway |
| **Identity** | None | Agent Identity (cryptographic) |
| **Observability** | None | Full tracing + evaluation |
| **Testing** | Manual | Agent Simulation (1,000+ scenarios) |
| **Scaling** | Cloud Run | Agent Runtime (auto-scaling) |
| **Data** | Mock/static | BigQuery + Vector Search |
| **Tools** | Limited | Full ecosystem integration |

---
## Workbook: 2-Week Migration Plan

### PLAN: My Migration Timeline
```
Week 1:
Day 1-2: Architecture → My agent graph: ________________
Day 3-4: Build in ADK → Agents to build: ______________
Day 5: Data layer → BigQuery setup: ___________________

Week 2:
Day 6-7: Security → Governance checklist items: ________
Day 8-9: Testing → Simulation scenarios: ______________
Day 10: Deploy → Runtime config: ______________________
Day 11-12: Rollout → Beta plan: ______________________

My start date: ____________
My target production date: ____________
```

### CHECKLIST: Production Readiness
- [ ] Agent graph designed and documented
- [ ] All agents implemented in ADK
- [ ] Memory Bank configured
- [ ] Agent Sandbox enabled where needed
- [ ] All agents registered with Identity
- [ ] Agent Gateway configured with routes
- [ ] Model Armor ENABLED
- [ ] Agent Simulation passed (1,000+ conversations)
- [ ] Authorization policies defined per agent
- [ ] Evaluation and Observability enabled
- [ ] Rollout plan defined (5% → 25% → 50% → 100%)

### ACTION ITEM
- [ ] Schedule your 2-week migration
- [ ] Create `my-workbook/ch37-migration-plan.md` with your timeline
