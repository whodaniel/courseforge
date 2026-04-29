# Chapter 15: Plugins

## Bundling Skills, Connectors & Sub-Agents

Plugins are pre-packaged bundles of skills, connectors, and sub-agents that customize Claude for a specific team or role. They're the highest-level composition primitive in the Anthropic ecosystem.

---

## 15.1 What Is a Plugin?

```
Plugin = Skills (instruction sets)
       + Connectors (external system access)
       + Sub-agents (specialized agent instances)
```

A plugin is a single installable unit that wires together everything Claude needs for a domain. One click, fully configured.

---

## 15.2 Pre-Built Plugins

| Plugin | Creator | Bundles | Best For |
|--------|---------|---------|----------|
| Brand Voice | Tribe AI | Brand style skill + copy connectors (social, CMS) | Marketing teams |
| Legal | Anthropic | Contract review skill + DMS connector + legal sub-agent | Legal operations |
| Finance | Anthropic | Spreadsheet skill + ERP connector + FP&A sub-agent | Finance teams |

Install from the Plugin Marketplace in Claude.ai → Settings → Plugins.

---

## 15.3 Plugin Architecture

```
┌─────────────────────────────────────┐
│            Plugin                    │
│                                      │
│  ┌──────────┐  ┌──────────┐         │
│  │  Skill 1 │  │  Skill 2 │  ...    │
│  └──────────┘  └──────────┘         │
│                                      │
│  ┌──────────┐  ┌──────────┐         │
│  │Connector1│  │Connector2│  ...    │
│  └──────────┘  └──────────┘         │
│                                      │
│  ┌──────────┐  ┌──────────┐         │
│  │Sub-agent1│  │Sub-agent2│  ...    │
│  └──────────┘  └──────────┘         │
│                                      │
└─────────────────────────────────────┘
```

**Skills** provide instructions. **Connectors** provide data access. **Sub-agents** provide specialized reasoning loops. Together, they form a complete domain solution.

---

## 15.4 Sub-Agents in Plugins

Sub-agents are scoped agent instances that handle specific tasks within the plugin's domain:

| Sub-Agent Example | Plugin | What It Does |
|-------------------|--------|-------------|
| Contract reviewer | Legal | Analyzes clauses, flags risks, suggests edits |
| Compliance checker | Legal | Verifies text against regulatory requirements |
| Forecast generator | Finance | Runs projection models, generates scenarios |
| Variance analyzer | Finance | Compares actuals vs. budget, explains gaps |
| Copy optimizer | Brand Voice | A/B tests headlines, scores brand alignment |

Sub-agents run as nested agentic loops within the parent Claude session.

---

## 15.5 Admin Controls (Enterprise)

| Control | Description |
|---------|-------------|
| Private marketplace | Create a curated plugin catalog for your org |
| Plugin approval | Admins must approve before team can install |
| Connector scoping | Limit which data sub-agents can access |
| Spend controls | Cap per-plugin token consumption |
| Audit logging | Full trace of plugin actions and sub-agent calls |

Enterprise admins can build a private marketplace with internal plugins that are invisible to other organizations.

---

## 15.6 Creating Custom Plugins

### For Your Team

1. Define the skills your team needs
2. Identify required connectors
3. Design sub-agents for complex workflows
4. Package into a plugin manifest
5. Publish to your org's marketplace (Enterprise) or share the config

### Plugin Manifest Structure

```yaml
name: customer-success
description: Plugin for customer success teams
version: 1.0.0
skills:
  - customer-communication
  - churn-analysis
connectors:
  - salesforce
  - zendesk
  - slack
sub_agents:
  - name: health-score
    description: Analyze account health and predict churn risk
  - name: outreach-drafter
    description: Draft personalized outreach based on account data
```

---

## 15.7 Decision Tree: Plugin vs. Skill vs. Connector

```
Need to customize Claude?
├── Single behavior change → Skill
├── Need external data access → Connector
├── Need behavior + data + specialized agent → Plugin
├── Whole team needs the same setup → Plugin (shared)
├── Just you, reusable pattern → Skill
└── Enterprise compliance + private catalog → Plugin + admin controls
```

---

## 15.8 Plugin vs. Alternatives Comparison

| Aspect | Skill Only | Skill + Connector | Full Plugin |
|--------|-----------|-------------------|-------------|
| Setup effort | Low | Medium | Medium-High |
| Team shareable | Yes | Yes | Yes |
| Includes sub-agents | No | No | Yes |
| Marketplace listing | No | No | Yes (Enterprise) |
| Admin controls | Limited | Per-connector | Full scope |
| Best for | Individual workflows | Data-dependent tasks | Domain solutions |

---

# Workbook

## EXERCISE

1. Install the Brand Voice plugin from the Plugin Marketplace. Test it by asking Claude to write a product description.
2. Install the Legal plugin. Upload a contract and ask the sub-agent to flag risky clauses.
3. Draft a plugin manifest for your team's domain (use the YAML structure above). Include at least one skill, one connector, and one sub-agent.
4. If on Enterprise, publish the plugin to your private marketplace and have a teammate install it.

## PLAN

Design a plugin for your team:

| Component | Name | Purpose |
|-----------|------|---------|
| Skill 1 | ticket-triage | Classify and prioritize incoming tickets |
| Skill 2 | response-template | Generate consistent customer responses |
| Connector 1 | zendesk | Read/write tickets |
| Connector 2 | slack | Post updates to #support channel |
| Sub-agent 1 | sentiment-analyzer | Detect escalation risk in customer messages |
| Sub-agent 2 | knowledge-fetcher | Find relevant KB articles for the issue |

## DECISION

Your 20-person support team needs consistent ticket triage, response templates, and escalation detection. You're on the Enterprise plan.

**Approach:**

| Decision | Choice | Rationale |
|----------|--------|-----------|
| Build or buy? | Build custom plugin | No pre-built plugin matches support workflow |
| Share method | Private marketplace | Enterprise feature, controlled rollout |
| Sub-agents | sentiment-analyzer + knowledge-fetcher | Both critical for support quality |
| Admin controls | Approve before install + connector scoping | Zendesk access limited to ticket fields |

## CHECKLIST

- [ ] At least one pre-built plugin installed and tested
- [ ] Plugin's sub-agent invoked and output reviewed
- [ ] Custom plugin manifest drafted (YAML)
- [ ] Skills for the plugin defined in SKILL.md files
- [ ] Connectors for the plugin identified and tested individually
- [ ] Sub-agent specifications written
- [ ] Plugin tested with a real workflow end-to-end
- [ ] Published to private marketplace (if Enterprise)

## ACTION ITEM

**This week**: Install one pre-built plugin relevant to your role. Test its sub-agent capabilities. Then draft a plugin manifest for your team's most common domain — even if you don't publish it yet, the act of defining skills + connectors + sub-agents clarifies what your team needs from Claude.
