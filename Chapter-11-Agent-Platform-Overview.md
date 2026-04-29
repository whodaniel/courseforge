# Chapter 11: Gemini Enterprise Agent Platform

## Architecture Overview

Gemini Enterprise Agent Platform (launched April 22, 2026) is the **evolution of Vertex AI** — a unified platform for building, scaling, governing, and optimizing AI agents. All Vertex AI services and roadmap are now delivered exclusively through Agent Platform.

---

## The Four Pillars

```
┌──────────────────────────────────────────────────────┐
│            GEMINI ENTERPRISE AGENT PLATFORM           │
├──────────────┬──────────────┬────────────┬───────────┤
│    BUILD     │    SCALE     │   GOVERN   │  OPTIMIZE │
├──────────────┼──────────────┼────────────┼───────────┤
│ ADK          │ Agent Runtime│ Agent      │ Agent     │
│ Agent Studio │ Memory Bank  │ Identity   │ Simulation│
│ Agent Garden │ Agent Sandbox│ Agent      │ Agent     │
│ Agent Studio │ Sessions     │ Registry   │ Evaluation│
│ → ADK export │ Streaming    │ Agent      │ Agent     │
│              │              │ Gateway    │ Observ.   │
│              │              │ Model Armor│ Agent     │
│              │              │            │ Optimizer │
└──────────────┴──────────────┴────────────┴───────────┘
```

### BUILD — Create agents quickly
- **ADK** — Code-first, graph-based agent framework
- **Agent Studio** — Low-code visual prototyping → export to ADK
- **Agent Garden** — Pre-built agent templates
- **AI-driven development** — Agents building agents

### SCALE — Run agents in production
- **Agent Runtime** — Sub-second cold starts, multi-day workflows
- **Memory Bank** — Persistent, long-term context
- **Agent Sandbox** — Secure code/browser execution
- **Sessions** — Trackable conversation history with custom IDs
- **Bidirectional Streaming** — Real-time audio/video via WebSocket

### GOVERN — Security, identity, and control
- **Agent Identity** — Cryptographic IDs for every agent
- **Agent Registry** — Central directory of all agents, tools, skills
- **Agent Gateway** — Air traffic control for agent connectivity
- **Model Armor** — Prompt injection & data leakage protection

### OPTIMIZE — Quality and continuous improvement
- **Agent Simulation** — Synthetic pre-launch testing
- **Agent Evaluation** — Continuous live-traffic scoring
- **Agent Observability** — Real-time reasoning trace inspection
- **Agent Optimizer** — Auto-cluster failures, suggest instruction refinements

---

## Key Architectural Concepts

### Agent vs. Model
A **model** generates text/images/audio from a prompt. An **agent** uses a model as its brain, but adds:
- Tool use (function calling, code execution, search)
- Persistent memory (Memory Bank)
- Identity and authorization (Agent Identity)
- Multi-step reasoning and orchestration
- Long-running state management

### The Agentic Era Thesis
Google's 2026 position: the industry is moving from **managing individual AI tasks** to **delegating business outcomes** to autonomous agents. Agent Platform is built for this shift.

### Multi-Agent Systems
Agents can delegate to other agents, forming multi-agent workflows:
- A **router agent** classifies user intent
- A **research agent** gathers information
- An **analysis agent** processes findings
- A **response agent** crafts the output

ADK provides graph-based orchestration for defining these relationships.

---

## From Vertex AI to Agent Platform

| Vertex AI (old) | Agent Platform (new) |
|---|---|
| Vertex AI Studio | Agent Studio |
| Vertex AI Agent Builder | ADK + Agent Garden |
| Vertex AI Model Garden | Model Garden (200+ models) |
| Vertex AI Endpoints | Agent Runtime |
| — | Memory Bank (NEW) |
| — | Agent Identity (NEW) |
| — | Agent Registry (NEW) |
| — | Agent Gateway (NEW) |
| — | Agent Sandbox (NEW) |
| — | Agent Simulation (NEW) |
| — | Agent Evaluation (NEW) |
| — | Agent Observability (NEW) |
| — | Agent Optimizer (NEW) |

---

## Access

```bash
# Console
https://console.cloud.google.com/agent-platform/overview

# Free trial
$300 free credits for new Google Cloud accounts
```

---

## Relationship to Gemini Enterprise App

| | **Agent Platform** | **Gemini Enterprise App** |
|---|---|---|
| **For** | Developers | Employees / business users |
| **What** | Build, deploy, and manage agents | Discover, use, and share agents |
| **Interface** | Console, API, ADK, Agent Studio | Web app, no-code Agent Designer |
| **Pipeline** | Build on Agent Platform → Register → Available in Enterprise App |

Agents built on Agent Platform can be **registered and deployed** to the Gemini Enterprise App, making them available to non-technical users across your organization.

---
## Workbook: Agent Platform Readiness Assessment

### DECISION: Do You Need Agent Platform Yet?

```
My product stage:

□ Idea/validation → Use AI Studio, skip Agent Platform
□ Working prototype → Consider Agent Platform if you need agents
□ Scaling to production → Agent Platform is the right choice
□ Enterprise deployment → Agent Platform is required

My product needs agents (not just API calls)? Y / N
My product needs persistent memory? Y / N
My product needs governance/security? Y / N
My product needs multi-step workflows? Y / N

If 2+ YES → Plan your Agent Platform migration
```

### PLAN: Agent Platform Migration Timeline

```
Current state: _________________________________

Target state: _________________________________

Migration phases:
  Phase 1 (Week ___): ________________________________
  Phase 2 (Week ___): ________________________________
  Phase 3 (Week ___): ________________________________

Which pillars do I need?
  BUILD: Y / N → Which tools: __________________
  SCALE: Y / N → Which tools: __________________
  GOVERN: Y / N → Which tools: __________________
  OPTIMIZE: Y / N → Which tools: __________________
```

### ACTION ITEM

- [ ] Create a Google Cloud account if you don't have one (use $300 free credits)
- [ ] Explore the Agent Platform console at console.cloud.google.com/agent-platform/overview
- [ ] Document your readiness assessment in `my-workbook/ch11-agent-platform-readiness.md`
