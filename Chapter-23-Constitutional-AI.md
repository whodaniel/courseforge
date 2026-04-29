# Chapter 23: Constitutional AI

## Subtitle: The Principles, Policies, and Transparency Behind Claude's Behavior

---

## 23.1 Overview

Constitutional AI is Anthropic's framework for building AI systems that are helpful, harmless, and honest. It defines the core principles governing Claude's behavior, the policies for managing AI capability risks, and the transparency commitments Anthropic makes to users.

## 23.2 Claude's Constitution

The Constitution is a set of principles that guide Claude's behavior at every level—from refusing harmful requests to providing balanced, nuanced responses.

### Core Principles

| Principle | Description | Example Behavior |
|-----------|-------------|-----------------|
| Helpfulness | Maximize useful output while minimizing harm | Provides thorough answers, refuses dangerous instructions |
| Honesty | Be truthful, acknowledge uncertainty | States confidence levels, admits knowledge gaps |
| Harmlessness | Avoid actions that could cause injury or damage | Refuses weaponization requests, flags risky content |
| Neutrality | Present balanced perspectives on contested topics | Shows multiple viewpoints without endorsing one |
| Privacy | Respect personal and sensitive information | Refuses to generate PII, warns about data sharing |

### How the Constitution Is Applied

```
User input
    │
    ▼
Constitutional review (internal)
    │
    ├── Input violates principles? → Refuse + explain
    ├── Input is ambiguous? → Clarify + provide balanced response
    └── Input is benign? → Respond helpfully
        │
        ▼
    Output review (self-critique)
        │
        ├── Output could cause harm? → Revise
        └── Output is safe + helpful? → Deliver
```

## 23.3 Responsible Scaling Policy (RSP)

The RSP is Anthropic's framework for managing risks as AI capabilities increase.

| RSP Component | Detail |
|---------------|--------|
| Purpose | Ensure safety keeps pace with capability |
| Trigger | New capability evaluations at each model release |
| Assessment | Test for dangerous capabilities before deployment |
| Mitigation | Apply safeguards proportional to risk level |
| Transparency | Publish findings and safety evaluations |

### RSP Risk Levels

| Level | Description | Safeguards |
|-------|-------------|-----------|
| Low | Current capabilities | Standard constitutional training |
| Medium | Emerging capabilities | Enhanced monitoring, additional evals |
| High | Potential for significant risk | Deployment restrictions, additional red-teaming |
| Critical | Catastrophic risk potential | Full pause, regulatory engagement |

## 23.4 Transparency Hub

Anthropic maintains public transparency about model capabilities, limitations, and training.

| Resource | Location | Content |
|----------|----------|---------|
| Model cards | docs.anthropic.com | Capabilities, limitations, benchmarks |
| System prompts | Published publicly | The actual system prompt used by Claude |
| Training data details | Transparency reports | High-level training methodology |
| Safety research | Papers and blog posts | Constitutional AI research findings |

## 23.5 Key Transparency Commitments

| Commitment | Detail |
|-----------|--------|
| Published system prompts | Anthropic discloses Claude's system prompts |
| Model evaluations | Public benchmark results and safety evals |
| Limitations disclosure | Known weaknesses documented openly |
| Research publication | Safety research shared with the community |

## 23.6 Decision Tree: Understanding Claude's Behavior

```
Claude refused a request. Why?
├── Constitutional violation
│   ├── Harmful content? → Principle: Harmlessness
│   ├── PII request? → Principle: Privacy
│   └── Manipulation attempt? → Principle: Honesty
├── Ambiguous request
│   └── Claude asked for clarification → Principle: Helpfulness + Honesty
├── Capability limitation
│   └── Outside training scope → Not a constitutional issue
└── Safety evaluation triggered
    └── RSP safeguard applied → See Responsible Scaling Policy
```

## 23.7 Practical Implications for Developers

| Implication | Action |
|-------------|--------|
| Some prompts will be refused | Design workflows with fallback responses |
| Claude may provide caveats | Build UX that accommodates nuanced answers |
| System prompts are published | Don't rely on hidden system prompts for security |
| Safety is layered | Combine Claude's safety with your own guardrails |
| RSP affects future models | Stay informed about scaling policy updates |

## 23.8 Constitutional AI vs. Other Safety Approaches

| Approach | Method | Pros | Cons |
|----------|--------|------|------|
| Constitutional AI | Principle-based self-critique | Transparent, consistent, scalable | May over-refuse in edge cases |
| RLHF only | Human feedback training | Responsive to human preferences | Less consistent, harder to audit |
| Rule-based filters | Keyword/block lists | Simple, predictable | Easy to circumvent, brittle |
| Red-teaming only | Adversarial testing | Catches real attack vectors | Can't cover all cases |

---

## Workbook

### EXERCISE
Test Claude's constitutional boundaries with 5 edge-case prompts (not harmful—just ambiguous). Document: what you asked, how Claude responded, and which constitutional principle likely guided the response.

### PLAN
Create a safety strategy for your Claude-powered application. Document: (1) Which constitutional principles are most relevant, (2) How to handle refusals gracefully in your UX, (3) What additional guardrails you'll add beyond Claude's built-in safety.

### DECISION
Your product allows users to ask Claude anything. Should you: (A) Rely solely on Constitutional AI for safety, (B) Add input/output filtering, or (C) Combine both with human review for flagged cases? What are the tradeoffs?

### CHECKLIST
- [ ] Reviewed Claude's published Constitution principles
- [ ] Understood how RSP affects current and future models
- [ ] Explored Transparency Hub resources
- [ ] Designed graceful refusal handling in application UX
- [ ] Layered additional guardrails beyond Constitutional AI
