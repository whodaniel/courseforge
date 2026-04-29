# Chapter 6: Adaptive & Extended Thinking — Reasoning Controls

Thinking is how Claude reasons before responding. The Anthropic API gives you two paradigms for controlling this: **adaptive thinking** (the model decides) and **extended thinking** (you decide). Understanding when and how to use each is critical for getting the best results at the right cost.

---

## Comparison Table: Thinking Modes by Model

| Model | Adaptive Thinking | Extended Thinking | No Thinking | Default Behavior |
|---|---|---|---|---|
| **Opus 4.7** | ✅ (only option) | ❌ Not supported | ❌ Thinking always on | `thinking: {type: "adaptive"}` |
| **Opus 4.6** | ✅ | ✅ | ✅ | Extended (legacy default) |
| **Sonnet 4.6** | ✅ | ✅ | ✅ | Choose based on task |
| **Haiku 4.5** | ❌ | ✅ | ✅ | No thinking (fastest) |
| **Mythos Preview** | ✅ (always on) | ❌ | ❌ | Adaptive with omitted display |

---

## Adaptive Thinking

Adaptive thinking lets the model calibrate its own reasoning investment. Simple prompts get light thinking; complex prompts get deep thinking. You don't specify a token budget — you specify an *effort level*.

### API Shape

```python
response = client.messages.create(
    model="claude-opus-4-7",
    max_tokens=16000,
    thinking={
        "type": "adaptive",
        "effort": "high"  # "low" | "medium" | "high"
    },
    messages=[{"role": "user", "content": "..."}]
)
```

### Effort Parameter

| Effort | Behavior | Token Usage | When to Use |
|---|---|---|---|
| `low` | Minimal reasoning; near-instant thinking | ~100-500 thinking tokens | Formatting, known-pattern tasks, simple extraction |
| `medium` | Balanced reasoning | ~500-5000 thinking tokens | Default for most production workloads |
| `high` | Deep, thorough reasoning | ~5000-30000+ thinking tokens | Novel problems, complex code, multi-step analysis |

**Key detail:** These are approximate ranges. The model dynamically allocates within the effort band. You cannot set an exact token budget with adaptive thinking.

### Where Adaptive Works

- Opus 4.7: Only thinking mode available
- Opus 4.6: Available alongside extended thinking
- Sonnet 4.6: Available alongside extended thinking
- Mythos Preview: Always on, cannot be disabled

---

## Extended Thinking

Extended thinking gives you explicit control over the reasoning budget via `budget_tokens`. The model will think for up to that many tokens before producing its response.

### API Shape

```python
response = client.messages.create(
    model="claude-sonnet-4-6",
    max_tokens=16000,
    thinking={
        "type": "extended",
        "budget_tokens": 10000
    },
    messages=[{"role": "user", "content": "..."}]
)
```

### Key Parameters

| Parameter | Description |
|---|---|
| `budget_tokens` | Maximum tokens the model can spend on thinking. Must be ≥1024. |
| `type` | Must be `"extended"` |

### Thinking Display

Extended thinking responses include a `thinking` block with a `display` field:

| Display Value | Meaning | When to Use |
|---|---|---|
| `"summarized"` | A compressed summary of the model's reasoning is included | Debugging, transparency, audit trails |
| `"omitted"` | No thinking content is shown; the model thought but output is hidden | Production where reasoning exposure is a risk |

**Mythos default:** `"omitted"` — security reasoning is hidden by default.

### Summarized Thinking

When `display` is `"summarized"`, you receive a compressed version of the thinking, not the raw chain-of-thought. This is intentional — raw thinking tokens can be very long and are often redundant.

---

## Thinking Encryption & Signature for Multi-Turn

In multi-turn conversations, thinking blocks are **encrypted and signed** between turns:

| Property | Detail |
|---|---|
| **Encryption** | Thinking content is encrypted before being returned in the response |
| **Signature** | Each thinking block includes a cryptographic signature |
| **Purpose** | Prevents tampering with thinking blocks between turns |
| **Requirement** | You MUST pass thinking blocks back unchanged in subsequent turns |

