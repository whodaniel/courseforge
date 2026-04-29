# Story Forge — Architecture

## What Is Story Forge?

A personal story crafting application that helps authors transform their life experiences, projects, and creative work into compelling narratives. Built from TNF's reusable infrastructure. Currently being beta-tested on Daniel Goldberg himself (dogfooding the customer journey).

Story Forge is not a writing tool. It is a **story discovery and orchestration platform**. The writing is the last step, not the first. Before an author writes a single word, Story Forge has already:
- Scanned their digital life for narrative material
- Reconstructed their timeline from evidence
- Extracted characters from their projects and relationships
- Identified themes they didn't know they were exploring
- Generated the questions that unlock their story

Then, and only then, does the writing begin.

---

## Core Principle

**The author IS the first user. The novel IS the first product. The process IS the first feature.**

This is recursive product development:
- We are BUILDING Story Forge
- We are USING Story Forge to write "The New Fuse"
- We are DOCUMENTING the process (these files)
- We are CODIFYING the process as a reusable primitive

Every feature in Story Forge exists because Daniel needed it to write his novel. Every feature will be available to future authors writing their own stories.

---

## Architecture: 5 Layers

```
┌─────────────────────────────────────────────────┐
│  Layer 5: PRODUCTION                            │
│  Ship the Story                                 │
│  (Export, SEO, Serialization, Analytics)        │
├─────────────────────────────────────────────────┤
│  Layer 4: CREATION                              │
│  Write the Story                                │
│  (Scene Editor, Co-writing, Drafting)           │
├─────────────────────────────────────────────────┤
│  Layer 3: INTELLIGENCE                          │
│  The Story Agents                               │
│  (Architect, Continuity, Voice, Timeline)       │
├─────────────────────────────────────────────────┤
│  Layer 2: MEMORY                                │
│  Store the Story Universe                       │
│  (Story Bible, Characters, Timeline, Assets)    │
├─────────────────────────────────────────────────┤
│  Layer 1: INGESTION                             │
│  Read the Author's World                        │
│  (Scanners, Connectors, Life Scanner)           │
└─────────────────────────────────────────────────┘
```

---

### Layer 1: Ingestion — Read the Author's World

This layer reaches into the author's digital life and pulls out raw narrative material.

#### Reused from TNF:

- **MemPalace Router** → Route story research into Wings/Halls/Rooms
  - The same spatial memory system that organizes TNF agent knowledge now organizes story research
  - Narrative Wing, Characters Wing, World Wing, Timeline Wing, Assets Wing
  - Each Wing has Halls (categories), Rooms (topics), Drawers (items)

- **Chrome Extension Platform Detection** → Detect Google Docs, AI Studio, capture content
  - Extended to detect writing platforms (Google Docs, Medium, Notion)
  - Content capture with source attribution
  - Automatic classification into MemPalace Wings

- **Karpathy Wiki Compiler** → Batch ingest research → cross-linked story bible
  - Research papers, articles, books, videos → cross-linked wiki pages
  - Bidirectional linking creates emergent connections
  - The compounding memory grows with each ingestion

- **Master Clock** → Always-on scanning for new assets
  - Detects new files, new commits, new documents
  - Triggers re-ingestion when new content appears
  - Heartbeat ensures no content is missed

#### New components:

- **Google Docs Connector** (MCP server)
  - Read/write manuscripts in Google Docs
  - Track revision history for draft comparison
  - Sync with Story Forge's internal chapter store
  - MCP tools: `docs_list`, `docs_read`, `docs_write`, `docs_sync`

- **ScaleNut Connector** (MCP server)
  - SEO analysis of story content (market positioning)
  - Readability scoring per chapter/scene
  - Competitive analysis against published novels in same genre
  - Audience targeting based on content themes
  - MCP tools: `scalenut_analyze`, `scalenut_position`, `scalenut_readability`

- **Life Scanner** — Automated scan of personal digital history
  - Git history analyzer (commit patterns → work habits → emotional inference)
  - File system scanner (project inventory → creative range)
  - API connector (GitHub, Supabase, Arweave → verified timestamps)
  - Privacy filter (excludes medical, legal, financial, personal communications)
  - Output: Structured timeline events, asset catalog, character candidates

