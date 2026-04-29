# Chapter 21: Code Execution

## Subtitle: Running Python in Sandboxed Environments via Claude

---

## 21.1 Overview

Code execution is a server tool that lets Claude run Python code in an isolated sandbox—enabling data analysis, visualizations, calculations, and file processing without external infrastructure.

## 21.2 Tool Details

| Property | Value |
|----------|-------|
| Server tool | `code_execution` |
| Language | Python |
| Environment | Sandboxed, ephemeral |
| Free tier | 50 hours daily per organization |
| Paid tier | $0.05/hour per container after free tier |

## 21.3 Use Cases

| Use Case | Example |
|----------|---------|
| Data analysis | "Analyze this CSV and find correlations" |
| Visualizations | "Create a chart showing revenue trends" |
| Calculations | "Run a Monte Carlo simulation with these parameters" |
| File processing | "Convert this dataset from JSON to CSV" |
| Statistical testing | "Perform a t-test on these two groups" |
| Code prototyping | "Write and test a sorting algorithm" |

## 21.4 How It Works

```
User request requiring computation
            │
            ▼
Claude generates Python code
            │
            ▼
Code sent to sandboxed environment
            │
            ▼
Execution + output captured
            │
            ▼
Claude interprets results and responds
```

## 21.5 Pricing Decision Tree

```
Daily code execution needs?
├── Under 50 hours → Free tier covers it
│   └── No additional cost
├── 50–500 hours/day → Budget for paid tier
│   └── At $0.05/hr: 100 extra hrs = $5/day
├── 500+ hours/day → Consider dedicated infrastructure
│   └── Custom MCP tool calling your own compute
└── Burst usage only → Free tier likely sufficient
    └── 50 hrs/day = ~2 hrs continuous
```

## 21.6 Cost Projections

| Usage Level | Daily Hours | Monthly Cost (22 days) | Tier |
|-------------|------------|----------------------|------|
| Light | 10 | $0 | Free |
| Moderate | 40 | $0 | Free |
| Standard | 75 | $27.50 | Free + Paid |
| Heavy | 200 | $165.00 | Mostly Paid |
| Enterprise | 500+ | $495+ | Paid + Consider custom |

## 21.7 Sandbox Capabilities

| Feature | Support |
|---------|---------|
| Standard library | Full access |
| Popular packages | numpy, pandas, matplotlib, scipy, etc. |
| Network access | Limited/restricted |
| File I/O | Supported within sandbox |
| Persistent storage | Ephemeral—data lost after execution |
| Concurrent execution | Supported |
| Execution timeout | Enforced per container |

## 21.8 Comparison: Code Execution vs. Alternatives

| Approach | Pros | Cons | Best For |
|----------|------|------|----------|
| Code execution (server tool) | Zero setup, integrated, sandboxed | Ephemeral, Python only | Quick analysis, one-off tasks |
| Custom MCP tool | Full control, any language | Requires infrastructure | Production pipelines |
| Claude Code | Full dev environment, any language | Requires local setup | Development workflows |
| External API call | Unlimited flexibility | Network dependency, latency | Specialized computations |

## 21.9 Best Practices

| Practice | Detail |
|----------|--------|
| Keep code focused | Each execution should do one thing well |
| Handle errors gracefully | Wrap computations in try/except blocks |
| Use for prototyping | Test logic in sandbox before moving to production |
| Monitor usage | Track hours against free tier and budget |
| Pre-install awareness | Check if required packages are available in sandbox |
| Save critical output | Extract results before sandbox resets |

---

## Workbook

### EXERCISE
Write a Python script that Claude's code execution tool could run to analyze a sample CSV. Include: data loading, summary statistics, and a matplotlib chart. Test it by pasting into a Claude conversation with code execution enabled.

### PLAN
Map your team's computation needs: which tasks fit code execution vs. which need persistent infrastructure. Create a decision matrix with columns for: Task, Frequency, Data Persistence Needed, Recommended Approach.

### DECISION
Your data science team runs 300 daily analyses averaging 15 minutes each. Should you: (A) Use code execution free + paid tiers, (B) Build a custom compute MCP server, or (C) Use a hybrid approach? Calculate the monthly cost for each.

### ACTION ITEM
Enable code execution on your API account. Run 3 different computation tasks and record: execution time, whether it stayed within sandbox limits, and output quality.

### CHECKLIST
- [ ] Code execution enabled in API configuration
- [ ] Usage tracking in place (hours/day)
- [ ] Free tier usage estimated
- [ ] Budget allocated for potential paid tier usage
- [ ] Team trained on sandbox limitations
