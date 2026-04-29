# Ch 30: Developer Experience

## Subtitle: Make It Easy — Documentation, SDKs, and Community Building

---

### Documentation Stack

| Document | Audience | Purpose | Update Frequency |
|---|---|---|---|
| README | Everyone | First impression, quick start | Every release |
| API docs | Developers | Endpoint reference | Every API change |
| Tutorials | New users | Guided walkthroughs | Monthly |
| Cookbooks | Power users | Recipe-style solutions | Bi-weekly |
| Architecture guide | Architects | System design decisions | Quarterly |
| Changelog | All users | What changed per version | Every release |

**README template for AI projects:**
```markdown
# Project Name

One-line description of what it does.

## Quick Start
```bash
pip install mypackage
```
```python
from mypackage import Client
client = Client(api_key="...")
result = client.analyze("your text here")
```

## Features
- Feature 1
- Feature 2

## Installation
| Method | Command |
|--------|---------|
| pip | `pip install mypackage` |
| Docker | `docker run myorg/myimage` |

## Documentation
Full docs at https://docs.myproject.com

## License
Apache 2.0
```

---

### SDK Design: Python, TypeScript, REST

**Python SDK:**
```python
from myai import MyAIClient

client = MyAIClient(api_key="mk_...")
result = client.analyze(text="Analyze this contract", type="risk")
print(result.score, result.findings)

# Async support
async with MyAIClient(api_key="mk_...") as client:
    result = await client.analyze_async(text="Contract text")
```

**TypeScript SDK:**
```typescript
import { MyAIClient } from '@myorg/sdk';

const client = new MyAIClient({ apiKey: 'mk_...' });
const result = await client.analyze({ text: 'Contract text', type: 'risk' });
console.log(result.score, result.findings);
```

| SDK Principle | Implementation |
|---|---|
| Type safety | Pydantic (Python), Zod (TypeScript) |
| Error handling | Custom exceptions with error codes |
| Retries | Exponential backoff with jitter |
| Timeouts | Configurable per-request |
| Streaming | Async generators / async iterables |
| Logging | Structured logging, configurable level |

---

### Quick-Start Guide Template

```markdown
# Quick Start: Get Running in 5 Minutes

## Step 1: Install
```bash
pip install myai
```

## Step 2: Get API Key
Sign up at https://myproject.com → Settings → API Keys → Create Key

## Step 3: Your First Request
```python
from myai import MyAIClient

client = MyAIClient()  # Auto-reads MYAI_API_KEY env var
result = client.analyze("Your first text")
print(result)
```

## Step 4: Next Steps
- [Tutorial: Building a RAG Pipeline](/tutorials/rag)
- [API Reference](/api/reference)
- [Examples Repository](https://github.com/myorg/examples)
```

---

### Community Building

| Channel | Platform | Purpose | Cadence |
|---|---|---|---|
| Discord | discord.gg/myproject | Real-time help, discussions | Ongoing |
| GitHub Discussions | github.com/myorg/repo | Q&A, feature requests | Ongoing |
| GitHub Issues | github.com/myorg/repo | Bug reports, contributions | Ongoing |
| Meetups | meetup.com | Local community, demos | Monthly |
| YouTube | youtube.com/@myproject | Tutorials, walkthroughs | Weekly |
| Blog | myproject.com/blog | Updates, deep dives | Bi-weekly |
| X/Twitter | @myproject | Updates, community highlights | Daily |

**Discord server structure:**
| Channel | Purpose |
|---|---|
| #general | General discussion |
| #help | Get help with issues |
| #show-and-tell | Share what you built |
| #contributors | Open-source contributions |
| #announcements | Release announcements |
| #bugs | Bug reports and triage |

---

### Sample Apps and Templates

| Template | Stack | Use Case |
|---|---|---|
| RAG Starter | LangChain + Chroma + vLLM | Document Q&A |
| Chatbot Starter | FastAPI + vLLM + WebSocket | Chat application |
| Agent Starter | LangGraph + tools + vLLM | Autonomous agent |
| Fine-tune Starter | Unsloth + evaluation | Custom model training |
| Multi-agent Starter | CrewAI + open models | Team-based workflows |

```bash
# Template CLI
npx create-myai-app my-rag-app --template=rag
cd my-rag-app
cp .env.example .env  # Add your API keys
python app.py
```

---

### Documentation Quality Checklist

| Criterion | Standard | Verification |
|---|---|---|
| Every API endpoint documented | 100% coverage | Automated check |
| Every SDK method has docstring | 100% coverage | CI linting |
| Quick-start guide works end-to-end | Tested monthly | Manual runthrough |
| Code examples are runnable | All tested | CI code block testing |
| Error messages link to docs | Every error code | Code review |
| Search works across docs | Algolia or similar | User testing |
| Docs versioned with releases | Every release | Git tags |

---

## Workbook

### EXERCISE
Build a developer experience for your AI product: 1) Write a README with quick start, 2) Create a Python SDK with type hints and async support, 3) Write a quick-start guide that works in under 5 minutes, 4) Set up a Discord server, 5) Create a sample app template.

### PLAN
Design your DX strategy: 1) Audit current documentation and fill gaps, 2) Build SDK for Python (primary) and TypeScript (secondary), 3) Create 3 sample app templates, 4) Set up community channels (Discord + GitHub Discussions), 5) Plan content calendar (tutorials, blog posts), 6) Implement doc testing in CI.

### DECISION
For most AI products: Prioritize Python SDK + REST API docs + quick-start guide. Add TypeScript SDK as second priority. Community: Start with Discord (real-time) + GitHub Discussions (async). Content: One tutorial per week, one blog post per month. Sample apps: Create templates for your top 3 use cases.

### CHECKLIST
- [ ] README written with working quick-start
- [ ] Python SDK with types, async, retries, and errors
- [ ] Quick-start guide tested end-to-end in <5 minutes
- [ ] API documentation covers every endpoint
- [ ] Discord or community forum set up
- [ ] At least one sample app template created

### ACTION ITEM
1. Write or update your README with a working quick-start (test it!)
2. Create a Python SDK with Pydantic models and async support
3. Write a 5-minute quick-start guide and test with a new user
4. Set up a Discord server with channels for help, discussion, and announcements
5. Create a sample app template for your primary use case
