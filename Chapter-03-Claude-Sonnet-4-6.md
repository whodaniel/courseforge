# Chapter 3: Claude Sonnet 4.6 — The Workhorse

Claude Sonnet 4.6 is the model most products should start with. It delivers near-frontier intelligence at 60% of Opus's input cost and 60% of Opus's output cost, with both adaptive and extended thinking support. If you're building something and unsure which model to pick, start here.

---

## Specifications

| Attribute | Value |
|---|---|
| **API ID** | `claude-sonnet-4-6` |
| **Context Window** | 1,000,000 tokens (input) |
| **Max Output** | 64,000 tokens |
| **Pricing** | $3/M input, $15/M output |
| **Knowledge Cutoff** | January 2026 |
| **Thinking Support** | Adaptive thinking + Extended thinking (manual `budget_tokens`) |
| **Prompt Caching** | Yes (5-min and 1-hour TTL) |
| **Batch Processing** | Yes (50% savings) |
| **Tool Use** | Client + Server tools |
| **Vision** | Yes |
| **Code Execution** | Server tool available |
| **MCP Connector** | Yes |
| **Structured Outputs** | Yes (strict tool use) |

---

## The Workhorse Positioning

Sonnet 4.6 sits at the intersection of three curves:

| Dimension | Opus 4.7 | **Sonnet 4.6** | Haiku 4.5 |
|---|---|---|---|
| **Intelligence** | ★★★★★ | ★★★★½ | ★★★★ |
| **Speed** | ★★★ | ★★★★ | ★★★★★ |
| **Cost efficiency** | ★★★ | ★★★★ | ★★★★★ |
| **Thinking flexibility** | Adaptive only | **Adaptive + Extended** | Extended only |
| **Context window** | 1M | 1M | 200K |

Sonnet is the only model that supports **both** adaptive and extended thinking. This makes it the most flexible model for experimentation — you can let the model decide (adaptive) or tightly control reasoning budget (extended) depending on the task.

---

## Extended Thinking on Sonnet 4.6

Sonnet supports two thinking modes, making it the most flexible model for reasoning control:

### Adaptive Thinking

```python
response = client.messages.create(
    model="claude-sonnet-4-6",
    max_tokens=16000,
    thinking={
        "type": "adaptive",
        "effort": "medium"  # "low" | "medium" | "high"
    },
    messages=[{"role": "user", "content": "Analyze this quarterly report and identify risks."}]
)
```

### Extended Thinking (Manual Budget)

```python
response = client.messages.create(
    model="claude-sonnet-4-6",
    max_tokens=16000,
    thinking={
        "type": "extended",
        "budget_tokens": 8000  # explicit token budget for thinking
    },
    messages=[{"role": "user", "content": "Solve this step by step: ..."}]
)
```

**When to use which:**

| Scenario | Recommended Mode | Why |
|---|---|---|
| Variable-complexity inputs | Adaptive | Model self-calibrates — saves tokens on easy prompts |
| Cost-critical with known complexity | Extended | Fixed budget prevents overspending on thinking |
| Production consistency | Extended | Reproducible thinking budget across requests |
| Agentic loops with tool use | Adaptive | Better calibration for multi-step reasoning |

---

## When Sonnet Beats Opus

Sonnet isn't just "Opus lite." There are scenarios where Sonnet is the *better* choice, not just the cheaper one:

| Scenario | Why Sonnet Wins |
|---|---|
| **High-volume APIs** (>10K requests/day) | 40% input savings, 40% output savings compound fast |
| **Latency-sensitive features** | Sonnet generates tokens faster — lower time-to-first-token |
| **Mixed-complexity routing** | Use adaptive thinking to auto-scale reasoning investment |
| **A/B testing reasoning strategies** | Only model supporting both adaptive and extended thinking |
| **Batch processing** | 50% off $3/$15 is cheaper than 50% off $5/$25 |
| **Prototype → production** | Start with Sonnet; only escalate to Opus when you hit a quality wall |

**The escalation test:** Run 50 real inputs through Sonnet. If ≥90% meet your quality bar, stay on Sonnet. If not, identify which inputs fail and route only those to Opus (tiered model strategy, Ch.40).

---

## Sonnet with Tool Use — The Default Agentic Stack

Most production agents should run on Sonnet with tool use:

```python
response = client.messages.create(
    model="claude-sonnet-4-6",
    max_tokens=4096,
    tools=[
        {
            "name": "get_customer",
            "description": "Retrieve customer details by ID",
            "input_schema": {
                "type": "object",
                "properties": {
                    "customer_id": {"type": "string", "description": "The customer's unique ID"}
                },
                "required": ["customer_id"]
            }
        },
        {
            "name": "search_knowledge_base",
            "description": "Search internal knowledge base for articles",
            "input_schema": {
                "type": "object",
                "properties": {
                    "query": {"type": "string"},
                    "limit": {"type": "integer", "default": 5}
                },
                "required": ["query"]
            }
        }
    ],
    messages=[
        {
            "role": "user",
            "content": "Customer c-7823 is reporting a billing error. Look up their account and find relevant help articles."
        }
    ]
)

for block in response.content:
    if block.type == "tool_use":
        print(f"Tool call: {block.name}({block.input})")
    elif block.type == "text":
        print(block.text)
```

**Why Sonnet for agents:** Most agentic workflows involve 2-5 tool calls per session. Sonnet's cost advantage compounds across each call. At scale, a Sonnet agent costs ~40% less per session than an Opus agent with similar tool use.

---

## Prompt Caching for Sonnet

| Scenario | Without Caching | With 5-min Cache | Savings |
|---|---|---|---|
| 50K-token system prompt + tools | $0.15/request | $0.017/request | 89% |
| Repeated tool definitions (15K tokens) | $0.045/request | $0.005/request | 89% |

At $3/M input, caching still saves significant money. For any Sonnet endpoint with a shared system prompt, enable caching.

---

## Workbook

### EXERCISE: Compare Sonnet vs. Opus on Same Prompts

Take the same three prompts from Chapter 2's exercise and run them through Sonnet 4.6. Compare:

| Prompt | Model | Quality (1-5) | Speed | Cost | Verdict |
|---|---|---|---|---|---|
| **Creative** | Opus 4.7 | | | | |
| | Sonnet 4.6 | | | | |
| **Analytical** | Opus 4.7 | | | | |
| | Sonnet 4.6 | | | | |
| **Coding** | Opus 4.7 | | | | |
| | Sonnet 4.6 | | | | |

**Goal:** Find your quality threshold — the point where Sonnet is "good enough" vs. where Opus is worth the premium.

---

### PLAN: Sonnet Deployment Plan

| Step | Action | Status |
|---|---|---|
| 1 | Set default model to `claude-sonnet-4-6` for all new features | [ ] |
| 2 | Enable adaptive thinking with `effort: "medium"` as default | [ ] |
| 3 | Add prompt caching to all Sonnet endpoints with shared system prompts | [ ] |
| 4 | Instrument token usage per endpoint | [ ] |
| 5 | Define escalation criteria: when to route to Opus | [ ] |
| 6 | Set up batch processing for async Sonnet workloads | [ ] |

---

### ACTION ITEM

- [ ] Run the Sonnet vs. Opus comparison exercise
- [ ] Set `claude-sonnet-4-6` as your project's default model
- [ ] Configure adaptive thinking with `effort: "medium"` as baseline
- [ ] Enable prompt caching on at least one Sonnet endpoint
- [ ] Document your escalation criteria (Sonnet → Opus) in `my-workbook/ch03-sonnet-plan.md`
- [ ] Estimate monthly Sonnet costs with and without caching
