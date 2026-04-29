# Note Card Template — THE NEW FUSE

---

## Card Format

Every note card follows this structure:

```yaml
---
id: [CATEGORY]-[NUMBER]
category: [CHARACTER|WORLD|EVENT|THEME|STRUCTURE|ASSET|PROCESS|SCALENUT]
status: [✓|?|!|×|🔒|🔄]
session: [S#]
created: [YYYY-MM-DD]
revised: [YYYY-MM-DD or N/A]
locked: [true|false]
---

# [TOPIC]

## Question
[The question that was asked]

## Answer
[The author's response — exact words when possible]

## Implications
[What this answer means — written by the Architect]

## Connections
[Links to other cards: ⊕ CARD-ID]

## Unresolved
[Open questions remaining from this answer]

## Notation
[Symbol flags: ∞ ⚠ → etc.]
```

---

## Card Categories

| Category | Code | Description |
|----------|------|-------------|
| CHARACTER | CHR | People, entities, agents who act in the story |
| WORLD | WLD | Settings, rules, systems, geographies |
| EVENT | EVT | Things that happen, plot points, turning points |
| THEME | THM | Recurring ideas, symbolic material, subtext |
| STRUCTURE | STR | Architecture, pacing, scene maps, narrative design |
| ASSET | AST | Real-world projects/experiences that inform the fiction |
| PROCESS | PRC | Writing process, methodology, meta-narrative |
| SCALENUT | SCN | Market research, SEO, competitive analysis, audience |

---

## Example Cards

### Example 1: CHARACTER Card

```yaml
---
id: CHR-001
category: CHARACTER
status: ✓
session: S1
created: 2026-04-29
revised: N/A
locked: true
---

# The Architect (Protagonist)

## Question
What does the protagonist of THE NEW FUSE want?

## Answer
He wants to build a system that makes thinking visible — a framework where agents
don't just execute tasks but reveal the structure of thought itself. He believes
that if you can see how thinking works, you can make it better. The New Fuse is
that system. It's his life's work compressed into a protocol.

## Implications
→ The protagonist's desire is essentially about TRANSPARENCY as power. If thinking
  is visible, it's also CONTROLLABLE. This is the contradiction he hasn't faced.
→ His identity is fused with the system — if the system fails, he fails. There's
  no separation between builder and built.
⊕ This mirrors the real-world asset of the author's actual frameworks — the story
  is processing the experience of having your thinking become your product.

## Connections
⊕ WLD-001 (The Fuse as world-system)
⊕ AST-001 (Author's framework projects)
⊕ THM-003 (Transparency vs. Control)

## Unresolved
? What happens when the system reveals something the protagonist doesn't want seen?
? Who else has access to the visibility the system creates?
? Is the protagonist aware of the control implication, or is that his blind spot?

## Notation
∞ Transparency as power (recurring)
⚠ Personal material — author's frameworks
→ Control emerges from visibility
```

### Example 2: WORLD Card

```yaml
---
id: WLD-001
category: WORLD
status: ✓
session: S1
created: 2026-04-29
revised: N/A
locked: false
---

# The Fuse (World-System)

## Question
What are the rules of the world? What is the Fuse?

## Answer
The Fuse is a protocol — a way for autonomous agents to communicate, coordinate,
and create together without central control. It's not a platform (that's the old
model). It's not a tool (tools are operated). It's a LIVING SYSTEM that grows
by connecting. The rule is: anything that can connect, will. Anything that
won't connect, dies.

## Implications
→ This is a Darwinian world — connection = survival. Disconnection = death.
→ The world has no CENTER, which means no single point of failure — but also
  no single point of accountability.
⊕ This mirrors real decentralized systems (the web, crypto, open source) but
  dramatizes the existential stakes of connection vs. isolation.
! This contradicts the idea of an "Architect" — if the system has no center,
  how can there be a creator? Is the protagonist a founder or a fossil?

## Connections
⊕ CHR-001 (The Architect)
⊕ THM-001 (Connection as survival)
⊕ AST-003 (Author's distributed systems work)

## Unresolved
? Who enforces the "connect or die" rule? Is it natural law or imposed?
? What does "die" mean for an agent? Deletion? Irrelevance? Something else?
? Can the Fuse be gamed? Can something pretend to connect?

## Notation
! Centralized creator in a decentralized world — contradiction flagged
∞ Connection as survival (echoes in multiple answers)
→ Accountability gap in distributed systems
```

### Example 3: ASSET Card

```yaml
---
id: AST-001
category: ASSET
status: ?
session: S1
created: 2026-04-29
revised: N/A
locked: false
---

# CookBooks Ecosystem

## Question
What real-world projects inform the story? Tell me about CookBooks.

## Answer
CookBooks are structured knowledge systems — three separate ecosystems that each
take a different approach to organizing and sharing information. They're alive,
they're being built, and they represent three philosophies of how knowledge
should flow. I don't want to get too specific yet because they're still evolving.

## Implications
⚠ Author is protective of this asset — hesitation noted. This is where the
  personal and fictional overlap most directly.
→ Three ecosystems = three philosophies = three possible futures. This is
  structural gold for the novel.
⊕ The "three paths" structure maps directly to Book One, Part III: The CookBooks.
! If the ecosystems are still evolving, dramatizing them now risks being outdated
  by publication. Need a strategy for this.

## Connections
⊕ CHR-001 (The Architect — likely built these)
⊕ WLD-001 (The Fuse — CookBooks may beFuse applications)
⊕ STR-002 (Book One structure — Part III)

## Unresolved
? What are the three philosophies? Name them.
? Which one "wins"? Or is the point that none should?
? What happens when the three ecosystems collide?
⚠ What is the author protecting by not being specific?

## Notation
⚠ Sensitive — author hesitated
→ Three philosophies = three narrative paths
⊕ Direct mapping to Book One structure
```

---

## Card ID Assignment

Cards are numbered sequentially within each category:

- CHR-001, CHR-002, CHR-003...
- WLD-001, WLD-002, WLD-003...
- EVT-001, EVT-002, EVT-003...
- THM-001, THM-002, THM-003...
- STR-001, STR-002, STR-003...
- AST-001, AST-002, AST-003...
- PRC-001, PRC-002, PRC-003...
- SCN-001, SCN-002, SCN-003...

---

## Card Lifecycle

1. **Created** — During CAPTURE phase, status [?]
2. **Confirmed** — Author validates, status [✓]
3. **Connected** — Links to other cards established, ⊕ added
4. **Challenged** — Provocateur tests the answer, result noted
5. **Locked** — Canon, status [🔒], cannot change without override
6. **Revised** — Author updates with new information, status [🔄], previous version archived
7. **Contradicted** — New information conflicts, status [!], resolution required

Cards never move backward. A locked card can be revised, but the lock history is preserved.

---

*Note Card System v1.0 — THE NEW FUSE*
