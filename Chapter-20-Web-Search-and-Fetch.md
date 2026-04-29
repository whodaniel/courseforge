# Chapter 20: Web Search & Fetch

## Subtitle: Real-Time Information Retrieval for Claude

---

## 20.1 Overview

Claude can search the web and fetch live content using server tools—enabling access to current events, real-time data, and up-to-date research without leaving the conversation.

## 20.2 Server Tools

| Tool | Server Tool ID | Function |
|------|---------------|----------|
| Web Search | `web_search_20260209` | Query the web for current information |
| Web Fetch | `web_fetch` | Retrieve content from a specific URL |

## 20.3 Pricing

| Component | Cost |
|-----------|------|
| Web search | $10 per 1,000 searches |
| Input tokens | Standard input token pricing applies |
| Output tokens | Standard output token pricing applies |

**Cost example:** 100 searches = $1.00 + token costs for processing results.

## 20.4 Model Compatibility

| Model | Web Search | Web Fetch |
|-------|-----------|-----------|
| Claude Opus 4.7 | Yes | Yes |
| Claude Sonnet 4.6 | Yes | Yes |
| Claude Haiku 4.5 | Yes | Yes |

Works with all current models. Claude autonomously decides when to search based on the user's request.

## 20.5 How It Works

```
User asks question
       │
       ▼
Claude evaluates: Do I need current information?
       │
   ┌───┴───┐
   NO      YES
   │        │
   ▼        ▼
Answer    Invoke web_search_20260209
from         │
training     ▼
data     Parse results
              │
              ▼
           Synthesize answer with citations
```

## 20.6 Use Cases

| Use Case | Example Prompt | Tool Used |
|----------|---------------|-----------|
| Current events | "What happened in the stock market today?" | web_search |
| Real-time data | "What's the current exchange rate for EUR/USD?" | web_search |
| Research | "Find recent papers on RLHF techniques" | web_search |
| Content retrieval | "Summarize the content at [URL]" | web_fetch |
| Fact verification | "Is this claim about [topic] accurate?" | web_search |
| Competitive analysis | "What are competitors saying about [product]?" | web_search + web_fetch |

## 20.7 Best Practices

| Practice | Detail |
|----------|--------|
| Be specific | "Search for Q1 2026 SaaS revenue reports" > "Search for revenue" |
| Let Claude decide | Don't force search when training data suffices |
| Combine with citations | Reference sources for verifiable outputs |
| Monitor spend | Track search volume against budget |
| Use web_fetch for URLs | When you have a specific URL, fetch directly instead of searching |
| Cache when possible | If same query runs repeatedly, cache results in your application |

## 20.8 Decision Tree: When to Enable Web Search

```
Does your use case need real-time data?
├── YES → Enable web search
│   ├── One-time lookup? → Let Claude auto-search
│   ├── Repeated queries? → Cache results in your app layer
│   └── Known URL? → Use web_fetch directly
├── NO → Keep web search disabled
│   └── Rely on training data for static knowledge
└── HYBRID → Enable but let Claude decide
    └── Claude will only search when needed
```

## 20.9 Comparison: Web Search vs. Web Fetch

| Feature | Web Search | Web Fetch |
|---------|-----------|-----------|
| Input | Natural language query | Specific URL |
| Output | Search results list | Page content |
| Cost | $10/1,000 searches | Token costs only |
| Best for | Discovery, research | Known sources, content extraction |
| Citations | Returns source URLs | Returns fetched content |

---

## Workbook

### EXERCISE
Write 5 prompts that would benefit from web search vs. 5 that don't need it. For each search-requiring prompt, estimate the cost (search fee + approximate token cost).

### DECISION
Your team is building a financial dashboard that needs hourly exchange rates. Should you: (A) Enable web search on every request, (B) Build a scheduled fetch + cache layer, or (C) Use a dedicated financial API with a custom MCP connector? Justify your choice.

### ACTION ITEM
Enable web search in your API configuration. Run 3 test queries and log: query, whether Claude chose to search, result quality, and cost.

### CHECKLIST
- [ ] Web search enabled in API settings
- [ ] Budget allocated for search costs
- [ ] Use cases documented where real-time data is required
- [ ] Monitoring in place for search volume and spend
- [ ] Evaluated web_fetch for known-URL use cases
