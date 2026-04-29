# Chapter 39: Recipe — Multi-Tool Agent

## Subtitle: Building an Agent with Web Search, Code Execution, and Custom Tools

---

## 39.1 Overview

This recipe demonstrates building a production-grade multi-tool agent that combines web search, code execution, and custom MCP tools with robust error handling and multi-step reasoning.

## 39.2 Agent Architecture

```
User request
     │
     ▼
Request Router
├── Needs real-time data? → Web Search tool
├── Needs computation? → Code Execution tool
├── Needs external action? → Custom MCP tools
├── Needs multiple? → Multi-step orchestration
└── General knowledge? → Direct response
     │
     ▼
Tool Execution Layer
├── Input validation
├── Execution with timeout
├── Output inspection
└── Error handling + retry
     │
     ▼
Response Synthesis
├── Combine tool results
├── Format structured output
└── Add citations/sources
```

## 39.3 Tool Selection Logic

| Signal in Request | Tool Selected | Example |
|------------------|---------------|---------|
| "current", "today", "latest", "now" | web_search | "What's the current price of BTC?" |
| Specific URL referenced | web_fetch | "Summarize [URL]" |
| "calculate", "analyze", "compute" | code_execution | "Run a Monte Carlo simulation" |
| Domain-specific action | Custom MCP tool | "Update the Salesforce record" |
| Multiple signals | Multi-step chain | "Research competitors + analyze their revenue" |

## 39.4 Full Code Example

```python
from anthropic import Anthropic
import json

client = Anthropic()

tools = [
    {
        "name": "web_search",
        "description": "Search the web for current information",
        "input_schema": {
            "type": "object",
            "properties": {
                "query": {"type": "string", "description": "Search query"}
            },
            "required": ["query"]
        }
    },
    {
        "name": "code_execution",
        "description": "Execute Python code in a sandbox",
        "input_schema": {
            "type": "object",
            "properties": {
                "code": {"type": "string", "description": "Python code to execute"},
                "description": {"type": "string", "description": "What the code does"}
            },
            "required": ["code", "description"]
        }
    },
    {
        "name": "crm_lookup",
        "description": "Look up customer data in CRM",
        "input_schema": {
            "type": "object",
            "properties": {
                "customer_id": {"type": "string"},
                "fields": {
                    "type": "array",
                    "items": {"type": "string"},
                    "description": "Fields to retrieve"
                }
            },
            "required": ["customer_id"]
        }
    }
]

def execute_tool(tool_name, tool_input):
    """Execute a tool with error handling and timeout."""
    try:
        if tool_name == "web_search":
            return call_web_search(tool_input["query"])
        elif tool_name == "code_execution":
            return call_code_execution(tool_input["code"])
        elif tool_name == "crm_lookup":
            return call_crm_lookup(
                tool_input["customer_id"],
                tool_input.get("fields", [])
            )
        else:
            return {"error": f"Unknown tool: {tool_name}"}
    except TimeoutError:
        return {"error": f"Tool {tool_name} timed out"}
    except Exception as e:
        return {"error": f"Tool {tool_name} failed: {str(e)}"}

def run_agent(user_message, max_iterations=10):
    messages = [{"role": "user", "content": user_message}]

    for i in range(max_iterations):
        response = client.messages.create(
            model="claude-sonnet-4-6",
            max_tokens=4096,
            system="You are a helpful assistant with access to web search, code execution, and CRM tools. Use tools when needed. Always validate tool outputs before presenting results.",
            tools=tools,
            messages=messages
        )

        if response.stop_reason == "end_turn":
            return response.content[0].text

        if response.stop_reason == "tool_use":
            tool_results = []
            for block in response.content:
                if block.type == "tool_use":
                    result = execute_tool(block.name, block.input)
                    tool_results.append({
                        "type": "tool_result",
                        "tool_use_id": block.id,
                        "content": json.dumps(result)
                    })

            messages.append({"role": "assistant", "content": response.content})
            messages.append({"role": "user", "content": tool_results})

    return "Agent reached maximum iterations without completing."
```

## 39.5 Error Handling & Graceful Degradation

| Error Type | Handling Strategy | User Experience |
|-----------|------------------|----------------|
| Tool timeout | Retry once, then fallback | "I couldn't retrieve live data, but based on my knowledge..." |
| Tool unavailable | Skip tool, use cached/training data | "The CRM is currently unavailable. I can help with general questions." |
| Invalid tool output | Validate, retry with adjusted input | "Let me try a different approach to get that information." |
| Rate limit hit | Exponential backoff + queue | "Processing your request, please wait..." |
| Multiple tool failures | Fall back to knowledge-only response | "I'm experiencing technical difficulties with some tools. Here's what I can tell you..." |

## 39.6 Multi-Step Reasoning Patterns

| Pattern | Description | Example Flow |
|---------|-------------|-------------|
| Sequential chain | Tool B depends on Tool A's output | Search → Extract data → Calculate |
| Parallel calls | Independent tools called simultaneously | Search + CRM lookup at once |
| Iterative refinement | Use tool output to refine next call | Search broadly → Fetch specific → Analyze |
| Conditional routing | Different tools based on intermediate results | If revenue > threshold → detailed analysis |

## 39.7 Decision Tree: Agent Complexity

```
How many tools does your agent need?
├── 1 tool → Simple agent (single tool definition)
├── 2-3 tools → Standard agent (basic orchestration)
├── 4-6 tools → Complex agent (multi-step reasoning)
└── 7+ tools → Consider splitting into specialized sub-agents
```

---

## Workbook

### EXERCISE
Implement the multi-tool agent code from this chapter. Add a 4th custom tool specific to your domain. Test with 5 multi-step requests that require at least 2 tools in sequence.

### PLAN
Design your agent's error handling strategy. For each tool, define: timeout value, retry count, fallback behavior, and user-facing message when the tool fails.

### DECISION
Your agent needs web search + CRM + payment processing. Should payment processing use: (A) A direct MCP tool with auto-approval, (B) A tool that requires human confirmation for payments > $100, or (C) A tool that logs and queues for manual review? What are the safety tradeoffs?

### ACTION ITEM
Build the multi-tool agent prototype. Run 10 test scenarios and document: which tools were called, whether multi-step reasoning worked correctly, any error handling triggered, and total token cost per scenario.

### CHECKLIST
- [ ] Tool definitions created with proper schemas
- [ ] Error handling implemented per tool
- [ ] Timeout and retry logic configured
- [ ] Graceful degradation tested
- [ ] Multi-step reasoning validated with test scenarios
- [ ] Token costs estimated per interaction
