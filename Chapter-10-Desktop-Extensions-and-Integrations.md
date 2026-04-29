# Chapter 10: Desktop Extensions & Integrations

## Chrome, Slack, Office

Claude extends beyond the desktop app into the tools you already use. Extensions and integrations bring Claude's capabilities into your browser, messaging, and office suite — with skills working consistently across every surface.

---

## 10.1 Extension & Integration Catalog

| Integration | Platform | What It Does | Install From |
|-------------|----------|-------------|--------------|
| Claude for Chrome | Chrome browser | Summarize pages, draft emails, explain selected text | Chrome Web Store |
| Claude for Slack | Slack workspace | /claude command, thread replies, channel monitoring | Slack App Marketplace |
| Claude for Excel | Microsoft Excel | Formula generation, data analysis, chart suggestions | Office Add-in Store |
| Claude for PowerPoint | Microsoft PowerPoint | Slide content, layout suggestions, speaker notes | Office Add-in Store |
| Claude for Word | Microsoft Word | Draft, edit, summarize, reformat documents (beta) | Office Add-in Store |

---

## 10.2 Claude for Chrome

The browser extension embeds Claude into your web workflow:

| Action | How | Example |
|--------|-----|---------|
| Summarize page | Right-click, then Summarize with Claude | Condense a 5,000-word article |
| Explain selection | Highlight text, then Explain with Claude | Decode a technical spec |
| Draft reply | Click into a text field, then Draft with Claude | Write a Gmail response |
| Ask about page | Click extension icon, type question | What is the main argument here? |

**Permissions**: The extension reads the active tab content only when you trigger an action. No passive surveillance.

**Configuration**: Set default behavior (summarize style, response length) in extension options.

---

## 10.3 Claude for Slack

Add Claude to any Slack workspace from the App Marketplace. Once installed:

| Command | Purpose | Example |
|---------|---------|---------|
| /claude [question] | Ask in any channel | /claude what does this error mean? |
| @Claude [message] | Mention in thread | @Claude summarize this thread |
| DM with Claude | Private conversation | Open DM with Claude app |

**Admin controls (Team/Enterprise):**

- Restrict which channels Claude can respond in
- Set rate limits per user
- Enable/disable thread summarization
- Audit log of all Claude interactions

**Decision Tree: Slack Integration Scope**

```
Adding Claude to Slack?
├── Single user, personal workspace → Install, default settings
├── Small team, open channels → Install, enable in specific channels
├── Large org, sensitive channels → Install, admin-restrict to approved channels
└── Compliance required → Enterprise plan + audit logging enabled
```

---

## 10.4 Claude for Office

### Excel

| Capability | How to Invoke | Result |
|-----------|---------------|--------|
| Formula generation | Describe what you need in natural language | Claude writes the formula |
| Data analysis | Select range, then Analyze with Claude | Summary statistics, trends |
| Chart suggestions | Visualize this data | Recommended chart type and implementation |
| Data cleanup | Standardize these addresses | Transformed data in new column |

### PowerPoint

| Capability | How to Invoke | Result |
|-----------|---------------|--------|
| Slide content | Create 5 slides about Q4 results | Drafted slides with bullet points |
| Layout suggestions | Improve this slide layout | Restructured content |
| Speaker notes | Generate speaker notes for this deck | Notes per slide |

### Word (Beta)

| Capability | How to Invoke | Result |
|-----------|---------------|--------|
| Draft document | Describe document type and content | Generated draft |
| Edit and revise | Select text, then Make more concise | Revised selection |
| Summarize | Summarize this document | Key points extracted |
| Reformat | Convert to bullet points | Reformatted content |

---

## 10.5 Skills Across Surfaces

Skills (Chapter 14) work everywhere — Chrome, Slack, Office, Claude.ai, and Claude Code. A skill you create for brand voice applies identically whether you are drafting in Word or responding in Slack.

```
Skill created in Claude.ai
  → Available in Chrome extension
    → Available in Slack /claude
      → Available in Office add-ins
        → Available in Claude Code
```

This cross-surface consistency is the key architectural advantage. You teach Claude once; it works everywhere.

---

## 10.6 Comparison: Which Integration When?

| Need | Best Integration | Why |
|------|-----------------|-----|
| Summarize a webpage | Chrome | Direct page access |
| Answer team questions | Slack | Collaborative, in-context |
| Spreadsheet work | Excel | Native cell access |
| Presentation drafting | PowerPoint | Direct slide manipulation |
| Document editing | Word | Inline editing (beta) |
| Multi-step, cross-app | Claude.ai or Cowork | Orchestration across tools |

---

# Workbook

## EXERCISE

1. Install Claude for Chrome. Navigate to a long article and use Summarize with Claude. Verify accuracy by checking two claims.
2. Add Claude to a Slack workspace. Use /claude to ask a question and @Claude in a thread for follow-up.
3. In Excel, select a data range and ask Claude to generate a formula. Apply the formula and verify the result.
4. In PowerPoint, ask Claude to generate speaker notes for an existing deck.
5. In Word (beta), draft a one-page memo using Claude.

## PLAN

Map your daily tool usage to Claude integrations:

| Time Block | Tool | Claude Integration | Task |
|------------|------|--------------------|------|
| Morning email | Chrome | Draft with Claude | Email replies |
| Standup | Slack | /claude | Quick lookups |
| Data work | Excel | Formula generation | Complex formulas |
| Deck review | PowerPoint | Speaker notes | Prep for meeting |
| Doc writing | Word | Draft and edit | Report sections |

## DECISION

Your marketing team lives in Slack and Google Docs. They need Claude for channel Q&A and document drafting. The finance team needs Claude in Excel only. Both teams share one Slack workspace.

**How do you deploy?**

| Team | Integration | Admin Setting |
|------|------------|---------------|
| Marketing | Slack (all channels) + Chrome | No restrictions |
| Finance | Slack (#finance only) + Excel | Restrict Claude to #finance channel |

## CHECKLIST

- [ ] Claude for Chrome installed and tested on 3+ websites
- [ ] Claude for Slack added to workspace; /claude and @Claude tested
- [ ] Claude for Excel installed; formula generation verified
- [ ] Claude for PowerPoint installed; speaker notes generated
- [ ] Claude for Word installed (if beta access available)
- [ ] At least one Skill verified working across two different surfaces
- [ ] Admin controls configured for Slack channel restrictions (if applicable)

## ACTION ITEM

**This week**: Install the two integrations you use most (likely Chrome + Slack or Chrome + Excel). Complete at least one real task in each. Verify that a skill you have set up works in both surfaces. If you are a team admin, configure channel restrictions for Slack.