---

### Layer 2: Memory — Store the Story Universe

This layer persists everything the ingestion layer discovers, plus everything the author creates.

#### Reused from TNF:

- **Supabase PostgreSQL** → All story data persistence
  - Same database cluster, new schema extensions
  - Row-level security for multi-tenant support
  - Real-time subscriptions for collaborative editing

- **Drizzle ORM** → Type-safe database access
  - Extends existing TNF schema with story-specific tables
  - Migration system for schema evolution
  - Type-safe queries with full TypeScript inference

- **Compounding Memory** → Multi-layer knowledge base
  - Wiki pages (cross-linked Markdown)
  - Vector embeddings (pgvector for semantic search)
  - Structured data (Drizzle tables for queries)
  - Agent memories (per-agent context windows)

- **Agent Memories table** → Per-agent story context
  - Each story agent has its own memory store
  - Characters have dedicated memory for dialogue consistency
  - Continuity checker has memory for tracking contradictions

- **pgvector** → Semantic search across story content
  - Embed all chapters, scenes, notes, research
  - Find thematic connections across the story universe
  - Power the "show me similar moments" feature

#### New components:

- **Story Bible** — Canonical reference for characters, locations, rules
  - Single source of truth for the story world
  - Versioned: each draft creates a snapshot
  - Cross-referenced with chapter content
  - Change detection: flag chapters that violate the bible

- **Character Sheets** — Structured character profiles with evolution tracking
  - Physical description, personality, speech patterns
  - Relationship map to other characters
  - Evolution tracker: how the character changes across chapters
  - Voice samples: representative dialogue snippets

- **Timeline Store** — Branching timeline with alternate versions
  - Real-world timeline (what actually happened)
  - Story-world timeline (the fictional sequence)
  - Alternate timelines (what-if scenarios, abandoned plot lines)
  - Temporal consistency checks via Timeline Guardian agent

- **Asset Registry** — Versioned inventory of all story materials
  - Every source document, every draft, every research paper
  - Versioning: track how materials evolve
  - Provenance: where did this material come from?
  - Usage tracking: which chapters reference which materials

---

### Layer 3: Intelligence — The Story Agents

This layer provides the AI-powered intelligence that makes Story Forge more than a text editor.

#### Reused from TNF:

- **A2A Protocol** → Agent-to-agent communication
  - Story agents communicate via signed A2A messages
  - Resource pointers for sharing story content between agents
  - Negotiation protocol for resolving agent disagreements

- **Agent Forge** → Create specialized story agents
  - Same infrastructure that creates TNF task agents
  - New persona templates for story-specific agents
  - Custom tool bindings for story operations

- **TheNewFuseMCPServer** → Tool integration for story agents
  - Extends the 1185-line MCP server with story-specific tools
  - CRUD operations for stories, chapters, characters, events
  - Chat integration for in-character dialogue

- **DACC Signing** → Provenance tracking (who wrote what)
  - Every piece of text is signed: human author, AI agent, or collaborative
  - Attribution history for every paragraph
  - Integrity verification for manuscript preservation

- **Agent Flight Recorder** → Session telemetry
  - Track every agent session: duration, tools used, outputs generated
  - Audit trail for editorial decisions
  - Analytics for agent effectiveness (which agents help most?)

- **100+ Pre-built Agent Personas** → scriptwriter, content-writer, storyboard-artist, etc.
  - Existing TNF personas adapted for story crafting
  - New personas added for story-specific workflows

#### New Story Agents:

- **Story Architect** — Question battery, narrative discovery
  - The primary agent for backstory discovery
  - Generates the 5-ring question battery
  - Routes discoveries to MemPalace Wings
  - Logs every step in the discovery log
  - Tools: `scan_asset`, `generate_questions`, `classify_discovery`, `log_session`

