# Chapter 12: Tool Use

## Client Tools, Server Tools & the Agentic Loop

Tool use is how Claude interacts with the world. It's the mechanism that transforms a language model into an agent — deciding what to do, acting, observing, and iterating.

---

## 12.1 Two Categories of Tools

| Category | Who Executes | Examples | When to Use |
|----------|-------------|----------|-------------|
| Client Tools | You (your code) | `function_calling`, `bash`, `text_editor` | Custom logic, local I/O, private APIs |
| Server Tools | Anthropic (on Claude's side) | `web_search`, `code_execution`, `web_fetch`, `tool_search` | No infrastructure needed; instant setup |

---

## 12.2 The Agentic Loop

```
1. Claude receives user message + tool definitions
2. Claude decides: respond with text OR invoke a tool
3. If tool → Claude returns a tool_use block
4. You execute the tool (client) or Anthropic executes it (server)
5. You return a tool_result
6. Claude observes the result and decides again (go to step 2)
7. Loop continues until Claude responds with final text
```

This loop is the core of every agent built on Claude.

---

## 12.3 Client Tool Definition

```python
tools = [
    {
        "name": "get_weather",
        "description": "Get current weather for a city",
        "input_schema": {
            "type": "object",
            "properties": {
                "city": {"type": "string", "description": "City name"},
                "unit": {"type": "string", "enum": ["celsius", "fahrenheit"]}
            },
            "required": ["city"]
        }
    }
]

response = client.messages.create(
    model="claude-sonnet-4-20250514",
    max_tokens=1024,
    tools=tools,
    messages=[{"role": "user", "content": "What's the weather in Tokyo?"}]
)

if response.stop_reason == "tool_use":
    tool_input = response.content[1].input  # {"city": "Tokyo"}
    result = get_weather(**tool_input)        # Your function
    # Return tool_result in next message
```

---

## 12.4 Server Tools

Server tools execute on Anthropic's infrastructure. No code to write:

```python
response = client.messages.create(
    model="claude-sonnet-4-20250514",
    max_tokens=1024,
    tools=[{"type": "web_search_20250305", "name": "web_search"}],
    messages=[{"role": "user", "content": "Latest Claude pricing"}]
)
# Claude runs web_search internally, result appears in response
```

| Server Tool | What It Does | Pricing |
|-------------|-------------|---------|
| `web_search` | Live web retrieval | $10/1K searches |
| `code_execution` | Run Python in sandbox | 50 free hrs/day, then $0.05/hr |
| `web_fetch` | Fetch and parse a specific URL | Standard token rates |
| `tool_search` | Discover available MCP tools | Standard token rates |

---

## 12.5 Tool Choice

Control when and how Claude uses tools:

| Value | Behavior | When to Use |
|-------|----------|-------------|
| `auto` | Claude decides freely | General agentic tasks |
| `none` | Claude must not use tools | Pure conversation |
| `any` | Claude must use at least one tool | Force tool usage |
| `tool` | Claude must use a specific named tool | Directed workflows |

```python
response = client.messages.create(
    model="claude-sonnet-4-20250514",
    max_tokens=1024,
    tools=tools,
    tool_choice={"type": "tool", "name": "get_weather"},
    messages=[{"role": "user", "content": "Tokyo weather"}]
)
```

---

## 12.6 Strict Tool Use

Set `strict: true` on any tool definition to guarantee Claude's output conforms exactly to the JSON schema:

```python
{
    "name": "lookup_order",
    "description": "Look up an order by ID",
    "input_schema": {
        "type": "object",
        "properties": {
            "order_id": {"type": "string", "pattern": "^ORD-"}
        },
        "required": ["order_id"]
    },
    "strict": true
}
```

With `strict: true`, Claude will never produce an `order_id` that doesn't match `^ORD-`.

---

## 12.7 Tool Use Pricing

Tool definitions add tokens to the system prompt:

| Tool Choice | Additional System Prompt Tokens |
|-------------|-------------------------------|
| `auto` / `none` | 346 |
| `any` / `tool` | 313 |

These tokens are billed at standard input rates on every request.

---

## 12.8 Extended Thinking with Tool Use

Extended thinking (chain-of-thought) works with tool use, but with a constraint:

- Only `auto` and `none` `tool_choice` values are supported
- In multi-turn conversations, you **must** preserve thinking blocks from previous turns

```python
# Multi-turn: include thinking blocks from previous response
messages.append({"role": "assistant", "content": response.content})
# response.content includes thinking + tool_use blocks
messages.append({"role": "user", "content": [
    {"tool_result": ..., "tool_use_id": ...}
]})
```

Dropping thinking blocks between turns degrades reasoning quality.

---

## 12.9 Decision Tree: Client vs. Server Tool

```
Need a tool?
├── Standard capability (search, code exec, URL fetch) → Server Tool
├── Custom business logic → Client Tool
├── Access to private APIs / databases → Client Tool
├── Need guaranteed schema conformance → Client Tool + strict: true
├── Want zero infrastructure → Server Tool
└── Both needed → Mix client + server tools in same request
```

---

# Workbook

## EXERCISE

1. Define a client tool `calculate_mortgage` with strict schema validation. Call it via the API and verify the output matches the schema.
2. Enable `web_search` as a server tool. Ask Claude a question that requires live data. Verify citations.
3. Set `tool_choice` to `none` and confirm Claude responds with text only. Then set to `any` and confirm at least one tool is used.
4. Build a multi-turn agentic loop: Claude calls a tool → you return the result → Claude calls another tool → final answer.

## PLAN

Design your tool architecture:

| Tool Name | Type | Purpose | strict? |
|-----------|------|---------|---------|
| `query_database` | Client | SQL queries to internal DB | true |
| `web_search` | Server | Live information | — |
| `send_email` | Client | Email notifications | true |
| `code_execution` | Server | Data transformation | — |
| `format_report` | Client | Template rendering | true |

## DECISION

You're building a support agent. It needs to: search the web for public docs, query your internal ticketing DB, and guarantee output schema for downstream automation.

**Configuration:**

| Tool | Type | strict | Why |
|------|------|--------|-----|
| `web_search` | Server | — | No infra needed, live data |
| `query_tickets` | Client | true | Private DB, schema guarantee |
| `format_response` | Client | true | Downstream API contract |
| `tool_choice` | auto | — | Let Claude decide per query |

## CHECKLIST

- [ ] At least one client tool defined and called successfully
- [ ] At least one server tool enabled and tested
- [ ] `strict: true` verified on a tool (invalid input rejected)
- [ ] `tool_choice` tested with all four values (auto, none, any, tool)
- [ ] Multi-turn agentic loop implemented end-to-end
- [ ] Extended thinking + tool use tested with thinking block preservation
- [ ] Token cost of tool definitions measured and documented

## ACTION ITEM

**This week**: Define two client tools for your most common business operations. Enable `web_search` as a server tool. Build a complete agentic loop that uses at least one client tool and one server tool in sequence. Add `strict: true` to any tool feeding downstream automation.
