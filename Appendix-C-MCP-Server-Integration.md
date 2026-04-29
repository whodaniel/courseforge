# Appendix C: MCP Server Integration Guide

## Model Context Protocol with Google AI

Google Cloud now provides **50+ fully managed MCP servers** for connecting agents to Cloud services. MCP (Model Context Protocol) is the standard for giving AI agents access to external tools and data sources.

---

## What is MCP?

MCP is a protocol that allows AI agents to:
- **Discover** available tools and data sources
- **Call** tools with structured parameters
- **Receive** results in a standardized format

```
┌─────────┐     MCP      ┌──────────────┐
│  Agent   │◄────────────►│  MCP Server   │
│ (Client) │              │  (Connector)  │
└─────────┘              └──────┬───────┘
                                 │
                          ┌──────▼───────┐
                          │  External     │
                          │  Service      │
                          │  (BigQuery,   │
                          │   Salesforce, │
                          │   etc.)       │
                          └──────────────┘
```

---

## Google-Managed MCP Servers (Selected)

| Service | MCP Server | What It Provides |
|---|---|---|
| **BigQuery** | `@google-cloud/mcp-bigquery` | Query data, list tables, get schemas |
| **Cloud Storage** | `@google-cloud/mcp-storage` | Read/write files in GCS buckets |
| **Firestore** | `@google-cloud/mcp-firestore` | CRUD operations on Firestore documents |
| **Pub/Sub** | `@google-cloud/mcp-pubsub` | Publish/subscribe to event streams |
| **Cloud SQL** | `@google-cloud/mcp-cloudsql` | Query relational databases |
| **Calendar** | `@google-cloud/mcp-calendar` | Manage calendar events |
| **Gmail** | `@google-cloud/mcp-gmail` | Send and read email |
| **Drive** | `@google-cloud/mcp-drive` | Access Google Drive files |
| **Maps** | `@google-cloud/mcp-maps` | Geocoding, directions, places |

*50+ servers available. See the full list in the Agent Platform documentation.*

---

## Configuring MCP in Gemini CLI

```json
// ~/.gemini/mcp_config.json
{
  "mcpServers": {
    "bigquery": {
      "command": "npx",
      "args": ["-y", "@google-cloud/mcp-bigquery"],
      "env": {
        "GOOGLE_CLOUD_PROJECT": "my-project"
      }
    },
    "storage": {
      "command": "npx",
      "args": ["-y", "@google-cloud/mcp-storage"],
      "env": {
        "GOOGLE_CLOUD_PROJECT": "my-project"
      }
    }
  }
}
```

---

## Configuring MCP in Gemini Code Assist

```json
// .vscode/mcp.json (for Code Assist agent mode)
{
  "mcpServers": {
    "bigquery": {
      "command": "npx",
      "args": ["-y", "@google-cloud/mcp-bigquery"]
    }
  }
}
```

---

## Configuring MCP in ADK

```python
from google.cloud.agentplatform import MCPTool

bigquery_tool = MCPTool.from_server(
    name="bigquery",
    server_config={
        "command": "npx",
        "args": ["-y", "@google-cloud/mcp-bigquery"],
        "env": {"GOOGLE_CLOUD_PROJECT": "my-project"},
    },
)

agent = Agent(
    name="data_analyst",
    model="gemini-3.1-pro-preview",
    instruction="Analyze data using BigQuery.",
    tools=[bigquery_tool],
)
```

---

## Building Custom MCP Servers

For your own services and APIs, you can build custom MCP servers:

```python
# Using the MCP Python SDK
from mcp.server import Server

server = Server("my-custom-api")

@server.tool()
async def get_customer(customer_id: str) -> dict:
    """Get customer details by ID"""
    # Your custom logic here
    return await fetch_customer(customer_id)

@server.tool()
async def create_order(customer_id: str, items: list) -> dict:
    """Create a new order for a customer"""
    # Your custom logic here
    return await place_order(customer_id, items)
```

---

## Pro Tips

1. **Use Google-managed MCP servers when available.** They're maintained, secured, and optimized for the Google Cloud ecosystem.

2. **Build custom MCP servers for internal APIs.** This is how you give agents access to your proprietary systems — CRM, ERP, internal tools.

3. **Test MCP servers independently.** Before connecting to an agent, test your MCP server with simple tool calls to verify it works correctly.

4. **Secure MCP connections.** Use VPC Service Controls and proper authentication for MCP servers accessing sensitive data.