- **Continuity Checker** — Detects contradictions across chapters
  - Reads every chapter and cross-references with Story Bible
  - Flags: timeline inconsistencies, character contradictions, world rule violations
  - Severity levels: error (must fix), warning (should fix), info (consider)
  - Tools: `check_chapter`, `check_timeline`, `check_character`, `report_contradictions`

- **Character Voice Coach** — Maintains consistent character dialogue
  - Reads character sheets and voice samples
  - Analyzes dialogue in draft chapters
  - Scores consistency per character per chapter
  - Suggests rewrites for out-of-character dialogue
  - Tools: `analyze_voice`, `score_consistency`, `suggest_rewrite`

- **Timeline Guardian** — Prevents temporal inconsistencies
  - Maintains the story-world timeline
  - Checks that events are chronologically possible
  - Detects anachronisms (technology, language, cultural references)
  - Tools: `verify_event_order`, `check_anachronisms`, `propose_fix`

- **Theme Weaver** — Identifies and strengthens recurring themes
  - Scans all content for thematic patterns
  - Maps themes to chapters and characters
  - Identifies under-explored themes
  - Suggests places to strengthen thematic resonance
  - Tools: `identify_themes`, `map_theme_coverage`, `suggest_reinforcement`

- **Foreshadowing Engine** — Plants and resolves narrative seeds
  - Tracks planted seeds (foreshadowing) and their resolutions
  - Flags unresolved seeds (Chekhov's guns that haven't fired)
  - Suggests resolution opportunities
  - Tools: `track_seeds`, `find_unresolved`, `suggest_resolution`

---

### Layer 4: Creation — Write the Story

This layer is where the actual writing happens, powered by the intelligence and memory layers below.

#### Reused from TNF:

- **Workflow Engine** → Draft → Edit → Proofread → Publish pipeline
  - Same workflow engine that orchestrates TNF tasks
  - New workflow templates for writing pipelines
  - Conditional branching: if continuity check fails → revision loop

- **Task System** → Individual writing assignments
  - Each chapter is a task
  - Each scene within a chapter is a subtask
  - Tasks can be assigned to human, AI, or collaborative

- **Chat System** → Character dialogue workspace
  - Chat with characters in-character (powered by character agents)
  - Test dialogue scenarios before writing them
  - Explore character reactions to plot events

- **Prompt Templates** → Reusable story prompts
  - Scene generation templates
  - Dialogue templates per character
  - Description templates per location
  - Conflict templates per genre

#### New components:

- **Scene Editor** — Write/edit scenes with AI co-writing
  - Rich text editing with AI suggestions inline
  - Three modes: Solo (human writes), Co-write (human + AI), AI Draft (AI writes, human edits)
  - Context panel: shows relevant Story Bible entries, character sheets, timeline events
  - Continuity panel: real-time consistency checks as you type
  - Tools: `write_scene`, `ai_suggest`, `context_lookup`, `consistency_check`

- **Chapter Organizer** — Drag-and-drop chapter reordering
  - Visual chapter grid with status indicators
  - Drag-and-drop reordering with automatic timeline adjustment
  - Word count targets per chapter
  - Status tracking: outline → rough draft → revised → final

- **Draft Comparison** — Visual diff between draft versions
  - Side-by-side comparison of draft versions
  - Inline diff highlighting (added/removed/modified text)
  - Provenance tracking: who changed what and when
  - Rollback to any previous version

- **Annotation System** — Margin notes, highlights, sticky notes
  - Imported from Virtual Library concept
  - Per-paragraph annotations by human or AI agents
  - Annotation types: note, question, flag, suggestion, connection
  - Filterable by type, author, chapter

- **Brainstorm Board** — Visual ideation space
  - Infinite canvas for spatial thinking
  - Cards for ideas, characters, scenes, themes
  - Connections drawn between cards
  - AI-assisted: "What if..." generation from existing cards

---

### Layer 5: Production — Ship the Story

This layer handles everything after the writing is done: publishing, distribution, and analytics.

#### Reused from TNF:

- **CI/CD Pipeline** → Automated publishing workflows
  - Same pipeline that deploys TNF releases
  - New stages: manuscript build, format conversion, distribution
  - Automated quality gates: readability score, continuity check pass

