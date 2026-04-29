# Chapter 10: Gemini Code Assist

## AI Pair Programming in Your Editor

Gemini Code Assist brings the latest Gemini models directly into your IDE — VS Code and JetBrains — with code-aware chat, completion, and a powerful **agent mode** powered by Gemini CLI.

---

## Editions

| Edition | Target | Key Features |
|---|---|---|
| **Standard** | Individual developers, small teams | Code completion, chat, agent mode, CLI quotas |
| **Enterprise** | Organizations with governance needs | All Standard + VPC-SC, CMEK, audit logging, admin controls |

---

## Core Features

### Code Completion
- Real-time suggestions as you type
- Full function and code block suggestions
- Identifies vulnerabilities and errors with fix suggestions
- Supports Go, Java, JavaScript, Python, SQL, and more

### Chat
- Code-aware conversations — the model understands your open files
- Ask questions about your codebase
- Generate code from natural language descriptions
- Debug issues with AI-assisted troubleshooting

### Agent Mode (Preview)
Powered by Gemini CLI under the hood:
- Autonomous multi-step task execution
- Built-in tools: grep, terminal, file read/write, web search/fetch
- MCP server support for extended capabilities
- Yolo mode for unattended execution

---

## Setup

```bash
# VS Code
1. Install "Gemini Code Assist" extension from the VS Code Marketplace
2. Sign in with your Google account
3. Start chatting or coding

# JetBrains
1. Install the Gemini Code Assist plugin from the JetBrains Marketplace
2. Sign in with your Google account
3. Access via the tool window
```

---

## Code Customization

Code Assist supports **code customization** — giving the model context about your codebase's patterns, conventions, and style:

- Configure which files to include for context
- Set up `.aiexclude` files to exclude sensitive paths
- Enable local codebase awareness for project-specific suggestions
- Customize via organization-level settings

---

## Key Configuration

### Release Channels
Choose between stable and pre-release channels for earlier access to features.

### `.aiexclude` Files
Exclude files from AI analysis:
```
# .aiexclude
secrets/**
.env
**/credentials.json
internal/**
```

### Local Codebase Awareness
Enable the model to understand your full project context — not just the file you have open.

### VPC Service Controls (Enterprise)
Run Code Assist within your VPC-SC perimeter for data sovereignty.

### Customer-Managed Encryption Keys (Enterprise)
Encrypt Code Assist data with your own CMEK keys.

---

## Code Assist vs. Gemini CLI

| | **Code Assist** | **Gemini CLI** |
|---|---|---|
| **Interface** | IDE panel | Terminal |
| **Code completion** | Inline as you type | Not available |
| **Chat** | IDE-integrated chat | Terminal chat |
| **Agent mode** | Subset of CLI features | Full feature set |
| **Enterprise governance** | Full (audit, VPC-SC, CMEK) | Inherits Code Assist policies |
| **Quota sharing** | Yes — CLI and agent mode share quotas | Same quotas |

**Key insight:** Code Assist and Gemini CLI **share quotas**. Using agent mode in Code Assist consumes the same allocation as using the CLI directly.

---

## Pro Tips

1. **Use agent mode for complex refactors.** Instead of manually making changes across 20 files, describe the refactor and let the agent execute.

2. **Configure `.aiexclude` immediately.** Prevent the AI from accessing secrets, credentials, and internal-only code paths.

3. **Enterprise users: enable audit logging.** Track who asked what, which code was generated, and maintain compliance records.

4. **Code customization = better suggestions.** Invest time configuring codebase awareness — the model's suggestions improve dramatically when it understands your project's patterns.

---
## Workbook: AI Pair Programming Setup

### EXERCISE: Install Code Assist in Your IDE

```
IDE used: ____________ (VS Code / JetBrains)

Installation time: __________ minutes

Test tasks:
1. Ask Code Assist to explain a function: Quality ___
2. Ask it to write a new feature: Quality ___
3. Try agent mode for a multi-file refactor: Quality ___
```

### PLAN: Code Assist Configuration

```
My .aiexclude file needs to exclude:
1. _______________
2. _______________
3. _______________

Codebase awareness: Enabled / Disabled
  → If enabled, scope to: ________________________

Release channel: Stable / Pre-release
  → Why: ________________________________________
```

### ACTION ITEM

- [ ] Install Code Assist in your primary IDE
- [ ] Create your `.aiexclude` file
- [ ] Document your Code Assist config in `my-workbook/ch10-code-assist-setup.md`
