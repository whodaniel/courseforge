# Chapter 30: Gemini Enterprise for CX

## Customer-Facing AI

Gemini Enterprise for Customer Experience is an end-to-end application for delivering AI-powered customer interactions across every touchpoint — text, voice, and image.

---

## Key Capabilities

| Feature | Detail |
|---|---|
| **Shopping agents** | Guide customers from idea to purchase across modalities |
| **Food ordering agents** | Specialized for restaurant and grocery ordering |
| **Multimodal interactions** | Text, voice, and image input |
| **Omnichannel persistence** | Context retained across channels (search → chat → phone) |
| **Real-time personalization** | Data activates in real-time for personalized recommendations |
| **100+ prebuilt connectors** | Connect to CRM, payments, inventory systems |

---

## Architecture

```
Customer (text/voice/image)
         │
         ▼
┌─────────────────────────┐
│  Gemini Enterprise for CX│
│                          │
│  ┌─────────────────┐    │
│  │  Shopping Agent  │────┼── Product catalog
│  └─────────────────┘    │── Inventory system
│  ┌─────────────────┐    │── Payment gateway
│  │  Support Agent   │────┼── CRM (Salesforce, etc.)
│  └─────────────────┘    │── Knowledge base
│  ┌─────────────────┐    │
│  │  Ordering Agent  │────┼── POS system
│  └─────────────────┘    │── Kitchen display
│                          │
└─────────────────────────┘
```

---

## Specialized Commerce Agents

| Agent Type | What It Does |
|---|---|
| **Shopping Agent** | Plans, reasons, and acts to guide customers from vague idea to perfect product match |
| **Food Ordering Agent** | Handles menu browsing, customization, cart management, and checkout for restaurants and grocery |

### Shopping Agent Example
```
Customer: "I need a gift for my sister. She's into yoga and sustainable fashion."
Shopping Agent: 
  → Queries product catalog for yoga + sustainable fashion
  → Filters by price range, ratings, availability
  → Personalizes based on customer's purchase history
  → "Here are 5 gift ideas your sister will love: 
     1. Organic cotton yoga mat ($65) - Best seller, 4.8★
     2. Bamboo yoga block set ($35) - Eco-friendly, pairs well with #1
     3. Recycled fabric activewear bundle ($120) - Premium choice
     ..."
```

---

## Omnichannel Context Persistence

```
Day 1 — Web Search:
  Customer searches for "running shoes" on your site

Day 2 — Chat:
  Customer opens chat: "I was looking at running shoes yesterday"
  Agent remembers the search and continues the conversation

Day 3 — Phone:
  Customer calls: "I want to buy those shoes we discussed"
  Agent has full context from web + chat interactions
```

Context is **never lost** across channels. The customer never has to start over.

---

## Data Privacy

**Your data never trains Google's foundation models.** This is a critical differentiator — your customer interaction data remains yours.

---

## Pro Tips

1. **Start with a shopping agent for e-commerce.** This has the clearest ROI path: higher conversion rates through personalized product discovery.

2. **Connect your CRM.** The value of CX agents multiplies when connected to customer history from Salesforce, HubSpot, etc.

3. **Enable voice interactions.** Voice is the most natural interface for many customers. Gemini Enterprise for CX handles voice natively.

4. **Monitor with Agent Evaluation.** Customer-facing agents need the highest quality bar. Enable continuous evaluation with a higher sample rate (20-50%).

---
## Workbook: CX Strategy Planning

### DECISION: CX Architecture Choice

```
My product's primary interaction channel:

□ Web chat widget → Gemini Enterprise for CX
□ Voice (phone) → Gemini Enterprise for CX (voice)
□ In-app assistant → Agent Platform (embedded)
□ API-first → Agent Gateway

My choice: ____________
Why: ________________________________________________
```

### PLAN: CX Agent Features

```
Commerce agent type needed:
□ Shopping agent (product discovery)
□ Food ordering agent
□ Support agent
□ None (different domain)

Connectors needed:
1. _______________ (CRM)
2. _______________ (Payments)
3. _______________ (Inventory)
4. _______________ (Support)

Omnichannel persistence: Y / N
Voice support: Y / N
```

### ACTION ITEM

- [ ] Document your CX architecture in `my-workbook/ch30-cx-architecture.md`