- **DevOps Bridge MCP** → Trigger publishing workflows
  - MCP tools for remote publishing control
  - `publish_draft`, `export_format`, `schedule_release`

- **Resource Registry** → Versioned manuscript management
  - Same versioning system for manuscript releases
  - Semantic versioning for drafts (v0.1.0-alpha, v1.0.0-release)

#### New components:

- **ScaleNut Integration** — SEO optimization, audience targeting, competitive analysis
  - Chapter-level readability scoring
  - Market positioning against comparable novels
  - Keyword analysis for discoverability
  - Audience segment identification

- **Export Engine** — Markdown → EPUB, PDF, MOBI, HTML
  - Pandoc-based conversion pipeline
  - Custom templates for each format
  - Cover image generation (from Stable Diffusion integration)
  - Metadata embedding (ISBN, author, publisher)

- **Serialization Manager** — Chapter-by-chapter release scheduling
  - Schedule chapters for timed release
  - Cliffhanger optimization (suggest chapter break points)
  - Reader notification system
  - Release calendar with dependencies

- **Analytics Dashboard** — Reader engagement, readability scores, word counts
  - Word count tracking over time
  - Readability trends across chapters
  - Agent contribution metrics (how much did AI help?)
  - Progress visualization toward completion

---

## Data Model (Supabase/Drizzle)

### New Tables (extending TNF schema)

