# Chapter 5: Claude Mythos Preview — The Specialist (Project Glasswing)

Claude Mythos Preview is an invitation-only research model purpose-built for defensive cybersecurity. It operates under Project Glasswing, Anthropic's initiative to apply frontier AI to security defense. If you're building security tools, this is the model designed for your domain.

---

## Project Glasswing Overview

Project Glasswing is Anthropic's dedicated defensive cybersecurity program. Key facts:

| Attribute | Detail |
|---|---|
| **Model** | Claude Mythos Preview |
| **Access** | Invitation-only — no self-serve sign-up |
| **Domain** | Defensive cybersecurity exclusively |
| **Thinking** | Adaptive thinking enabled by default |
| **Display default** | Thinking display defaults to `"omitted"` (thinking is not shown in output by default) |
| **Availability** | Research preview — not for general-purpose production use |

**What "defensive cybersecurity" means:** Threat analysis, vulnerability assessment, incident response, security monitoring, malware analysis (defensive), and security workflow automation. This model is not intended for offensive security operations.

---

## How to Get Access

Mythos is not available through the standard API or console. Access is managed through the Project Glasswing program:

| Step | Action |
|---|---|
| 1 | Apply through Anthropic's security programs portal |
| 2 | Describe your defensive cybersecurity use case |
| 3 | Undergo review and approval |
| 4 | Receive API credentials scoped to Mythos endpoints |
| 5 | Comply with usage guidelines (defensive use only) |

> **No self-serve sign-up.** You cannot select `claude-mythos-preview` in the standard Console. Access is granted on a case-by-case basis.

---

## Thinking Behavior

Mythos uses adaptive thinking by default, but with a key difference in display:

| Setting | Value |
|---|---|
| **Thinking type** | `adaptive` (default, cannot be disabled) |
| **Thinking display** | Defaults to `"omitted"` — the model thinks but does not expose reasoning in the response |
| **Effort** | Typically `"high"` for security analysis tasks |

### Why Omitted Display?

Security reasoning can be sensitive. By defaulting to omitted display, Mythos:

- Protects the chain of reasoning from exposure in logs or UI
- Prevents inadvertent disclosure of security analysis methodology
- Allows the model to think deeply without creating audit trails of reasoning that could be misused

You can configure the display to `"summarized"` if your workflow requires visibility into the model's reasoning.

---

## Use Cases

| Use Case | Description | Mythos Advantage |
|---|---|---|
| **Threat analysis** | Analyze indicators of compromise, threat intelligence reports | Domain-tuned for security terminology and TTPs |
| **Vulnerability assessment** | Review code, configs, and infrastructure for weaknesses | Understands CVE patterns, misconfigurations, attack vectors |
| **Incident response** | Triage alerts, correlate events, recommend containment steps | Structured security reasoning with defensive posture |
| **Security monitoring** | Interpret logs, detect anomalies, surface actionable findings | Trained on security log patterns and detection logic |
| **Malware analysis (defensive)** | Analyze malware behavior, identify IOCs, write detection rules | Defensive-focused — no offensive capabilities |
| **Compliance checking** | Validate configurations against CIS, NIST, SOC 2 frameworks | Knowledge of security frameworks and compliance patterns |
| **Security workflow automation** | Build agentic workflows for security operations | Adaptive thinking for multi-step security reasoning |

---

## When to Use Mythos vs. Opus 4.7

```
Is your task defensive cybersecurity?
│
├─► NO → Use Opus 4.7, Sonnet 4.6, or Haiku 4.5
│
└─► YES → Do you have Mythos access?
    │
    ├─► YES → Use Mythos Preview
    │   └─► Especially for: threat analysis, vulnerability assessment,
    │       incident response, security log interpretation
    │
    └─► NO → Use Opus 4.7 as a fallback
        └─► Opus is highly capable for security tasks but not domain-tuned
        └─► Apply for Mythos access for long-term security workloads
```

---

## Mythos in a Security Pipeline

```python
# Conceptual — actual endpoint and auth vary by access program
response = client.messages.create(
    model="claude-mythos-preview",
    max_tokens=8000,
    thinking={
        "type": "adaptive",
        "effort": "high"
    },
    messages=[{
        "role": "user",
        "content": """
        Analyze the following network log entries for indicators of compromise.
        Identify any patterns consistent with lateral movement, C2 communication,
        or data exfiltration. Prioritize findings by severity.

        [LOG ENTRIES FOLLOW]
        """
    }]
)
```

**Note:** The exact API shape may differ based on your access program. Consult your Project Glasswing documentation for endpoint-specific details.

---

## Limitations

| Limitation | Detail |
|---|---|
| **Invitation-only** | No self-serve access; must apply and be approved |
| **Defensive use only** | Cannot be used for offensive security operations |
| **Research preview** | Not SLA-backed; may change without notice |
| **Thinking display** | Defaults to omitted; summarized display available |
| **No general-purpose use** | Not a replacement for Opus/Sonnet/Haiku in non-security tasks |

---

## Workbook

### EXERCISE: Research Project Glasswing

1. Visit Anthropic's security programs page and review the Project Glasswing documentation
2. Identify 3 specific use cases in your organization that could benefit from Mythos
3. Draft an access application outlining your defensive cybersecurity needs

| Research Question | Your Finding |
|---|---|
| What is the application process? | |
| What usage restrictions apply? | |
| What security domains does Mythos cover? | |
| How does thinking display work? | |
| What is the expected response time for applications? | |

---

### PLAN: Security Workflow Design

If you were to build a security workflow with Mythos, design it here:

| Workflow Step | Mythos Role | Input | Output | Human Review Required? |
|---|---|---|---|---|
| Alert ingestion | | | | Yes / No |
| Initial triage | | | | Yes / No |
| Deep analysis | | | | Yes / No |
| Remediation recommendation | | | | Yes / No |
| Post-incident review | | | | Yes / No |

**Principle:** Mythos should augment human analysts, not replace them. Every high-severity finding should require human confirmation before action.

---

### ACTION ITEM

- [ ] Research Project Glasswing and document findings
- [ ] List 3 potential Mythos use cases for your organization
- [ ] Draft a Project Glasswing access application (even if not submitting yet)
- [ ] Design one security workflow that incorporates Mythos → `my-workbook/ch05-mythos-workflow.md`
- [ ] If you don't have Mythos access, document which Opus 4.7 endpoints serve as interim fallbacks
