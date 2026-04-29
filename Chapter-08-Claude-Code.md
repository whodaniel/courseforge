# Chapter 8: Claude Code — The AI Coding Agent

**Subtitle:** Autonomous coding across your terminal, IDE, and beyond

---

## Overview

Claude Code is Anthropic's AI coding agent — a tool that doesn't just suggest code, but autonomously plans, edits, tests, and ships it. It operates across every major development surface: terminal, desktop app, VS Code (plus Cursor and Windsurf), JetBrains IDEs, web, and even Slack.

---

## Installation

**macOS / Linux:**
```bash
curl -fsSL https://claude.ai/install.sh | bash
```

**Windows (PowerShell):**
```powershell
irm https://claude.ai/install.ps1 | iex
```

**IDE Extensions:** Install from the VS Code Marketplace, JetBrains Plugin Repository, or via your IDE's extension manager.

---

## Surfaces & Environments

| Surface | Type | Key Capability |
|---------|------|----------------|
| **Terminal** | CLI | Full agentic coding, file operations, git |
| **Desktop App** | Native app | Parallel task management, visual diffs, preview servers |
| **VS Code** | Extension | Inline code editing, integrated terminal |
| **Cursor** | Extension | Same VS Code extension, works in Cursor |
| **Windsurf** | Extension | Same VS Code extension, works in Windsurf |
| **JetBrains** | Plugin | IntelliJ, PyCharm, WebStorm, etc. |
| **Web** | Browser | Code from any machine |
| **Slack** | Integration | Code actions from Slack messages |

---

## Core Capabilities

### Onboarding & Triage

Claude Code can onboard to new codebases by reading documentation, exploring structure, and generating orientation summaries. It triages issues by reading bug reports, reproducing problems, and identifying root causes.

### Refactoring & Code Modification

Describe what you want changed. Claude Code plans the modification, edits the relevant files, runs tests, and validates the result. It handles multi-file refactors, dependency updates, and API migrations.

### Issues to PRs

Give Claude Code an issue URL or description. It will: (1) understand the problem, (2) implement the fix, (3) write tests, (4) create a pull request with a description referencing the issue.

### Routines

Automated scheduled tasks that run without manual intervention:

| Routine Type | Trigger | Example |
|-------------|---------|---------|
| **API call** | External webhook | Deploy on merge to main |
| **Event-triggered** | File change, PR event | Lint on PR open |
| **Cron** | Time-based schedule | Nightly dependency audit at 2 AM |

### Background Execution

Claude Code can run long tasks in the background — large refactors, test suite migrations, or multi-repo changes. Check status when you return.

### Desktop App Features

The desktop app provides:

- **Parallel task management** — Run multiple coding agents simultaneously
- **Visual diffs** — Review changes before applying
- **Preview servers** — Spin up local dev servers and preview in-app
- **PR status** — Track open pull requests and their review state

### Mobile Pairing

Describe a task from your phone. Claude Code starts working. Come back to your desk to find a PR ready for review.

### Computer Use (Research Preview)

Claude Code can interact with your screen — open applications, navigate browsers, click UI elements. This enables workflows beyond the terminal, such as visual regression testing or interacting with GUI-only tools.

---

## Pricing & Plans

| Plan | Price | Claude Code Access |
|------|-------|--------------------|
| **Pro** | $17/mo | Included |
| **Max 5x** | $100/mo | 5× usage multiplier |
| **Max 20x** | $200/mo | 20× usage multiplier |
| **Team** | $20/seat/mo | Included with team features |
| **Enterprise** | Custom | Included with admin controls |
| **API** | Pay-as-you-go | No per-seat fee, token-based |

---

## Decision Tree: When to Use Claude Code vs. Claude.ai

```
START
 ├─ Is the task primarily about writing or editing code?
 │   ├─ Yes → Claude Code
 │   └─ No → Continue
 ├─ Do you need autonomous file modifications?
 │   ├─ Yes → Claude Code
 │   └─ No → Continue
 ├─ Do you need to run commands or tests?
 │   ├─ Yes → Claude Code
 │   └─ No → Continue
 ├─ Is it a one-off question about a codebase?
 │   ├─ Yes → Claude.ai CODE mode (sufficient)
 │   └─ No → Continue
 └─ Do you need CI/CD integration or scheduled tasks?
     ├─ Yes → Claude Code (Routines)
     └─ No → Claude.ai may suffice
```

---

## Key Configuration

```bash
# Initialize in a project
claude init

# Set custom instructions
claude config set instructions "Always use TypeScript strict mode"

# Add a routine
claude routine add --cron "0 2 * * *" --task "Run npm audit and report"

# Run in background
claude run --background "Refactor auth module to use new OIDC provider"
```

---

## Workbook

### EXERCISE

Install Claude Code in your terminal. Run `claude init` in an existing project. Ask Claude Code to: (1) Summarize the project architecture, (2) Identify the top 3 technical debt items, (3) Create a branch and fix one of them, (4) Open a PR. Time each step.

### PLAN

Identify 5 recurring development tasks (e.g., dependency updates, test writing, PR reviews, changelog generation, migration scripts). For each, design a Claude Code Routine with the appropriate trigger type. Document the routine configuration.

### DECISION

**Which surface should you use?**

| Scenario | Best Surface | Why |
|----------|-------------|-----|
| Deep refactor spanning 10+ files | Desktop app | Visual diffs, parallel tasks |
| Quick bug fix during code review | VS Code extension | Inline, minimal context switch |
| Nightly scheduled task | Terminal + cron routine | Automated, no UI needed |
| Coding away from your desk | Mobile pairing + Slack | Start from phone, review later |
| Exploring a new codebase | Terminal | Full filesystem access, agentic exploration |

### CHECKLIST

- [ ] Install Claude Code CLI on your primary machine
- [ ] Install the IDE extension for your editor
- [ ] Run `claude init` in your main project
- [ ] Set project-specific instructions
- [ ] Create at least one Routine
- [ ] Test background execution on a long task
- [ ] Try mobile pairing from your phone

### ACTION ITEM

This week: Pick your most tedious recurring coding task. Create a Claude Code Routine that automates it. Run it daily for 5 days. Track the time saved and any issues encountered. Adjust the routine instructions based on failures.