```typescript
// stories — Top-level story projects
stories = pgTable('stories', {
  id: uuid('id').primaryKey(),
  userId: uuid('user_id'),
  title: varchar('title', { length: 500 }),
  genre: varchar('genre', { length: 100 }),
  status: varchar('status'), // 'discovery' | 'scaffolding' | 'drafting' | 'editing' | 'published'
  targetWordCount: integer('target_word_count'),
  currentWordCount: integer('current_word_count'),
  metadata: jsonb('metadata'), // genre, audience, themes, era
  createdAt: timestamp('created_at'),
  updatedAt: timestamp('updated_at'),
});

// chapters — Chapters within a story
chapters = pgTable('chapters', {
  id: uuid('id').primaryKey(),
  storyId: uuid('story_id'),
  order: integer('order'),
  title: varchar('title', { length: 500 }),
  status: varchar('status'), // 'outline' | 'rough-draft' | 'revised' | 'final'
  content: text('content'),
  wordCount: integer('word_count'),
  timelineStart: timestamp('timeline_start'), // story-world time
  timelineEnd: timestamp('timeline_end'),
  povCharacterId: uuid('pov_character_id'),
  metadata: jsonb('metadata'),
});

// characters — Story characters
characters = pgTable('characters', {
  id: uuid('id').primaryKey(),
  storyId: uuid('story_id'),
  name: varchar('name', { length: 200 }),
  role: varchar('role'), // 'protagonist' | 'antagonist' | 'ally' | 'narrator' | 'bystander'
  personality: text('personality'),
  speechPattern: text('speech_pattern'),
  physicalDescription: text('physical_description'),
  arc: text('arc'),
  relationships: jsonb('relationships'), // { characterId: relationshipType }
  backstory: text('backstory'),
  agentId: uuid('agent_id'), // link to TNF agent for in-character chat
  metadata: jsonb('metadata'),
});

// story_events — Events in the story timeline
story_events = pgTable('story_events', {
  id: uuid('id').primaryKey(),
  storyId: uuid('story_id'),
  chapterId: uuid('chapter_id'), // nullable: events can exist outside chapters
  timestamp: timestamp('timestamp'), // story-world time
  eventType: varchar('event_type'), // 'plot' | 'backstory' | 'foreshadow' | 'callback'
  title: varchar('title', { length: 500 }),
  description: text('description'),
  characterIds: uuid('character_ids').array(),
  locationId: uuid('location_id'),
  metadata: jsonb('metadata'),
});

// locations — Story world locations
locations = pgTable('locations', {
  id: uuid('id').primaryKey(),
  storyId: uuid('story_id'),
  name: varchar('name', { length: 200 }),
  description: text('description'),
  atmosphere: text('atmosphere'),
  metadata: jsonb('metadata'),
});

// discovery_logs — Backstory discovery process logs
discovery_logs = pgTable('discovery_logs', {
  id: uuid('id').primaryKey(),
  storyId: uuid('story_id'),
  sessionId: uuid('session_id'),
  source: varchar('source', { length: 200 }),
  sourceType: varchar('source_type'), // 'git' | 'filesystem' | 'api' | 'chrome-ext' | 'interview' | 'scalenut'
  dataExtracted: jsonb('data_extracted'),
  questionsGenerated: jsonb('questions_generated'),
  confidenceLevel: varchar('confidence_level'), // 'high' | 'medium' | 'low' | 'speculative'
  connections: jsonb('connections'),
  loggedAt: timestamp('logged_at'),
});

// note_cards — Virtual note cards from Story Architect sessions
note_cards = pgTable('note_cards', {
  id: uuid('id').primaryKey(),
  storyId: uuid('story_id'),
  topic: varchar('topic', { length: 100 }),
  question: text('question'),
  answer: text('answer'),
  implications: text('implications'),
  connections: jsonb('connections'),
  unresolved: jsonb('unresolved'),
  ring: integer('ring'), // 1-5 question ring
  status: varchar('status'), // 'draft' | 'confirmed' | 'contradicted' | 'resolved'
  createdAt: timestamp('created_at'),
  updatedAt: timestamp('updated_at'),
});

// annotations — Margin notes and highlights
annotations = pgTable('annotations', {
  id: uuid('id').primaryKey(),
  chapterId: uuid('chapter_id'),
  paragraphIndex: integer('paragraph_index'),
  startOffset: integer('start_offset'),
  endOffset: integer('end_offset'),
  type: varchar('type'), // 'note' | 'question' | 'flag' | 'suggestion' | 'connection'
  content: text('content'),
  authorType: varchar('author_type'), // 'human' | 'agent'
  authorId: uuid('author_id'),
  resolved: boolean('resolved'),
  createdAt: timestamp('created_at'),
});

// draft_versions — Versioned manuscript snapshots
draft_versions = pgTable('draft_versions', {
  id: uuid('id').primaryKey(),
  storyId: uuid('story_id'),
  chapterId: uuid('chapter_id'),
  version: varchar('version', { length: 50 }), // semver
  content: text('content'),
  diffFromPrevious: text('diff_from_previous'),
  authorType: varchar('author_type'), // 'human' | 'agent' | 'collaborative'
  wordCount: integer('word_count'),
  readabilityScore: integer('readability_score'),
  continuityCheckPassed: boolean('continuity_check_passed'),
  createdAt: timestamp('created_at'),
});

// foreshadowing_seeds — Tracked narrative seeds
foreshadowing_seeds = pgTable('foreshadowing_seeds', {
  id: uuid('id').primaryKey(),
  storyId: uuid('story_id'),
  plantedChapterId: uuid('planted_chapter_id'),
  resolvedChapterId: uuid('resolved_chapter_id'), // nullable until resolved
  description: text('description'),
  seedType: varchar('seed_type'), // 'foreshadow' | 'mystery' | 'promise' | 'chekhovs_gun'
  urgency: varchar('urgency'), // 'low' | 'medium' | 'high' | 'overdue'
  status: varchar('status'), // 'planted' | 'hinted' | 'partially_resolved' | 'resolved' | 'abandoned'
  metadata: jsonb('metadata'),
  createdAt: timestamp('created_at'),
  updatedAt: timestamp('updated_at'),
});

// brainstorm_cards — Cards on the brainstorm board
brainstorm_cards = pgTable('brainstorm_cards', {
  id: uuid('id').primaryKey(),
  storyId: uuid('story_id'),
  boardId: uuid('board_id'),
  cardType: varchar('card_type'), // 'idea' | 'character' | 'scene' | 'theme' | 'question' | 'connection'
  title: varchar('title', { length: 500 }),
  content: text('content'),
  positionX: integer('position_x'),
  positionY: integer('position_y'),
  connections: jsonb('connections'), // [{ cardId, relationshipType }]
  createdAt: timestamp('created_at'),
  updatedAt: timestamp('updated_at'),
});
```

