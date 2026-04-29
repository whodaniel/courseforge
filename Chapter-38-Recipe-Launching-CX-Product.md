# Chapter 38: Recipe — Launching a Customer-Facing AI Product

## The Go-to-Market Playbook

Your agent system is production-ready (Chapter 37). Now it's time to make it customer-facing. This recipe covers the CX layer, onboarding, and launch.

---

## Step 1: Choose Your CX Architecture

```
Option A: Embedded Chat Widget
  → Gemini Enterprise for CX on your website
  → Fastest to launch, lowest barrier to entry
  → Use when: Your product is primarily web-based

Option B: Voice Agent
  → Gemini Enterprise for CX with voice channel
  → Natural phone-based interactions
  → Use when: Your users prefer phone interactions

Option C: In-App AI Assistant
  → Agent Platform agents embedded in your mobile/desktop app
  → Deepest integration, best UX
  → Use when: AI is core to your product experience

Option D: API-First
  → Agent Gateway as your AI API
  → Other apps/agents call your agent
  → Use when: You're selling AI as a service
```

---

## Step 2: Build the CX Layer

### Using Gemini Enterprise for CX

```
1. Create a CX Agent in CX Agent Studio
2. Design conversation flows:
   - Greeting & onboarding
   - Core use case flows (intent-based for transactions)
   - Open-ended assistance (generative for recommendations)
   - Escalation to human agents

3. Connect to your production agents:
   - CX Agent → Agent Gateway → Your Agent Fleet
   - All traffic routed through Gateway for security

4. Configure connectors:
   - CRM (Salesforce, HubSpot)
   - Payments (Stripe)
   - Inventory
   - Support ticketing (Zendesk)
```

### Using Agent Gateway (API-First)

```
1. Define API routes in Agent Gateway
2. Configure authentication (API keys, OAuth)
3. Enable Model Armor for all external input
4. Set rate limits per customer tier
5. Document your API with OpenAPI spec
6. Deploy and provide SDKs
```

---

## Step 3: Onboarding Experience

### First-Time User Experience

```
User's first interaction:
1. Welcome message explaining what the AI can do
2. Quick setup: "What are you looking for?" (captures initial preferences)
3. Memory Bank starts building the user profile
4. Guided first interaction with suggested prompts
5. Feedback mechanism: "Was this helpful?"
```

### Progressive Disclosure

```
Interaction 1: Basic capabilities only
Interaction 3: Introduce advanced features
Interaction 5: Full capabilities unlocked
Ongoing: Personalization deepens via Memory Bank
```

---

## Step 4: Launch Sequence

### Pre-Launch (1 week before)
- [ ] Run final Agent Simulation with updated scenarios
- [ ] Verify all security configurations (Model Armor, Gateway, Identity)
- [ ] Set up monitoring dashboards (Evaluation, Observability)
- [ ] Prepare rollback plan
- [ ] Brief support team on AI capabilities and known limitations
- [ ] Set up human escalation paths

### Launch Day
- [ ] Deploy at low traffic (5-10%)
- [ ] Monitor evaluation scores and safety metrics in real-time
- [ ] Have the team on standby for issues
- [ ] Collect initial user feedback

### Post-Launch (first 48 hours)
- [ ] Review all safety violation alerts
- [ ] Check evaluation scores against simulation baselines
- [ ] Run Agent Optimizer on first failure patterns
- [ ] Increase traffic to 25%, then 50%, then 100%
- [ ] Document lessons learned

### Week 1 Review
- [ ] Run Agent Optimizer on the full week's data
- [ ] Review top failure patterns
- [ ] Apply instruction refinements
- [ ] Re-simulate with updated instructions
- [ ] Plan next sprint improvements

---

## Step 5: Growth & Iteration

### Weekly Cadence
```
Monday: Review Agent Optimizer suggestions
Tuesday: Implement refinements
Wednesday: Re-simulate and validate
Thursday: Deploy improvements
Friday: Review evaluation metrics
```

### Monthly Cadence
```
Week 1: Full Agent Simulation with updated scenarios
Week 2: Security audit (threat detection, Model Armor review)
Week 3: User research (what are people asking for that the agent can't do?)
Week 4: Feature planning (add new tools, agents, or capabilities)
```

---

## Pro Tips

1. **Start narrow, go broad.** Launch with a focused use case. Expand capabilities after proving value.

2. **Human escalation is not failure.** A good agent knows when to hand off. Make the escalation path seamless.

3. **Transparency builds trust.** Tell users they're interacting with AI. Let them see what the agent knows about them (Memory Bank transparency).

4. **Feedback loops are essential.** Every interaction should have a feedback mechanism. Use it to improve.

---
## Workbook: Launch Readiness

### CHECKLIST: Go/No-Go Decision
- [ ] Agent Simulation passed with >90% task completion
- [ ] Security configurations verified (Model Armor, Gateway, Identity)
- [ ] Monitoring dashboards active (Evaluation, Observability)
- [ ] Human escalation path tested
- [ ] Support team briefed on AI capabilities and limitations
- [ ] Rollback plan documented
- [ ] Privacy policy updated for AI memory storage
- [ ] User feedback mechanism in place

My launch date: ____________
My confidence level (1-5): ____

### PLAN: Post-Launch Review Schedule
```
48-hour review: ____________ (date)
Check: safety violations, evaluation scores, user feedback

1-week review: ____________ (date)
Check: Optimizer suggestions, failure patterns, quality trends

1-month review: ____________ (date)
Check: full Agent Simulation, security audit, feature expansion planning
```

### ACTION ITEM
- [ ] Complete the go/no-go checklist
- [ ] Document your launch plan in `my-workbook/ch38-launch-plan.md`
