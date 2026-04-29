# Chapter 19: Connectors Directory

## Subtitle: Integrating Claude with 100+ Third-Party Tools via MCP

---

## 19.1 What Are Connectors?

Connectors are MCP-based integrations that let Claude interact directly with third-party tools and services. They transform Claude from a conversational assistant into an active participant in your existing workflows—reading, writing, and acting across your tool stack.

## 19.2 How Connectors Work

| Component | Role |
|-----------|------|
| MCP (Model Context Protocol) | Open protocol that standardizes how Claude communicates with external tools |
| Connector | An MCP server implementation for a specific third-party service |
| Claude | Acts as the MCP client, invoking tools based on user requests |
| Skills | Specialized capabilities that can leverage connectors for richer interactions |

## 19.3 Connector Categories

| Category | Example Connectors | Common Use Cases |
|----------|-------------------|-----------------|
| Productivity | Asana, Notion, Linear, Monday.com | Task management, project tracking |
| Communication | Slack, Intercom, Microsoft Teams | Messaging, notifications, support |
| Data | Google Drive, Airtable, Box | File access, database queries |
| Code | GitHub, GitLab, Bitbucket | PR reviews, issue tracking |
| Sales & Marketing | Salesforce, HubSpot, Marketo | CRM lookups, lead scoring |
| Financial Services | Plaid, Stripe, QuickBooks | Transaction analysis, reporting |
| Life Sciences | 10x Genomics, Benchling | Genomic data, lab workflows |
| Healthcare | Epic, Cerner | Patient data, clinical workflows |
| Education | Canvas, Blackboard | LMS integration, grading |
| Nonprofit | Blackbaud, DonorPerfect | Donation tracking, reporting |
| Design | Figma, Adobe Creative Cloud | Asset retrieval, design reviews |
| Health & Wellness | Fitbit, MyFitnessPal | Activity data, nutrition tracking |

## 19.4 Capability Levels

| Capability | Description | Example |
|-----------|-------------|---------|
| Interactive | Bidirectional real-time interaction | Slack: send messages, read threads |
| Read & Write | Full CRUD operations | Salesforce: create/update records |
| Read-only | Fetch data without modification | Google Drive: search and retrieve files |

## 19.5 Compatibility Matrix

| Platform | Connector Support |
|----------|------------------|
| Claude (claude.ai) | Full connector support |
| Claude Code | Connector access via MCP |
| Skills | Can invoke connectors within skill workflows |

## 19.6 Featured Connectors

| Connector | Category | Capability | Key Actions |
|-----------|----------|------------|-------------|
| Atlassian (Jira/Confluence) | Productivity | Read & Write | Create issues, search docs, update tickets |
| Slack | Communication | Interactive | Send messages, read channels, manage threads |
| Google Drive | Data | Read-only | Search files, read documents, list folders |
| Salesforce | Sales & Marketing | Read & Write | Query accounts, create opportunities, update leads |
| Airtable | Data | Read & Write | Read bases, create records, update fields |
| Asana | Productivity | Read & Write | Create tasks, update projects, list workspaces |
| GitHub | Code | Read & Write | List repos, create issues, review PRs |
| Notion | Productivity | Read & Write | Read pages, create databases, update content |
| Box | Data | Read-only | Browse files, download documents |
| Zapier | Productivity | Interactive | Trigger workflows, check zap status |
| HubSpot | Sales & Marketing | Read & Write | Manage contacts, deals, and tickets |
| Linear | Productivity | Read & Write | Create issues, update status, manage cycles |
| Intercom | Communication | Interactive | Read conversations, send replies, manage contacts |
| 10x Genomics | Life Sciences | Read-only | Access genomic datasets, query analyses |
| Benchling | Life Sciences | Read & Write | Read protocols, update entries, search sequences |
| Blackbaud | Nonprofit | Read & Write | Query constituents, manage gifts, run reports |

## 19.7 Decision Tree: Choosing a Connector

```
Need third-party integration?
├── Is there a pre-built connector?
│   ├── YES → Check capability level matches your needs
│   │   ├── Interactive needed? → Slack, Zapier, Intercom
│   │   ├── Read & Write needed? → Salesforce, Airtable, Notion
│   │   └── Read-only sufficient? → Google Drive, Box
│   └── NO → Build custom MCP server (see Appendix C)
├── Need multiple connectors?
│   └── Use Skills to orchestrate multi-connector workflows
└── Need admin controls?
    └── Enterprise: manage connector access per user/group
```

## 19.8 Connector Setup Workflow

| Step | Action | Detail |
|------|--------|--------|
| 1 | Navigate to Settings | claude.ai → Settings → Connectors |
| 2 | Browse or search | Find connector by name or category |
| 3 | Select connector | Review capabilities and permissions |
| 4 | Authenticate | Complete OAuth flow or enter API credentials |
| 5 | Set permissions | Choose Interactive, Read & Write, or Read-only |
| 6 | Enable | Toggle on for use in conversations |
| 7 | Test | Ask Claude to perform an action with the connector |

## 19.9 Submitting Your Own Connector

- Submit via the official Google Form on the Anthropic connectors page
- Must comply with MCP Directory Terms and Conditions
- Include: tool name, capability level, API documentation, auth method
- Review process typically takes 2–4 weeks

## 19.10 Admin Controls for Connectors

| Control | Description | Tier |
|---------|-------------|------|
| Enable/disable per connector | Turn specific connectors on/off | Enterprise |
| Per-user permissions | Control which users access which connectors | Enterprise |
| Permission level management | Set Read-only vs. Read & Write per connector | Enterprise |
| Audit logging | Track connector usage and actions | Enterprise |
| Custom connector approval | Require admin approval for new connectors | Enterprise |

## 19.11 Connector Best Practices

| Practice | Detail |
|----------|--------|
| Start with Read-only | Grant minimum permissions first, escalate as needed |
| Test in isolation | Verify each connector works before combining |
| Use Skills for orchestration | Skills can coordinate multiple connectors in sequence |
| Monitor usage | Track connector call volume and costs |
| Review permissions regularly | Audit connector access quarterly |
| Plan for failure | Build fallback workflows when connectors are unavailable |

---

## Workbook

### EXERCISE
List the top 5 third-party tools your team uses daily. For each, identify the connector capability level you'd need (Interactive, Read & Write, or Read-only) and map it to an existing connector from the directory.

### PLAN
Design a connector strategy for your organization. Which teams need which connectors? Create a phased rollout plan: Phase 1 (critical tools), Phase 2 (enhancement tools), Phase 3 (nice-to-have).

### CHECKLIST
- [ ] Identified all tools requiring Claude integration
- [ ] Verified connector availability for each tool
- [ ] Confirmed capability levels meet requirements
- [ ] Reviewed MCP Directory Terms and Conditions
- [ ] Submitted custom connector request if needed
- [ ] Configured admin controls for connector access
