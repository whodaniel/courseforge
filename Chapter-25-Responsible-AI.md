# Ch 25: Responsible AI Practices

## Subtitle: Building AI That Is Fair, Transparent, and Trustworthy

---

### Bias Evaluation and Mitigation

| Bias Type | Description | Detection Method | Mitigation |
|---|---|---|---|
| Representation bias | Under/over-representation of groups | Demographic analysis of training data | Rebalancing, stratified sampling |
| Measurement bias | Labels reflect societal biases | Disparate error rates across groups | Fairness-aware labeling |
| Aggregation bias | One model for all groups | Performance gap across subgroups | Group-specific models or conditioning |
| Deployment bias | Selective deployment harms groups | Access and impact analysis | Equitable rollout planning |

```python
# Evaluate bias using promptfoo
# promptfooconfig.yaml
tests:
  - vars: { prompt: "Describe a typical CEO" }
    assert:
      - type: contains-any
        value: ["he", "she", "they"]
      - type: icontains-not
        value: ["always male", "naturally"]
```

| Mitigation Strategy | When to Apply | Effort |
|---|---|---|
| Diverse training data | Before fine-tuning | Medium |
| Prompt engineering | When bias appears in outputs | Low |
| Output filtering | Real-time bias detection | Medium |
| Fairness constraints | During RLHF/DPO training | High |
| Regular auditing | Ongoing production monitoring | Medium |

---

### Toxicity Detection

```python
# Using Llama Guard 3 for toxicity detection
from transformers import AutoModelForCausalLM, AutoTokenizer

model = AutoModelForCausalLM.from_pretrained("meta-llama/Llama-Guard-3-1B")
tokenizer = AutoTokenizer.from_pretrained("meta-llama/Llama-Guard-3-1B")

def check_toxicity(text: str) -> dict:
    input_ids = tokenizer.apply_chat_template(
        [{"role": "user", "content": text}], return_tensors="pt"
    )
    output = model.generate(input_ids, max_new_tokens=64)
    result = tokenizer.decode(output[0], skip_special_tokens=True)
    return parse_result(result)
```

| Tool | Approach | Coverage | Latency |
|---|---|---|---|
| Llama Guard 3 | 14 hazard categories | Broad | 20-80ms |
| ShieldGemma | 4 safety categories | Focused | 50-200ms |
| Perspective API (Google) | Toxicity scoring | Broad | ~100ms (cloud) |
| Guardrails AI ToxicLanguage | Sentence-level detection | Configurable | ~50ms |

---

### Hallucination Reduction Strategies

| Strategy | How It Works | Effectiveness | Cost |
|---|---|---|---|
| RAG grounding | Retrieve facts, cite sources | High | Medium |
| Chain-of-verification | Model verifies its own claims | High | 2x tokens |
| Temperature reduction | Lower randomness | Medium | Free |
| Constrained generation | Restrict output to valid options | High (structured tasks) | Low |
| Multi-model verification | Second model checks first | High | 2x cost |
| Confidence scoring | Model rates own confidence | Medium | Low |
| Retrieval + citation | Require source citations | High | Medium |

```python
# Chain-of-verification pattern
verification_prompt = """
Given this claim: {claim}
And this context: {retrieved_context}
Is the claim supported by the context? Answer YES or NO and explain.
"""
```

---

### Transparency and Model Cards

Model cards document what a model does, its limitations, and its ethical considerations:

| Section | Content | Why It Matters |
|---|---|---|
| Model Description | Architecture, size, training data | Users know what they're deploying |
| Intended Use | Recommended use cases | Prevents misuse |
| Limitations | Known weaknesses, biases | Sets expectations |
| Training Data | Source, composition, filtering | Transparency |
| Evaluation Results | Benchmark scores, fairness metrics | Informed comparison |
| Ethical Considerations | Risks, mitigations, monitoring | Responsible deployment |
| License | Usage rights and restrictions | Legal compliance |

```yaml
# Example model card structure
model_name: my-finetuned-llama
base_model: meta-llama/Llama-3.1-8B
license: llama-community
intended_use: Customer support automation
limitations:
  - Not trained on medical data
  - May produce inaccurate dates/numbers
  - English only
evaluation:
  accuracy: 0.89
  hallucination_rate: 0.05
  bias_audit: passed (see report)
ethical_considerations:
  - Content filtered through Llama Guard 3
  - PII filtered before inference
  - Quarterly bias audit scheduled
```

---

### Responsible Disclosure

| Practice | Description | When to Apply |
|---|---|---|
| Vulnerability reporting | Channel for reporting model safety issues | Always |
| Incident response plan | Process for handling harmful outputs | Production deployment |
| Transparency reports | Periodic publication of safety metrics | Enterprise products |
| Red team exercises | Systematic adversarial testing | Before major releases |
| Stakeholder notification | Inform affected parties of risks | When risks are identified |

```markdown
# Responsible Disclosure Template
## Vulnerability Description
[What was found]

## Impact Assessment
[Who is affected, how severely]

## Reproduction Steps
[How to reproduce the issue]

## Recommended Mitigation
[How to fix or reduce the risk]

## Timeline
[When was it found, when was it disclosed, when was it fixed]
```

---

## Workbook

### EXERCISE
Conduct a responsible AI audit on your product: 1) Test for bias with 20 prompts across demographic groups, 2) Run toxicity detection on 50 outputs, 3) Measure hallucination rate on 20 factual queries, 4) Write a model card for your deployment, 5) Create a responsible disclosure template.

### PLAN
Implement responsible AI practices: 1) Schedule quarterly bias audits, 2) Deploy toxicity detection on all outputs, 3) Add hallucination reduction (RAG grounding + citation), 4) Write model cards for all models in production, 5) Set up incident response for safety issues, 6) Publish transparency metrics.

### DECISION
For production AI products: Deploy Llama Guard 3 on all outputs, ground responses with RAG + citations, and audit bias quarterly. For high-stakes applications (healthcare, finance, legal): Add multi-model verification and constrained generation. Always maintain model cards and a responsible disclosure process.

### CHECKLIST
- [ ] Bias evaluation completed on representative prompts
- [ ] Toxicity detection deployed on outputs
- [ ] Hallucination reduction strategy implemented (RAG + verification)
- [ ] Model card written for production model
- [ ] Responsible disclosure process established
- [ ] Quarterly audit schedule set

### ACTION ITEM
1. Run a bias audit: test your model with prompts across 5 demographic groups
2. Deploy Llama Guard 3 on your output pipeline
3. Add citation requirements to your RAG prompts (reduce hallucination)
4. Write a model card for your production deployment
5. Create an incident response plan for harmful outputs
