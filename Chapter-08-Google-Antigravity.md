# Chapter 8: Google Antigravity

## The Agentic IDE

Google Antigravity (antigravity.google) is a new agentic development platform that **evolves the IDE into the agent-first era**. It's designed for developers who want agents to elevate all aspects of software development — not just code completion, but full project understanding, architecture, testing, and deployment.

---

## What Makes Antigravity Different

Traditional IDE AI: You type → AI suggests the next line.

Antigravity: You describe intent → Agent reasons about the entire project → Plans, executes, and validates multi-step changes across the codebase.

| Traditional AI Assist | Antigravity Agent |
|---|---|
| Line-by-line completion | Project-level reasoning |
| Single file context | Full codebase awareness |
| React to your typing | Proactively plan and execute |
| No tool use | Uses terminal, browser, search, file system |
| No memory across sessions | Persistent project understanding |

---

## Key Features

1. **Agent-First Architecture** — The AI is an agent, not an autocomplete. It reasons, plans, uses tools, and executes multi-step workflows.

2. **Full-Stack Understanding** — Agents understand your entire project: frontend, backend, database, infrastructure, tests.

3. **Built-in Tools** — Terminal access, file system, web search, browser automation, code execution.

4. **MCP Server Support** — Connect to external services via Model Context Protocol servers for extended capabilities.

5. **Gemini 3.1 Pro Powered** — Uses the most capable model for agent reasoning and code generation.

---

## Getting Started

```
1. Download from antigravity.google/download
2. Open your project directory
3. Describe what you want to build or change
4. The agent plans, proposes, and executes
5. Review, approve, iterate
```

---

## Antigravity vs. Gemini CLI vs. Code Assist

| | **Antigravity** | **Gemini CLI** | **Code Assist** |
|---|---|---|---|
| **Environment** | Standalone IDE | Terminal | VS Code / JetBrains extension |
| **Agent capability** | Full project agent | Terminal agent | Chat + agent mode |
| **Visual editing** | Yes (full IDE) | No (terminal only) | Yes (in your existing IDE) |
| **Target user** | Developer who wants the agent-first experience | Developer who lives in the terminal | Developer who wants AI in their existing workflow |
| **Cost** | Free to start | Free (pay-as-you-go API key) | Per-user license (Standard/Enterprise) |

---

## When to Use Antigravity

```
Use Antigravity when:
  ✓ You're starting a new project from scratch
  ✓ You want the AI to own the full development cycle
  ✓ You prefer a purpose-built agent IDE over adding AI to your existing IDE
  ✓ You're building AI-native applications (agents, multimodal apps)

Use Gemini CLI when:
  ✓ You live in the terminal
  ✓ You want AI assistance in existing scripts/workflows
  ✓ You need headless/CI integration

Use Code Assist when:
  ✓ You're committed to VS Code or JetBrains
  ✓ You want AI layered into your existing workflow
  ✓ Your team needs enterprise governance features
```

---

## Pro Tips

1. **Give Antigravity a project brief.** Instead of asking for individual changes, describe the full product vision. The agent will plan and execute holistically.

2. **Let it run.** Antigravity's agent can execute multi-step plans — writing code, running tests, fixing failures, and iterating. Trust the loop and review the result.

3. **Connect MCP servers.** Extend Antigravity's capabilities by connecting it to your databases, APIs, and internal tools via MCP servers.

4. **Use with AI Studio for rapid prototyping.** Prototype in AI Studio → graduate to Antigravity for full development → deploy to Cloud Run or Agent Platform.

---
## Workbook: Choosing Your Development Environment

### DECISION: Antigravity vs. CLI vs. Code Assist

```
My primary development workflow:

□ I prefer a dedicated AI-first IDE → Antigravity
□ I live in the terminal → Gemini CLI
□ I want AI in my existing VS Code/JetBrains → Code Assist
□ I want to try all three → Start with CLI (free)

My choice: ____________
Why: ________________________________________________
```

### EXERCISE: Test Your Primary Tool

Spend 1 hour in your chosen tool. Try to build one feature of your product:

```
Tool used: ____________

Feature attempted: _____________________________________

Time to working result: __________ minutes

Quality of generated code (1-5): ____

Would I use this daily? Y / N

What I liked: _________________________________________

What I didn't: ________________________________________
```

### ACTION ITEM

- [ ] Install your primary tool (Antigravity, CLI, or Code Assist)
- [ ] Build one feature of your product in that tool
- [ ] Document your experience in `my-workbook/ch08-dev-environment.md`
