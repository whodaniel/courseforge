# Agent Architecture

## Multi-Agent System for courseforge

---

## Agent Graph

```
                         ┌──────────────────┐
                         │   Course Agent    │
                         │   (Router)        │
                         │   Model: Flash    │
                         │   Role: Classify  │
                         │   & delegate      │
                         └────────┬─────────┘
                                  │
      ┌──────────┬──────────┬─────┴──────┬───────────┬──────────┐
      │          │          │            │           │          │
┌─────▼────┐┌───▼────┐┌───▼─────┐┌─────▼────┐┌────▼───┐┌───▼────┐
│ Content  ││Exercise││ Tutor   ││Assessment││ Visual ││ Course │
│ Agent    ││ Agent  ││ Agent   ││ Agent    ││ Agent  ││ Builder│
│          ││        ││         ││          ││        ││ Agent  │
│ Model:   ││Model:  ││Model:   ││Model:    ││Model:  ││Model:  │
│ Pro      ││Pro     ││Flash    ││Pro       ││Imagen/ ││Pro     │
│          ││        ││         ││          ││Nano    ││        │
│ Role:    ││Role:   ││Role:    ││Role:     ││Role:   ││Role:   │
│ Generate ││Generate││Answer   ││Evaluate  ││Create  ││Compose │
│ chapter  ││& eval  ││learner ││submissions││diagrams││outlines│
│ content  ││exercises││questions││& give    ││& images││& plans │
│          ││        ││         ││feedback  ││        ││        │
│ Tools:   ││Tools:  ││Tools:   ││Tools:    ││Tools:  ││Tools:  │
│ Search,  ││Code    ││Search,  ││Rubric    ││Imagen  ││Search, │
│ Code exec││exec    ││Memory   ││engine    ││API     ││BQ      │
└──────────┘└────────┘└─────────┘└──────────┘└────────┘└────────┘
```

---

## Agent Specifications

### Course Agent (Router)
- **Model:** Gemini 3.1 Flash (fast classification)
- **Instruction:** Classify the user's request and delegate to the appropriate specialist
- **Routing logic:**
  - Content generation / editing → Content Agent
  - Exercise creation / evaluation → Exercise Agent
  - Learner question → Tutor Agent
  - Submission evaluation → Assessment Agent
  - Visual asset creation → Visual Agent
  - Course outline / planning → Course Builder Agent

### Content Agent
- **Model:** Gemini 3.1 Pro (high-quality generation)
- **Instruction:** Generate comprehensive chapter content for the given topic, depth, and audience
- **Tools:** Search (grounding), Code execution
- **Memory:** Access to course context and previous chapters
- **Output:** Markdown chapter with tables, code examples, decision frameworks

### Exercise Agent
- **Model:** Gemini 3.1 Pro (nuanced exercise design)
- **Instruction:** Generate hands-on exercises that test the learning objective. Include evaluation rubrics.
- **Tools:** Code execution (to validate code exercises)
- **Output:** Exercise definition + rubric + sample solution

### Tutor Agent
- **Model:** Gemini 3.1 Flash (fast, conversational)
- **Instruction:** Help learners understand concepts. Answer questions clearly. Suggest exercises for practice.
- **Tools:** Search, Memory Bank (learner context)
- **Memory Bank:** Enabled (remembers learner's progress and questions)

### Assessment Agent
- **Model:** Gemini 3.1 Pro (careful evaluation)
- **Instruction:** Evaluate learner submissions against rubrics. Provide specific, actionable feedback.
- **Tools:** Rubric engine, code execution
- **Output:** Score per dimension + written feedback + improvement suggestions

### Visual Agent
- **Model:** Imagen 4 / Nano Banana
- **Instruction:** Generate diagrams, illustrations, and visual aids for course content
- **Output:** Images (diagrams, concept illustrations, architecture drawings)

### Course Builder Agent
- **Model:** Gemini 3.1 Pro (complex planning)
- **Instruction:** Analyze a domain description and produce a complete course outline with parts, chapters, learning objectives, and prerequisite maps.
- **Tools:** Search (domain research), BigQuery (analytics on existing courses)
- **Output:** Course manifest (JSON) + part/chapter outlines

---

## Long-Running Workflows

### Course Generation (Multi-Day)
```
Day 1: Domain analysis → Course outline
Day 2-3: Chapter generation (batch)
Day 4: Exercise generation
Day 5: Review, refinement, publication
```

This runs as a **multi-day Agent Runtime workflow** with Memory Bank maintaining course context.

### Personalized Learning Path (Real-Time)
```
Learner enrolls → Pre-assessment → Adaptive sequence generated
→ Per-chapter: content delivery → exercise → evaluation → next chapter
→ Capstone → Certification
```

This runs as a **session-based workflow** with Memory Bank for learner persistence.
