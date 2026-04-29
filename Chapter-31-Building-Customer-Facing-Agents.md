# Chapter 31: Building Customer-Facing Agents

## Subtitle: Architecture, Guardrails, and Best Practices for Public AI Agents

---

## 31.1 Overview

Building a customer-facing AI agent requires careful attention to tool integration, memory management, safety guardrails, and output consistency. This chapter covers the architectural patterns and best practices for deploying Claude as a public-facing agent.

## 31.2 Core Agent Components

| Component | Purpose | Implementation |
|-----------|---------|---------------|
| Tool use | External system integrations | MCP connectors, custom tools |
| Memory | Persistent context across sessions | Conversation history, user profiles |
| Web search | Real-time information retrieval | Server tool: web_search_20260209 |
| Code execution | Calculations and data processing | Server tool: code_execution |
| Structured outputs | Consistent response formatting | JSON schema enforcement |
| Guardrails | Safety and behavior boundaries | System prompt + input/output filters |

## 31.3 Agent Architecture

```
Customer message
       │
       ▼
  Input guardrails
  ├── Content filter
  ├── Scope validation
  └── Rate limit check
       │
       ▼
  Claude processing
  ├── Load memory/context
  ├── Evaluate tool needs
  ├── Execute tools if needed
  └── Generate response
       │
       ▼
  Output guardrails
  ├── Format validation
  ├── PII detection
  ├── Safety check
  └── Brand compliance
       │
       ▼
  Response to customer
       │
       ▼
  Update memory
```

## 31.4 Tool Use for External Integrations

| Integration Type | Example | Tool Definition |
|-----------------|---------|-----------------|
| Account lookup | Query user profile | `lookup_account(user_id)` |
| Order management | Check order status | `get_order(order_id)` |
| Payment processing | Process refund | `process_refund(amount, order_id)` |
| Knowledge base | Search documentation | `search_docs(query)` |
| External APIs | Third-party data | Custom MCP tool |

### Tool Selection Logic

```
Customer request
       │
       ▼
Claude evaluates: Which tool(s) needed?
├── Account query → lookup_account
├── Order question → get_order
├── Refund request → process_refund + get_order
├── Documentation → search_docs
├── Real-time data → web_search
├── Calculation needed → code_execution
└── General question → No tool, answer directly
```

## 31.5 Memory for Persistent Context

| Memory Type | Scope | Storage |
|-------------|-------|---------|
| Conversation memory | Single session | In-context (message history) |
| User profile memory | Cross-session | External store (vector DB, relational DB) |
| Organizational memory | All users | Knowledge base (Files API) |

## 31.6 Structured Outputs

| Pattern | Description | Use Case |
|---------|-------------|----------|
| JSON schema | Enforce exact output structure | API responses, form fills |
| Template-based | Fill predefined templates | Email drafts, reports |
| Markdown format | Consistent formatting | Knowledge articles, summaries |

## 31.7 Guardrails and Safety

| Guardrail Layer | Implementation | Protects Against |
|----------------|---------------|-----------------|
| Input scope | Validate request is within allowed topics | Off-topic queries, abuse |
| Input content | Filter harmful or manipulative content | Prompt injection, harassment |
| Tool permissions | Restrict which tools and actions are available | Unauthorized actions |
| Output format | Validate response matches required schema | Malformed responses |
| Output content | Filter PII, sensitive data, harmful content | Data leakage, safety violations |
| Rate limiting | Cap requests per user per time period | Abuse, cost overruns |

## 31.8 Decision Tree: Agent Complexity Level

```
What does your agent need?
├── Q&A only (no tools)
│   └── Simple agent: system prompt + knowledge base
├── Q&A + tools
│   └── Standard agent: add tool definitions + scope limits
├── Multi-step workflows
│   └── Advanced agent: add memory + multi-tool orchestration
└── Full autonomous actions
    └── Production agent: add all guardrails + human-in-loop for high-stakes
```

## 31.9 Production Readiness Checklist

| Item | Status |
|------|--------|
| System prompt defined with scope and boundaries | ☐ |
| Tool definitions with minimal permissions | ☐ |
| Input/output guardrails configured | ☐ |
| Memory management strategy | ☐ |
| Structured output schema enforced | ☐ |
| Error handling and graceful degradation | ☐ |
| Monitoring and alerting in place | ☐ |
| Evaluation dataset and testing complete | ☐ |
| Escalation path to human agents | ☐ |
| Rate limiting and abuse prevention | ☐ |

---

## Workbook

### EXERCISE
Design a customer-facing agent for a specific use case (e.g., insurance claims assistant). Define: system prompt, 4 tool definitions with parameters, memory strategy, and guardrail configuration.

### PLAN
Map your agent's tool dependencies. For each tool: (1) What action it performs, (2) Minimum permissions required, (3) Error handling behavior, (4) Fallback if tool is unavailable.

### DECISION
Your e-commerce agent needs to process returns. Should it: (A) Auto-approve returns under $50, (B) Always require human confirmation, or (C) Use risk-based routing? Define the criteria and guardrails for each approach.

### ACTION ITEM
Build a prototype agent with at least 2 tools and basic guardrails. Test with 10 inputs: 5 normal, 3 edge cases, and 2 adversarial. Document how the guardrails handled each.

### CHECKLIST
- [ ] Agent architecture designed
- [ ] Tool definitions created with minimal permissions
- [ ] Input/output guardrails configured
- [ ] Memory strategy implemented
- [ ] Structured output schema enforced
- [ ] Production readiness checklist completed
