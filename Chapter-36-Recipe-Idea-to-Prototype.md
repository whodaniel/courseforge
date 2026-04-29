# Chapter 36: Recipe — Idea → Prototype

## Subtitle: The 8-Hour Sprint from Concept to Working Prototype

---

## 36.1 Overview

This recipe provides a structured 8-hour sprint methodology for moving from an idea to a working prototype using the full Anthropic ecosystem. No prior Claude experience required.

## 36.2 Sprint Timeline

| Hours | Phase | Tools | Output |
|-------|-------|-------|--------|
| 1–2 | Research | claude.ai Deep Research | Problem understanding, market data, competitive landscape |
| 3–4 | Design | Claude Artifacts | Mockups, UX flows, architecture diagrams |
| 5–7 | Build | Claude Code | Working prototype (vibe coding) |
| 8 | Deploy & Share | Claude Code + API | Live demo, shareable link |

## 36.3 Phase 1: Research (Hours 1–2)

### Activities

| Activity | Tool | Duration | Output |
|----------|------|----------|--------|
| Problem definition | claude.ai | 15 min | Clear problem statement |
| Market research | Deep Research | 30 min | Market size, competitors, trends |
| User research | claude.ai | 15 min | Target user personas |
| Feature prioritization | claude.ai | 30 min | MVP feature list |
| Technical feasibility | claude.ai | 30 min | Architecture decisions |

### Research Prompt Template

```
I'm building [product description]. Help me research:
1. Market size and growth trends
2. Top 5 competitors and their approaches
3. Key user pain points this solves
4. Technical requirements and constraints
5. Recommended MVP feature set
```

## 36.4 Phase 2: Design (Hours 3–4)

### Activities

| Activity | Tool | Duration | Output |
|----------|------|----------|--------|
| UX wireframes | Claude Artifacts | 30 min | HTML/CSS mockups |
| Data model | Claude | 15 min | Schema design |
| API design | Claude | 15 min | Endpoint definitions |
| User flow | Claude Artifacts | 30 min | Interactive flow diagrams |
| Architecture diagram | Claude | 30 min | System architecture |

### Design with Artifacts

Claude Artifacts generate interactive HTML/CSS/JS mockups you can preview instantly:
- UI wireframes with realistic layouts
- Interactive prototypes with clickable elements
- Architecture diagrams rendered as SVG

## 36.5 Phase 3: Build (Hours 5–7)

### Activities

| Activity | Tool | Duration | Output |
|----------|------|----------|--------|
| Project setup | Claude Code | 15 min | Repo, dependencies, config |
| Core features | Claude Code (vibe coding) | 90 min | Working feature implementation |
| Integration | Claude Code | 30 min | API connections, data flow |
| Polish | Claude Code | 15 min | UI refinement, error handling |

### Vibe Coding with Claude Code

Vibe coding = describing what you want in natural language and letting Claude Code generate, iterate, and fix code in your terminal/IDE.

```
You: "Build a React component that shows a dashboard
     with revenue charts and user metrics"

Claude Code: [generates component, installs dependencies,
             fixes errors, runs dev server]

You: "Add a date range filter and make the charts responsive"

Claude Code: [updates component, adds filtering logic]
```

## 36.6 Phase 4: Deploy & Share (Hour 8)

| Activity | Tool | Duration |
|----------|------|----------|
| Build and test | Claude Code | 15 min |
| Deploy to hosting | Claude Code | 20 min |
| Create demo | Claude | 15 min |
| Share with team | Any channel | 10 min |

## 36.7 Common Pitfalls & Prevention

| Pitfall | Prevention |
|---------|-----------|
| Scope creep | Stick to MVP feature list from Phase 1 |
| Perfect design paralysis | Ship wireframes, not pixel-perfect mockups |
| Overengineering | Build the simplest version that works |
| Skipping research | Research first, always—assumptions are expensive |
| Not testing with users | Get 1 real user to try the prototype |
| Ignoring errors | Let Claude Code fix bugs as they appear |
| Deployment delays | Use simple hosting (Vercel, Netlify, Railway) |

## 36.8 Decision Tree: When to Use This Recipe

```
Have an idea for an AI product?
├── Need to validate quickly? → This 8-hour sprint
├── Have more time? → Extend phases as needed
├── Building on existing product? → Skip to Phase 3 (Build)
└── Pure research project? → Focus on Phase 1 only
```

---

## Workbook

### EXERCISE
Run a mini 2-hour version of this sprint. Pick any idea, do 30 min of research with Claude, 30 min of design with Artifacts, and 60 min of building with Claude Code. Document what you produced.

### PLAN
Schedule a full 8-hour sprint. Prepare: (1) Problem statement, (2) Team participants, (3) Tool access (claude.ai, Claude Code, API keys), (4) Hosting account, (5) Demo audience.

### ACTION ITEM
Before your sprint, complete these prerequisites: Sign up for claude.ai, install Claude Code, create a deployment account (Vercel/Netlify), and write a one-paragraph problem statement.

### CHECKLIST
- [ ] Problem statement written
- [ ] claude.ai account active
- [ ] Claude Code installed and configured
- [ ] Deployment platform account created
- [ ] 8-hour time block scheduled
- [ ] MVP feature list defined (max 5 features)
- [ ] Demo audience identified
