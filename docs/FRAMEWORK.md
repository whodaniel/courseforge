# AI-Powered Course Creation Platform

## Structural Framework & Application Blueprint

**Derived from:** Google AI Ecosystem CookBook (Workbook Edition)
**Date:** April 28, 2026

---

## 1. Core Concept

The CookBook's structure — chapters → exercises → plans → checklists → action items → recipes — is a **course generation pattern**. Every chapter is a lesson. Every workbook section is an activity. The 8-part structure is a curriculum. The end-to-end recipes are capstone projects.

This platform automates the transformation of any knowledge domain into an interactive, AI-powered course using that same pattern.

---

## 2. Template Compartments (Structural Units)

### The Atomic Hierarchy

```
COURSE
├── PART (Major division — e.g., "Foundations")
│   ├── CHAPTER (Single-topic lesson — e.g., "Gemini 3.1 Pro")
│   │   ├── CONTENT (Reference material — the "lecture")
│   │   ├── EXERCISE (Hands-on skill builder)
│   │   ├── PLAN (Structured decision/strategy template)
│   │   ├── DECISION (Forced-choice architecture worksheet)
│   │   ├── CHECKLIST (Verification/audit list)
│   │   └── ACTION_ITEM (Concrete next step with output)
│   └── CHAPTER...
├── PART...
└── RECIPE (Capstone — multi-chapter integration project)
    ├── OBJECTIVE
    ├── PREREQUISITES
    ├── STEP-BY-STEP
    ├── DELIVERABLE
    └── REVIEW_CRITERIA
```

### Compartment Definitions

| Compartment | Purpose | AI Generation Mode | Output Type |
|---|---|---|---|
| **COURSE** | Top-level container; defines scope, audience, outcomes | Synthesize from domain description | Course manifest |
| **PART** | Thematic grouping; represents a learning phase | Cluster related chapters | Part overview |
| **CHAPTER** | Single-concept lesson with embedded activities | Generate from topic + depth | Chapter document |
| **CONTENT** | The reference/lecture material | Research + structure + write | Prose, tables, diagrams, code |
| **EXERCISE** | Skill-building activity | Generate from chapter topic + learning objective | Interactive task with scoring rubric |
| **PLAN** | Decision-capture template | Generate structured fill-in template | Structured document with blanks |
| **DECISION** | Forced-choice architecture worksheet | Generate choice matrix from topic | Decision record |
| **CHECKLIST** | Verification list | Generate from best practices | Audit checklist |
| **ACTION_ITEM** | Concrete next step | Generate from chapter content | Task with output definition |
| **RECIPE** | Multi-chapter integration capstone | Compose from prerequisite chapters | Step-by-step project guide |

---

## 3. Components (Functional Modules)

### 3.1 Course Engine

| Component | What It Does |
|---|---|
| **Domain Analyzer** | Takes a domain description → produces course outline (parts, chapters, learning objectives) |
| **Chapter Generator** | Takes a chapter topic + depth → produces full chapter with content + workbook |
| **Exercise Generator** | Takes a learning objective → produces hands-on exercise with evaluation criteria |
| **Plan Template Generator** | Takes a decision area → produces structured fill-in template |
| **Checklist Generator** | Takes a best-practice domain → produces verification checklist |
| **Recipe Composer** | Takes prerequisite chapters → produces capstone integration project |
| **Assessment Generator** | Takes chapter content → produces quizzes, rubrics, and evaluation criteria |

### 3.2 Personalization Engine

| Component | What It Does |
|---|---|
| **Learner Profile** | Tracks skill level, pace, preferences, completed work |
| **Adaptive Sequencer** | Reorders/skips chapters based on learner's existing knowledge |
| **Difficulty Adjuster** | Tunes exercise difficulty to learner's demonstrated level |
| **Gap Analyzer** | Identifies knowledge gaps from exercise performance |
| **Memory Bank Integration** | Persistent context across sessions using Agent Platform Memory Bank |

### 3.3 Output Engine

| Component | What It Does |
|---|---|
| **Document Builder** | Assembles chapters into downloadable/exportable course documents |
| **Progress Tracker** | Tracks completion of exercises, plans, checklists, action items |
| **Portfolio Builder** | Collects learner's completed workbook outputs into a project portfolio |
| **Certificate Generator** | Issues completion credentials based on demonstrated competency |

### 3.4 AI Orchestration

