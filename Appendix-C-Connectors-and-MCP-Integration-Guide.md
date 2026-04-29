# Appendix C: Connectors & MCP Integration Guide

## Subtitle: How MCP Works, Adding Connectors, and Building Custom MCP Servers

---

## C.1 How MCP Works

The Model Context Protocol (MCP) is an open protocol that standardizes how AI models communicate with external tools and data sources.

### MCP Architecture

```
Claude (MCP Client)
       │
       ▼
   MCP Protocol (JSON-RPC)
       │
       ▼
   MCP Server (Connector)
       │
       ▼
   Third-Party Service
   (Slack, Salesforce, etc.)
```

| Component | Role | Example |
|-----------|------|---------|
| MCP Client | Claude, acting as the protocol client | Claude in claude.ai |
| MCP Protocol | JSON-RPC based communication standard | Tool calls, results |
| MCP Server | Implementation for a specific service | Slack MCP connector |
| Third-party service | The actual external system | Slack API |

## C.2 MCP Protocol Basics

| Operation | Description |
|-----------|-------------|
| List tools | Discover available tools on a server |
| Call tool | Execute a specific tool with parameters |
| List resources | Discover available data resources |
| Read resource | Access a specific data resource |
| List prompts | Discover available prompt templates |

## C.3 How to Add Connectors in Claude.ai

| Step | Action | Detail |
|------|--------|--------|
| 1 | Navigate to Settings | Claude.ai → Settings → Connectors |
| 2 | Browse directory | Search or browse by category |
| 3 | Select connector | Click on desired integration |
| 4 | Authenticate | Follow OAuth/API key flow for that service |
| 5 | Configure permissions | Select Read-only, Read & Write, or Interactive |
| 6 | Enable | Toggle connector on for use in conversations |
| 7 | Test | Ask Claude to use the connector in a conversation |

## C.4 How to Build Your Own MCP Server

### Server Architecture

```python
# Example: Simple MCP server with FastMCP
from fastmcp import FastMCP

mcp = FastMCP("my-custom-server")

@mcp.tool()
def lookup_inventory(product_id: str) -> dict:
    """Look up inventory for a product."""
    # Your business logic here
    return {"product_id": product_id, "stock": 42}

@mcp.tool()
def create_order(product_id: str, quantity: int) -> dict:
    """Create a new order."""
    # Your business logic here
    return {"order_id": "ORD-123", "status": "created"}

if __name__ == "__main__":
    mcp.run()
```

### MCP Server Development Steps

| Step | Action | Detail |
|------|--------|--------|
| 1 | Choose framework | FastMCP (Python) or MCP SDK (Node/TypeScript) |
| 2 | Define tools | Specify name, description, input schema |
| 3 | Implement logic | Connect to your internal APIs/services |
| 4 | Add authentication | Implement required auth flows |
| 5 | Test locally | Use MCP inspector for testing |
| 6 | Deploy | Host your MCP server (cloud, on-prem) |
| 7 | Register | Add server URL in Claude.ai or Claude Code |

## C.5 Connector Categories & Examples

| Category | Connectors | Key Actions |
|----------|-----------|-------------|
| Productivity | Asana, Notion, Linear, Monday.com | Create tasks, update projects |
| Communication | Slack, Intercom, Teams | Send messages, read threads |
| Data & Storage | Google Drive, Airtable, Box | Read files, query databases |
| Code & Dev | GitHub, GitLab, Bitbucket | Create issues, review PRs |
| Sales & Marketing | Salesforce, HubSpot, Marketo | Manage leads, update deals |
| Financial | Plaid, Stripe, QuickBooks | Query transactions, process payments |
| Life Sciences | 10x Genomics, Benchling | Access genomic data, manage protocols |
| Healthcare | Epic, Cerner | Patient data access (compliance required) |
| Education | Canvas, Blackboard | LMS integration |
| Nonprofit | Blackbaud, DonorPerfect | Donation management |
| Design | Figma, Adobe Creative Cloud | Asset access |
| Health & Wellness | Fitbit, MyFitnessPal | Activity and nutrition data |

## C.6 Admin Controls for Connectors

| Control | Description | Tier |
|---------|-------------|------|
| Enable/disable per connector | Turn specific connectors on/off | Enterprise |
| Per-user permissions | Control which users access which connectors | Enterprise |
| Permission level management | Set Read-only vs. Read & Write per connector | Enterprise |
| Audit logging | Track connector usage and actions | Enterprise |
| Custom connector approval | Require admin approval for new connectors | Enterprise |

## C.7 Decision Tree: Build vs. Use Existing Connector

```
Need integration with a third-party tool?
├── Connector exists in directory?
│   ├── YES → Use existing connector
│   │   ├── Capability level matches? → Install
│   │   └── Capability too limited? → Extend or build custom
│   └── NO → Build custom MCP server
│       ├── Have API access? → Yes, build server
│       └── No API access? → Request integration from vendor
└── Need internal system integration?
    └── Always custom MCP server
        ├── Use FastMCP for Python backends
        └── Use MCP SDK for Node/TypeScript backends
```

## C.8 MCP Server Best Practices

| Practice | Detail |
|----------|--------|
| Minimal permissions | Each tool should have least-privilege access |
| Clear descriptions | Tool descriptions help Claude choose correctly |
| Input validation | Validate all inputs before executing |
| Error handling | Return meaningful errors Claude can understand |
| Rate limiting | Protect your services from overuse |
| Logging | Log all tool calls for audit and debugging |
| Versioning | Version your MCP server API for backward compatibility |

---

## Workbook

### EXERCISE
Build a simple MCP server using FastMCP with 3 tools relevant to your organization. Test it locally with the MCP inspector, then register it with Claude.ai.

### PLAN
Document all integrations your organization needs. Categorize each as: (1) Use existing connector, (2) Build custom MCP server, (3) Request from vendor. Prioritize by business impact.

### DECISION
Your team needs Salesforce integration. The Marketplace connector is read-only, but you need write access. Should you: (A) Extend the existing connector, (B) Build from scratch, or (C) Request write access from the connector publisher? Compare effort, timeline, and maintenance.

### CHECKLIST
- [ ] Existing connectors reviewed and installed as needed
- [ ] Custom MCP server needs identified
- [ ] FastMCP or MCP SDK selected for custom servers
- [ ] Admin controls configured for Enterprise tier
- [ ] MCP server development environment set up
