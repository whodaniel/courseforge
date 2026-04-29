# Chapter 14: Skills

## Teaching Claude Your Way of Working

Skills are persistent instruction sets that teach Claude how to work your way. A skill is a `SKILL.md` file plus optional resources — reference documents, scripts, code — that Claude loads on demand.

---

## 14.1 What Is a Skill?

```
Skill = SKILL.md (instructions)
      + resources/ (optional: reference files, scripts, templates)
```

Skills work across every Claude surface — Claude.ai, Claude Code, API, Chrome, Slack, Office. Create once, use everywhere.

| Skill Type | Who Creates | Example |
|------------|------------|---------|
| Built-in | Anthropic | Code review, data analysis |
| Company-specific | Your org's admin | Brand voice, security review |
| Individual | You | Personal writing style, project conventions |

---

## 14.2 Skill Anatomy

A `SKILL.md` file contains:

```markdown
---
name: brand-voice
description: Write in our company's brand voice
triggers:
  - marketing copy
  - blog post
  - social media
---

# Brand Voice Skill

## Tone
- Confident but not arrogant
- Direct, no jargon
- Second person ("you") for customer-facing content

## Rules
- Never use exclamation marks more than once per paragraph
- Always include a CTA in marketing copy
- Maximum 3 sentences per paragraph

## Reference
- See brand-guide-v3.pdf in resources/
```

Place the file and its `resources/` directory in your skill store. Claude loads it when the trigger matches.

---

## 14.3 Creating Skills

### Option A: Write Manually

1. Create a `SKILL.md` with frontmatter and instructions
2. Add reference files to a `resources/` subdirectory
3. Upload to your skill store (Claude.ai → Settings → Skills)

### Option B: Use the Skill-Creator Skill

Describe what you want in natural language. Claude generates the `SKILL.md` and suggests resources.

```
You: "Create a skill for writing security advisories. It should follow
      CVSS scoring format, include affected versions, and always add
      remediation steps."

Claude: [Generates SKILL.md with triggers, rules, and template]
```

---

## 14.4 Stacking Skills

Skills compose. For a single task, Claude can load multiple skills:

```
Task: Write a blog post about our new API feature
    → Loads: brand-voice skill
    → Loads: technical-writing skill
    → Loads: seo-optimization skill
```

Stack order matters. Later skills can override earlier ones. Put the most specific skill last.

---

## 14.5 Skills in the API

Load skills programmatically via the `skills` parameter:

```python
response = client.messages.create(
    model="claude-sonnet-4-20250514",
    max_tokens=2048,
    skills=[
        {"name": "brand-voice"},
        {"name": "legal-review"}
    ],
    messages=[{"role": "user", "content": "Draft our terms of service update"}]
)
```

Skills inject their instructions into the system prompt, consuming input tokens but ensuring consistent behavior.

---

## 14.6 Skills Across Surfaces

| Surface | How Skills Load | Configuration |
|---------|----------------|---------------|
| Claude.ai | Automatic on trigger match or manual selection | Settings → Skills |
| Claude Code | `AGENTS.md` references or CLI `--skill` flag | Project-level |
| API | `skills` parameter in request | Per-request |
| Chrome extension | Inherits account skills | Auto |
| Slack | Inherits account skills | Auto |
| Office add-ins | Inherits account skills | Auto |

---

## 14.7 Decision Tree: Skill vs. System Prompt vs. Custom Instructions

```
Need persistent behavior?
├── One-time context → System prompt (per-request)
├── Conversation-level preferences → Custom instructions (Claude.ai Projects)
├── Reusable across conversations & surfaces → Skill
├── Needs reference files / scripts → Skill (with resources/)
└── Multiple behaviors to compose → Stack of Skills
```

---

## 14.8 Skill Development Workflow

```
1. Identify the repeated pattern
   "I keep telling Claude to format API docs the same way"
2. Draft SKILL.md with rules and examples
3. Test in Claude.ai chat
4. Iterate on instructions (too vague → add specifics)
5. Add reference files to resources/
6. Share with team (company-specific skill)
7. Stack with complementary skills
8. Version and maintain
```

Developer docs: platform.claude.com/docs/en/agents-and-tools/agent-skills/overview

---

# Workbook

## EXERCISE

1. Write a `SKILL.md` for your personal code review preferences. Include triggers, rules, and a reference to your team's style guide.
2. Use the skill-creator skill to generate a skill for "writing customer-facing release notes." Review and edit the output.
3. Stack two skills in a Claude.ai conversation: a writing-style skill + a format skill. Verify both sets of rules are applied.
4. Call the API with the `skills` parameter and confirm the skill's instructions appear in the model's behavior.

## PLAN

Inventory the skills you need:

| Skill Name | Type | Triggers | Resources Needed | Priority |
|------------|------|----------|-----------------|----------|
| brand-voice | Company | marketing, blog, social | brand-guide.pdf | High |
| code-review | Individual | PR review, code feedback | style-guide.md | High |
| incident-report | Company | incident, postmortem | template.md | Medium |
| data-analysis | Built-in | analyze, charts, metrics | — | Low |
| api-docs | Company | API documentation | openapi.yaml | Medium |

## DECISION

Your team of 8 writers all need to follow the same brand voice. Each writer also has personal formatting preferences for different content types (blog vs. email vs. social).

**Skill architecture:**

| Layer | Skill | Scope | Shared? |
|-------|-------|-------|---------|
| Company | brand-voice | All writers | Yes (company-level) |
| Content type | blog-format | Blog writers | Team skill |
| Content type | email-format | All writers | Team skill |
| Individual | personal-style | Per writer | Private |

## CHECKLIST

- [ ] At least one SKILL.md created manually
- [ ] Skill tested in Claude.ai conversation
- [ ] Skill tested via API with `skills` parameter
- [ ] Skill-creator skill used to generate at least one skill
- [ ] Two skills stacked and both rule sets verified
- [ ] Reference files added to a skill's resources/
- [ ] Skill shared with at least one teammate (if applicable)

## ACTION ITEM

**This week**: Create your first skill — the one thing you find yourself repeating most often to Claude. Write the `SKILL.md`, add at least one reference file, and test it in two different surfaces (e.g., Claude.ai and API). Share it with a colleague if it's broadly useful.
