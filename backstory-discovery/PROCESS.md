# Automated Backstory Discovery Process

## Overview

The Story Architect systematically reads Daniel Goldberg's digital platforms, applications, and assets to reconstruct his personal history, motivations, and the story of how his media empire was built. Every step is logged. The process itself becomes part of the novel.

This is not passive research — it is an active interrogation of the digital record. The Story Architect treats every commit, every file, every abandoned branch as evidence in a forensic reconstruction of a creative life. The goal is not just to catalog what was built, but to understand WHY it was built, what it MEANT, and what it COST.

The output of this process feeds directly into:
- **MemPalace** — Organized into Wings/Halls/Rooms for spatial retrieval
- **Timeline System** — Branching chronological visualization
- **Compounding Memory Wiki** — Cross-linked story bible
- **Story Forge** — The authoring application that turns discoveries into narrative

---

## Phase 1: Asset Ingestion

The Architect reads every asset in the catalog and extracts:

- **Creation story**: When was this built? Why? What problem did it solve?
- **Emotional context**: What was Daniel feeling when he started this? When he abandoned it? When he shipped it?
- **Connections**: How does this asset connect to other assets? (Dependencies, inspirations, evolutions)
- **Temporal markers**: Dates, milestones, turning points
- **Narrative gaps**: What we DON'T know — questions for the human

### Ingestion Philosophy

