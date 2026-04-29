# Chapter 20: Agent Search

## AI-Powered Discovery & Recommendations

Agent Search (formerly Vertex AI Search) is a fully-managed platform for building personalized, agentic search experiences for your websites and applications — optimized for ROI.

---

## Key Capabilities

| Feature | Detail |
|---|---|
| **AI-powered search** | Google-quality search for your content |
| **Personalized recommendations** | User-specific results that optimize discovery |
| **Browsing feeds** | Curated content feeds for engagement |
| **Multi-modal search** | Text, image, and hybrid search |
| **Grounded responses** | Answers based on your data, not general knowledge |
| **Agentic search** | Search that reasons, filters, and acts on behalf of users |

---

## What Makes Agent Search Different from Regular Search

| Regular Search | Agent Search |
|---|---|
| Returns a list of links | Understands intent, reasons about results |
| Keyword matching | Semantic understanding |
| One-size-fits-all ranking | Personalized per user |
| Static results | Dynamic, context-aware |
| User must interpret results | Agent can synthesize and act on results |

---

## Use Cases for Product Designers

### E-Commerce Product Discovery
```
User: "I need a gift for my mom who loves gardening"
Agent Search:
  1. Understands intent (gift, gardening, for mom)
  2. Searches product catalog with semantic understanding
  3. Filters by price range, ratings, and relevance
  4. Personalizes based on user's past purchases
  5. Returns curated recommendations with explanations
```

### Documentation Search
```
Developer: "How do I implement streaming with the Gemini API?"
Agent Search:
  1. Searches your documentation corpus
  2. Finds the relevant streaming guide
  3. Returns a grounded answer with code examples
  4. Links to the exact section for deeper reading
```

### Internal Knowledge Base
```
Employee: "What's our refund policy for enterprise clients?"
Agent Search:
  1. Searches internal policy documents
  2. Finds the relevant policy section
  3. Synthesizes a clear answer grounded in policy text
  4. Cites the source document
```

---

## Setting Up Agent Search

```
Step 1: Create a search app in Agent Platform
Step 2: Connect your data store (website, documents, products)
Step 3: Configure ranking and personalization
Step 4: Enable grounded responses (optional)
Step 5: Deploy the search widget or API
Step 6: Integrate with your agent system
```

---

## Agent Search + Agent Platform

Agent Search is a tool your agents can use:

```python
search_tool = Tool.from_agent_search(
    name="product_search",
    data_store="projects/my-project/locations/global/collections/default_collection/dataStores/products",
    search_type="hybrid",  # text + semantic
)

agent = Agent(
    name="shopping_assistant",
    model="gemini-3.1-pro-preview",
    instruction="Help users find products. Use product_search to find relevant items.",
    tools=[search_tool],
)
```

---

## Pro Tips

1. **Grounded responses > link lists.** Users want answers, not links. Configure Agent Search to synthesize grounded responses from your content.

2. **Personalization drives conversion.** Enable user-specific ranking. Personalized search results convert significantly higher than generic ones.

3. **Index your full product catalog.** The more content Agent Search has access to, the better it can surface relevant results.

4. **Combine with BigQuery Vector Search.** For advanced use cases, use BigQuery for embedding generation and similarity search, then feed results into Agent Search for ranking and presentation.

---
## Workbook: Search Integration Plan

### DECISION: Does Your Product Need Agent Search?
```
My product helps users:
Find products/content?      Y / N → Agent Search
Answer questions from docs? Y / N → Agent Search
Get recommendations?        Y / N → Agent Search
Browse a catalog?           Y / N → Agent Search

If any YES → Continue below
```

### PLAN: Agent Search Configuration
```
Content to index:
1. _______________ → Size: ___
2. _______________ → Size: ___

Search type: text / hybrid / semantic
Personalization: enabled / disabled
Grounded responses: enabled / disabled

Integration point:
□ Standalone search widget
□ Tool for my agent
□ Both
```

### ACTION ITEM
- [ ] Document your search strategy in `my-workbook/ch20-search-plan.md`
