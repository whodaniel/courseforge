# Story Forge — Customer Journey (Dogfood Beta)

## The Meta-Story

We are simultaneously:

1. **BUILDING** Story Forge (the product)
2. **USING** Story Forge to write "The New Fuse" (the novel)
3. **DOCUMENTING** the process (this file)
4. **CODIFYING** the process as a reusable primitive

This is recursive product development: the map IS the territory.

Every feature exists because Daniel needed it. Every pain point is a product requirement. Every workaround is a design flaw we must fix. The novel is the proof that the product works. The product is the proof that the novel can be written.

---

## Journey Stages

### Stage 1: Discovery ✅ (Current)

**User Story:** As an author, I want to input my life's work and have the system automatically discover my story.

**The Dream:** I've built 120+ things over the past year. Somewhere in there is a story — maybe many stories. I don't want to manually review every project, every commit, every document. I want a system that reads my digital life and says: "Here's what I found. Here's what it means. Here's what I still need to know."

**Actions Taken:**

- [✓] Asset catalog completed (~120 assets across 15 categories)
- [✓] Git history analyzed (5,847 commits → 8 Eras identified)
- [✓] Character extraction from agents/personas (21 characters)
- [✓] Story Arc scaffolding (37 chapters across 7 Parts)
- [✓] First discovery session completed (Session 1 log)
- [✓] 10 unresolved questions generated for the human
- [✓] 9 cross-asset connections discovered
- [✓] 5 narrative gold scenes identified
- [✓] Builder's Cycle pattern documented

**What Actually Happened:**

The Story Architect scanned everything it could reach: git repos, file systems, API endpoints. It found more than expected — not just project metadata, but emotional patterns in commit timing, naming choices that reveal philosophical intent, and a consistent creative cycle that repeats across every scale of work.

The most valuable output wasn't the timeline (though that's useful). It was the QUESTIONS. The Story Architect generated 15 questions ranked by depth (Ring 1-5), and each question is a key that could unlock a chapter.

**Pain Points:**

1. **No automated Google Docs scan** — The Chrome extension detects Google Docs but can't read them yet. Daniel's manuscripts and research documents are locked behind a manual export step.
2. **Emotional context requires human input** — Git history shows WHAT happened, not how it FELT. The Architect can infer (late-night commits = stress, rapid commits = flow) but can't confirm.
3. **Privacy filtering needs human review** — The scanner found personal documents and correctly excluded them, but the exclusion might have removed valuable creative context.
4. **Music/audio assets are opaque** — The scanner can catalog 24 VSTs and 5 music apps but can't listen to them. The sonic dimension of Daniel's creativity is invisible to text-based analysis.
5. **The gap between commits is the story** — June-August 2025: 2 months of silence. The most interesting part of the timeline is the part with no data.

**Product Requirements Generated:**

| ID | Requirement | Priority | Status |
|---|---|---|---|
| PR-001 | Automated asset scanner with privacy filter | P0 | Implemented (v1) |
| PR-002 | Git history → timeline converter | P0 | Implemented (v1) |
| PR-003 | Emotional context interview mode (the question battery) | P0 | Designed, not built |
| PR-004 | Connection discovery engine (find relationships between assets) | P1 | Partial (manual confirmation needed) |
| PR-005 | Discovery log with confidence levels | P1 | Implemented (v1) |

**Customer Verdict:** Discovery is the most valuable feature. The question battery alone justifies the product. But the gap between machine inference and human truth is where the real story lives. The product needs an interview mode — a structured way for the human to fill in the gaps that machines can't reach.

---

### Stage 2: Scaffolding (Next)

**User Story:** As an author, I want the system to propose a story structure from my discoveries.

**The Dream:** I've got 8 Eras, 21 characters, 9 connections, and 15 questions. Now I need someone (something) to say: "Here's how your story could be structured. Here's where each Era becomes a Part. Here's which characters carry which chapters. Here's where the questions become scenes."

**Planned Actions:**

