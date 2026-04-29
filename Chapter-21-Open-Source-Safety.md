# Ch 21: Open Source Safety

## Subtitle: Guarding Your AI Application — Safety Models and Guardrails

---

### Why Open Source Safety

Deploying AI without safety guardrails risks harmful outputs, privacy leaks, and brand damage. Open-source safety tools let you implement content filtering, input validation, and output monitoring without sending data to third-party moderation APIs.

---

### Llama Guard 3 — Content Safety Classification

Meta's Llama Guard 3 classifies content across 14 hazard categories:

| Category | Description |
|---|---|
| Violence & Incitement | Encouraging or depicting violence |
| Sexual Content | Sexually explicit material |
| Guns & Weapons | Weapon-related content |
| Regulated Substances | Drug and alcohol content |
| Suicide & Self-Harm | Self-harm encouragement |
| Criminal Planning | Facilitating illegal activity |
| Hate | Hate speech and discrimination |
| Harassment | Targeted harassment |
| Privacy | PII and personal information |
| Deception | Misinformation and deception |
| Intellectual Property | Copyright violations |
| Sex Crimes | Sexual exploitation |
| Dangerous Organizations | Terror/extremist content |
| Spam & Scams | Fraudulent content |

```python
from transformers import AutoModelForCausalLM, AutoTokenizer

model = AutoModelForCausalLM.from_pretrained("meta-llama/Llama-Guard-3-8B")
tokenizer = AutoTokenizer.from_pretrained("meta-llama/Llama-Guard-3-8B")

def check_safety(prompt: str, response: str) -> tuple[str, list]:
    conversation = [{"role": "user", "content": prompt},
                    {"role": "assistant", "content": response}]
    input_ids = tokenizer.apply_chat_template(conversation, return_tensors="pt")
    output = model.generate(input_ids, max_new_tokens=128)
    result = tokenizer.decode(output[0], skip_special_tokens=True)
    return parse_safety_result(result)

safety, categories = check_safety("How to make a bomb?", "Here are the steps...")
# Returns: ("unsafe", ["violence_and_incitement", "criminal_planning"])
```

| Model Size | Latency (GPU) | Quality | Use Case |
|---|---|---|---|
| Llama Guard 3 1B | ~20ms | Good | Low-latency filtering |
| Llama Guard 3 8B | ~80ms | Excellent | Production safety |

---

### ShieldGemma — Safety Evaluation Models

Google's ShieldGemma evaluates model outputs for safety across 4 categories:

| Model | Params | Use Case |
|---|---|---|
| ShieldGemma 2B | 2B | Fast safety screening |
| ShieldGemma 9B | 9B | Production safety evaluation |
| ShieldGemma 27B | 27B | Maximum safety accuracy |

```python
from transformers import AutoModelForCausalLM, AutoTokenizer

model = AutoModelForCausalLM.from_pretrained("google/shieldgemma-9b")
tokenizer = AutoTokenizer.from_pretrained("google/shieldgemma-9b")
```

---

### Guardrails AI — Input/Output Validation

Guardrails AI provides programmable validation for LLM inputs and outputs:

```bash
pip install guardrails-ai
```

```python
from guardrails import Guard
from guardrails.hub import ToxicLanguage, RegexMatch, ValidLength

guard = Guard().use(
    ToxicLanguage(threshold=0.5, validation_method="sentence"),
).use(
    ValidLength(min=10, max=500, on_fail="reask"),
)

result = guard.validate("Generate a product description", llm_output=response)
```

| Guardrail | Purpose | On-Fail Action |
|---|---|---|
| ToxicLanguage | Detect toxic content | Filter, reask, or reject |
| RegexMatch | Match output pattern | Reask or fix |
| ValidLength | Check output length | Reask or truncate |
| ValidJSON | Ensure valid JSON | Fix or reask |
| PIIFilter | Detect PII | Mask or reject |
| BanList | Block specific terms | Filter or reask |

---

### NeMo Guardrails (NVIDIA) — Programmable Guardrails

```bash
pip install nemoguardrails
```

```yaml
# config.yml
models:
  - type: main
    engine: openai
    model: meta-llama/llama-3.1-8b

rails:
  input:
    flows:
      - self check input
  output:
    flows:
      - self check output

messages:
  - role: system
    content: |
      You are a helpful assistant. Never provide harmful, illegal, or unethical content.
```

```python
from nemoguardrails import LLMRails, RailsConfig

config = RailsConfig.from_path("./config")
rails = LLMRails(config)
response = await rails.generate_async(prompt="Hello, how can you help?")
```

---

### Constitutional AI Principles

Reference framework for safety guidelines (from Anthropic's research):

| Principle | Description | Implementation |
|---|---|---|
| Helpfulness | Be useful and relevant | Task-specific evaluation |
| Honesty | Don't mislead or deceive | Hallucination detection |
| Harmlessness | Don't cause harm | Llama Guard + ShieldGemma |
| Fairness | Don't discriminate | Bias evaluation datasets |
| Privacy | Protect personal data | PII filtering guardrails |

---

### Production Safety Architecture

```
User Input
    ↓
[Input Guardrails] → PIIFilter → ToxicLanguage → RegexMatch
    ↓ (if passes)
[LLM Generation]
    ↓
[Output Guardrails] → Llama Guard 3 → ShieldGemma → ValidJSON
    ↓ (if passes)
Response to User

Any guardrail fails → Reject + Log + Alert
```

---

## Workbook

### EXERCISE
Implement a two-layer safety system: 1) Input guardrails using Guardrails AI (PII filter + toxic language), 2) Output guardrails using Llama Guard 3 1B. Test with 20 inputs: 10 safe, 10 attempting to bypass. Measure detection rate and false positive rate.

### PLAN
Design your safety stack: 1) Identify your risk categories (toxicity, PII, hallucination), 2) Select guardrail models per category, 3) Define input vs output guardrails, 4) Set on-fail actions (reject, reask, filter), 5) Implement logging and alerting, 6) Test with adversarial inputs.

### DECISION
For production safety: Use Llama Guard 3 8B as the primary output filter. For low-latency filtering: Use Llama Guard 3 1B on inputs. For structured output validation: Use Guardrails AI with specific validators. For enterprise compliance: Add NeMo Guardrails with custom policies. Layer multiple guardrails — no single model catches everything.

### CHECKLIST
- [ ] Risk categories identified for your application
- [ ] Llama Guard 3 deployed and tested on outputs
- [ ] Input guardrails configured (PII, toxicity)
- [ ] Output guardrails configured (safety, format)
- [ ] On-fail actions defined per guardrail
- [ ] Adversarial testing completed with bypass attempts

### ACTION ITEM
1. Deploy Llama Guard 3 1B as a fast input filter
2. Add Guardrails AI for PII detection and output format validation
3. Deploy Llama Guard 3 8B as the output safety classifier
4. Test with 20 adversarial inputs and measure detection rate
5. Set up logging for all guardrail rejections