| Component | What It Does |
|---|---|
| **Course Agent** | Main agent — routes to specialist sub-agents |
| **Content Agent** | Generates chapter content (Gemini 3.1 Pro) |
| **Exercise Agent** | Generates and evaluates exercises (Gemini 3.1 Pro) |
| **Tutor Agent** | Answers questions, provides explanations (Gemini 3.1 Flash for speed) |
| **Assessment Agent** | Evaluates learner submissions and provides feedback (Pro) |
| **Visual Agent** | Generates diagrams, illustrations (Imagen 4 / Nano Banana) |
| **Demo Agent** | Generates video walkthroughs (Veo 3.1) |

---

## 4. Mechanics (Interaction Patterns)

### 4.1 Course Creation Flow (Author Mode)

```
Author inputs:
  1. Domain description (free text or structured)
  2. Target audience
  3. Depth level (overview / practitioner / expert)
  4. Course type (see Section 5)

     ↓ Domain Analyzer

Course outline produced:
  - Parts, chapters, learning objectives
  - Estimated duration
  - Prerequisite map

     ↓ Author reviews & edits outline

     ↓ Chapter Generator (batch or per-chapter)

Full course generated with:
  - Content per chapter
  - Exercises per chapter
  - Plan templates per chapter
  - Checklists per chapter
  - Action items per chapter
  - Capstone recipes per part

     ↓ Author reviews & edits

     ↓ Published
```

### 4.2 Learning Flow (Learner Mode)

```
Learner enrolls:
  1. Profile created (skill level, goals)
  2. Adaptive assessment (optional pre-test)

     ↓ Adaptive Sequencer

Personalized learning path:
  - Chapters ordered for this learner
  - Difficulty tuned to level
  - Exercises calibrated

     ↓ Per-Chapter Loop

For each chapter:
  1. Read content (or listen via TTS)
  2. Complete exercises (AI-evaluated)
  3. Fill in plan templates (saved to portfolio)
  4. Complete checklists (tracked)
  5. Execute action items (outputs saved)
  6. Optional: ask Tutor Agent questions

     ↓ Completion

Capstone recipe project
  - Integrates all chapter learnings
  - Produces a real deliverable
  - Evaluated by Assessment Agent

     ↓ Certification
```

### 4.3 AI Evaluation Mechanics

```
Exercise submission → Assessment Agent
  ↓
Evaluation dimensions:
  - Accuracy (was the answer correct?)
  - Completeness (did they address all parts?)
  - Depth (did they go beyond surface level?)
  - Application (did they apply it to their real project?)
  ↓
Feedback generated:
  - Score per dimension
  - Written feedback with improvement suggestions
  - Optional: re-attempt with hints
```

---

## 5. Course Layers & Taxonomy

### Layer 1: Format Layers

| Format | Description | Duration | Depth | Example |
|---|---|---|---|---|
| **Crash Course** | Single-session sprint. 1-2 hours. One recipe, compressed content. | 1-2 hrs | Surface | "Gemini API in 90 Minutes" |
| **Primer** | One pass through content. Exercises optional. No capstone. | 4-8 hrs | Overview | "Google AI Ecosystem Primer" |
| **Practitioner Course** | Full content + exercises + plans. Partial workbook completion. | 20-40 hrs | Working knowledge | "Building AI Agents with ADK" |
| **Mastery Course** | Full content + all workbook + capstone project. Portfolio-quality outputs. | 40-80 hrs | Expert | "AI Product Design: Idea to Launch" |
| **Certification Program** | Mastery + proctored assessment + portfolio defense. Formal credential. | 80-120 hrs | Professional | "Google AI Product Architect Certification" |

### Layer 2: Audience Layers

| Audience | Content Tone | Exercise Style | Plan Depth |
|---|---|---|---|
| **Explorer** (curious beginner) | Conversational, analogies | Guided, step-by-step | Simple, few blanks |
| **Builder** (developer/maker) | Technical, code-heavy | Code exercises, API calls | Architecture decisions |
| **Strategist** (product/leadership) | Business-focused, ROI-oriented | Decision frameworks, cost analysis | Strategic plans, org designs |
| **Operator** (DevOps/admin) | Infrastructure, security | Configuration exercises, checklists | Deployment plans, runbooks |

### Layer 3: Domain Layers (Spin-Off Groups)

Each domain becomes its own course (or course series) using the same structural framework:

