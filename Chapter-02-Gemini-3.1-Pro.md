# Chapter 2: Gemini 3.1 Pro

## The Workhorse

Gemini 3.1 Pro is Google's most capable general-purpose model as of April 2026. It's the model you reach for when the task requires **deep reasoning, complex instruction following, agentic behavior, or multimodal understanding**.

---

## Specs

| Attribute | Value |
|---|---|
| Input | Text, Image, Video, Audio, PDF |
| Output | Text, Image, Audio |
| Input context | 1 million tokens |
| Output context | 64K tokens |
| Knowledge cutoff | January 2025 |
| Tool use | Function calling, Structured output, Search, Code execution |
| Best for | Agentic workflows, Advanced coding, Long context, Multimodal reasoning |

---

## Benchmark Performance (Selected)

| Benchmark | Gemini 3.1 Pro (Thinking High) | Notes |
|---|---|---|
| Humanity's Last Exam | 44.4% (no tools) / 51.4% (with tools) | Academic reasoning |
| ARC-AGI-2 | 77.1% | Abstract reasoning puzzles |
| GPQA Diamond | 94.3% | Scientific knowledge |
| SWE-Bench Verified | 80.6% | Agentic coding |
| Terminal-Bench 2.0 | 68.5% | Agentic terminal coding |
| MCP Atlas | 69.2% | Multi-step MCP workflows |
| BrowseComp | 85.9% | Agentic search |
| MRCR v2 (8-needle, 128K) | 84.9% | Long context retrieval |
| MMMLU | 92.6% | Multilingual Q&A |

---

## When to Use Pro vs. Flash

```
Use Pro when:
  ✓ The task requires multi-step reasoning
  ✓ You need agentic tool use (function calling, code execution, search)
  ✓ You're processing long documents (>100K tokens)
  ✓ You need the highest quality code generation
  ✓ The output must follow complex, nested instructions

Use Flash when:
  ✓ Speed and cost matter more than peak quality
  ✓ The task is classification, extraction, or summarization
  ✓ You're running high-volume batch processing
  ✓ Context is under 100K tokens
  ✓ Simple single-turn interactions
```

---

## Access Patterns

### Via AI Studio (quickest start)
```
1. Go to aistudio.google.com
2. Select "gemini-3.1-pro-preview" as the model
3. Start chatting or coding
4. One-click deploy to Cloud Run when ready
```

### Via Gemini API (Python)
```python
from google import genai

client = genai.Client()

response = client.models.generate_content(
    model="gemini-3.1-pro-preview",
    contents="Explain the architecture of a multi-agent system",
)
print(response.text)
```

### Via Agent Platform (production)
```python
# Access via Agent Platform for enterprise features:
# - Grounding with your data
# - Agent Runtime for long-running workflows
# - Memory Bank for persistent context
# - Agent Gateway for secure access
# See Chapter 11 for full Agent Platform setup
```

---

## Pro Tips

1. **Thinking mode is your friend.** Gemini 3.1 Pro's "thinking" variants (low/medium/high) allow the model to reason internally before responding. Use "Thinking High" for complex tasks — the quality difference is dramatic.

2. **1M context changes everything.** You can feed entire codebases, full research papers, or hours of video/audio into a single call. Use this instead of chunking/RAG when accuracy matters.

3. **Agentic coding is the killer feature.** Pro excels at building tools, writing and executing code, browsing, and chaining actions. This is what makes it the backbone of AI Studio's vibe coding and Antigravity's agentic development.

4. **Combine with Search grounding.** When you need up-to-date information, use Gemini's built-in Search tool to ground responses in current web data rather than relying on the January 2025 knowledge cutoff.

5. **Structured output for pipelines.** Use `response_mime_type="application/json"` to get clean JSON outputs for downstream processing — no parsing hacks needed.

---

## Workbook: Pro vs. Flash Decision Framework

### EXERCISE: The Quality Test

Pick **3 real tasks** from your product. Run each with both Pro and Flash. Score the results:

| Task | Pro Quality (1-5) | Flash Quality (1-5) | Quality Gap | Flash Acceptable? |
|---|---|---|---|---|
| Task 1: ______________ | | | | Y / N |
| Task 2: ______________ | | | | Y / N |
| Task 3: ______________ | | | | Y / N |

**Rule of thumb:** If Flash scores ≥4 on a task, use Flash. Only escalate to Pro when quality gaps are material.

### PLAN: Your Pro/Flash Routing Strategy

```
Tasks that MUST use Pro (quality-critical):
  1. ___________________________________
  2. ___________________________________
  3. ___________________________________

Tasks that CAN use Flash (good-enough quality):
  1. ___________________________________
  2. ___________________________________
  3. ___________________________________

Estimated Flash % of total traffic: _______%
Estimated cost savings vs. all-Pro: $_______/month
```

### EXERCISE: Thinking Mode Exploration

Run the same complex prompt with Thinking Low, Medium, and High:

```
Prompt: ____________________________________________

Thinking Low:  Quality ___  Latency ___  Tokens used ___
Thinking Med:  Quality ___  Latency ___  Tokens used ___
Thinking High: Quality ___  Latency ___  Tokens used ___

My choice for production: ____________ because ____________
```

### ACTION ITEM

- [ ] Document your Pro/Flash routing decisions in `my-workbook/ch02-pro-flash-routing.md`
- [ ] Test at least one task with structured JSON output enabled
