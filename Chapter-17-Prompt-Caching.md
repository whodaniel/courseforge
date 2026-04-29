# Chapter 17: Prompt Caching

## Reducing Cost & Latency

Prompt Caching eliminates redundant token processing. When you send the same prefix across requests, Claude reads the cached version instead of reprocessing — up to 90% cost savings and significantly faster time-to-first-token.

---

## 17.1 How It Works

```
Request 1: [system prompt][tools][long context][user message]
            ├────────────── cached ──────────────┤

Request 2: [system prompt][tools][long context][user message]
            ├──────── cache HIT ─────────────┤
            (read from cache, not reprocessed)
```

The cache stores the processed token prefix. When a subsequent request shares that prefix, the cached portion is read at 0.10× base input price instead of the full 1.25× write price.

---

## 17.2 Cache Tiers

| TTL | Duration | When to Use |
|-----|----------|-------------|
| Default | 5 minutes | Conversations with rapid follow-ups |
| Extended | 1 hour | Shared system prompts across many users |

A cache hit within the TTL window reads at the discounted rate. After the TTL expires, the next request writes a fresh cache.

---

## 17.3 Pricing

| Operation | Multiplier | Example (Sonnet, $3/MTok input) |
|-----------|-----------|----------------------------------|
| Cache write | 1.25× base input | $3.75/MTok |
| Cache read (hit) | 0.10× base input | $0.30/MTok |
| Standard input (no cache) | 1.00× base input | $3.00/MTok |

**Savings calculation:**

| Scenario | Without Caching | With Caching | Savings |
|----------|----------------|-------------|---------|
| 100 requests, 10K shared prefix | 100 × 10K × $3/MTok = $3.00 | 1 × 10K × $3.75 + 99 × 10K × $0.30 = $0.34 | 89% |

---

## 17.4 Marking Cacheable Content

Use the `cache_control` breakpoint on messages you want cached:

```python
response = client.messages.create(
    model="claude-sonnet-4-20250514",
    max_tokens=1024,
    system=[
        {
            "type": "text",
            "text": "You are a helpful assistant with these rules: ...[5000 tokens]...",
            "cache_control": {"type": "ephemeral"}
        }
    ],
    tools=[
        {"name": "search", "input_schema": {...},
         "cache_control": {"type": "ephemeral"}}
    ],
    messages=[
        {"role": "user", "content": "What is our refund policy?"}
    ]
)
```

The `cache_control` breakpoint marks everything up to that point as cacheable.

---

## 17.5 Where to Place Cache Breakpoints

| Content Type | Typical Size | Cache Strategy |
|-------------|-------------|----------------|
| System prompt | 1–10K tokens | `cache_control` on system message |
| Tool definitions | 500–5K tokens | `cache_control` on last tool |
| Long context (documents, code) | 10K–100K+ tokens | `cache_control` on the context block |
| Few-shot examples | 2–20K tokens | `cache_control` on the examples block |

**Rule of thumb**: Cache anything over ~2K tokens that stays constant across requests.

---

## 17.6 Multi-Turn Caching

In a multi-turn conversation, the cache covers the shared prefix:

```python
# Turn 1: system + tools + long docs cached
messages = [{"role": "user", "content": "Summarize this document"}]

# Turn 2: same prefix still cached (within TTL)
messages.append({"role": "assistant", "content": response_text})
messages.append({"role": "user", "content": "Now extract key dates"})
```

The system prompt + tools + document prefix is read from cache on Turn 2. Only the new messages are processed at full price.

---

## 17.7 Cache Behavior Details

| Scenario | Result |
|----------|--------|
| Exact prefix match within TTL | Cache HIT (0.10× read) |
| Prefix differs by even one token | Cache MISS (1.25× write) |
| TTL expired | Cache MISS (1.25× write, new cache) |
| Multiple cache breakpoints | Each breakpoint creates a separate cache entry |
| Extended cache (1hr TTL) | Use `cache_control: {"type": "ephemeral", "ttl": 3600}` |

---

## 17.8 Decision Tree: To Cache or Not to Cache

```
Sending repeated requests?
├── Shared prefix > 2K tokens → ENABLE caching
│   ├── Rapid follow-ups (< 5 min) → Default TTL
│   └── Many users, same prompt (> 5 min gaps) → Extended TTL (1hr)
├── Every request is unique → Caching not beneficial
├── Very short prompts (< 500 tokens) → Not worth the write overhead
└── Multi-turn conversation → Cache on first turn, reads on subsequent
```

---

# Workbook

## EXERCISE

1. Make an API call without caching. Record the input token count and cost.
2. Add `cache_control` to the system message. Make the same call. Verify the cache write (1.25× input).
3. Make a second call with the same prefix within 5 minutes. Verify the cache read (0.10× input). Calculate savings.
4. Set up an extended cache (1-hour TTL). Make a call, wait 6 minutes, call again. Verify it still hits the extended cache.

## PLAN

Identify your caching opportunities:

| Content | Token Count | Cache Breakpoint | TTL |
|---------|------------|-----------------|-----|
| System prompt + rules | ~3K | system message | 5 min |
| Tool definitions (8 tools) | ~2K | Last tool | 5 min |
| Product catalog context | ~15K | Context block | 1 hour |
| Code repository context | ~50K | Context block | 5 min |

Estimated monthly savings: ____ (calculate based on request volume × per-request savings)

## DECISION

Your app serves 10,000 requests/day. Each request includes a 20K-token system prompt (shared across all users) and a 5K-token user-specific context. Users average 3 turns per conversation.

**Should you cache?**

| Component | Tokens/Request | Requests/Day | Daily Cost (No Cache) | Daily Cost (With Cache) |
|-----------|---------------|-------------|----------------------|------------------------|
| System prompt | 20K | 10,000 | 10K × 20K × $3/MTok = $600 | 1 × $75 + 9999 × $6 = $60.07 |
| User context | 5K | 30,000 | 30K × 5K × $3/MTok = $450 | Varies per session |

**Savings on system prompt alone**: ~$540/day = ~$16,200/month. Definitely cache.

## CHECKLIST

- [ ] First caching call made; cache write confirmed
- [ ] Cache read confirmed on second call (0.10× price)
- [ ] Savings calculated for your production traffic
- [ ] Cache breakpoints placed on all shared prefixes > 2K tokens
- [ ] Extended TTL configured for long-lived shared prompts
- [ ] Multi-turn caching verified (subsequent turns read from cache)
- [ ] Cache miss scenario tested (prefix change → full write)
- [ ] Monitoring set up for cache hit rate metrics

## ACTION ITEM

**This week**: Identify the largest shared prefix in your most frequent API call. Add `cache_control` to it. Measure the cost difference over 10 requests. If savings exceed 50%, roll out caching to all production endpoints with shared system prompts.
