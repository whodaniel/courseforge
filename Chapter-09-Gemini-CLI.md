# Chapter 9: Gemini CLI

## AI in Your Terminal

The Gemini CLI (geminicli.com) is an open-source AI agent that brings Gemini directly into your terminal. It uses a **ReAct (Reason and Act) loop** with built-in tools and MCP server support to complete complex tasks — from fixing bugs and creating features to deep research and task management.

---

## Key Facts

| Attribute | Detail |
|---|---|
| Type | Open-source terminal AI agent |
| License | Open source |
| Model | Gemini (via API key or Code Assist quota) |
| Pricing | Free tier via Code Assist quotas; Pay-as-you-go with API key |
| Availability | Cloud Shell (zero setup), local install, CI/CD |
| Paradigm | ReAct loop — Reason → Act → Observe → Repeat |

---

## What Gemini CLI Can Do

### Built-in Tools
- **Grep** — Search files and code
- **Terminal** — Execute shell commands
- **File read/write** — Read, create, and modify files
- **Web search** — Search the internet for information
- **Web fetch** — Retrieve and process web content

### MCP Server Integration
Connect to any Model Context Protocol server for extended capabilities:
- Database access
- API integrations
- Internal tool access
- Custom workflows

### Commands
| Command | Purpose |
|---|---|
| `/memory` | Manage agent memory and context |
| `/stats` | View usage statistics |
| `/tools` | List available tools |
| `/mcp` | Manage MCP server connections |

---

## Installation

```bash
# Install (see geminicli.com/docs/get-started/installation)
# Available in Cloud Shell with zero additional setup

# For local install:
npm install -g @anthropic-ai/gemini-cli
# or
brew install gemini-cli
```

---

## Usage Patterns

### Bug Fixing
```bash
$ gemini "Fix the authentication bug in src/auth.ts — users are getting 
         401 errors after the token refresh logic runs"
```

### Feature Development
```bash
$ gemini "Add a dark mode toggle to the React app. Update all components 
         to respect the theme context. Add a toggle button in the navbar."
```

### Test Generation
```bash
$ gemini "Write comprehensive tests for the payment processing module. 
         Cover success, failure, timeout, and edge cases."
```

### Deep Research
```bash
$ gemini "Research the current state of WebAssembly garbage collection 
         proposals. Summarize the key proposals, their status, and 
         implications for language compilers."
```

### Yolo Mode
Enable "Yolo mode" to let the agent execute commands without confirmation — for trusted environments where you want maximum speed.

---

## Gemini CLI in Cloud Shell

The Gemini CLI is available without additional setup in **Google Cloud Shell**. This means:

- Zero installation for Google Cloud users
- Pre-authenticated with your Cloud credentials
- Direct access to your Cloud resources
- Perfect for Cloud-native development workflows

---

## Code Assist Agent Mode (VS Code)

Gemini CLI also powers **Gemini Code Assist agent mode** in VS Code. A subset of CLI functionality is available directly in the Code Assist chat:

- MCP server configuration
- Built-in tools (grep, terminal, file ops)
- Web search and fetch
- Yolo mode
- `/memory`, `/stats`, `/tools`, `/mcp` commands

---

## When to Use CLI vs. Other Tools

```
Use Gemini CLI when:
  ✓ You're most productive in the terminal
  ✓ You need headless/automated AI workflows (CI/CD)
  ✓ You want a free or low-cost AI agent
  ✓ You're working with scripts, configs, or infrastructure
  ✓ You need MCP server integrations

Use Antigravity when:
  ✓ You want a visual IDE with agent-first design
  ✓ You're building full applications

Use Code Assist when:
  ✓ You want AI in your existing VS Code/JetBrains setup
  ✓ You need enterprise governance features
```

---

## Pro Tips

1. **Use `/memory` to build project context.** Store key decisions, architecture notes, and conventions so the agent remembers them across sessions.

2. **MCP servers unlock everything.** Connect Gemini CLI to your database, your API, your deployment pipeline — it becomes a universal operator for your stack.

3. **Cloud Shell = zero friction.** If you're a Google Cloud user, start with Cloud Shell's built-in Gemini CLI. No install, no auth, no config.

4. **Chain with shell scripts.** Gemini CLI can be invoked from shell scripts for automated workflows — code review, documentation generation, dependency updates.

---
## Workbook: Terminal-First AI Workflow

### EXERCISE: Install and Test Gemini CLI

```bash
# Install the CLI (pick one method)
npm install -g @anthropic-ai/gemini-cli
# or use Cloud Shell

# Test it
gemini "Explain the architecture of my product: [describe your product]"
```

Record your results:

```
Installation method: ____________

First prompt result quality (1-5): ____

Latency: ____

Did it understand your domain? Y / N
```

### PLAN: CLI in Your Workflow

```
How I'll use Gemini CLI:

□ Daily coding assistance
□ Automated code review
□ CI/CD integration
□ Documentation generation
□ Research and exploration

MCP servers I need to connect:
1. _______________ (for ____________)
2. _______________ (for ____________)
3. _______________ (for ____________)
```

### ACTION ITEM

- [ ] Install Gemini CLI and run 3 product-relevant prompts
- [ ] Save useful CLI workflows in `my-workbook/ch09-cli-workflows.md`
