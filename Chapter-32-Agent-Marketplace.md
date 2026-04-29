# Chapter 32: Agent Marketplace

## Partner-Built Agents

The Agent Marketplace is a growing ecosystem of pre-built agents from Google's partner network — deployable directly into your Gemini Enterprise environment.

---

## What's Available

| Category | Examples |
|---|---|
| **Business operations** | SAP integration, Salesforce automation, HR workflows |
| **Industry-specific** | Healthcare claims, financial analysis, supply chain |
| **Productivity** | Meeting assistants, document workflows, email management |
| **Data & analytics** | BI dashboards, data pipelines, reporting agents |
| **Customer experience** | Chatbots, voice agents, support automation |

---

## How It Works

```
1. Browse the Agent Marketplace in Gemini Enterprise
2. Select a partner-built agent
3. Configure it for your environment (data connections, auth, policies)
4. Deploy — it runs in your Agent Runtime with your governance
5. Manage it alongside your custom agents in Agent Registry
```

---

## Marketplace Agents vs. Custom Agents

| | **Marketplace Agent** | **Custom Agent (ADK)** |
|---|---|---|
| **Time to deploy** | Hours | Days/weeks |
| **Customization** | Configuration only | Full code control |
| **Quality** | Varies by partner | You control it |
| **Maintenance** | Partner updates | Your responsibility |
| **Cost** | Subscription/per-use | Development + compute |
| **Best for** | Standard processes, quick wins | Custom workflows, competitive advantage |

---

## When to Use Marketplace Agents

```
Use a marketplace agent when:
  ✓ The use case is standard (invoice processing, CRM sync, etc.)
  ✓ You need to ship fast
  ✓ You don't have the expertise to build it yourself
  ✓ The partner's agent meets your quality and security standards

Build custom when:
  ✓ The use case is core to your competitive advantage
  ✓ No marketplace agent covers your needs
  ✓ You need full control over behavior and data
  ✓ You have specific compliance requirements
```

---

## Due Diligence Checklist

Before deploying a marketplace agent:

- [ ] Does it meet your security standards?
- [ ] Is it registered in your Agent Registry?
- [ ] Does it route through your Agent Gateway?
- [ ] Is Model Armor enabled for it?
- [ ] Does it have appropriate Agent Identity and authorization policies?
- [ ] Can you audit its actions?
- [ ] What data does it access and where does it send it?
- [ ] Is the partner's SLA acceptable?

---

## Pro Tips

1. **Treat marketplace agents like any other third-party software.** Apply the same security review and governance you'd apply to any vendor tool.

2. **Start with marketplace for non-differentiating tasks.** Invoice processing, expense management, and standard workflows don't differentiate your business. Use marketplace agents here and invest your custom development budget in areas that do.

3. **Monitor marketplace agents with the same rigor as custom agents.** Enable Agent Evaluation and Observability for marketplace agents too.

4. **Contribute your own agents.** If you build a generally useful agent, publishing it to the marketplace can generate revenue and establish your expertise.

---
## Workbook: Build vs. Buy Analysis

### DECISION: Marketplace vs. Custom for Each Capability

```
Capability: _______________
  Available in Marketplace? Y / N
  Match quality: ___/5
  Custom build time: ___ days
  Marketplace deploy time: ___ hours
  Decision: BUILD / BUY
  Why: ________________________________________

Capability: _______________
  Available in Marketplace? Y / N
  Match quality: ___/5
  Custom build time: ___ days
  Marketplace deploy time: ___ hours
  Decision: BUILD / BUY
  Why: ________________________________________
```

### CHECKLIST: Marketplace Agent Due Diligence

- [ ] Security review completed
- [ ] Agent Registry entry verified
- [ ] Agent Gateway routing configured
- [ ] Model Armor enabled
- [ ] Data access scope verified
- [ ] Partner SLA reviewed

### ACTION ITEM

- [ ] Complete your build vs. buy analysis in `my-workbook/ch32-build-vs-buy.md`