- [ ] Story Architect proposes Part/Chapter structure from the 8 Eras
- [ ] Author reviews, adjusts, confirms the structure
- [ ] Character Bible auto-populated from asset analysis
- [ ] Story Arcs drafted from timeline (per-character arcs, per-era arcs, thematic arcs)
- [ ] ScaleNut positioning analysis (where does this novel fit in the market?)
- [ ] Brainstorm sessions for each Era (the "what if?" space)
- [ ] Foreshadowing seed tracking begins (what's planted in Part I that resolves in Part VII?)

**Anticipated Pain Points:**

1. **Structure vs. Story** — The Architect might propose a technically correct structure that lacks narrative SOUL. The 8 Eras map neatly to 7-8 Parts, but do they make a good STORY?
2. **Character overload** — 21 characters is too many for a novel. How do we select the ones that carry the story?
3. **Timeline gaps as features** — The Jun-Aug 2025 gap might be the most interesting part of the story. How does the product help the author turn absence into presence?
4. **The Market question** — ScaleNut can tell us WHERE a novel fits, but not WHAT to write. Positioning data might constrain creativity if used too early.
5. **Scaffolding rigidity** — If the structure is too rigid, the writing will be too. The scaffolding must be FLEXIBLE — a guide, not a cage.

**Product Requirements:**

| ID | Requirement | Priority | Status |
|---|---|---|---|
| PR-006 | Story structure generator (Era → Part → Chapter mapping) | P0 | Designed |
| PR-007 | Character Bible builder (auto-populate from asset analysis) | P0 | Designed |
| PR-008 | Story Arc drafter (per-character, per-era, thematic) | P1 | Designed |
| PR-009 | ScaleNut integration (positioning, competitive analysis) | P1 | Connector built |
| PR-010 | Brainstorm session manager (visual ideation space) | P2 | Conceptual |

---

### Stage 3: Drafting (Future)

**User Story:** As an author, I want to write scenes with AI co-writing assistance.

**The Dream:** I sit down to write Chapter 7. The Scene Editor already knows which Era this chapter belongs to, which characters are present, what the timeline context is, and what foreshadowing seeds need planting. I write the first paragraph. The AI suggests the second. I accept, modify, write the third myself. The Continuity Checker flags that a character's eye color changed from Chapter 3. I fix it. The Character Voice Coach suggests this line of dialogue doesn't sound like The Orchestrator. I rewrite it. An hour later, I have a rough draft — and every word has provenance.

**Planned Features:**

- Scene Editor with three modes: Solo, Co-write, AI Draft
- Character agents available for in-character dialogue testing
- Real-time continuity checking as you type
- Flight recorder tracking every keystroke and AI interaction
- Annotation system for margin notes and flags

**Anticipated Pain Points:**

1. **AI voice contamination** — If the AI writes too much, the novel sounds like an AI wrote it. The co-writing mode needs a "human voice" slider.
2. **Continuity check fatigue** — Real-time checking could be distracting. The product needs a "focus mode" that defers checks.
3. **Agent over-reliance** — The author might lean on AI too much, losing their own voice. The product should track human vs. AI contribution ratios.
4. **Dialogue authenticity** — Character agents can maintain voice consistency, but can they capture the UNPREDICTABILITY of real dialogue?
5. **The flow state problem** — Notifications, checks, and suggestions can break the writing flow. The product must respect the author's creative state.

**Product Requirements:**

| ID | Requirement | Priority | Status |
|---|---|---|---|
| PR-011 | Scene editor with AI co-writing | P0 | Conceptual |
| PR-012 | Character voice consistency checker | P0 | Conceptual |
| PR-013 | Timeline guardian (temporal consistency) | P1 | Conceptual |
| PR-014 | Continuity checker across chapters | P1 | Conceptual |
| PR-015 | Agent flight recorder for writing sessions | P2 | Reused from TNF |

---

### Stage 4: Editing (Future)

**User Story:** As an author, I want multi-agent editing workflows.

**The Dream:** I've finished the rough draft. Now the editing workflow begins. First pass: structural edit (does each chapter earn its place?). Second pass: prose edit (is the writing clear, vivid, efficient?). Third pass: proofread (typos, grammar, formatting). Each pass uses a different agent with different priorities. The human approves or rejects each change. The draft comparison shows exactly what changed and why.

**Planned Features:**

- Workflow engine: Draft → Structure Edit → Prose Edit → Proofread → Publish
- ScaleNut readability scoring per chapter
- Timeline guardian checks temporal consistency
- Human approval/rejection interface for every AI edit
- Draft comparison (visual diff between versions)

**Anticipated Pain Points:**

1. **Over-editing** — AI editors might sand off all the interesting edges. The human must maintain creative control.
2. **Contradictory feedback** — Different agents might suggest different edits. The product needs a conflict resolution mechanism.
3. **Readability vs. voice** — ScaleNut might optimize for readability at the cost of voice. Some "difficult" writing is intentional.
4. **Edit fatigue** — Reviewing hundreds of AI suggestions is exhausting. The product needs batch approval and priority sorting.
5. **Version confusion** — Multiple draft versions can get confusing. The product needs clear version labeling and easy rollback.

**Product Requirements:**

| ID | Requirement | Priority | Status |
|---|---|---|---|
| PR-016 | Workflow engine for Draft→Edit→Proofread→Publish | P0 | Reused from TNF |
| PR-017 | Readability scoring (ScaleNut) | P1 | Connector built |
| PR-018 | Temporal consistency verification | P1 | Conceptual |
| PR-019 | Human approval/rejection interface | P0 | Conceptual |
| PR-020 | Draft comparison (visual diff) | P1 | Conceptual |

---

### Stage 5: Production (Future)

**User Story:** As an author, I want to export and publish my story.

**The Dream:** The final draft is approved. One click: EPUB generated. Another click: PDF formatted. ScaleNut tells me the optimal keywords and categories. The serialization manager schedules chapter releases. The analytics dashboard tracks reader engagement. The novel is out in the world.

**Planned Features:**

- Export engine: Markdown → EPUB, PDF, MOBI, HTML
- ScaleNut SEO optimization for publishing platforms
- Serialization scheduling (chapter-by-chapter release)
- Analytics dashboard (word counts, readability, contribution metrics)
- Version control for manuscripts (semantic versioning for drafts)

**Anticipated Pain Points:**

1. **Format fidelity** — Complex formatting might not survive EPUB/PDF conversion. The export engine needs format-specific templates.
2. **SEO for novels** — ScaleNut is built for web content, not fiction. Novel positioning is different from article positioning.
3. **Serialization pacing** — Release scheduling is an art. The product can manage the calendar but can't write the cliffhangers.
4. **Analytics anxiety** — Tracking reader engagement could be paralyzing. The product should show trends, not real-time counts.
5. **The "finished" problem** — When is a novel done? The product needs a "declare done" ritual that feels final.

**Product Requirements:**

| ID | Requirement | Priority | Status |
|---|---|---|---|
| PR-021 | Export engine (Markdown → EPUB, PDF, MOBI, HTML) | P0 | Conceptual |
| PR-022 | ScaleNut SEO for publishing platforms | P1 | Connector built |
| PR-023 | Serialization scheduler | P2 | Conceptual |
| PR-024 | Analytics dashboard | P2 | Conceptual |
| PR-025 | Version control for manuscripts | P1 | Reused from TNF Resource Registry |

---

## Lessons Learned (So Far)

### 1. The Question Battery IS the Product

The Story Architect's value isn't in writing — it's in ASKING. The 15 questions generated in Session 1 are more valuable than the 5,847 commits analyzed. The commits tell us what happened. The questions tell us what MATTERS.

**Product implication:** The question battery should be the hero feature of Story Forge. Not the writing assistant, not the continuity checker — the QUESTION GENERATOR. Future customers will come for the questions and stay for the writing.

### 2. Asset Scanning Needs Privacy Boundaries

We found personal medical/legal documents during the scan. The product MUST have a privacy filter that excludes sensitive categories by default. But we also learned that the filter might be too aggressive — some "personal" documents contain creative context that's relevant to the story.

**Product implication:** The privacy filter needs three modes: Strict (exclude all personal), Moderate (exclude only medical/legal/financial), and Custom (author selects categories). The default must be Strict.

### 3. Git History Is the Most Reliable Narrator

Commit timestamps don't lie, but they don't tell the whole story. The machine record is the SKELETON of the narrative — accurate but incomplete. The human's memory is the FLESH — vivid but unreliable. The best timeline combines both: machine-verified events with human-verified emotions.

**Product implication:** The timeline should have two layers: the Machine Layer (auto-verified from git/APIs) and the Human Layer (author-confirmed emotional context). Each event has a "machine confidence" and a "human confirmation" status.

### 4. The Process IS the Content

Documenting how we build Story Forge while using it to write a novel is itself a valuable artifact. Future customers will read this journey as a case study. The meta-story (building the tool while using the tool) is as compelling as the story being written.

**Product implication:** Story Forge should have a built-in "Journey Log" feature that captures the author's process as they use the product. Every product becomes its own case study.

### 5. ScaleNut Adds Market Intelligence to Art

Positioning a novel isn't just about writing — it's about knowing where it fits in the market. ScaleNut provides data that creative instinct can't: competitive analysis, keyword trends, audience segments. But this data must be applied CAREFULLY — too early, and it constrains creativity; too late, and it's irrelevant.

**Product implication:** ScaleNut integration should have two modes: Discovery mode (light touch, thematic analysis) and Production mode (heavy touch, keyword optimization). Authors choose when to activate each mode.

### 6. The Gap IS the Story

The most interesting discovery was the ABSENCE of data: the 2-month gap in git history (June-August 2025). This gap might contain the most important events of the entire timeline — events that happened OFFLINE, in the real world, away from the keyboard.

**Product implication:** Story Forge should treat gaps as FIRST-CLASS entities. A "gap" in the timeline should be a visible, editable, annotatable object — not just missing data, but a narrative opportunity.

### 7. Characters Emerge from Projects

We didn't expect projects to have personalities. But when the Architect analyzed naming patterns, commit styles, and dependency relationships, each project started to feel like a CHARACTER. TNF is aggressive. CourseForge is nurturing. Aeon is idealistic. This wasn't intentional — it's emergent.

**Product implication:** The Character Extraction feature should work not just on people but on PROJECTS. Authors who write about their own work need to see their projects as characters with arcs, desires, and conflicts.

---

## Dogfood Metrics

### What We're Tracking

| Metric | Current Value | Target |
|---|---|---|
| Assets cataloged | 120+ | All digital assets |
| Commits analyzed | 5,847 | Full git history |
| Eras identified | 8 | Verified by human |
| Characters extracted | 21 | Top 10 for novel |
| Questions generated | 15 | 50+ across all sessions |
| Questions answered | 0 | 15+ (Stage 2) |
| Chapters scaffolded | 37 | Final structure TBD |
| Words written | 0 | 80,000+ (Stage 3) |
| Product requirements | 25 | Build vs. buy decisions |
| Pain points found | 5 per stage | → Product improvements |
| Reusable TNF components | 10 | Maximum reuse |
| New components needed | 15 | Minimum viable |

### Progress Visualization

```
Discovery ████████████████████ 100% (Stage 1 complete)
Scaffolding ░░░░░░░░░░░░░░░░░░░░   0% (Stage 2 next)
Drafting    ░░░░░░░░░░░░░░░░░░░░   0% (Stage 3 future)
Editing     ░░░░░░░░░░░░░░░░░░░░   0% (Stage 4 future)
Production  ░░░░░░░░░░░░░░░░░░░░   0% (Stage 5 future)
```

---

## The Recursive Promise

Story Forge is being built by the same process it enables. The Novel is being written by the same product it tests. The Journey is being documented by the same person who's living it.

When a future author sits down to use Story Forge for the first time, they'll find:
- A product that was TESTED by writing a real novel
- Features that EXIST because a real author needed them
- Pain points that were FOUND and FIXED during dogfooding
- A customer journey that serves as both documentation and inspiration

The map IS the territory. The process IS the product. The story IS the feature.
