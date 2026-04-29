# Chapter 3: Imagen 4 & Nano Banana

## Visual Generation

Google offers two distinct image generation paths. Choosing the right one depends on whether images are **part of a conversational flow** or **standalone production assets**.

---

## The Two Paths

| | **Nano Banana (Gemini 3.1 Flash Image)** | **Imagen 4** |
|---|---|---|
| **What it is** | Image generation built natively into Gemini | Dedicated text-to-image model |
| **Best for** | Images inline in chat/app flows, iterative editing | Highest fidelity standalone images |
| **Resolution** | Standard | Up to 2K |
| **Speed** | Fast | Ultra-fast mode available (10x faster than previous) |
| **Typography** | Good | Excellent — longer text strings, new layouts |
| **Art styles** | General | Wide range — photorealism to abstract to illustration |
| **Access** | AI Studio, Agent Platform | Agent Platform, Gemini App, Whisk |

---

## Nano Banana — When to Use

Nano Banana (internally named "Gemini 3.1 Flash Image" / "gemini-3-pro-image-preview") is the right choice when:

- You're building a **conversational app** where image generation is one capability among many
- You need to **edit images** within a dialogue (e.g., "make the background blue")
- The image is **part of a multimodal workflow** (understand an image → reason about it → generate a new one)
- You want **one API call** to handle text reasoning + image generation

```python
# Example: Generate an image within a Gemini conversation
from google import genai

client = genai.Client()

response = client.models.generate_content(
    model="gemini-3-pro-image-preview",
    contents="Design a minimalist logo for a coffee brand called 'Arabica Labs' — earth tones, clean geometry",
)
# Response includes both text reasoning and generated image
```

---

## Imagen 4 — When to Use

Imagen 4 is the right choice when:

- You need **maximum resolution** (up to 2K)
- You're generating **product mockups, packaging, or print assets**
- **Typography and spelling** in the image must be precise
- You need **specific art styles** rendered accurately
- You're generating **large batches** of images (ultra-fast mode)

### Key Capabilities

1. **Photorealism** — Landscapes, people, animals, food with true-to-life detail
2. **Fine Details** — Macro/close-up textures, gradients, colors that look touchable
3. **Diverse Art Styles** — Photorealism, impressionism, abstract, illustration, comics, pixel art
4. **Typography & Spelling** — Comics, packaging, collectibles, stamps, labels with improved text rendering
5. **Ultra-Fast Mode** — 10x faster than previous Imagen for rapid ideation

### Access via Agent Platform

```python
# Via the Vertex AI / Agent Platform Imagen API
from vertexai.preview.vision_models import ImageGenerationModel

model = ImageGenerationModel.from_pretrained("imagen-4.0-generate-001")

images = model.generate_images(
    prompt="Product packaging for artisan hot sauce, minimalist design, 
            red and black color scheme, label reads 'INFERNO' in bold serif",
    number_of_images=4,
    language="en",
)

for i, image in enumerate(images):
    image.save(f"hot-sauce-packaging-{i}.png")
```

### Access via Whisk (Visual Exploration)

**Google Whisk** (labs.google/fx/tools/whisk) is a visual remixing tool powered by Imagen. Use it for:
- Exploring design directions without writing prompts
- Remixing existing images into new concepts
- Rapid visual brainstorming sessions

---

## Prompting Guide for Imagen 4

### For Photorealistic Product Shots
```
A product photograph of a matte black wireless headphone standing on a 
dark grey concrete surface. Dramatic side lighting creates a sharp shadow. 
The headband has a subtle leather texture. Shallow depth of field. 
Shot on medium format digital. Commercial product photography style.
```

### For Packaging & Typography
```
A craft beer can label design for "THUNDERHEAD BREWING CO." featuring 
a stylized cumulonimbus cloud in electric blue and silver. Bold vintage 
serif typography. Navy blue background. Gold foil accent border.
```

### For UI/UX Mockups
```
A clean mobile app mockup displayed on an iPhone 17 Pro. The app shows 
a fitness dashboard with a circular progress ring, heart rate chart, 
and workout summary cards. Dark mode UI. Minimalist design system.
```

---

## Choosing Between the Two

```
Is the image part of a multi-turn conversation or workflow?
  YES → Nano Banana
  NO ↓

Do you need >1080p resolution or precise typography?
  YES → Imagen 4
  NO ↓

Do you need the absolute highest visual fidelity?
  YES → Imagen 4
  NO ↓

Default → Nano Banana (simpler API, integrated with Gemini reasoning)
```

---

## Workbook: Visual Asset Planning

### EXERCISE: Generate Your Product's Visual Language

Generate **5 key visual assets** for your product using both Nano Banana and Imagen 4. Compare quality:

| Asset | Nano Banana Quality | Imagen 4 Quality | Winner | Notes |
|---|---|---|---|---|
| Logo concept | | | | |
| Product mockup | | | | |
| UI screenshot | | | | |
| Social media image | | | | |
| Packaging/label | | | | |

### PLAN: Visual Asset Inventory

```
Product name: _______________________________
Brand style (describe in 3 words): __ __ __
Color palette: _________________

Images my product needs:
  1. ____________________ → Model: ____________ → Volume: ___/month
  2. ____________________ → Model: ____________ → Volume: ___/month
  3. ____________________ → Model: ____________ → Volume: ___/month
  4. ____________________ → Model: ____________ → Volume: ___/month

Do any images need precise text/typography? ____
  → If yes, these MUST use Imagen 4
```

### EXERCISE: Prompt Engineering for Your Brand

Write and refine an Imagen prompt that captures your brand's visual style:

```
Attempt 1: ____________________________________________
Result: ______________ (describe what you got)

Attempt 2 (refined): ____________________________________________
Result: ______________

Attempt 3 (final): ____________________________________________
Result: ______________

SAVE THIS PROMPT — it becomes your brand's image generation template.
```

### ACTION ITEM

- [ ] Save your brand image prompt template in `my-workbook/ch03-brand-visuals.md`
- [ ] Generate at least 1 product image with each model (Nano Banana + Imagen 4)
