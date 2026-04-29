# Appendix A: Quick Reference Card — Model Comparison Matrix

## At a Glance

| Model | Type | Context In | Context Out | Strengths | Cost Tier |
|---|---|---|---|---|---|
| **Gemini 3.1 Pro** | Multimodal LLM | 1M | 64K | Complex reasoning, agentic coding, long context | $$$$$ |
| **Gemini 3.1 Flash** | Multimodal LLM | 1M | 64K | Fast, cost-efficient, high-volume | $$ |
| **Nano Banana** | Multimodal (with image gen) | Standard | Standard | Inline image gen/editing, conversational | $$$ |
| **Imagen 4** | Text→Image | N/A | 2K res | Highest fidelity, typography, packaging | $$-$$$$ |
| **Veo 3.1** | Text/Image→Video+Audio | N/A | 8s clips | Native audio, camera controls, character consistency | $$$$ |
| **Lyria 3** | Text→Audio | N/A | Variable | Music, sound design | $$$ |
| **Gemini Audio** | Audio+Text↔Audio+Text | Standard | Standard | Speech understanding, TTS | $$ |
| **Gemma 4 2B** | Open LLM | 8K | 4K | On-device, mobile, edge | Free (self-hosted) |
| **Gemma 4 9B** | Open LLM | 8K | 4K | On-device quality tasks | Free (self-hosted) |
| **Gemma 4 27B** | Open LLM | 128K | 8K | Server-side open model, fine-tuning base | Free (self-hosted) |
| **Claude Opus** | Text LLM | 200K | 16K | Complex reasoning, long documents | $$$$$ |
| **Claude Sonnet** | Text LLM | 200K | 16K | Balanced quality and speed | $$$ |
| **Claude Haiku** | Text LLM | 200K | 8K | Fast, lightweight | $ |

---

## Modality Support

| Model | Text In | Image In | Video In | Audio In | Text Out | Image Out | Audio Out |
|---|---|---|---|---|---|---|---|
| Gemini 3.1 Pro | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Gemini 3.1 Flash | ✓ | ✓ | ✓ | ✓ | ✓ | — | — |
| Nano Banana | ✓ | ✓ | — | — | ✓ | ✓ | — |
| Imagen 4 | ✓ | ✓ | — | — | — | ✓ | — |
| Veo 3.1 | ✓ | ✓ | ✓ | — | — | ✓ | ✓ |
| Lyria 3 | ✓ | — | — | — | — | — | ✓ |
| Gemini Audio | ✓ | — | — | ✓ | ✓ | — | ✓ |

---

## Benchmark Quick Reference (Gemini 3.1 Pro)

| Benchmark | Score | Domain |
|---|---|---|
| Humanity's Last Exam | 44.4% (51.4% w/tools) | Academic reasoning |
| ARC-AGI-2 | 77.1% | Abstract reasoning |
| GPQA Diamond | 94.3% | Scientific knowledge |
| SWE-Bench Verified | 80.6% | Agentic coding |
| Terminal-Bench 2.0 | 68.5% | Agentic terminal coding |
| MCP Atlas | 69.2% | Multi-step MCP workflows |
| BrowseComp | 85.9% | Agentic search |
| MMMLU | 92.6% | Multilingual Q&A |
| MRCR v2 (128K) | 84.9% | Long context |
