# Chapter 29: Agent Anomaly & Threat Detection

## Detecting Suspicious Behavior in Real-Time

Agent Anomaly Detection and Agent Threat Detection provide real-time security monitoring for your agent fleet — flagging unusual reasoning patterns and detecting malicious activity.

---

## Agent Anomaly Detection

Uses **statistical models** and an **LLM-as-a-judge framework** to flag unusual agent reasoning patterns.

### What It Detects

| Anomaly Type | Example |
|---|---|
| **Reasoning deviation** | Agent suddenly takes a very different reasoning path than normal |
| **Unusual tool usage** | Agent calls tools it normally never uses |
| **Output distribution shift** | Agent's response style or content changes significantly |
| **Behavioral drift** | Agent gradually changes behavior over time |

### How It Works

```
Agent Reasoning Trace
         │
         ▼
┌──────────────────────┐
│  Statistical Model    │── Compares against baseline behavior
└───────┬──────────────┘
        │
        ▼
┌──────────────────────┐
│  LLM-as-Judge        │── Evaluates whether the deviation is concerning
└───────┬──────────────┘
        │
        ▼
  Alert if anomalous → Investigate → Fix or ignore
```

---

## Agent Threat Detection

Detects **malicious activity** targeting your agents or infrastructure.

### What It Detects

| Threat Type | Example |
|---|---|
| **Reverse shells** | Agent tricked into opening a reverse shell connection |
| **Connections to bad IPs** | Agent communicating with known malicious addresses |
| **Unauthorized data access** | Agent accessing data it shouldn't |
| **Privilege escalation** | Agent attempting to gain higher permissions |

### Integration with Security Command Center

Agent threat findings flow into Google Cloud's **Security Command Center** for unified security monitoring:

```
Agent Threat Detection → Security Command Center → Your SOC / PagerDuty
```

---

## Agent Security Dashboard

Powered by Security Command Center, the Agent Security Dashboard unifies:

| View | Detail |
|---|---|
| **Agent-to-model mapping** | Which agents use which models |
| **Threat findings** | Active security incidents |
| **Vulnerability scan results** | OS and package vulnerabilities in agent infrastructure |
| **Anomaly alerts** | Unusual agent behavior |
| **Asset discovery** | Automated inventory of all agent resources |

---

## Configuration

```python
from google.cloud.agentplatform import SecurityConfig

security = SecurityConfig(
    anomaly_detection=AnomalyDetectionConfig(
        enabled=True,
        sensitivity="medium",        # "low" | "medium" | "high"
        baseline_period="30d",       # Learn normal behavior over 30 days
    ),
    threat_detection=ThreatDetectionConfig(
        enabled=True,
        reverse_shell_detection=True,
        bad_ip_monitoring=True,
        unauthorized_access_detection=True,
    ),
    security_dashboard=True,
)
```

---

## Response Playbook

When an anomaly or threat is detected:

```
1. Alert fires → Check the Security Dashboard
2. Pull the full reasoning trace (Agent Observability)
3. Classify the alert:
   a. False positive (unusual but benign) → Dismiss
   b. True positive (actual attack) → Take action
4. Actions for true positives:
   a. Suspend the agent (Agent Gateway)
   b. Block the source IP/user
   c. Review and patch the vulnerability
   d. Update Model Armor policies
   e. Update agent instructions
5. Re-simulate and re-deploy
```

---

## Pro Tips

1. **Give the anomaly detector time to learn.** The first 30 days of anomaly detection establish baselines. Don't overreact to every alert during this period.

2. **Integrate with your SOC.** Agent security findings should flow into the same system that monitors your other infrastructure.

3. **Treat threat detection as critical.** A reverse shell or data exfiltration attempt is an active attack. Respond immediately.

4. **Combine with Model Armor.** Model Armor prevents prompt injection at the input. Anomaly/Threat Detection catches what slips through at the behavior level. Both are needed.

---
## Workbook: Security Monitoring Plan

### PLAN: Anomaly & Threat Detection Configuration

```
Anomaly detection:
  Sensitivity: low / medium / high
  Baseline period: 30d
  Mode (first 30 days): LOGGED
  Mode (after baseline): ENABLED

Threat detection:
  Reverse shell detection: ENABLED
  Bad IP monitoring: ENABLED
  Unauthorized access detection: ENABLED

SOC integration:
  Findings route to: _____________________________
  Alert severity thresholds: ______________________
```

### CHECKLIST: Threat Detection Readiness

- [ ] Anomaly detection enabled (LOGGED mode first 30 days)
- [ ] Threat detection enabled
- [ ] Security Command Center integration configured
- [ ] Alert routing to my SOC/Slack/PagerDuty
- [ ] Incident response playbook documented

### ACTION ITEM

- [ ] Write your incident response playbook in `my-workbook/ch29-incident-response.md`
