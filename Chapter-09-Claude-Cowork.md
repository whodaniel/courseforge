# Chapter 9: Claude Cowork — Task Delegation for Knowledge Work

**Subtitle:** Delegate real work to Claude while staying in control of every step

---

## Overview

Claude Cowork enables task delegation directly within the Claude desktop app. Unlike chat-based interaction, Cowork lets you assign multi-step tasks that involve local files, cloud applications, and scheduled automations — with explicit approval at every step. You choose exactly which folders and connectors Claude can access.

---

## How Cowork Works

```
You describe the task
       ↓
Claude plans the steps
       ↓
Claude presents Step 1 for approval
       ↓
You approve → Claude executes
       ↓
Claude presents Step 2 for approval
       ↓
You approve → Claude executes
       ↓
  ...until task is complete
```

Every action Claude takes requires your explicit approval. No step executes without your say-so.

---

## Supported File Types

| Category | Formats |
|----------|---------|
| **Documents** | .docx, .pdf, .txt, .md, .html |
| **Data** | .json, .csv, .xlsx |
| **Presentations** | .pptx |
| **Images** | .png, .jpg |
| **Code** | .py, .js, .ts, and more |

Claude reads, edits, creates, and summarizes these files locally — no upload to cloud required for local files.

---

## Scheduled Tasks

Cowork supports recurring automations that run on your schedule:

| Task Type | Example | Frequency |
|-----------|---------|-----------|
| **Email digest** | Check inbox, summarize new messages | Every morning at 8 AM |
| **Metrics pull** | Fetch KPIs from connected tools | Daily at 9 AM |
| **Slack digest** | Summarize unread channels | Weekly Monday 9 AM |
| **Report generation** | Compile data into formatted report | Weekly Friday 4 PM |
| **File organization** | Sort downloads folder by type | Daily at midnight |

Scheduled tasks follow the same approval model — you review and approve the plan once; subsequent runs follow the approved pattern.

---

## Computer Use (Research Preview)

Claude can interact with your screen to perform GUI-based tasks:

- Open applications and navigate menus
- Click buttons and fill forms in browsers
- Interact with desktop apps that lack APIs
- Perform visual verification of outputs

**Limitation:** Computer use is a research preview. Not suitable for HIPAA, FedRAMP, or FSI-regulated workloads where audit trails and compliance certifications are required.

---

## Plugins

Plugins bundle related skills, connectors, and sub-agents into coherent packages:

| Plugin | Purpose | Includes |
|--------|---------|----------|
| **Brand Voice** | Enforce brand guidelines across all outputs | Style guide skill, copy review connector, brand sub-agent |
| **Legal** | Contract review, compliance checks | Legal skill, clause library, review sub-agent |
| **Finance** | Financial analysis, report generation | Modeling skill, data connectors, reporting sub-agent |

Build custom plugins for your team's domain. Plugins are covered in detail in Chapter 15.

---

## Enterprise Features

| Feature | Description |
|---------|-------------|
| **Admin controls** | Manage who can create and run Cowork tasks |
| **Spend controls** | Set budgets and rate limits per user or team |
| **OpenTelemetry** | Full observability into task execution, latency, and token usage |
| **Compliance API** | Audit logs for regulated industries (note: not for HIPAA/FedRAMP/FSI) |

---

## Pricing

| Plan | Cowork Access | Notes |
|------|--------------|-------|
| **Pro** | Included | Uses more rate limit than Chat |
| **Max 5x / 20x** | Included | Higher rate limits |
| **Team** | Included | Admin controls available |
| **Enterprise** | Included | Full admin, observability, compliance |

---

## Decision Tree: Cowork vs. Chat vs. Code

```
START
 ├─ Does the task require reading or editing local files?
 │   ├─ Yes → COWORK
 │   └─ No → Continue
 ├─ Does the task need to run on a schedule?
 │   ├─ Yes → COWORK (Scheduled Tasks)
 │   └─ No → Continue
 ├─ Does the task require screen/GUI interaction?
 │   ├─ Yes → COWORK (Computer Use)
 │   └─ No → Continue
 ├─ Is the task purely about writing code?
 │   ├─ Yes → CLAUDE CODE
 │   └─ No → Continue
 └─ Is it a conversation or quick question?
     ├─ Yes → CLAUDE.AI CHAT
     └─ No → COWORK (most multi-step knowledge work)
```

---

## Workbook

### EXERCISE

Set up a daily email digest in Cowork: (1) Grant Claude access to your email connector, (2) Describe the task: "Every morning at 8 AM, check my inbox, summarize new messages by urgency and sender, and flag anything needing a response today," (3) Review and approve each step Claude proposes, (4) Let it run for 3 days and refine the instructions.

### PLAN

List all the repetitive knowledge-work tasks you do weekly. Categorize each as: (a) file-based (use Cowork), (b) scheduled (use Cowork Scheduled Tasks), (c) code-focused (use Claude Code), or (d) conversational (use Claude.ai). For each Cowork task, identify which connectors and file access permissions are needed.

### DECISION

**Should you approve each step or set up auto-approved patterns?**

| Scenario | Approval Mode | Rationale |
|----------|--------------|-----------|
| First time running a task | Step-by-step approval | Learn Claude's approach, catch issues |
| Well-tested recurring digest | Auto-approved pattern | Save time on predictable workflows |
| Tasks modifying shared documents | Step-by-step approval | Prevent unintended edits |
| Tasks involving external communications | Always step-by-step | Never auto-send messages |
| File organization tasks | Auto-approved after 3 successful runs | Low risk, high repetition |

### CHECKLIST

- [ ] Grant Claude access to at least one folder with work documents
- [ ] Connect one cloud service (email, Slack, or Google Drive)
- [ ] Create a scheduled task that runs daily
- [ ] Review the approval workflow for each step type
- [ ] Test Computer Use on a simple GUI task
- [ ] Install the Brand Voice or Legal plugin if applicable
- [ ] Set spend limits if on Team or Enterprise plan

### ACTION ITEM

This week: Identify the single most time-consuming repetitive task in your workweek. Build it as a Cowork task. Run it manually (with step-by-step approval) for 2 days. If it works reliably, convert it to a scheduled task. Document the time saved.