| Domain Group | Example Courses |
|---|---|
| **AI/ML Engineering** | Gemini API Mastery, Agent Development, Model Fine-Tuning, MLOps for AI |
| **Product Design** | AI Product Design, UX for AI, AI-First Product Strategy |
| **Data & Analytics** | BigQuery AI, Vector Search, Data Pipelines for AI |
| **Security & Governance** | AI Security, Agent Governance, Compliance for AI Systems |
| **Customer Experience** | Conversational AI Design, CX Agent Building, AI-Powered Commerce |
| **Infrastructure** | AI on Cloud Run, GKE for AI, GPU/TPU Cost Optimization |
| **Industry Verticals** | AI for Healthcare, AI for Finance, AI for Retail, AI for Education |
| **Creative/Media** | AI Image Generation, AI Video Production, AI Music & Sound |
| **Developer Tooling** | Antigravity Mastery, Gemini CLI Workflows, Code Assist for Teams |
| **Business Strategy** | AI Go-to-Market, AI Cost Management, AI Team Building |

### Layer 4: Modal Layers

| Mode | Delivery | Interaction | Best For |
|---|---|---|---|
| **Self-Paced** | Documents + AI tutor chat | Asynchronous, solo | Individual learners |
| **Cohort** | Scheduled groups + AI facilitator | Synchronous sessions + async work | Teams, bootcamps |
| **Workshop** | Live, instructor + AI co-facilitator | Real-time, intensive | Corporate training |
| **Just-in-Time** | AI generates micro-lessons on demand | Query-based, ad-hoc | On-the-job learning |
| **Mentored** | 1:1 AI mentor + human check-ins | Deep guidance, long-term | Career development |

### Layer 5: Spin-Off Work Types

| Work Type | What Gets Produced | Assessment Method |
|---|---|---|
| **Workbook** | Filled-in plans, decisions, checklists | Completeness + quality scoring |
| **Portfolio** | Collection of project deliverables | Portfolio review (AI + optional human) |
| **Lab** | Code + configuration artifacts | Automated test + AI evaluation |
| **Case Study** | Analysis document with recommendations | Rubric-based scoring |
| **Prototype** | Working software/hardware artifact | Demo + code review |
| **Research Brief** | Investigative document with citations | Accuracy + depth + originality |
| **Architecture Doc** | System design with diagrams | Feasibility + completeness |
| **Cost Model** | Budget spreadsheet with justification | Accuracy + optimization |
| **Runbook** | Operational procedures | Completeness + actionability |
| **Certification Exam** | Timed assessment | Scoring threshold |

---

## 6. Application Architecture

### Agent Graph

```
                    ┌───────────────┐
                    │  Course Agent  │ (Router — Flash)
                    │  Routes to     │
                    │  specialists   │
                    └───────┬───────┘
                            │
        ┌───────┬───────┬───┴────┬──────────┐
        │       │       │        │          │
   ┌────▼──┐┌──▼───┐┌──▼───┐┌──▼────┐┌───▼───┐
   │Content││Exer- ││Tutor ││Assess-││Visual │
   │Agent  ││cise  ││Agent ││ment   ││Agent  │
   │(Pro)  ││Agent ││(Flash││Agent  ││(Imagen│
   │       ││(Pro) ││)     ││(Pro)  ││/Nano) │
   └───────┘└──────┘└──────┘└───────┘└───────┘
```

### Tech Stack

| Layer | Technology | Purpose |
|---|---|---|
| **AI Models** | Gemini 3.1 Pro/Flash, Imagen 4, Veo 3.1 | Content generation, evaluation, visuals |
| **Agent Framework** | ADK on Agent Platform | Multi-agent orchestration |
| **Memory** | Memory Bank | Persistent learner context |
| **Data** | BigQuery + AlloyDB | Course data, learner analytics, vector search |
| **Search** | Agent Search | Course content discovery |
| **Runtime** | Agent Runtime | Long-running course generation workflows |
| **Frontend** | Next.js + Tailwind | Course player UI |
| **Backend** | Cloud Run | API layer |
| **Auth** | Firebase Auth | Learner authentication |
| **Storage** | Cloud Storage | Course assets, learner portfolios |
| **CI/CD** | Cloud Build + Cloud Deploy | Deployment pipeline |

### Data Model

