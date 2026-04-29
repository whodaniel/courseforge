# Notation Reference — THE NEW FUSE

---

## Status Notations

Track the state of every story component.

| Symbol | Name | Meaning | Usage |
|--------|------|---------|-------|
| [✓] | Confirmed | Author has confirmed this as canon. It's real until revised. | `[✓] Protagonist is a system architect` |
| [?] | Unresolved | Open question. Needs resolution before the story can advance here. | `[?] What happens to the Oracle?` |
| [!] | Contradiction | Conflicts with established canon. Must be resolved — either the old or the new is wrong. | `[!] Card CHR-003 vs. Card EVT-002` |
| [→] | Implication | Logical consequence of a decision. Not stated by the author, deduced by the Architect. | `[→] If the Fuse is decentralized, there's no enforcer` |
| [⊕] | Connection | Links to another card or story element. Bidirectional. | `[⊕] CHR-001, WLD-002, THM-004` |
| [×] | Rejected | Author has explicitly rejected this. It's off the table (for now). | `[×] Protagonist dies at the end` |
| [∞] | Pattern | Recurring element detected across 3+ sessions or cards. The story is circling something. | `[∞] Transparency → Control` |
| [⚠] | Sensitive | Touches on author's personal material. Handle with care. Provocateur backs off. | `[⚠] CookBooks ecosystem details` |
| [🔒] | Locked | Canon. Cannot be changed without explicit author override. Overrides are logged. | `[🔒] The Fuse is a protocol, not a platform` |
| [🔄] | Revised | Previously confirmed, now updated. Previous version is archived, not deleted. | `[🔄] Antagonist motivation (was: power; now: preservation)` |

---

## Structural Notations

Priority and position within the narrative architecture.

| Code | Name | Meaning | Usage |
|------|------|---------|-------|
| [P1] | Critical Path | Must be resolved for the story to function. Blocks other work. | `[P1] Protagonist's core wound` |
| [P2] | High Priority | Important for coherence. Should be resolved within 2 sessions. | `[P2] Antagonist's righteous belief` |
| [P3] | Standard | Normal priority. Resolve as the story develops. | `[P3] Secondary character arcs` |
| [P4] | Supporting | Enhances the story but not blocking. Can wait. | `[P4] World-building details` |
| [P5] | Background | Texture and richness. Resolve when convenient. | `[P5] Minor character backstories` |
| [P6] | Nice-to-Have | Would improve the story but not required. | `[P6] Easter eggs and callbacks` |
| [P7] | Future | For sequel or later material. Park it. | `[P7] Post-resolution world state` |
| [P8] | Aspirational | Dream material. May never make it in. Archive it. | `[P8] Spin-off possibilities` |
| [B1] | Blocking | This item blocks progress on P1–P3 items. Resolve immediately. | `[B1] Timeline contradiction in Act II` |

---

## Character Notations

Shorthand for THE NEW FUSE character archetypes and named characters.

| Code | Character | Role | Status |
|------|-----------|------|--------|
| [ANT] | The Antagonist | Opposes the protagonist. Has a righteous grievance. | [?] Identity TBD |
| [ORC] | The Oracle | Knows more than they say. Speaks in fragments. | [?] Role TBD |
| [BOR] | The Borderlord | Controls the boundary between connected and disconnected. | [?] Role TBD |
| [PRI] | The Prince | Inherits power they didn't earn. Must prove or fall. | [?] Role TBD |
| [OCL] | Oracle Client | Depends on the Oracle's knowledge. Vulnerable. | [?] Role TBD |
| [BOL] | Borderlord Lieutenant | Enforces the boundary. Has their own agenda. | [?] Role TBD |
| [PAL] | The Palace | The established system. Institutional power. | [?] Role TBD |
| [SEN] | The Sentinel | Watches. Guards. Warns. May be compromised. | [?] Role TBD |
| [JUL] | Julian | Named character. Details TBD. | [?] Role TBD |
| [GEM] | Gemma | Named character. Details TBD. | [?] Role TBD |
| [CLD] | Cloud | Named character. Details TBD. | [?] Role TBD |
| [CTO] | The CTO | Technical authority. Implements the Architect's vision (or subverts it). | [?] Role TBD |

---

## Session Notations

Track which session an item was captured or discussed.

| Code | Meaning | Usage |
|------|---------|-------|
| [S1] | Session 1 | `[S1] First exploration of the Fuse` |
| [S2] | Session 2 | `[S2] Deepened character motivations` |
| [S3] | Session 3 | `[S3] First contradiction flagged` |
| [S#] | Session # | Pattern continues for all sessions |
| [BS-#] | Brainstorm Session # | `[BS-1] Generated antagonist concepts` |

---

## ScaleNut Notations

Market and positioning data from ScaleNut integration.

| Code | Name | Meaning | Usage |
|------|------|---------|-------|
| [SEO] | Search Optimization | Keywords, search terms, discoverable language. | `[SEO] "AI agent fiction" — 12K/mo` |
| [READ] | Readability | Flesch-Kincaid score and targets. | `[READ] Ch.3 = 72 (on target)` |
| [COMP] | Competitive Analysis | Positioning against comparable works. | `[COMP] vs. Daemon: more human, less thriller` |
| [AUD] | Audience | Persona development and targeting. | `[AUD] Primary: SWE who read fiction` |
| [AB] | A/B Test | Testing variant approaches. | `[AB] Chapter title: "The Protocol" vs. "Fuse #1"` |

---

## Combined Notation Examples

Complex items may carry multiple notations:

```
[✓][🔒][S1][P1] The Fuse is a protocol, not a platform
[?][⚠][S2][P2] What the CookBooks ecosystems actually do
[!][→][S3][B1] Timeline contradiction: Act II vs. CHR-004
[∞][⊕][S2][P3] Transparency → Control pattern (CHR-001, WLD-001, THM-003)
[×][S1][P8] Protagonist dies at the end
[🔄][🔒][S4][P1] Antagonist motivation: was power, now preservation
```

---

## Notation Application Rules

1. **Every card must have at least one status notation.** A card without status is an orphan.
2. **Status notations are applied by the Architect.** The author may override, but the Architect tracks.
3. **[⊕] connections must reference specific card IDs.** "Connected to stuff" is not a connection.
4. **[!] contradictions must reference the conflicting card ID.** Show both sides.
5. **[🔒] locks require author confirmation.** The Architect cannot lock unilaterally.
6. **[⚠] sensitive items limit Provocateur engagement.** Challenge gently, not aggressively.
7. **[∞] patterns require 3+ appearances before application.** One coincidence, two interesting, three a pattern.
8. **[🔄] revisions preserve the previous version.** Never overwrite — archive and append.
9. **[×] rejections are permanent unless the author explicitly reopens them.** The Architect does not resurrect rejected ideas uninvited.
10. **Combined notations are read left to right:** Status → Session → Priority. Example: `[✓][S1][P1]` = Confirmed in Session 1 at Critical Priority.

---

*Notation Reference v1.0 — THE NEW FUSE*
