# Chapter 1: The Model Zoo

## What Each Model Does & When to Use It

Google's model lineup as of April 2026 is a **layered system** — each model is a specialized tool, not a general replacement for the others. Picking the right model is the first and most impactful decision you'll make.

---

## The Lineup at a Glance

| Model | Modality In | Modality Out | Context Window | Specialty | Access Tiers |
|---|---|---|---|---|---|
| **Gemini 3.1 Pro** | Text, Image, Video, Audio, PDF | Text, Image, Audio | 1M input / 64K output | Complex reasoning, agentic coding, multi-step workflows | AI Studio, API, Agent Platform, Antigravity, Gemini App |
| **Gemini 3.1 Flash** | Text, Image, Video, Audio, PDF | Text, Image | 1M input / 64K output | Fast, cost-efficient tasks, high-throughput | Same as above |
| **Nano Banana (Gemini 3.1 Flash Image)** | Text, Image | Text, Image | — | Native image generation & editing inside a Gemini model | AI Studio, Agent Platform |
| **Imagen 4** | Text, Image | Image | — | Dedicated text-to-image, 2K resolution, typography, packaging, art styles | Agent Platform, Gemini App, Whisk |
| **Veo 3.1** | Text, Image, Video | Video + Audio | — | Cinematic video generation with native audio (dialogue, SFX, ambient) | Gemini App, Flow, API |
| **Lyria 3** | Text | Audio | — | High-fidelity music generation, sound design | Agent Platform |
| **Gemini Audio** | Text, Audio | Text, Audio | — | Speech understanding, audio control, TTS | AI Studio |
| **Gemma 4** | Text | Text | Varies by size | Open-weight, on-device/self-hosted, frontier reasoning in open form | Local, Kaggle, AI Studio, HuggingFace |

---

## Decision Framework

```
What are you building?
│
├─ A reasoning/analysis/coding tool ──────► Gemini 3.1 Pro
├─ A high-volume fast task ──────────────► Gemini 3.1 Flash
├─ Images inline in a chat/app flow ─────► Nano Banana
├─ Best-possible standalone images ──────► Imagen 4
├─ Video content ────────────────────────► Veo 3.1
├─ Music or sound design ───────────────► Lyria 3
├─ Speech understanding/synthesis ───────► Gemini Audio
├─ On-device / self-hosted / open ───────► Gemma 4
│
└─ Multiple of the above? ───────────────► Multi-model pipeline via Agent Platform
```

---

## Key Principles

1. **Don't use Pro when Flash will do.** Flash is dramatically cheaper and faster for classification, extraction, summarization, and simple generation.

2. **Use Nano Banana when images are part of a conversation.** It generates images natively within the Gemini context — no API hopping. Use Imagen 4 when you need the highest fidelity, resolution, or typography control for standalone image assets.

3. **Veo 3.1 is a game-changer for product demos.** It generates video *with native audio* — dialogue, sound effects, ambient noise. No post-production audio layering needed.

4. **Gemma 4 for sovereignty.** If you need to run inference on your own hardware, air-gapped environments, or want full weight-level control, Gemma 4 is the answer.

5. **The real power is composition.** Most production systems will orchestrate multiple models. Agent Platform's ADK and Model Garden make this a first-class pattern.

---

## Model-Specific Chapters

Each model gets its own deep-dive chapter next:
- **Chapter 2:** Gemini 3.1 Pro
- **Chapter 3:** Imagen 4 & Nano Banana
- **Chapter 4:** Veo 3.1
- **Chapter 5:** Lyria 3 & Gemini Audio
- **Chapter 6:** Gemma 4

---

## Workbook: Model Selection for Your Product

### EXERCISE: Model Speed Dating

Open AI Studio (aistudio.google.com) and spend **10 minutes with each model**. For each, try the same prompt: *"Explain how a coffee maker works, then suggest 3 improvements."* Record your observations:

| Model | Response Quality (1-5) | Speed (1-5) | Notable Behavior |
|---|---|---|---|
| Gemini 3.1 Pro | | | |
| Gemini 3.1 Flash | | | |
| Nano Banana | | | |
| Gemma 4 27B | | | |

### DECISION: Your Product's Model Map

For each feature of your product, decide which model to use:

```
Feature 1: _______________________________
  → Model: ____________  → Why: ____________

Feature 2: _______________________________
  → Model: ____________  → Why: ____________

Feature 3: _______________________________
  → Model: ____________  → Why: ____________

Do any features need multiple models? Which ones?
  ________________________________________________
```

### PLAN: Model Cost Estimate

Using Appendix B pricing, estimate your monthly model costs:

```
Expected users/month: _________
Avg requests per user: _________
Avg input tokens per request: _________
Avg output tokens per request: _________

Primary model: ____________ → Monthly cost: $________
Secondary model: ____________ → Monthly cost: $________
Image generation (if any): ____________ → Monthly cost: $________

TOTAL ESTIMATED: $________/month
```

### ACTION ITEM

- [ ] Create a `my-workbook/ch01-model-map.md` file with your completed Model Map and Cost Estimate
- [ ] Open AI Studio and test at least 2 models with prompts relevant to your product
