# Ch 14: MCP (Model Context Protocol)

## Subtitle: The Universal Connector — Giving AI Models Access to Tools and Data

---

### What is MCP?

The Model Context Protocol (MCP) is an open protocol that standardizes how AI models connect to external tools, data sources, and services. Think of it as "USB for AI" — a universal plug that lets any model use any tool.

| Property | Detail |
|---|---|
| Protocol | JSON-RPC 2.0 over stdio or HTTP+SSE |
| Created by | Anthropic (open-sourced 2024) |
| Adopted by | Claude, Cursor, Windsurf, Zed, and others |
| SDKs | Python (FastMCP), TypeScript (MCP SDK) |
| Key Abstractions | Servers, Clients, Tools, Resources, Prompts |

---

### Architecture

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│  MCP Client  │────▶│  MCP Server  │────▶│  Data/Tool  │
│  (AI Model)  │     │  (Connector) │     │  (External) │
└─────────────┘     └─────────────┘     └─────────────┘

MCP Client: Consumes tools (runs inside AI app)
MCP Server: Exposes tools (wraps external service)
Transport: stdio (local) or HTTP+SSE (remote)
```

| MCP Primitive | Purpose | Example |
|---|---|---|
| **Tools** | Functions the model can call | `search_web`, `read_file`, `query_db` |
| **Resources** | Data the model can read | File contents, DB schemas, API responses |
| **Prompts** | Reusable prompt templates | "Review this code", "Summarize this doc" |

---

### Building an MCP Server (Python FastMCP)

```bash
pip install fastmcp
```

```python
from fastmcp import FastMCP

mcp = FastMCP("my-tools")

@mcp.tool()
def search_documents(query: str, limit: int = 5) -> list[dict]:
    """Search internal documents for relevant information."""
    results = vector_store.search(query, top_k=limit)
    return [{"title": r.title, "content": r.text, "score": r.score} for r in results]

@mcp.tool()
def query_database(sql: str) -> list[dict]:
    """Run a SQL query against the analytics database. Read-only."""
    if not sql.strip().upper().startswith("SELECT"):
        raise ValueError("Only SELECT queries allowed")
    return db.execute(sql).fetchall()

@mcp.resource("schema://analytics")
def get_schema() -> str:
    """Return the analytics database schema."""
    return db.get_schema()

@mcp.prompt()
def review_code(code: str) -> str:
    """Generate a code review prompt."""
    return f"Review this code for bugs, style issues, and improvements:\n\n{code}"

if __name__ == "__main__":
    mcp.run()  # Runs as stdio transport by default
```

---

### Building an MCP Server (TypeScript SDK)

```bash
npm install @modelcontextprotocol/sdk
```

```typescript
import { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";
import { z } from "zod";

const server = new McpServer({ name: "my-tools", version: "1.0.0" });

server.tool("search_documents", { query: z.string(), limit: z.number().default(5) },
  async ({ query, limit }) => ({
    content: [{ type: "text", text: JSON.stringify(await searchIndex(query, limit)) }]
  })
);

const transport = new StdioServerTransport();
await server.connect(transport);
```

---

### Consuming MCP Servers

```python
# Using MCP client in Python
from mcp import ClientSession, StdioServerParameters
from mcp.client.stdio import stdio_client

server_params = StdioServerParameters(command="python", args=["my_mcp_server.py"])

async with stdio_client(server_params) as (read, write):
    async with ClientSession(read, write) as session:
        await session.initialize()
        tools = await session.list_tools()
        result = await session.call_tool("search_documents", {"query": "RAG patterns"})
```

---

### MCP in Production Tools

| Tool | MCP Role | How It Works |
|---|---|---|
| Claude Desktop | MCP Client | Connects to user-configured MCP servers |
| Cursor | MCP Client | Uses MCP tools in code generation |
| Windsurf | MCP Client | MCP servers for codebase context |
| Zed | MCP Client | MCP for code assistance |

```json
// Claude Desktop config: ~/Library/Application Support/Claude/claude_desktop_config.json
{
  "mcpServers": {
    "my-tools": {
      "command": "python",
      "args": ["my_mcp_server.py"]
    },
    "remote-api": {
      "url": "https://my-mcp-server.example.com/sse"
    }
  }
}
```

---

### Decision Tree: When to Use MCP

```
Need to connect AI to external tools/data?
├─ Building a tool for Claude/Cursor/Windsurf users? → MCP (native support)
├─ Need standard protocol for multiple clients? → MCP (open protocol)
├─ Simple one-off tool call? → Direct function calling (simpler)
├─ Only using LangChain agents? → LangChain @tool (framework-native)
├─ Need remote tool hosting? → MCP with HTTP+SSE transport
└─ Local tools only? → MCP with stdio transport (simplest)
```

---

### MCP vs Alternatives

| Approach | Pros | Cons | Best For |
|---|---|---|---|
| MCP | Universal, multi-client, standard | Newer, less docs | Tool sharing across apps |
| LangChain Tools | Rich ecosystem, mature | LangChain-specific | LangChain apps |
| OpenAI Function Calling | Simple, widely supported | OpenAI-specific | OpenAI API apps |
| Direct API Calls | Full control | No standard, ad-hoc | Quick prototypes |

---

## Workbook

### EXERCISE
Build an MCP server with FastMCP that exposes 3 tools: 1) `search_docs` (search a local text file), 2) `get_config` (return a JSON config), 3) `calculate` (run a math expression). Test it with an MCP client or Claude Desktop.

### PLAN
Design your MCP integration: 1) List tools your AI product needs, 2) Group tools into MCP servers by domain, 3) Implement with FastMCP (Python) or MCP SDK (TypeScript), 4) Choose transport (stdio for local, HTTP+SSE for remote), 5) Register with your AI client, 6) Test and iterate.

### DECISION
For tools used by Claude/Cursor users: Use MCP with stdio transport — zero-config for local tools. For shared team tools: Use MCP with HTTP+SSE transport on an internal server. For LangChain-only apps: Use `@tool` decorator instead of MCP — simpler integration. For multi-framework apps: Use MCP for universal compatibility.

### CHECKLIST
- [ ] Tools identified and grouped by domain
- [ ] MCP server implemented with FastMCP or TypeScript SDK
- [ ] Transport selected (stdio vs HTTP+SSE)
- [ ] Server tested locally with MCP client
- [ ] Client configuration set up (Claude Desktop, Cursor, etc.)
- [ ] Error handling and validation implemented

### ACTION ITEM
1. Install FastMCP and create an MCP server with 2+ tools
2. Test the server with an MCP client (Python or Claude Desktop)
3. Add a resource and a prompt to your server
4. Configure Claude Desktop or Cursor to use your MCP server
5. Document your MCP server's tools, resources, and prompts in a README
