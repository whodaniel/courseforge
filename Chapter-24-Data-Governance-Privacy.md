# Ch 24: Data Governance & Privacy

## Subtitle: Keeping Data Safe — Compliance, Sovereignty, and On-Premise Strategies

---

### The Regulatory Landscape

| Regulation | Region | Key Requirements | Penalty |
|---|---|---|---|
| GDPR | EU/EEA | Consent, data minimization, right to deletion | Up to 4% global revenue |
| CCPA/CPRA | California, US | Opt-out, data access, deletion rights | $7,500 per intentional violation |
| AI Act | EU | Risk-based AI classification, transparency | Up to 7% global revenue |
| HIPAA | US (healthcare) | PHI protection, access controls | Up to $1.5M per violation |
| LGPD | Brazil | Consent, purpose limitation, DPO required | Up to 2% revenue (BRL 50M cap) |

---

### Self-Hosting for Data Control

Self-hosting keeps data within your infrastructure — the strongest privacy guarantee:

| Approach | Data Location | Control | Cost | Complexity |
|---|---|---|---|---|
| Cloud-hosted (OpenAI, Anthropic) | Provider's servers | None | Pay per token | Lowest |
| Cloud inference (Together, Fireworks) | Provider's servers | Limited | Pay per token | Low |
| Self-hosted cloud (vLLM on AWS/GCP) | Your cloud VPC | High | GPU rental | Medium |
| On-premise (vLLM on own hardware) | Your data center | Full | Hardware purchase | High |
| Hybrid (local + cloud fallback) | Split | Partial | Mixed | Medium |

```
Data sensitivity level?
├─ Public data only → Cloud APIs are fine
├─ Internal/business data → Self-hosted cloud (vLLM in VPC)
├─ PII/regulated data → On-premise or BYOC (Chroma, Qdrant)
└─ Top secret/classified → Air-gapped on-premise only
```

---

### PII Filtering

```python
# Option 1: Presidio (Microsoft)
from presidio_analyzer import AnalyzerEngine
from presidio_anonymizer import AnonymizerEngine

analyzer = AnalyzerEngine()
anonymizer = AnonymizerEngine()

text = "Contact John at john@example.com or 555-1234"
results = analyzer.analyze(text=text, language="en")
anonymized = anonymizer.anonymize(text=text, analyzer_results=results)
# Output: "Contact <PERSON> at <EMAIL_ADDRESS> or <PHONE_NUMBER>"
```

```python
# Option 2: Guardrails AI PII filter
from guardrails import Guard
from guardrails.hub import PIIFilter

guard = Guard().use(PIIFilter(pii_entities=["EMAIL", "PHONE", "SSN"], on_fail="mask"))
result = guard.validate(user_input)
```

| PII Type | Detection Method | Action |
|---|---|---|
| Names | NER model | Mask or replace |
| Email | Regex + NER | Mask or redact |
| Phone | Regex + NER | Mask or redact |
| SSN | Regex pattern | Block entirely |
| Address | NER model | Mask or replace |
| Credit card | Regex (Luhn) | Block entirely |
| Medical records | Domain NER | Mask or redact |

---

### Data Anonymization Techniques

| Technique | Description | Reversibility | Use Case |
|---|---|---|---|
| Masking | Replace with `<PII_TYPE>` | Irreversible | LLM context |
| Redaction | Remove entirely | Irreversible | Log files |
| Tokenization | Replace with token, keep map | Reversible | Database storage |
| Generalization | Replace with range/category | Irreversible | Analytics |
| Differential privacy | Add statistical noise | Irreversible | Model training |
| Pseudonymization | Replace with fake data | Reversible | Development/test |

---

### On-Premise Deployment Strategies

```yaml
# Kubernetes deployment for vLLM on-premise
apiVersion: apps/v1
kind: Deployment
metadata:
  name: vllm-inference
spec:
  replicas: 2
  template:
    spec:
      containers:
      - name: vllm
        image: vllm/vllm-openai:latest
        resources:
          limits:
            nvidia.com/gpu: 2
        args:
          - --model
          - meta-llama/Llama-3.1-8B
          - --host
          - "0.0.0.0"
          - --port
          - "8000"
```

| Strategy | Architecture | When to Use |
|---|---|---|
| Single server | One GPU server, vLLM + Chroma | Small team, <100 users |
| Kubernetes cluster | vLLM pods + vector DB pods | Medium org, 100-1000 users |
| Air-gapped | No internet, pre-downloaded models | Classified/highly regulated |
| Edge | llama.cpp on edge devices | Remote/offline deployment |
| Hybrid | On-prem for PII, cloud for public | Mixed data sensitivity |

---

### Privacy-Preserving AI Techniques

| Technique | How It Works | Trade-off |
|---|---|---|
| Local inference | Process data on-device | Limited model size |
| Federated learning | Train across nodes, share only gradients | Slower convergence |
| Differential privacy | Add calibrated noise to training data | Quality vs privacy |
| Homomorphic encryption | Compute on encrypted data | Very slow (100-1000x) |
| Secure enclaves | Hardware-isolated computation | Limited availability |
| Synthetic data | Train on generated data | Fidelity concerns |

---

## Workbook

### EXERCISE
Implement PII filtering on a sample dataset: 1) Install Presidio, 2) Run PII detection on 100 real-world text samples, 3) Measure detection rate and false positive rate, 4) Configure anonymization actions per PII type, 5) Test the filtered data through your LLM pipeline — verify no PII leaks.

### PLAN
Design your data governance strategy: 1) Classify your data by sensitivity level, 2) Map data flows (where data enters, is processed, stored), 3) Choose hosting strategy per sensitivity level, 4) Implement PII filtering on all inputs, 5) Set up audit logging, 6) Define data retention and deletion policies.

### DECISION
For public data: Cloud APIs are acceptable. For internal data: Self-hosted inference in your VPC. For PII/regulated data: On-premise with PII filtering before any model interaction. For maximum compliance: Air-gapped deployment with Presidio PII filtering and differential privacy for training.

### CHECKLIST
- [ ] Data classified by sensitivity level
- [ ] Data flows mapped and documented
- [ ] Hosting strategy chosen per data sensitivity
- [ ] PII filtering implemented on all inputs
- [ ] Audit logging configured
- [ ] Data retention and deletion policies defined

### ACTION ITEM
1. Install Presidio and run PII detection on sample data
2. Configure anonymization rules per PII type
3. Test your LLM pipeline with filtered vs unfiltered data
4. Document your data governance policy
5. Set up audit logging for all model interactions
