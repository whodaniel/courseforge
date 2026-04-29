# Appendix D: Glossary

## Key Terms in the Google AI Ecosystem

---

### A

**ADK (Agent Development Kit)** — Google's code-first framework for building production AI agents. Uses graph-based orchestration for multi-agent systems.

**Agent** — An AI system that uses a model as its brain, plus tools, memory, and orchestration to accomplish tasks autonomously. Unlike a model (which responds to prompts), an agent can plan, reason, use tools, and maintain state.

**Agent Garden** — A collection of pre-built agent templates in Agent Platform for common use cases (invoice processing, financial analysis, etc.).

**Agent Gateway** — The unified control point for all agent connectivity, providing security, routing, and Model Armor protection.

**Agent Identity** — A unique cryptographic ID assigned to every agent, creating an auditable trail for all actions.

**Agent Observability** — Real-time visibility into agent reasoning loops, tool calls, and decision points.

**Agent Optimizer** — Automatically clusters production failures and suggests system instruction refinements.

**Agent Registry** — A central directory of all agents, tools, and skills in an enterprise.

**Agent Runtime** — The execution engine that runs agents in production with sub-second cold starts and multi-day workflow support.

**Agent Sandbox** — A hardened, isolated environment for agents to execute code safely.

**Agent Simulation** — Pre-launch testing against synthetic human-like interactions.

**Agent Studio** — A low-code visual builder in Agent Platform for rapid agent prototyping.

**AI Studio** — Google's developer tool for building with Gemini models. Supports vibe coding and one-click Cloud Run deployment.

**AlloyDB** — Google's PostgreSQL-compatible database with built-in AI capabilities including vector search.

**Antigravity** — Google's new agentic IDE, designed for agent-first software development.

---

### B

**BigQuery AI** — ML and AI capabilities built directly into BigQuery, including SQL-native model training, AI functions, and vector search.

---

### C

**Chirp** — Google's speech-to-text model, supporting 125 languages.

**Cloud Run** — Serverless container platform with on-demand GPU access. Primary deployment target for AI Studio apps.

**CX Agent Studio** — Low-code builder for conversational AI experiences with both intent-based and generative capabilities.

---

### D

**Document AI** — Platform for extracting structured data from unstructured documents (PDFs, images, forms).

---

### E

**Embedding** — A numerical vector representation of text, images, or other data that captures semantic meaning for similarity search.

---

### F

**Flash** — Gemini 3.1 Flash. The fast, cost-efficient variant of Gemini, recommended as the default for most production tasks.

---

### G

**Gemma 4** — Google's most advanced open-weight model, available in 2B, 9B, and 27B variants for self-hosting.

**GKE (Google Kubernetes Engine)** — Managed Kubernetes platform supporting up to 15,000 nodes with diverse GPU/TPU accelerators.

**Grounding** — Connecting an AI model's responses to specific data sources (your documents, website, database) to ensure factual accuracy.

---

### I

**Imagen 4** — Google's latest text-to-image model with up to 2K resolution, improved typography, and ultra-fast mode.

---

### L

**Long-running agent** — An agent that maintains state and operates autonomously for up to 7 days on Agent Runtime.

**Lyria 3** — Google's music and audio generation model.

---

### M

**Memory Bank** — Persistent, long-term memory storage for agents, enabling personalized interactions across sessions.

**Memory Profile** — A per-user memory store with high-accuracy, low-latency recall.

**MCP (Model Context Protocol)** — The standard protocol for connecting AI agents to external tools and data sources.

**Model Armor** — Google's defense system against prompt injection, data leakage, and other adversarial attacks at the gateway level.

**Model Garden** — Agent Platform's model marketplace with 200+ models from Google, Anthropic, Meta, and open-source.

---

### N

**Nano Banana** — The internal/code name for Gemini 3.1 Flash Image, which provides native image generation within Gemini.

---

### P

**Pro** — Gemini 3.1 Pro. Google's most capable general-purpose model for complex reasoning and agentic tasks.

---

### R

**ReAct** — Reason and Act loop. The execution paradigm used by Gemini CLI and agent systems: Reason about the task → Act by using tools → Observe the result → Repeat.

---

### S

**ScaNN** — Google's vector similarity search algorithm, the same one used by Google Search. Available in BigQuery, AlloyDB, and Spanner.

**Sessions** — Conversation history tracking with custom IDs for CRM mapping.

---

### T

**TPU (Tensor Processing Unit)** — Google's custom AI accelerator, co-designed with Gemini models for optimal price-performance.

---

### V

**Veo 3.1** — Google's video generation model with native audio (dialogue, SFX, ambient sound).

**Vector Search** — Similarity search using embedding vectors, powered by ScaNN index.

**Vibe Coding** — Building applications by describing them in natural language to an AI that generates the full codebase. The primary workflow in AI Studio.

---

### W

**Whisk** — Google's visual remixing tool powered by Imagen, for exploring design directions without writing prompts.

**Workspace (ADK)** — A hardened, sandboxed environment for agents to run bash commands and manage files safely.
