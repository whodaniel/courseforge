# Chapter 7: Claude.ai — The AI for Problem Solvers

**Subtitle:** Mastering the consumer and pro web interface for maximum productivity

---

## Overview

Claude.ai is Anthropic's flagship consumer and professional web application. Positioned as "The AI for problem solvers," it provides a clean, ad-free, sponsorship-free experience focused on deep work. Available at [claude.ai](https://claude.ai), it serves as the primary entry point for individuals and teams interacting with Claude.

---

## Modes of Operation

Claude.ai offers six specialized modes, each optimized for a distinct category of work:

| Mode | Purpose | Best For |
|------|---------|----------|
| **Write** | Drafting and editing text | Essays, reports, emails, creative writing |
| **Learn** | Explaining concepts and tutoring | Study sessions, concept breakdowns, exam prep |
| **Code** | Writing and debugging software | Scripts, functions, code review, architecture |
| **Research** | Finding and synthesizing information | Literature reviews, market analysis, fact-checking |
| **Analyze** | Data interpretation and reasoning | Spreadsheets, metrics, trend identification |
| **Create** | Generating visual and multimedia content | Artifacts, diagrams, interactive prototypes |

---

## Core Features

### Artifacts

Artifacts are structured outputs rendered alongside the conversation — code previews, documents, diagrams, SVGs, React components, and more. They appear in a dedicated panel and can be iterated on independently of the main chat flow.

### Projects

Projects give Claude persistent context by bundling files, instructions, and settings into a named workspace. Key capabilities:

- Upload reference documents (PDFs, code, data files)
- Set custom instructions that apply across all conversations in the project
- Share projects with teammates for collaborative workflows
- Maintain organizational knowledge separate from individual chats

### Memory Across Conversations

Claude remembers preferences, style guidelines, and recurring context across all conversations. This reduces repetition and personalizes responses over time. Manage memories in Settings > Memory.

### Voice Mode

Hands-free interaction with Claude through spoken conversation. Useful for walking meetings, brainstorming sessions, and accessibility needs.

### Incognito Chats

Temporary conversations that are not saved and do not contribute to memory. Use for sensitive or one-off queries where persistence is unwanted.

### Web Search

Real-time web search integrated into responses. Claude can fetch current information, verify facts, and cite sources from the live web.

### Code Execution

Run Python code directly within Claude.ai. Output appears inline, enabling data analysis, computation, and prototyping without leaving the chat.

### Connectors (Remote MCP)

Connect Claude.ai to external services via the Model Context Protocol. Access Slack, Google Drive, Jira, and more directly from the chat interface. See Chapter 13 for full MCP details.

### Enterprise Search

For enterprise users: search across internal knowledge bases, wikis, and document repositories. Requires enterprise plan with connected data sources.

### Desktop Extensions

Extend Claude.ai functionality through desktop extensions that integrate with local applications and workflows. Covered in depth in Chapter 10.

---

## Platform Availability

| Platform | Availability | Notes |
|----------|-------------|-------|
| **Web** | claude.ai | Full feature set |
| **macOS Desktop** | Download from claude.ai | Native app with system integration |
| **Windows Desktop** | Download from claude.ai | x64 and ARM64 builds |
| **iOS** | App Store | Voice mode, mobile-optimized UI |
| **Android** | Google Play | Voice mode, mobile-optimized UI |

---

## Pricing Tiers

| Tier | Price | Key Limits |
|------|-------|------------|
| **Free** | $0/mo | Limited daily usage, standard models |
| **Pro** | $17/mo | Higher usage, advanced models, Projects, Connectors |
| **Max 5x** | $100/mo | 5× Pro usage, priority access |
| **Max 20x** | $200/mo | 20× Pro usage, maximum capacity |
| **Team** | $20/seat/mo | Pro features + admin controls, shared projects |
| **Enterprise** | Custom | Unlimited, SSO, compliance, enterprise search |

---

## Decision Tree: Choosing Your Claude.ai Mode

```
START
 ├─ Do you need to produce written output?
 │   ├─ Yes → Is it creative or analytical?
 │   │   ├─ Creative → WRITE mode
 │   │   └─ Analytical → ANALYZE mode
 │   └─ No → Continue
 ├─ Do you need to understand a concept?
 │   ├─ Yes → LEARN mode
 │   └─ No → Continue
 ├─ Do you need to write or debug code?
 │   ├─ Yes → CODE mode
 │   └─ No → Continue
 ├─ Do you need current information from the web?
 │   ├─ Yes → RESEARCH mode
 │   └─ No → Continue
 └─ Do you need to generate structured output?
     ├─ Yes → CREATE mode
     └─ No → Default to general chat
```

---

## Workbook

### EXERCISE

Create a Project called "Weekly Report Automation" with the following: (1) Upload a template markdown file for your report format. (2) Add custom instructions specifying your team's style guide and preferred data sources. (3) Start a conversation in Analyze mode and ask Claude to draft a report based on sample data. (4) Save the resulting Artifact as a reusable starting point.

### PLAN

Map your daily workflow to Claude.ai modes. List every recurring task (email drafting, code review, research, data analysis) and assign the optimal mode for each. Identify which tasks benefit from Project persistence versus Incognito chats. Determine which external services you need via Connectors.

### DECISION

**When should you use Projects vs. standard conversations?**

| Scenario | Recommendation |
|----------|---------------|
| Recurring task with same context | Project — avoids re-uploading files |
| One-time sensitive query | Incognito chat |
| Collaborative team workflow | Shared Project |
| Exploratory brainstorming | Standard conversation |
| Repeated code generation with same stack | Project with code files |

### CHECKLIST

- [ ] Set up at least one Project with custom instructions
- [ ] Configure Memory with your recurring preferences
- [ ] Install the desktop app for your OS
- [ ] Enable Voice Mode and test a hands-free session
- [ ] Connect one external service via Connectors
- [ ] Review and delete outdated Memories

### ACTION ITEM

This week: Create a Project for your most repetitive workflow. Add all reference files and custom instructions. Use it for every instance of that workflow for 5 days. Measure time saved versus your previous approach.