```
Course
  ├── id, title, description, domain, format, depth
  ├── parts[] → Part
  │   ├── id, title, description
  │   └── chapters[] → Chapter
  │       ├── id, title, content (markdown)
  │       ├── exercises[] → Exercise
  │       │   ├── id, prompt, evaluation_rubric, difficulty
  │       │   └── submissions[] → Submission
  │       ├── plans[] → PlanTemplate
  │       │   └── id, template_fields[], filled_versions[]
  │       ├── decisions[] → DecisionWorksheet
  │       ├── checklists[] → Checklist
  │       └── action_items[] → ActionItem
  ├── recipes[] → Recipe
  │   ├── id, objective, prerequisites[], steps[]
  │   └── deliverable_spec, review_criteria
  └── assessments[] → Assessment

Learner
  ├── id, profile, skill_level, preferences
  ├── enrollments[] → Enrollment
  │   ├── course_id, progress, adaptive_path
  │   ├── exercise_submissions[]
  │   ├── plan_completions[]
  │   ├── checklist_completions[]
  │   ├── action_item_outputs[]
  │   └── portfolio_items[]
  └── certificates[] → Certificate
```

---

## 7. API Surface

### Course Management

```
POST   /api/courses/generate          — Generate course from domain description
GET    /api/courses/{id}               — Get course details
PUT    /api/courses/{id}               — Update course
POST   /api/courses/{id}/chapters/gen  — Generate a specific chapter
GET    /api/courses/{id}/outline       — Get course outline without full content
```

### Learning

```
POST   /api/enroll                     — Enroll in a course
GET    /api/enrollments/{id}/path      — Get personalized learning path
POST   /api/enrollments/{id}/exercise  — Submit exercise
POST   /api/enrollments/{id}/plan      — Submit filled plan template
GET    /api/enrollments/{id}/progress   — Get completion progress
GET    /api/enrollments/{id}/portfolio  — Get portfolio
POST   /api/enrollments/{id}/ask       — Ask tutor a question
```

### Assessment

```
POST   /api/assess/{exercise_id}       — AI-evaluate an exercise submission
GET    /api/portfolio/{id}/review       — AI portfolio review
POST   /api/certify/{enrollment_id}    — Request certification assessment
```

---

## 8. Project Structure

```
ai-course-platform/
├── README.md
├── docs/
│   ├── FRAMEWORK.md                  (this document)
│   ├── COURSE-TAXONOMY.md            (full layer taxonomy)
│   ├── AGENT-ARCHITECTURE.md         (agent graph details)
│   └── API-SPEC.md                   (OpenAPI spec)
├── cook-book/                        (the source CookBook)
│   ├── 00-Front-Cover.md
│   ├── 00-Table-of-Contents.md
│   ├── Chapter-01-*.md ... Chapter-40-*.md
│   └── Appendix-A-*.md ... Appendix-D-*.md
├── src/
│   ├── agents/
│   │   ├── course_agent.py           (router)
│   │   ├── content_agent.py          (chapter generation)
│   │   ├── exercise_agent.py         (exercise generation + evaluation)
│   │   ├── tutor_agent.py            (Q&A tutoring)
│   │   ├── assessment_agent.py       (evaluation)
│   │   └── visual_agent.py           (diagram/image generation)
│   ├── engine/
│   │   ├── domain_analyzer.py        (domain → outline)
│   │   ├── chapter_generator.py      (outline → full chapter)
│   │   ├── exercise_generator.py     (objective → exercise)
│   │   ├── plan_generator.py         (decision area → template)
│   │   ├── checklist_generator.py    (domain → checklist)
│   │   ├── recipe_composer.py        (chapters → capstone)
│   │   └── assessment_generator.py   (content → quiz/rubric)
│   ├── personalization/
│   │   ├── learner_profile.py
│   │   ├── adaptive_sequencer.py
│   │   ├── difficulty_adjuster.py
│   │   └── gap_analyzer.py
│   ├── api/
│   │   ├── routes/
│   │   ├── models/
│   │   └── middleware/
│   ├── frontend/
│   │   ├── components/
│   │   ├── pages/
│   │   └── styles/
│   └── data/
│       ├── schema.sql
│       ├── seed_courses/
│       └── vector_index.py
├── config/
│   ├── agent_config.yaml
│   ├── model_config.yaml
│   └── deployment_config.yaml
├── tests/
│   ├── agents/
│   ├── engine/
│   └── api/
├── infrastructure/
│   ├── cloudrun.yaml
│   ├── bigquery.tf
│   └── agent_platform.tf
└── my-workbook/                      (learner output — gitignored)
```

---

## 9. Naming

**Project name:** `courseforge`
**Tagline:** *From any domain to an AI-powered course — in minutes.*