Every digital artifact has two stories: the **surface story** (what the code/docs say) and the **shadow story** (what was happening in the creator's life). The Story Architect reads both.

The surface story is machine-readable: timestamps, commit messages, file structures, API calls.
The shadow story requires inference: gaps in activity, emergency commits at 3am, abandoned branches, sudden pivots, the emotional residue left in variable names and comment tone.

### Ingestion Sources

| Source | Method | Data Extracted |
|---|---|---|
| TNF Git History | `git log --format` | 5,847 commits → timeline events |
| GitHub Repos | `gh repo list` | 50+ repos → project catalog |
| Chrome Extension | Platform detection | Google Docs, AI Studio content |
| TNF Master Clock | JSONL logs | Operational telemetry → daily work patterns |
| Supabase Database | Drizzle schema | User data, chat history, agent sessions |
| File System | Directory scans | Local projects, documents, creative work |
| Arweave/ArDrive | Blockchain queries | Permanent content archive |
| Video Intelligence Archive | Transcript parsing | 600+ YouTube transcripts → interests, influences |
| AI Writing Collections | Text analysis | Poetry, philosophy → voice, themes, obsessions |
| Music Projects | Audio/metadata | Prompt.DJ, Neon Galaxy → creative range |
| Stable Diffusion Prompts | Text analysis | 100+ iterations → visual imagination patterns |
| Music Plugins | File analysis | 24 VSTs → musical sophistication |
| Personal Documents | Careful extraction | ONLY non-sensitive: creative work, not medical/legal |
| ScaleNut API | Content analysis | SEO positioning, audience data |
| Google Docs | Chrome extension | Manuscripts, research documents |

### Ingestion Priority Tiers

Not all sources are equal. The Architect prioritizes by narrative density:

**Tier 1 — Primary Sources** (highest fidelity, most narrative value):
- Git commit history (machine-verified truth)
- GitHub repositories (public record of intent)
- File system projects (the actual artifacts)
- Supabase database (live operational data)

**Tier 2 — Secondary Sources** (rich context, requires interpretation):
- Master Clock logs (work patterns, intensity)
- Chrome extension captures (what was being researched)
- AI writing collections (inner voice, philosophy)
- Video transcripts (influences, interests)

**Tier 3 — Tertiary Sources** (ambient context, suggestive but not conclusive):
- Music projects and plugins (creative range, emotional palette)
- Stable Diffusion prompts (visual imagination)
- Arweave/ArDrive (permanent archives)
- ScaleNut data (market positioning)

**Tier 4 — Protected Sources** (requires explicit consent):
- Personal documents (ONLY with consent)
- Chat history (ONLY non-sensitive portions)
- Medical, legal, financial records (EXCLUDED by default)

### Ingestion Pipeline

```
1. SCAN → Automated directory/git/API scan
      ↓
2. EXTRACT → Pull metadata, dates, connections, content samples
      ↓
3. CLASSIFY → Map to MemPalace Wings (Narrative/Characters/World/Timeline/Assets)
      ↓
4. STORE → Write to compounding memory wiki + vector embeddings
      ↓
5. QUESTION → Generate unresolved questions for the human
      ↓
6. LOG → Record every step in the discovery log
```

#### Step 1: SCAN

The automated scanner traverses:
- **Git repositories**: `git log --all --format="%H|%an|%ae|%at|%s" --reverse`
- **File systems**: Directory tree with timestamps, file sizes, MIME types
- **APIs**: GitHub API for repo metadata, Supabase REST for live data
- **Chrome extension**: Captured content from Google Docs, AI platforms
- **Blockchain**: Arweave gateway queries for permanent content

Each scan produces a raw evidence file in `/backstory-discovery/scans/` with:
- Source identifier
- Scan timestamp
- Raw data (JSONL format)
- File count / commit count / record count

#### Step 2: EXTRACT

For each scanned artifact, extract:
- **Temporal data**: Creation date, modification dates, activity bursts
- **Metadata**: Language, framework, dependencies, file count
- **Content samples**: README files, commit messages, key code sections
- **Relationships**: Import statements, API calls, shared dependencies
- **Emotional indicators**: Commit message sentiment, activity timing, abandonment signals

Extraction uses the TNF MCP server's existing tool infrastructure:
- `agents_read` — Read agent configurations for persona extraction
- `workflows_read` — Read workflow definitions for process understanding
- `chat_read` — Read chat sessions for conversational context
- `tasks_read` — Read task histories for work pattern analysis

#### Step 3: CLASSIFY

Route each extracted item to the appropriate MemPalace Wing:

| Wing | Contents | Examples |
|---|---|---|
| **Narrative Wing** | Story structures, arcs, themes | Novel chapters, story beats, thematic patterns |
| **Characters Wing** | People, personas, agents | Daniel's agents, real people, character archetypes |
| **World Wing** | Settings, systems, environments | TNF architecture, technical stack, physical spaces |
| **Timeline Wing** | Chronological events | Commit dates, milestones, era boundaries |
| **Assets Wing** | Physical/digital artifacts | Projects, repos, apps, brands, tools |

Each Wing has Halls (major categories), Rooms (specific topics), and Drawers (individual items).

#### Step 4: STORE

Write classified items to:
1. **Compounding Memory Wiki** — Cross-linked Markdown files with bidirectional links
2. **pgvector embeddings** — Semantic search index for natural language queries
3. **Drizzle database** — Structured queries for timeline, connections, statistics
4. **Agent memories** — Per-agent context for specialized story agents

The wiki uses the Karpathy Wiki Compiler pattern:
- Each item gets a canonical page
- Pages cross-link to related items
- Orphan pages are flagged for human review
- The wiki grows with each discovery session

#### Step 5: QUESTION

For each discovery, generate questions ranked by the 5-Ring system:

| Ring | Question Type | Example |
|---|---|---|
| Ring 1 | Factual verification | "Was TNF started in May 2025?" |
| Ring 2 | Contextual understanding | "Why did you choose 'The New Fuse' as the name?" |
| Ring 3 | Emotional exploration | "What were you feeling during the ESM retreat?" |
| Ring 4 | Thematic synthesis | "Is the Build→Crisis→Fix pattern conscious or emergent?" |
| Ring 5 | Philosophical depth | "What is the Crystal of Consciousness, fundamentally?" |

Questions are stored in `note_cards` table with:
- Ring level (1-5)
- Source that generated the question
- Confidence level of the inference
- Suggested interview format (text/voice/in-person)

#### Step 6: LOG

Every step is recorded in the discovery log with:
- Timestamp (ISO 8601)
- Source examined
- Data extracted
- Questions generated
- Confidence level (high/medium/low/speculative)
- Connections found
- Time spent

Logs are stored in `/backstory-discovery/logs/` as Markdown files, one per session.

---

## Phase 2: Timeline Reconstruction

From ingested data, build the master timeline with five parallel tracks:

### Track 1: Chronological Timeline

Every asset mapped by creation date. This is the spine of the story.

- Sort all events by timestamp
- Identify activity bursts (high commit frequency = intense work periods)
- Identify gaps (no activity = potential narrative gaps or personal events)
- Map project lifecycles: start → peak → decline → abandon/evolve

### Track 2: Causal Timeline

What inspired what? What dependency chains exist?

- **Technical dependencies**: Project A imports Project B
- **Conceptual dependencies**: Project A's idea evolved into Project B
- **Tool dependencies**: Project A was built using Project B
- **Temporal dependencies**: Project A was started because Project B failed

Build a directed graph of causal relationships. Each edge has:
- Source event
- Target event
- Relationship type (inspired/required/replaced/evolved-from)
- Confidence level

### Track 3: Emotional Timeline

What was Daniel's state during each period?

Inference signals:
- **Commit frequency** → High = intense/focused, Low = uncertain/distracted
- **Commit timing** → Late night = obsessive, Business hours = disciplined
- **Commit messages** → "fix:" = frustrated, "feat:" = excited, "chore:" = maintenance mode
- **Branch behavior** → Many branches = exploring, Single branch = focused
- **Abandonment patterns** → Sudden stop = crisis or pivot, Gradual decline = loss of interest

These are INFERENCES, not facts. Each emotional inference is tagged with confidence level and requires human confirmation.

### Track 4: Thematic Timeline

What recurring themes appear across projects?

Themes identified so far:
- **Orchestration** — The desire to coordinate multiple agents/systems
- **Memory** — Persistent, compounding knowledge (MemPalace, ChromaDB, wikis)
- **Identity** — Who is the builder? (Daniel Who brand, agent personas)
- **Sovereignty** — Independence from platforms (self-hosting, Arweave, own auth)
- **Creation at Scale** — Building systems that build systems (Agent Forge, CookBooks)
- **The Fuse** — Connection, ignition, the spark that starts everything

### Track 5: Narrative Timeline

Which events become chapters? Which become subtext?

Classification:
- **Chapter events** — Dramatic, pivotal, with clear cause and effect
- **Subtext events** — Ambient context that shapes the world without direct narration
- **Foreshadowing events** — Early occurrences that gain meaning later
- **Callback events** — Later occurrences that reference earlier events
- **Offscreen events** — Things that happen between chapters, implied not shown

### Timeline Sources (ordered by reliability)

1. **Git commit timestamps** — Machine-verified, cannot be falsified
2. **File creation dates** — Mostly reliable, can be affected by copies
3. **GitHub repo creation dates** — Verified by GitHub API
4. **Domain registration dates** — Public WHOIS records
5. **Deployment logs** — Railway/GCP timestamps
6. **Personal recollection** — Most vivid, least reliable, but emotionally true

The timeline system uses the TNF Timeline System's React hooks and D3 visualization for interactive exploration. Multiple timeline versions can be maintained (factual vs. narrative vs. emotional).

---

## Phase 3: Character Extraction

From the timeline and assets, extract the characters. Characters are not just people — they are any entity with an arc.

### Character Categories

1. **Daniel Who** — The builder, the architect, the emperor. The protagonist.
2. **The Projects** — Each major project as a "character" with its own arc
3. **The Crises** — Each major crisis as an antagonist
4. **The Breakthroughs** — Each breakthrough as a triumph
5. **The Tools** — Each AI agent/tool as an ally or rival
6. **The Abandoned** — Projects that were started and left behind (ghosts)

### Character Extraction Method

For each project/asset, answer:

- **What is its "personality"?**
  - TNF: Aggressive, ambitious, ever-expanding (The Orchestrator)
  - CourseForge: Nurturing, educational, structured (The Teacher)
  - Aeon: Free, decentralized, idealistic (The Dreamer)
  - Chrome Extension: Watchful, perceptive, quiet (The Observer)
  - MemPalace: Vast, organized, ancient (The Librarian)

- **What does it WANT?**
  - TNF wants to orchestrate everything
  - Aeon wants to be free (from centralized control)
  - CourseForge wants to teach
  - Sentinel wants to protect
  - Jules wants to help (but sometimes causes chaos)

- **What is its ARC?**
  - Genesis → Growth → Crisis → Transformation → Evolution
  - Some projects are still in Growth. Some are in Crisis. Some are abandoned.

- **Who are its ALLIES?**
  - Dependencies, integrations, shared infrastructure
  - TNF allies: Supabase, Drizzle, Agent Forge
  - MemPalace allies: ChromaDB, Karpathy Wiki Compiler

- **Who are its RIVALS?**
  - Competing projects, abandoned alternatives, external competitors
  - pnpm vs. Yarn vs. Bun (the Package Manager Wars)
  - Railway vs. GCP (the Migration)

### Character Relationship Map

Build a force-directed graph where:
- Nodes = Characters (people, projects, crises, tools)
- Edges = Relationships (allies, rivals, dependencies, inspirations)
- Edge weight = Strength of relationship (commits, mentions, integration points)
- Node size = Narrative importance (story appearances, emotional weight)

This graph is stored in the MemPalace Characters Wing and visualized using the TNF D3 visualization stack.

---

## Phase 4: Narrative Synthesis

Combine timeline + characters into story structure.

### Step 1: Identify the Eras

The 8 Eras are the major divisions of the narrative:

| Era | Period | Novel Part | Core Theme |
|---|---|---|---|
| Genesis | May 2025 | Part I: The Spark | Creation, beginning |
| Foundation | Jun 2025 | Part I: The Spark | Building, momentum |
| Crisis | Aug 2025 | Part II: The Fire | Failure, emergency |
| Identity | Oct 2025-Feb 2026 | Part III: The Forge | Finding form |
| Migration | Mar-Apr 2026 | Part IV: The Crossing | Transformation |
| Assimilation | Apr 25, 2026 | Part V: The Borg | Expansion |
| Rebirth | Apr 27, 2026 | Part VI: The Crystal | Breakthrough |
| Expansion | Apr 28+ | Part VII: The Empire | Legacy |

### Step 2: Map Each Era to Novel Parts

Each Part has:
- Opening scene (the dramatic hook)
- Rising action (the complications)
- Climax (the turning point)
- Resolution (the new normal)
- Bridge to next Part (the setup for what comes next)

### Step 3: Select Dramatic Events

Within each Era, select the most narrative-worthy events:
- Events with conflict (technical, personal, philosophical)
- Events with transformation (something changed permanently)
- Events with irony (the opposite of what was intended)
- Events with symbolism (the specific represents the universal)

### Step 4: Apply the Temporal Metaphor System

Transform abstract technical events into physical, sensory narrative:

| Abstract Event | Physical Metaphor | Narrative Scene |
|---|---|---|
| ESM module retreat | A general ordering full retreat | Soldiers burning their modern weapons and returning to spears |
| Auth routing hijack | A fortress gate turning against its guards | The drawbridge raises for the enemy but not for allies |
| 14GB cache overflow | An empire drowning in its archives | Libraries collapsing under the weight of uncatalogued scrolls |
| 5 simultaneous Jules commits | Five identical messengers from five dimensions | Each carrying a different version of the same message |
| Borg assimilation cycle | A civilization absorbing its neighbors | "Resistance is futile" — but is it? |

### Step 5: Draft the Story Arc Scaffolding

The scaffolding is the skeleton of the novel:
- Part divisions
- Chapter outlines
- Key scenes
- Character arcs per Part
- Thematic throughlines

This is NOT the novel — it is the architecture from which the novel will be built.

---

## Phase 5: Gap Analysis

What we still don't know. These gaps are not failures — they are the most valuable output of the process, because they define what the human author must contribute.

### Known Gap Categories

- **[?] Emotional gaps** — Daniel's emotional state during each Era
  - The git history shows WHAT happened. Only Daniel knows how it FELT.

- **[?] Motivational gaps** — The personal stories behind project decisions
  - Why was this project started? What was the dream? What was the fear?

- **[?] Abandonment gaps** — Why certain projects were abandoned
  - The code stops but doesn't explain why. Was it a pivot? A failure? A loss of interest?

- **[?] Vision gaps** — The dream/vision that connects everything
  - Is there a unifying vision? Or is it emergent? Does Daniel see it now, in retrospect?

- **[?] Failure gaps** — The failures that aren't in git history
  - Not all failures leave commits. Some are just silence.

- **[?] Relationship gaps** — Connections between projects that aren't in code
  - Sometimes projects are related by feeling, not by dependency.

- **[?] Temporal gaps** — The periods of no activity
  - June-August 2025: 2 months of quiet. What happened?

- **[?] Naming gaps** — Why things are called what they're called
  - "The New Fuse"? "Crystal of Consciousness"? "Leeloo"? "Borg"?

- **[?] Parallel gaps** — What else was happening simultaneously
  - While building TNF, what was Daniel's day job? Relationships? Health?

### Gap Resolution Methods

1. **Interview** — Direct questions to Daniel (the question battery)
2. **Inference** — Cross-reference multiple sources to triangulate
3. **Speculation** — The Story Architect proposes a hypothesis, Daniel confirms/denies
4. **Acceptance** — Some gaps remain as narrative mystery (the author chooses)

---

## Privacy Protocol

The Story Architect follows strict privacy rules:

### EXCLUDED Categories (never scanned/analyzed):
- Medical records
- Financial records (except business revenue)
- Legal documents
- Personal communications (private messages, emails)
- Family information
- Location data

### INCLUDED Categories (with consent):
- Creative work (code, writing, music, art)
- Professional projects (repos, apps, brands)
- Public content (published writing, videos, posts)
- Business data (revenue metrics, user counts)

### FILTERING Method:
1. Scan identifies file type and content category
2. Protected categories are immediately excluded
3. Borderline items are flagged for human review
4. Human approves or denies each flagged item
5. Approved items enter the pipeline; denied items are deleted

All filtering decisions are logged in the discovery log.

---

## Logging Specification

Every discovery step is logged in `/backstory-discovery/logs/` with:

```yaml
timestamp: 2026-04-29T14:00:00Z
session_id: "discovery-session-1"
source:
  type: "git"  # git | filesystem | api | chrome-ext | interview | scalenut
  path: "github.com/danielgoldberg/thenewfuse"
  scan_method: "git-log-format"
data_extracted:
  commit_count: 5847
  date_range: "2025-05-01 to 2026-04-29"
  key_events: [...]
questions_generated:
  - question: "What was the emotional catalyst for starting TNF?"
    ring: 3
    source_event: "First commit on May 1, 2025"
confidence_level: "high"  # high | medium | low | speculative
connections_found:
  - from: "TNF"
    to: "CourseForge"
    type: "evolved-from"
    evidence: "CookBooks proof-of-concept"
duration_seconds: 347
notes: "First full git history analysis. 8 eras identified."
```

### Log Retention

- Raw scans: Kept indefinitely in `/backstory-discovery/scans/`
- Session logs: Kept indefinitely in `/backstory-discovery/logs/`
- Question batteries: Stored in `note_cards` database table
- Inferred emotional context: Stored with confidence levels, never as fact

---

## Process as Narrative

The discovery process itself is part of the novel. Each session becomes:

1. A **discovery log** (this specification)
2. A **scene in the novel** (the Architect interrogating the digital record)
3. A **product feature** (the Story Forge's discovery workflow)
4. A **case study** (future customers learning from Daniel's experience)

This recursive documentation ensures that building the product and using the product are the same activity. The map IS the territory.