```python
# Turn 1
response1 = client.messages.create(
    model="claude-sonnet-4-6",
    max_tokens=8000,
    thinking={"type": "extended", "budget_tokens": 5000},
    messages=[{"role": "user", "content": "Start analyzing this dataset..."}]
)

# Extract thinking block for next turn
thinking_block = None
text_block = None
for block in response1.content:
    if block.type == "thinking":
        thinking_block = block
    elif block.type == "text":
        text_block = block

# Turn 2 — MUST include previous thinking block
response2 = client.messages.create(
    model="claude-sonnet-4-6",
    max_tokens=8000,
    thinking={"type": "extended", "budget_tokens": 5000},
    messages=[
        {"role": "user", "content": "Start analyzing this dataset..."},
        {"role": "assistant", "content": [thinking_block, text_block]},  # Include thinking!
        {"role": "user", "content": "Now compare with Q2 data..."}
    ]
)
```

> **Critical:** If you omit the thinking block from the assistant message in a multi-turn conversation, the model loses context from its previous reasoning, and the signature validation will fail.

---

## Streaming Thinking Behavior

When streaming with thinking enabled:

| Behavior | Detail |
|---|---|
| **Thinking tokens stream first** | You receive thinking content before text content |
| **Adaptive thinking** | Thinking duration varies; you may see a pause before text tokens begin |
| **Extended thinking** | Thinking tokens stream up to `budget_tokens`, then text begins |
| **Event types** | `content_block_start` → `content_block_delta` → `content_block_stop` for each block |

```python
with client.messages.stream(
    model="claude-opus-4-7",
    max_tokens=16000,
    thinking={"type": "adaptive", "effort": "high"},
    messages=[{"role": "user", "content": "Explain quantum entanglement simply."}]
) as stream:
    for event in stream:
        if event.type == "content_block_delta":
            if event.delta.type == "thinking_delta":
                pass  # Thinking content (may be empty if display is omitted)
            elif event.delta.type == "text_delta":
                print(event.delta.text, end="", flush=True)
```

---

## Extended Thinking with Tool Use — Limitations

When combining extended thinking with tool use, there are important constraints:

| Constraint | Detail |
|---|---|
| **`tool_choice`** | Must be `"auto"` or `"none"` — cannot use `{"name": "specific_tool"}` |
| **Thinking block preservation** | Must pass thinking blocks back in multi-turn tool use loops |
| **Budget reset** | `budget_tokens` applies per request, not per tool call iteration |
| **Adaptive thinking** | No `tool_choice` restrictions when using adaptive thinking |

**Workaround for forced tool choice:** If you need a specific tool with extended thinking, use the tool's description to strongly guide the model, or switch to adaptive thinking which has no `tool_choice` restrictions.

```python
# CORRECT: Extended thinking with tool_choice="auto"
response = client.messages.create(
    model="claude-sonnet-4-6",
    max_tokens=8000,
    thinking={"type": "extended", "budget_tokens": 5000},
    tool_choice={"type": "auto"},
    tools=[...],
    messages=[...]
)

# INCORRECT: Extended thinking with forced tool choice
# This will return an API error:
response = client.messages.create(
    model="claude-sonnet-4-6",
    max_tokens=8000,
    thinking={"type": "extended", "budget_tokens": 5000},
    tool_choice={"type": "tool", "name": "my_tool"},  # ERROR
    tools=[...],
    messages=[...]
)

# CORRECT: Adaptive thinking has no tool_choice restriction
response = client.messages.create(
    model="claude-sonnet-4-6",
    max_tokens=8000,
    thinking={"type": "adaptive", "effort": "medium"},
    tool_choice={"type": "tool", "name": "my_tool"},  # OK with adaptive
    tools=[...],
    messages=[...]
)
```

---

## Model-Specific Behavior Differences

