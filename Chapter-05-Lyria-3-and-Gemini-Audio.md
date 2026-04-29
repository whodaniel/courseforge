# Chapter 5: Lyria 3 & Gemini Audio

## Sound & Speech

Google's audio capabilities split into two domains: **creative audio/music generation** (Lyria 3) and **speech understanding/synthesis** (Gemini Audio). Both are accessible through Agent Platform's Model Garden.

---

## Lyria 3 — Music & Sound Design

| Attribute | Detail |
|---|---|
| Input | Text prompt |
| Output | High-fidelity audio (music, soundscapes) |
| Best for | Music composition, sound design, ambient audio, jingles |
| Access | Agent Platform Model Garden |

### Use Cases
- **Product soundtracks** — Generate background music for product videos
- **Brand audio identity** — Create sonic logos and brand music
- **Game/app audio** — Ambient soundscapes and interactive audio
- **Podcast intros/outros** — Custom theme music
- **Sound design** — SFX and audio textures for multimedia

### Example
```python
# Via Agent Platform (conceptual)
from vertexai.preview import LyriaModel

model = LyriaModel.from_pretrained("lyria-3.0")

audio = model.generate_audio(
    prompt="Upbeat lo-fi hip hop with warm vinyl crackle, 
            mellow electric piano, and soft drums. 
            90 BPM. Morning coffee vibes.",
    duration_seconds=30,
)

audio.save("brand-background-music.wav")
```

---

## Gemini Audio — Speech Understanding & Synthesis

| Attribute | Detail |
|---|---|
| Input | Text, Audio |
| Output | Text, Audio |
| Best for | Speech-to-text, text-to-speech, audio understanding, voice control |
| Access | AI Studio, Agent Platform |

### Capabilities

1. **Speech Understanding** — Transcribe and reason about audio content (meetings, lectures, podcasts)
2. **Audio Generation** — Text-to-speech with natural intonation
3. **Voice Control** — Build voice-driven interfaces for your products
4. **Multimodal Audio** — Understand audio in context with text and images

### Complementary APIs

For specialized speech tasks, Google Cloud also offers:

| API | Best For |
|---|---|
| **Speech-to-Text** | Production transcription, 125 languages, real-time |
| **Text-to-Speech** | 220+ voices, 40+ languages, custom voice creation |
| **Translation AI** | Real-time translation, glossary support |

---

## Combining Audio Models

The real power comes from composition:

```
Product Video Pipeline:
1. Veo 3.1 → Generate video with native ambient audio
2. Lyria 3 → Generate background music track
3. Gemini Audio → Generate voiceover narration
4. Mix in post-production or via automated pipeline

Voice-First Product Pipeline:
1. Speech-to-Text → Capture user voice input
2. Gemini 3.1 Pro → Reason about the intent
3. Text-to-Speech → Respond with natural voice
4. Lyria 3 → Add ambient audio to the experience
```

---

## Key Considerations

- **Licensing:** Check current terms for commercial use of Lyria-generated music. Music licensing has specific considerations around copyright and distribution.
- **Latency:** Real-time speech pipelines need <200ms response. Use Speech-to-Text streaming + Gemini Flash for fastest path.
- **Quality:** Lyria 3 produces high-fidelity output suitable for most commercial contexts. For broadcast/mastering quality, post-process in a DAW.
- **Veo + Audio:** Veo 3.1's native audio covers most video audio needs. Use Lyria and Gemini Audio as supplements, not replacements, for video content.

---

## Workbook: Audio Strategy for Your Product

### DECISION: Does Your Product Need Custom Audio?

```
Does your product have:                        Y / N
  Voice interactions (speech in/out)?           ___
  Background music/ambient sound?               ___
  Sound effects or UI sounds?                   ___
  Podcast or audio content?                     ___
  Accessibility needs (screen reader, TTS)?     ___

If all NO → Skip audio for now. Revisit when needed.
If any YES → Continue below.
```

### PLAN: Audio Model Selection

```
My product needs:

Speech understanding (STT):     → Use: _________________
Text-to-speech (TTS):           → Use: _________________
Music/background audio:         → Use: _________________
Sound effects:                  → Use: _________________
Video with native audio:        → Use: _________________
```

### EXERCISE: Test Speech Understanding

Upload a short audio file (meeting recording, voice memo) to AI Studio with Gemini Audio. Ask it to summarize the content. Evaluate:

```
Audio length: ____ minutes
Summary accuracy (1-5): ____
Key points captured? ____
Missed anything important? ________________________
```

### ACTION ITEM

- [ ] If your product needs voice: test Gemini Audio in AI Studio with a sample interaction
- [ ] Document audio decisions in `my-workbook/ch05-audio-strategy.md`
