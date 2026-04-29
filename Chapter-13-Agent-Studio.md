# Chapter 13: Agent Studio

## Low-Code Agent Prototyping

Agent Studio is the low-code, visual interface within Agent Platform for rapidly prototyping and testing generative AI agents. It's the fastest way to go from idea to working agent — and when you're ready, export directly to ADK for full code control.

---

## What Agent Studio Provides

| Capability | Detail |
|---|---|
| **Visual builder** | Drag-and-drop agent construction |
| **Prompt testing** | Design, test, and iterate on prompts |
| **Model selection** | Choose from 200+ models in Model Garden |
| **Tool configuration** | Add function calling, search, code execution |
| **Grounding** | Connect to your data sources |
| **Export to ADK** | Graduate from low-code to full-code |
| **One-click deploy** | Deploy to Agent Runtime when ready |

---

## The Prototyping Workflow

```
Step 1: Create Agent in Agent Studio
────────────────────────────────────
- Define the agent's purpose and instructions
- Select the model (Gemini 3.1 Pro, Flash, etc.)
- Add tools (search, code execution, custom functions)
- Connect data sources for grounding

Step 2: Test Interactively
─────────────────────────
- Chat with your agent in real-time
- Test edge cases and failure modes
- Iterate on instructions and tool configs
- Evaluate response quality

Step 3: Export to ADK (When Ready)
──────────────────────────────────
- Export the agent's logic to ADK code
- Customize with full programmatic control
- Add complex orchestration (graphs, sub-agents)
- Integrate with enterprise systems

Step 4: Deploy to Agent Runtime
───────────────────────────────
- Deploy the ADK agent to production
- Enable Memory Bank, Sessions, Observability
- Register with Agent Identity
- Route through Agent Gateway
```

---

## Agent Studio vs. AI Studio

| | **Agent Studio** | **AI Studio** |
|---|---|---|
| **Purpose** | Build production agents | Build apps & prototypes quickly |
| **Target** | Enterprise developer | Any developer |
| **Features** | Enterprise grounding, ADK export, Agent Runtime | Vibe coding, Cloud Run deploy |
| **Pipeline** | Agent Studio → ADK → Agent Runtime | AI Studio → Cloud Run |
| **Cost** | Part of Agent Platform (Cloud pricing) | Free tier available |
| **Best for** | Production agent systems | Rapid app prototyping |

---

## When to Use Agent Studio

```
Use Agent Studio when:
  ✓ You're building a production agent (not just a prompt)
  ✓ You need enterprise data grounding
  ✓ You plan to deploy on Agent Runtime
  ✓ Your agent needs tools, memory, and governance
  ✓ You want to prototype before writing ADK code

Use AI Studio when:
  ✓ You're building a standalone app (not an agent system)
  ✓ You want the fastest possible prototype
  ✓ You're deploying to Cloud Run
  ✓ You don't need enterprise governance features
```

---

## Pro Tips

1. **Prototype in Agent Studio, build in ADK.** Agent Studio is for validation. ADK is for production. Don't try to build complex multi-agent systems entirely in the visual builder.

2. **Test your grounding.** If your agent is grounded in enterprise data, test with realistic queries against your actual data sources — not toy examples.

3. **Use the prompt gallery.** Agent Studio includes sample prompts for common patterns (extraction, classification, generation, etc.). Start from templates, not from scratch.

4. **Iterate on system instructions.** The system instruction is the single highest-leverage knob for agent quality. Spend 80% of your prototyping time here.

---
## Workbook: Low-Code Agent Prototyping

### EXERCISE: Build Your First Agent in Agent Studio

If you have Agent Platform access, build your primary agent:

```
Agent name: ________________
Model chosen: ________________
System instruction (draft): ____________________________________________
____________________________________________________________
Tools added: ________________________________
Data connections: ____________________________

Test results:
  Query 1: _______________ → Response quality: ___/5
  Query 2: _______________ → Response quality: ___/5
  Query 3: _______________ → Response quality: ___/5

Failure modes found: ________________________________________
```

### DECISION: Agent Studio vs. ADK

```
My product needs:
  Visual prototyping first? Y / N → Agent Studio
  Full code control from start? Y / N → ADK
  Both (prototype → export)?     Y / N → Studio → ADK

My path: ____________
```

### ACTION ITEM
- [ ] If you have Agent Platform access: prototype your agent in Agent Studio
- [ ] If not: draft your system instructions in `my-workbook/ch13-agent-studio-draft.md`