### Schema Relationships

```
stories
  ├── chapters (1:N)
  │     ├── story_events (1:N)
  │     ├── annotations (1:N)
  │     ├── draft_versions (1:N)
  │     └── foreshadowing_seeds (planted/resolved)
  ├── characters (1:N)
  │     └── agentId → agents table (1:1)
  ├── locations (1:N)
  ├── discovery_logs (1:N)
  ├── note_cards (1:N)
  ├── foreshadowing_seeds (1:N)
  └── brainstorm_cards (1:N)
```

---

## Customer Journey (Beta Testing on Daniel)

### Stage 1: Discovery ✅ (Current)

- Story Architect reads all ~120 assets
- Extracts timeline, characters, themes
- Generates question battery for Daniel
- Log: every discovery step recorded

### Stage 2: Scaffolding (Next)

- Story Architect proposes Part/Chapter structure
- Author reviews, adjusts, confirms
- Character Bible auto-populated from asset analysis
- Story Arcs drafted from timeline
- ScaleNut: positioning, competitive analysis
- Brainstorm sessions for each Era

### Stage 3: Drafting (Future)

- Scene-by-scene writing with AI co-writing
- Character agents provide in-character dialogue
- Continuity checker runs on every draft
- Flight recorder tracks every edit

### Stage 4: Editing (Future)

- Multi-agent editing workflow (structure → prose → proofread)
- ScaleNut readability scoring per chapter
- Timeline guardian checks temporal consistency
- Human author approves/rejects each edit

### Stage 5: Production (Future)

- Export to EPUB/PDF/HTML
- ScaleNut SEO optimization for publishing platforms
- Serialization scheduling
- Analytics dashboard

---

## MCP Server Extensions

The existing TheNewFuseMCPServer (1185 lines) is extended with story-specific tools:

### Story CRUD Tools
```
story_create        — Create a new story project
story_read          — Read story metadata and status
story_update        — Update story properties
story_list          — List all stories for a user
story_delete        — Delete a story (soft delete)
```

### Chapter Tools
```
chapter_create      — Create a chapter within a story
chapter_read        — Read chapter content
chapter_update      — Update chapter content
chapter_reorder     — Change chapter order
chapter_compare     — Compare two draft versions
```

### Character Tools
```
character_create    — Create a character
character_read      — Read character sheet
character_update    — Update character properties
character_chat      — Start in-character chat session
character_voice_check — Check dialogue consistency
```

### Timeline Tools
```
event_create        — Create a story event
event_read          — Read event details
event_update        — Update event properties
timeline_verify     — Check timeline consistency
timeline_visualize  — Generate D3 timeline data
```

### Discovery Tools
```
discovery_scan      — Trigger asset scan
discovery_log       — Log a discovery
discovery_questions — Get unanswered questions
discovery_resolved  — Mark a question as resolved
```

### Foreshadowing Tools
```
seed_plant          — Plant a narrative seed
seed_track          — Track seed status
seed_resolve        — Resolve a planted seed
seed_overdue        — Find unresolved overdue seeds
```

---

## Security and Privacy

### Data Isolation

Each story is isolated by `storyId` with row-level security. Authors cannot access other authors' stories unless explicitly shared.

### Privacy Filter

The Life Scanner implements a mandatory privacy filter:
- **Always excluded**: Medical, legal, financial, personal communications
- **Requires consent**: Personal documents, chat history
- **Always included**: Creative work, professional projects, public content

### Attribution and Provenance

Every piece of text in Story Forge has DACC-signed provenance:
- **Human-authored**: Written by the author
- **AI-generated**: Generated by an agent (attributed to specific agent)
- **Collaborative**: Human started, AI completed (or vice versa)
- **Edited**: Original text modified by human or AI

This provenance is preserved through all draft versions and exports.

### Export Rights

Exported manuscripts include metadata indicating which portions were AI-assisted, for compliance with emerging AI disclosure regulations.
