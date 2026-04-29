# Chapter 14: Agent Garden

## Pre-Built Agent Templates

Agent Garden is a curated collection of ready-to-use agent templates within Agent Platform. Instead of building from scratch, you start from a template and customize it for your use case.

---

## Available Templates (April 2026)

| Template | Use Case |
|---|---|
| **Code Modernization Agent** | Analyze, plan, and execute legacy code migrations |
| **Financial Analysis Agent** | Process financial data, generate reports, flag anomalies |
| **Economic Research Agent** | Gather and synthesize economic data from multiple sources |
| **Invoice Processing Agent** | Extract, classify, and process invoices from documents |
| **Customer Support Agent** | Multi-turn support with escalation and tool use |
| **Data Analysis Agent** | Query BigQuery, generate visualizations, surface insights |
| **Content Generation Agent** | Create marketing content, product descriptions, SEO copy |
| **Document QA Agent** | Answer questions from your document corpus |
| **Code Review Agent** | Review PRs, suggest improvements, enforce standards |

*Templates are expanding — check Agent Garden in the console for the latest.*

---

## How to Use

```bash
# In the Agent Platform console
1. Navigate to Agent Garden
2. Browse or search for templates
3. Select a template → "Use this template"
4. Customize instructions, tools, and data connections
5. Test in Agent Studio
6. Export to ADK for further customization (optional)
7. Deploy to Agent Runtime
```

---

## Customization Points

Every template can be customized at:

| Layer | What You Change |
|---|---|
| **System instructions** | The agent's behavior, personality, constraints |
| **Model selection** | Which model powers the agent (Pro, Flash, Claude, etc.) |
| **Tools** | Add/remove function calling, search, code execution |
| **Data connections** | Ground in your specific data sources |
| **Orchestration** | Add sub-agents, change routing logic |
| **Guardrails** | Set safety filters, content policies, authorization |

---

## When to Use Templates vs. Build from Scratch

```
Use a template when:
  ✓ Your use case closely matches an available template
  ✓ You need to ship fast (hours, not days)
  ✓ You want best-practice architecture as a starting point
  ✓ Your team is new to agent development

Build from scratch when:
  ✓ Your use case is novel and doesn't match any template
  ✓ You need custom orchestration logic
  ✓ Template constraints limit your requirements
  ✓ You have specific architectural requirements
```

---

## Pro Tips

1. **Templates are starting points, not final products.** Always customize the system instructions and tool configuration for your specific domain.

2. **Combine templates.** Use a Customer Support template for the front-line, a Financial Analysis template for backend processing, and route between them with a custom router agent.

3. **Contribute back.** If you build a generally useful agent, consider publishing it to the Agent Marketplace for other organizations.

4. **Templates include best-practice guardrails.** They come with safety filters and content policies pre-configured. Don't remove these without understanding the implications.

---
## Workbook: Template Selection

### EXERCISE: Find Your Starting Template

Browse Agent Garden in the Agent Platform console. Find the closest match to your product:

```
Closest template: ________________
Match quality: ___/5
What I'd customize: ________________________________
What I'd remove: ____________________________________
What I'd add: _______________________________________
```

### PLAN: Template vs. Custom Decision

```
Available templates that match my use case:
  1. ________________ → Match: ___/5
  2. ________________ → Match: ___/5

Use a template as starting point? Y / N
Which one: ________________
Customization needed: ________________________________________
```

### ACTION ITEM
- [ ] Browse Agent Garden and identify the best starting template for your product
- [ ] Document your template choice and customizations in `my-workbook/ch14-template-choice.md`
