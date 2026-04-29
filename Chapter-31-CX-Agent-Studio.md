# Chapter 31: CX Agent Studio

## Building Conversational Experiences

CX Agent Studio is a low-code visual builder for creating conversational AI experiences — combining intent-based and generative AI capabilities into natural, rich conversational interfaces.

---

## Key Features

| Feature | Detail |
|---|---|
| **Visual flow builder** | Drag-and-drop conversation design |
| **Intent + generative hybrid** | Deterministic paths for compliance + flexible AI for open-ended queries |
| **Prebuilt connectors** | 100+ connectors to CRM, payments, inventory, etc. |
| **Multi-channel deployment** | Web, mobile, messaging platforms, IVR, voice |
| **Multimodal support** | Text, voice, image input |
| **Human handoff** | Seamless escalation to human agents |

---

## The Hybrid Architecture

The key insight of CX Agent Studio: **not everything should be generative**.

```
User: "What's my order status?"
→ Deterministic path: Call order_status API, return structured data
→ Fast, reliable, auditable

User: "What's the best laptop for video editing?"
→ Generative path: AI reasons about product catalog, user needs
→ Flexible, personalized, conversational
```

| Pattern | When to Use |
|---|---|
| **Intent-based (deterministic)** | Compliance-critical, transactional, structured data retrieval |
| **Generative (AI-powered)** | Open-ended, personalized, recommendation, creative |
| **Hybrid** | Most production systems — intent routing + generative responses |

---

## Building a CX Agent

```
Step 1: Define Intents
─────────────────────
- order_status
- return_request
- product_recommendation
- general_question

Step 2: Design Flows
─────────────────────
- Intent "order_status" → Call API → Return structured response
- Intent "return_request" → Compliance flow → Human approval if needed
- Intent "product_recommendation" → Generative AI with catalog access
- Intent "general_question" → Gemini with grounding

Step 3: Connect Systems
────────────────────────
- Salesforce (customer data)
- Shopify (product catalog, orders)
- Stripe (payments)
- Zendesk (support tickets)

Step 4: Test & Deploy
──────────────────────
- Test with Agent Simulation
- Deploy to web widget, mobile SDK, or voice channel
- Enable Agent Evaluation for monitoring
```

---

## Human-in-the-Loop

For critical workflows, CX Agent Studio supports seamless human handoff:

```
Customer → Agent handles routine queries
         → Agent detects escalation trigger
         → Agent transfers to human with full context
         → Human resolves and closes
         → Context flows back to agent for next interaction
```

---

## Pro Tips

1. **Use deterministic paths for transactions.** Order status, returns, and payments should follow fixed flows. Don't let AI "creatively" process a refund.

2. **Use generative paths for recommendations.** Product discovery, advice, and open-ended questions benefit from AI reasoning.

3. **Design escalation triggers.** Define clear rules for when the agent should hand off to a human: sentiment detection, compliance triggers, customer request.

4. **Test with real customer data patterns.** Use your actual top-50 customer queries as simulation scenarios.

---
## Workbook: Conversation Flow Design

### EXERCISE: Design Your Core Conversation Flows

For each primary user intent, design the flow:

```
Intent 1: _______________
  Flow type: deterministic / generative / hybrid
  Steps: ___________________________________________
  Escalation trigger: _______________________________

Intent 2: _______________
  Flow type: deterministic / generative / hybrid
  Steps: ___________________________________________
  Escalation trigger: _______________________________

Intent 3: _______________
  Flow type: deterministic / generative / hybrid
  Steps: ___________________________________________
  Escalation trigger: _______________________________
```

### DECISION: What's Deterministic vs. Generative?

```
Must be deterministic (compliance-critical):
1. _______________
2. _______________

Can be generative (flexible, personalized):
1. _______________
2. _______________

Hybrid (AI-guided, structured output):
1. _______________
2. _______________
```

### ACTION ITEM

- [ ] Document your conversation flows in `my-workbook/ch31-conversation-flows.md`
