# Chapter 7: Google AI Studio

## The Fastest Path from Prompt to App

Google AI Studio (aistudio.google.com) is the primary developer-facing tool for building with Gemini models. As of April 2026, it supports **full-stack vibe coding** — turning ideas into production-ready apps that integrate best-of-Gemini functionality, with one-click deployment.

---

## What You Can Do

| Capability | Detail |
|---|---|
| **Chat with models** | Gemini 3.1 Pro, Flash, Nano Banana, Gemma variants |
| **Vibe coding** | Describe an app → AI Studio builds it with integrated Gemini features |
| **Prompt design** | Design, test, and save prompts with system instructions |
| **Multimodal input** | Text, images, video, audio, PDFs, code |
| **Structured output** | JSON mode for clean API outputs |
| **Function calling** | Define tools the model can use |
| **One-click deploy** | Push apps directly to Cloud Run |
| **Fine-tuning** | Tune models on your data (via Agent Platform integration) |

---

## The Vibe Coding Workflow

This is the highest-leverage feature in the entire ecosystem. Here's how it works:

```
Step 1: Describe Your App
─────────────────────────
"I want a recipe app that lets users photograph ingredients 
in their fridge and get AI-generated recipe suggestions"

Step 2: AI Studio Generates
───────────────────────────
- Full frontend (React/HTML)
- Gemini API integration (vision for ingredient detection, text for recipes)
- UI components, state management, styling
- All running in the browser immediately

Step 3: Iterate
───────────────
"Add dietary filter buttons (vegan, keto, gluten-free)"
"Make the UI darker and more minimal"
"Add a favorites list that persists in localStorage"

Step 4: Deploy
──────────────
Click "Deploy to Cloud Run" → Get a production URL in minutes
```

---

## Model Selection in AI Studio

| Use Case | Model to Select |
|---|---|
| General coding, reasoning, analysis | `gemini-3.1-pro-preview` |
| Fast tasks, high volume | `gemini-3.1-flash` |
| Image generation within chat | `gemini-3-pro-image-preview` |
| Self-hosted / open model | `gemma-4-27b-it` |

---

## Key Features for Product Builders

### System Instructions
Define your product's behavior once, apply it everywhere:
```
You are the AI assistant for "FlavorLab", a recipe recommendation app.
You help users discover recipes based on ingredients they have.
Always suggest 3 recipes per query. Include prep time, difficulty, 
and dietary tags. Be enthusiastic but concise.
```

### Structured Output
For downstream processing, always use JSON mode:
```json
{
  "type": "object",
  "properties": {
    "recipes": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "name": {"type": "string"},
          "ingredients": {"type": "array", "items": {"type": "string"}},
          "prep_minutes": {"type": "integer"},
          "difficulty": {"type": "string", "enum": ["easy", "medium", "hard"]},
          "dietary_tags": {"type": "array", "items": {"type": "string"}}
        }
      }
    }
  }
}
```

### Grounding with Google Search
Enable "Search as a tool" to ground responses in current information — critical for products that need up-to-date data.

---

## AI Studio → Agent Platform Pipeline

When you outgrow AI Studio's simplicity:

```
AI Studio (prototype)
    ↓ Export prompts & logic
Agent Studio (Agent Platform) — test with enterprise features
    ↓ Export to ADK
ADK (Agent Development Kit) — full code control
    ↓ Deploy
Agent Runtime — production with Memory Bank, governance, observability
```

This is the canonical path from idea → prototype → production in the Google ecosystem.

---

## Pro Tips

1. **Start every project in AI Studio.** Even if you'll eventually build on Agent Platform, AI Studio gives you the fastest feedback loop for validating ideas.

2. **Use vibe coding for MVPs, not just demos.** The one-click Cloud Run deploy means your vibe-coded prototype *is* your MVP. Ship it, get feedback, then decide if you need to rebuild on Agent Platform.

3. **Save your prompts.** AI Studio's saved prompts become your system instructions when you move to production.

4. **Test with real data.** Upload real documents, images, and audio files to test how the model handles your actual use case — not just toy examples.

---
## Workbook: Your First Vibe-Coded App

### EXERCISE: Vibe Code Your Product's MVP

Open AI Studio and describe your product. Set a 30-minute timer. Build as much as you can.

```
Product description I gave AI Studio: ____________________________________________________________

What was generated in 30 minutes: ____________________________________________________________

What worked: ____________________________________________

What didn't: ____________________________________________

What I'd change: ________________________________________
```

### PLAN: AI Studio → Production Pipeline

```
My product can be vibe-coded in AI Studio? Y / N

Features that work in AI Studio: _________________________

Features that need Agent Platform: _______________________

My graduation path:
  AI Studio prototype → Cloud Run (MVP) → Agent Platform (production)
  OR
  AI Studio prototype → Agent Platform (skip Cloud Run)

Decision: ____________ because ___________________________
```

### CHECKLIST: AI Studio Readiness

- [ ] I have a Google account with AI Studio access
- [ ] I can describe my product in a single paragraph
- [ ] I've tested at least 2 models in AI Studio
- [ ] I've enabled Search grounding for my product's domain
- [ ] I've tested structured JSON output mode
- [ ] I've saved my best prompts for reuse

### ACTION ITEM

- [ ] Vibe-code a 30-minute prototype of your product in AI Studio
- [ ] Document what works and what needs upgrading in `my-workbook/ch07-aistudio-prototype.md`