| Behavior | Opus 4.7 | Opus 4.6 / Sonnet 4.6 | Haiku 4.5 |
|---|---|---|---|
| **No thinking mode** | ❌ Always thinks | ✅ Can disable thinking | ✅ Default is no thinking |
| **Adaptive effort** | `low`/`medium`/`high` | `low`/`medium`/`high` | ❌ Not available |
| **Manual budget** | ❌ Not supported | ✅ `budget_tokens` | ✅ `budget_tokens` |
| **Forced tool_choice** | ✅ Any (adaptive only) | ✅ With adaptive only; `auto`/`none` with extended | ✅ No restrictions (no adaptive) |
| **Thinking display** | Summarized/omitted | Summarized/omitted | Summarized/omitted |
| **Multi-turn thinking** | Must preserve blocks | Must preserve blocks | Must preserve blocks |

---

## Migration Guide: Extended → Adaptive Thinking

If you're currently using extended thinking with `budget_tokens` and want to migrate to adaptive:

| Current Config | Migration |
|---|---|
| `budget_tokens: 1000-2000` | `effort: "low"` |
| `budget_tokens: 2000-8000` | `effort: "medium"` |
| `budget_tokens: 8000+` | `effort: "high"` |

### Migration Checklist

1. Replace `thinking: {type: "extended", budget_tokens: N}` with `thinking: {type: "adaptive", effort: "low"|"medium"|"high"}`
2. Remove any `budget_tokens` logic from your codebase
3. Test with 50+ real inputs — compare output quality
4. If using `tool_choice: {type: "tool", name: "..."}`, adaptive removes the restriction
5. Monitor token usage — adaptive may use more or fewer thinking tokens than your fixed budget
6. Update cost estimates based on observed thinking token usage

### Why Migrate?

| Factor | Extended Thinking | Adaptive Thinking |
|---|---|---|
| **Ease of use** | Must tune `budget_tokens` per use case | Set effort level; model handles the rest |
| **Cost efficiency** | Risk of over-allocating budget | Model spends only what's needed |
| **Quality** | Under-allocating hurts quality | Model self-calibrates for best results |
| **Opus 4.7** | Not supported | Required |
| **Future direction** | Legacy path | Anthropic's recommended approach |

> **Recommendation:** For new projects, default to adaptive thinking. Only use extended thinking when you need precise cost control per request (e.g., fixed-budget production pipelines).

---

## Workbook

### EXERCISE: Test Thinking Modes

Run the same prompt through all available thinking configurations on Sonnet 4.6:

| Config | Quality (1-5) | Thinking Tokens Used | Latency | Cost |
|---|---|---|---|---|
| No thinking | | 0 | | |
| Extended, `budget_tokens: 2000` | | | | |
| Extended, `budget_tokens: 8000` | | | | |
| Adaptive, `effort: "low"` | | | | |
| Adaptive, `effort: "medium"` | | | | |
| Adaptive, `effort: "high"` | | | | |

**Prompt:** "Design a database schema for a multi-tenant SaaS platform that supports custom fields per tenant, with audit logging and soft deletes."

**Goal:** See how thinking investment affects output quality for a structured design task.

---

### DECISION: Which Thinking Mode for Which Task?

| Task Type | Thinking Mode | Effort/Budget | Rationale |
|---|---|---|---|
| Classification (Haiku) | | | |
| Simple Q&A | | | |
| Code review | | | |
| Multi-step agent | | | |
| Document analysis | | | |
| Security analysis | | | |

**Rule:** If the task is structured and volume is high → minimize thinking. If the task is novel and cost of failure is high → maximize thinking.

---

### PLAN: Thinking Configuration for Your Product

| Feature | Model | Thinking Mode | Effort/Budget | Estimated Thinking Tokens/Request | Cost Impact |
|---|---|---|---|---|---|
| | | | | | |
| | | | | | |
| | | | | | |

**Optimization:** For features where thinking adds <5% quality improvement, disable it or use `effort: "low"`. The token savings compound at scale.

---

### ACTION ITEM

- [ ] Run the thinking modes exercise and record results
- [ ] Document your thinking configuration for each feature → `my-workbook/ch06-thinking-config.md`
- [ ] If using extended thinking with `budget_tokens`, create a migration plan to adaptive
- [ ] Verify multi-turn thinking block preservation in your agent loops
- [ ] Test `tool_choice` constraints with your current thinking + tool use configuration
- [ ] Estimate the cost impact of thinking tokens on your monthly bill (thinking tokens are billed at input rates)
