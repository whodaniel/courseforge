# Chapter 29: Usage Monitoring & Spend Controls

## Subtitle: Observability, Budgets, and Administrative Controls

---

## 29.1 Overview

Anthropic provides comprehensive usage monitoring and spend controls—from individual user limits to organization-wide budgets, with enterprise-grade observability and compliance monitoring.

## 29.2 Spend Controls

| Level | Feature | Tier Required |
|-------|---------|---------------|
| User-level spend limits | Per-user budget caps | Enterprise |
| Organization-level limits | Organization-wide budget | Team and Enterprise |
| Admin controls (Cowork) | Enable/disable Cowork access | Enterprise |
| Admin controls (Code) | Enable/disable Claude Code access | Enterprise |
| Admin controls (Connectors) | Per-connector access management | Enterprise |

## 29.3 Spend Control Configuration

| Control | Scope | Granularity |
|---------|-------|-------------|
| Monthly budget cap | Organization | Total spend across all usage |
| Per-user limit | Individual | Monthly spend per user |
| Per-feature limit | Feature | Separate budgets for API, Cowork, Code |
| Alert thresholds | Organization | Notifications at % of budget |

## 29.4 Usage Analytics Dashboard

| Metric | Description | Available For |
|--------|-------------|--------------|
| Total spend | Aggregate cost over time | All tiers |
| Token usage | Input/output tokens by model | All tiers |
| Request volume | API calls per time period | All tiers |
| Cost by feature | Breakdown by API, Cowork, Code | Team and Enterprise |
| User-level usage | Individual consumption | Enterprise |
| Connector usage | Per-connector call volume | Enterprise |

## 29.5 OpenTelemetry Observability

| Property | Detail |
|----------|--------|
| Availability | Enterprise tier |
| Protocol | OpenTelemetry standard |
| Signals | Traces, metrics, logs |
| Integration | Export to your existing observability stack |

### What You Can Monitor

| Signal | Metrics |
|--------|---------|
| Traces | Request flow, latency per step, tool call chains |
| Metrics | Token usage, request rate, error rate, cost |
| Logs | API call details, model responses, errors |

## 29.6 Compliance API

| Feature | Detail |
|---------|--------|
| Purpose | Monitor Claude usage for compliance |
| Availability | Enterprise tier |
| Capabilities | Query usage data, audit trails, policy enforcement |
| Integration | Connect to GRC platforms |

## 29.7 Decision Tree: Setting Up Spend Controls

```
Organization size?
├── Small team (<10 users)
│   └── Organization-level budget cap sufficient
│       └── Set monthly cap + 80% alert
├── Medium team (10-100)
│   ├── Per-user limits for high-use individuals
│   └── Organization cap as safety net
├── Large org (100+)
│   ├── Per-user limits for all users
│   ├── Per-feature budgets (API, Cowork, Code)
│   ├── OpenTelemetry for detailed observability
│   └── Compliance API for audit requirements
└── Enterprise with regulatory needs
    ├── All of the above
    ├── Compliance API integration
    └── Custom retention and audit policies
```

## 29.8 Admin Control Matrix

| Feature | Cowork | Code | Connectors |
|---------|--------|------|-----------|
| Enable/disable access | Yes | Yes | Yes |
| Per-user permissions | Yes | Yes | Yes |
| Per-connector control | N/A | N/A | Yes |
| Usage limits | Yes | Yes | N/A |
| Audit logging | Yes | Yes | Yes |

## 29.9 Budget Alert Strategy

| Alert Level | Threshold | Action |
|-------------|-----------|--------|
| Informational | 50% of budget | Notification only |
| Warning | 75% of budget | Notification + review usage |
| Critical | 90% of budget | Notification + restrict non-essential |
| Cap | 100% of budget | Auto-stop or require approval |

## 29.10 Best Practices

| Practice | Detail |
|----------|--------|
| Set budgets early | Define limits before usage scales |
| Use tiered alerts | Multiple thresholds provide early warning |
| Monitor daily | Check dashboard for unexpected spikes |
| Attribute costs | Tag usage by project/team for accountability |
| Review monthly | Adjust budgets based on actual usage trends |
| Enable observability | OpenTelemetry gives the richest monitoring data |

---

## Workbook

### EXERCISE
Design a spend control policy for a 50-person organization. Define: organization monthly budget, per-user limits, alert thresholds, and which features (Cowork, Code, Connectors) each role can access.

### PLAN
Create an observability strategy. Document: (1) Which metrics matter most for your use case, (2) OpenTelemetry integration plan, (3) Dashboard layout for daily monitoring, (4) Alert routing and escalation procedures.

### DECISION
Your team's API costs doubled last month with no clear explanation. Should you: (A) Implement per-user spending limits, (B) Enable OpenTelemetry for detailed tracing, (C) Both? What information does each approach provide?

### ACTION ITEM
Log into your usage analytics dashboard. Identify the top 3 cost drivers and 1 action you can take to reduce each.

### CHECKLIST
- [ ] Organization monthly budget set
- [ ] Per-user limits configured (Enterprise)
- [ ] Alert thresholds defined (50%, 75%, 90%)
- [ ] Usage analytics dashboard reviewed
- [ ] OpenTelemetry integration planned (Enterprise)
- [ ] Admin controls configured for Cowork, Code, Connectors
