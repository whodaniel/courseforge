# Chapter 13: MCP Connector

## Connecting Claude to Everything

The MCP Connector lets you connect Claude to any remote MCP server without writing client code. Model Context Protocol (modelcontextprotocol.io) is the open standard that makes every SaaS app a tool Claude can use.

---

## 13.1 What Is MCP?

MCP (Model Context Protocol) is an open protocol that standardizes how AI models connect to external systems. Think of it as USB for AI — one connector standard, infinite devices.

```
Claude (API / Claude.ai / Cowork)
    │
    ▼
MCP Connector (Anthropic-hosted)
    │
    ▼
Remote MCP Server (third-party hosted)
    │
    ▼
SaaS App (Slack, Jira, Salesforce, ...)
```

You don't write client code. You don't host infrastructure. You just point Claude at an MCP server URL and authenticate.

---

## 13.2 Directory: 100+ Connectors

The MCP directory lists connectors built by third parties:

| Category | Connectors |
|----------|-----------|
| Communication | Slack, Microsoft Teams, Discord |
| Project Management | Jira, Asana, Linear, Trello, Notion |
| CRM | Salesforce, HubSpot |
| Storage | Google Drive, Dropbox, OneDrive, S3 |
| Databases | PostgreSQL, Snowflake, BigQuery |
| Dev Tools | GitHub, GitLab, PagerDuty |
| Productivity | Airtable, Zapier, Google Sheets |
| Finance | QuickBooks, Stripe |

Browse the full directory at modelcontextprotocol.io/servers.

---

## 13.3 Configuring a Connector

### In the API

```python
response = client.messages.create(
    model="claude-sonnet-4-20250514",
    max_tokens=1024,
    tools=[{
        "type": "mcp_connector",
        "server_name": "slack",
        "server_url": "https://mcp.slack.com/sse",
        "authorization": "Bearer xoxb-..."
    }],
    messages=[{"role": "user", "content": "List unread messages in #engineering"}]
)
```

### In Claude.ai / Cowork

1. Open Settings → Connectors
2. Click "Add Connector"
3. Select from directory or enter custom MCP server URL
4. Authenticate with OAuth or API key
5. Connector appears in your session's available tools

---

## 13.4 How Connectors Work

Each MCP server exposes three primitives:

| Primitive | What It Provides | Example |
|-----------|-----------------|---------|
| Tools | Actions Claude can perform | `send_message`, `create_issue`, `query_records` |
| Resources | Data Claude can read | `channel_history`, `ticket_details` |
| Prompts | Template instructions | `summarize_thread`, `triage_issue` |

Claude discovers available tools/resources at runtime. You don't pre-define them — the MCP server advertises them.

---

## 13.5 Admin Controls (Team/Enterprise)

| Control | Description |
|---------|-------------|
| Approve connectors | Admin must approve before team can use |
| Block connectors | Prevent specific servers from being added |
| Scope access | Limit which data fields a connector can reach |
| Audit logging | Track every MCP tool invocation |
| Per-user permissions | Different connectors for different roles |

---

## 13.6 Building Your Own MCP Server

If the directory doesn't have what you need, build it:

```python
from fastmcp import FastMCP

mcp = FastMCP("my-company-api")

@mcp.tool()
def get_customer(customer_id: str) -> dict:
    """Look up a customer by ID."""
    return db.customers.find_one(id=customer_id)

@mcp.tool()
def create_order(customer_id: str, items: list) -> dict:
    """Create a new order."""
    return db.orders.insert(customer_id=customer_id, items=items)

mcp.run()  # Starts SSE server
```

Deploy to any host. Register the URL with Claude as a custom connector.

---

## 13.7 Decision Tree: Connector vs. Client Tool

```
Need external system access?
├── Directory has a connector → Use MCP Connector (zero code)
├── Need custom logic on internal API → Build MCP Server → Register as Connector
├── Simple, one-off API call → Client tool (function_calling)
├── Need full control over execution → Client tool
└── Want it available across Claude.ai + API + Cowork → MCP Server
```

---

## 13.8 Security Model

| Layer | Responsibility |
|-------|---------------|
| Authentication | You provide OAuth token or API key per connector |
| Authorization | MCP server enforces what actions are allowed |
| Data in transit | TLS (HTTPS) required for all remote MCP servers |
| Admin gating | Team/Enterprise admins control connector approval |
| Execution | Third-party server runs the tool; Anthropic proxies the request |

**Key principle**: Claude never stores your connector credentials. Auth tokens are passed through to the MCP server at request time.

---

# Workbook

## EXERCISE

1. Browse the MCP directory at modelcontextprotocol.io/servers. List three connectors relevant to your workflow.
2. In Claude.ai or Cowork, add the Slack connector. Authenticate and ask Claude to list recent messages in a channel.
3. Via the API, configure an MCP connector for Google Drive. Ask Claude to list files in a shared folder.
4. Build a custom MCP server using FastMCP (Python) with two tools. Deploy it locally and register it as a connector.

## PLAN

Map your external systems to MCP connectors:

| System | Directory Connector? | Custom Server Needed? | Priority |
|--------|---------------------|----------------------|----------|
| Slack | ✓ Yes | No | High |
| Jira | ✓ Yes | No | High |
| Internal CRM | — No | Yes | Medium |
| Snowflake | ✓ Yes | No | Low |
| Custom API | — No | Yes | Medium |

## DECISION

Your team uses Slack, Jira, and a proprietary inventory API. You want Claude to triage Slack messages, update Jira tickets, and check stock levels.

**Approach:**

| System | Strategy | Effort |
|--------|----------|--------|
| Slack | Use directory MCP connector | 10 min |
| Jira | Use directory MCP connector | 10 min |
| Inventory API | Build custom MCP server with FastMCP | 2–4 hours |

## CHECKLIST

- [ ] Browsed MCP directory and identified relevant connectors
- [ ] At least one directory connector installed and tested
- [ ] API-based MCP connector call successful
- [ ] Custom MCP server built and deployed (even locally)
- [ ] Custom server registered as connector in Claude.ai or API
- [ ] Admin controls reviewed (if Team/Enterprise)
- [ ] Authentication credentials stored securely (env vars, not code)

## ACTION ITEM

**This week**: Install two directory connectors for your most-used SaaS tools. Test each with a simple query. If you have an internal API, start building a custom MCP server with FastMCP — even a single tool is valuable. Deploy it and register the URL with Claude.
