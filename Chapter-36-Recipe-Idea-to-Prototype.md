# Chapter 36: Recipe — Idea → Prototype in a Day

## The 8-Hour Sprint

This recipe takes you from a product idea to a deployed, working prototype in a single day using the Google AI ecosystem.

---

## Prerequisites

- Google account
- Google Cloud account (free $300 credits for new accounts)
- AI Studio access (free)
- 8 hours of focused time

---

## Hour-by-Hour Breakdown

### Hours 1-2: Ideation & Research

**Tools:** Gemini App (Deep Research), AI Studio

```
9:00 AM — Open Gemini App
  → "Research the market for [your product idea]. Who are the 
     competitors? What are users asking for? What gaps exist?"

9:30 AM — Synthesize findings
  → Use Gemini 3.1 Pro to summarize research into a product brief:
     - Target user
     - Core problem
     - Key features (MVP scope only)
     - Differentiator

10:00 AM — Define the MVP
  → "Based on this research, define a minimal viable product with 
     exactly 3 core features. Write user stories for each."

10:30 AM — Design the data model
  → "Design the data model for this app. What entities exist? 
     What are their relationships? Output as a schema."
```

### Hours 3-4: Visual Design & Branding

**Tools:** AI Studio (Nano Banana), Imagen 4 (via Gemini App)

```
11:00 AM — Generate brand assets
  → In Gemini App: "Design a logo for [product name], a [category] 
     app. Style: [modern/minimal/playful]. Colors: [palette]."
  → Generate multiple variations, pick the best

11:30 AM — Create UI mockups
  → In AI Studio with Nano Banana: "Generate a mobile app UI 
     mockup for [product]. Show the main dashboard, the primary 
     feature screen, and settings. Modern dark mode design."

12:00 PM — Product demo video
  → In Gemini App with Veo 3.1: "Create a 15-second product 
     demo video showing [key feature] in action. Modern tech 
     aesthetic. Upbeat background music."

12:30 PM — LUNCH
```

### Hours 5-7: Build the App

**Tools:** AI Studio (vibe coding), Antigravity, or Gemini CLI

```
1:00 PM — Start vibe coding
  → Open AI Studio → New chat with Gemini 3.1 Pro
  → "Build me a [product type] app with these features:
     [3 features from the brief]. Use [framework]. Include:
     - Authentication (Google Sign-In)
     - Data storage (Firebase Firestore)
     - AI integration (Gemini API for [core AI feature])
     - Responsive design
     - The branding we designed earlier"

2:00 PM — Iterate
  → "Add the [second feature]"
  → "Improve the UI — make it match this mockup [upload image]"
  → "Connect the Gemini API for [specific AI feature]"
  → "Add error handling and loading states"

3:00 PM — Add AI-powered features
  → Implement the core AI feature using Gemini API:
     - Text generation/reasoning: Gemini 3.1 Pro
     - Image analysis: Gemini 3.1 Pro (vision)
     - Image generation: Nano Banana
     - Search grounding: Enable Search tool

3:30 PM — Test end-to-end
  → Walk through every user flow
  → Fix bugs via AI Studio chat
  → Polish the UI
```

### Hour 8: Deploy & Share

**Tools:** AI Studio (one-click deploy), Cloud Run

```
4:00 PM — Deploy to Cloud Run
  → Click "Deploy to Cloud Run" in AI Studio
  → Select region, GPU (if needed), min instances
  → Wait 3-5 minutes for deployment

4:30 PM — Share with stakeholders
  → Send the production URL
  → Create a short demo video with Veo 3.1
  → Write a launch announcement with Gemini

5:00 PM — DONE. You have a working, deployed AI product.
```

---

## Time Budget Summary

| Phase | Time | Tools |
|---|---|---|
| Research & Planning | 2 hours | Gemini App, AI Studio |
| Design & Branding | 1.5 hours | Nano Banana, Imagen 4, Veo 3.1 |
| App Development | 3 hours | AI Studio (vibe coding) |
| Testing & Polish | 1 hour | AI Studio |
| Deploy & Share | 0.5 hours | Cloud Run, Veo 3.1 |

---

## Common Pitfalls

| Pitfall | Prevention |
|---|---|
| **Scope creep** | Stick to exactly 3 features. No more. |
| **Perfectionism** | Ship the 80% version. Iterate after launch. |
| **Skipping research** | 2 hours of research saves 20 hours of building the wrong thing. |
| **Custom infrastructure** | Use AI Studio + Cloud Run. No Kubernetes on day one. |
| **Ignoring edge cases** | Ship and learn. Edge cases reveal themselves with real users. |

---
## Workbook: Execute the 8-Hour Sprint

### CHECKLIST: Pre-Sprint Preparation
- [ ] I have a Google account
- [ ] I have AI Studio access
- [ ] I have a Google Cloud account (or will use free credits)
- [ ] I can describe my product in 1 paragraph
- [ ] I've cleared my calendar for 8 hours

### PLAN: My Sprint Schedule
```
9:00 AM — Research & Planning (Hours 1-2)
My product idea: _____________________________________
Target user: ________________________________________
3 MVP features: _____________________________________

11:00 AM — Visual Design (Hours 3-4)
Brand style: ________________________________________
UI approach: ________________________________________

1:00 PM — Build the App (Hours 5-7)
Framework: __________________________________________
Core AI feature: _____________________________________

4:00 PM — Deploy & Share (Hour 8)
Target: Cloud Run deployment URL
My product URL after sprint: ________________________________
```

### EXERCISE: Sprint Retrospective
After completing the sprint, fill this out:
```
What I built: ___________________________________________
What worked: ____________________________________________
What didn't: ____________________________________________
Hours actually taken: ___ (target: 8)
Quality of prototype (1-5): ____
Next step: Graduate to Agent Platform (Ch 37) or iterate in AI Studio?
Decision: _______________________________________________
```

### ACTION ITEM
- [ ] Pick a date for your 8-hour sprint
- [ ] Document your sprint plan in `my-workbook/ch36-sprint-plan.md`
- [ ] After sprint: document retrospective in same file
