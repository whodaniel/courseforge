# Chapter 4: Veo 3.1

## Video with Native Audio

Veo 3.1 is Google's state-of-the-art video generation model. Its defining feature: **native audio generation** — dialogue, sound effects, ambient noise, and music are generated alongside the video in a single pass. No post-production audio layering required.

---

## What Makes Veo 3.1 Different

| Feature | Detail |
|---|---|
| **Native audio** | Dialogue, SFX, ambient sound generated with the video |
| **Camera controls** | Precise framing and movement (dolly, pan, zoom, crane) |
| **Character consistency** | Provide a reference image → character maintains appearance across scenes |
| **Style matching** | Provide a style reference → video matches the aesthetic |
| **Scene extension** | Extend clips into longer videos while maintaining visual & audio consistency |
| **First/last frame** | Provide start and end images → Veo creates the transition |
| **Ingredient images** | Feed reference images of objects/characters/scenes to guide generation |

---

## Access Points

| Platform | Use Case |
|---|---|
| **Gemini App** (gemini.google.com/veo) | Quick video creation, consumer use |
| **Google Flow** (labs.google/flow) | Creative filmmaking tool with full Veo controls |
| **Gemini API** | Programmatic video generation in your apps |
| **Agent Platform** | Production pipelines with Veo in Model Garden |

---

## Prompting Guide

### With Dialogue
```
A medium shot of a cartographer in a cluttered study, poring over an 
ancient map spread across a large table. Warm lamplight illuminates 
the scene.

Cartographer: "According to this old sea chart, the lost island 
isn't myth! We must prepare an expedition immediately!"
```

### With Sound Design
```
A close-up of diced onions hitting a scorching hot pan, instantly 
creating a dramatic sizzle. Audio: distinct sizzle, oil crackling.
```

### With Camera Direction
```
The camera slowly pushes forward into a breathtaking ice cave, jagged 
walls sculpted into patterns of blues and whites. The crunch of ice 
underfoot and the drip-drip of melting water create a serene soundscape. 
The camera emerges from the narrow opening into a vast sun-drenched 
valley revealing polar bears playfully sliding down an ice slope.
```

### With Character Consistency
```
1. Upload a reference image of your character
2. Prompt: "The character walks through a candy wonderland, 
   marveling at giant lollipops and chocolate rivers."
3. Veo maintains the character's appearance throughout
```

### With Style Matching
```
1. Upload a style reference image (e.g., origami art, oil painting, anime)
2. Prompt: "A cat walks along a neighborhood sidewalk"
3. Veo renders the entire video in the matched style
```

---

## Product Design Use Cases

1. **Product demo videos** — Generate cinematic product walkthroughs with narration
2. **Marketing content** — Create social media video assets at scale
3. **App previews** — Show your app in action with UI animations
4. **Concept storytelling** — Pitch a product vision with a short film
5. **Animated brand content** — Character-driven brand storytelling with consistent characters

---

## Technical Notes

- Veo 3.1 generates 8-second clips natively
- Use **scene extension** to chain clips into longer videos
- Audio is **synchronized** to visual actions (footsteps, doors, sizzles)
- Dialogue lip-sync is approximate but functional for most use cases
- For production audio post, export and refine in traditional DAWs

---

## Flow vs. API

```
Use Flow (labs.google/flow) when:
  ✓ You're a creative/filmmaker exploring ideas
  ✓ You want visual controls for camera, style, ingredients
  ✓ Iteration speed matters more than automation

Use the API when:
  ✓ You're generating videos at scale
  ✓ Video gen is part of an automated pipeline
  ✓ You need to embed video gen in your product
  ✓ You're building an agent that creates video content
```

---

## Workbook: Video Content Strategy

### EXERCISE: First Video Generation

Go to gemini.google.com/veo or labs.google/flow. Generate **3 test videos** for your product:

| Video | Prompt Used | Quality (1-5) | Audio Quality | Prompt Adherence (1-5) |
|---|---|---|---|---|
| Product demo | | | | |
| Brand story | | | | |
| Feature walkthrough | | | | |

### PLAN: Video Content Pipeline

```
Does my product need video content? ____

If yes:
  Types of video needed:
    1. ____________________ → Frequency: ___/month
    2. ____________________ → Frequency: ___/month
    3. ____________________ → Frequency: ___/month

  Does my video need dialogue? ____
  Does my video need sound design? ____
  Does my video need character consistency? ____

  Access point: Flow (creative) or API (automated)? __________
```

### EXERCISE: Audio-in-Video Test

Write a Veo prompt with **specific audio instructions**:

```
Prompt with audio: ____________________________________________
____________________________________________________________

Did the generated audio match your instructions? ____
What surprised you? ________________________________________
```

### ACTION ITEM

- [ ] Generate at least 1 video with native audio for your product concept
- [ ] Decide: Will your product use video generation? Document in `my-workbook/ch04-video-strategy.md`