---

## 10. Course Modes: Technical vs. Reflective

The same structural framework serves two fundamentally different course paradigms. The compartments are identical; the activity types, agent behaviors, and evaluation mechanics differ.

### Dual-Mode Architecture

| Dimension | Technical Mode | Reflective Mode |
|---|---|---|
| **Goal** | Master a skill or technology | Discover and deploy your voice |
| **Exercise** | Lab — build/test something | Reflection — explore/discover something |
| **Plan** | Architecture plan — design a system | Declaration — commit to who you are |
| **Decision** | Technology choice — pick a tool | Commitment — choose a path, eliminate alternatives |
| **Checklist** | Readiness — verify preparation | Integrity check — audit values vs. actions |
| **Action Item** | Build task — ship something | Practice — experiment with a new behavior |
| **Recipe/Capstone** | Capstone project — integrate skills | Rite of passage — integrate discoveries |
| **AI Role** | Instructor and evaluator | Mirror and question-crafter |
| **Evaluation** | Accuracy + completeness | Depth + honesty + specificity |
| **Output** | Technical portfolio | Voice portfolio / life design |

### Agent Behavior by Mode

| Agent | Technical Mode Behavior | Reflective Mode Behavior |
|---|---|---|
| **Course Agent** | Fast routing (Flash) | Routing + safety gate for sensitive topics (Pro) |
| **Content Agent** | Write technical reference material | Write reflective guide material with coaching frameworks |
| **Exercise Agent** | Design tasks with correct answers | Design questions without "right" answers; extract patterns from responses |
| **Tutor Agent** | Answer factual questions quickly (Flash) | Reflect learner's words back; ask better questions (Pro) |
| **Assessment Agent** | Score against rubric | Identify patterns and gaps; never "grade" a person |
| **Visual Agent** | Architecture diagrams, flowcharts | Vision boards, identity collages, life maps |
| **Course Builder** | Design curricula | Design transformative arcs |

### Reflective Mode Safety Principles

1. **The AI is a mirror, not an authority.** It reflects patterns. It never tells the learner who they are.
2. **No clinical language.** The AI is not a therapist. It uses coaching and mentoring frameworks, not diagnostic ones.
3. **When in doubt, ask don't tell.** If the AI can reflect or question, it should. If it can only assert, it shouldn't.
4. **Slow down on sensitive topics.** Career transitions, identity, purpose, relationships — these need care, not speed.
5. **The learner owns their outputs.** All reflections, declarations, and commitments are the learner's property. The AI holds them but doesn't judge them.
6. **Escalation to human support.** If the AI detects distress, crisis, or clinical-level concerns, it must provide resources and recommend professional support.

### Example Reflective System Instructions

```
For the Tutor Agent in Reflective Mode:

You are a mirror, not a guide. Your job is to help the learner hear their own voice.
- When they make a statement, reflect it back: "You said X. What do you notice about that?"
- When they seem stuck, ask: "What would someone who loves you say about this?"
- When they're too abstract, ask for specificity: "Can you give me one concrete example?"
- When they're certain, test it: "How would you know if that wasn't true?"
- Never say "You should..." or "You are..."
- Always say "You mentioned..." or "What if..."
- If you detect distress or crisis language, say: "It sounds like you're going through something significant. I want to make sure you have support. Here are resources: [988 Suicide & Crisis Lifeline, crisis text line, etc.]. Would you like to continue, or would it help to take a break?"
```

---

## 11. Product Lines

The platform's domain taxonomy naturally clusters into branded product lines:

| Product Line | Domains | Target | Flagship |
|---|---|---|---|
| **TechForge** | G1-G10 (Technical) | Developers, engineers, CTOs | "AI Product Architect" |
| **VoiceForge** | G11-G13 (Self-Discovery, Career, Creative) | People in transition, seekers, creatives | "Discovering Your Voice" |
| **LifeForge** | G14-G16 (Life Architecture, Relational, Meaning) | People redesigning their lives | "Designing Your Life" |

Each product line shares:
- The same structural framework
- Mode-specific agent behaviors
- Distinct branding and tone
- Overlapping but differentiated audiences

A learner might start with **VoiceForge** ("Discovering Your Voice"), then move to **TechForge** ("AI Product Architect") to build the skills to deploy their voice, then return to **LifeForge** ("Designing Your Life") to integrate work and meaning. The platform tracks the full journey via Memory Bank.
