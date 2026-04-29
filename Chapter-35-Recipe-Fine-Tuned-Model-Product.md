# Ch 35: Recipe — Building and Launching a Fine-Tuned Model Product

## Subtitle: From Base Model to Market — Full Fine-Tuning Product Workflow

---

### Overview

This recipe covers the complete workflow: choose a base model, fine-tune it for your domain, serve it in production, package it as a product, and launch. Timeline: 4-6 weeks from start to launch.

---

### Timeline

| Week | Phase | Output |
|---|---|---|
| 1 | Data preparation + base model selection | Clean dataset, chosen model |
| 2 | Fine-tuning + evaluation | Trained LoRA adapter, eval scores |
| 3 | Serving + packaging | vLLM deployment, Docker image, API |
| 4 | Safety + evaluation + docs | Guardrails, eval pipeline, documentation |
| 5 | Beta testing + iteration | Beta feedback, model improvements |
| 6 | Launch | Product live, marketing push |

---

### Step 1: Choose Base Model

| Use Case | Base Model | Params | Why |
|---|---|---|---|
| General assistant | Llama-3.1-8B | 8B | Best general 8B, Apache-adjacent license |
| High quality needed | Llama-3.3-70B | 70B | Frontier quality, fine-tunable |
| Code generation | Qwen2.5-Coder-7B | 7B | Code-specialized |
| Multi-lingual | Qwen2.5-7B | 7B | Strong multi-lingual support |
| Cost-sensitive | Gemma-3-4B | 4B | Small, fast, capable |
| Maximum quality | Llama-4-Maverick-17B-128E | 17B MoE | Best open model quality |

```
Choosing a base model?
├─ Quality is paramount? → Llama-3.3-70B (fine-tune with QLoRA)
├─ Cost/speed priority? → Llama-3.1-8B (fine-tune with LoRA)
├─ Code-focused? → Qwen2.5-Coder-7B
├─ Multi-lingual? → Qwen2.5-7B
└─ Edge deployment? → Gemma-3-4B
```

---

### Step 2: Prepare Training Data

```python
# Format: Alpaca-style JSONL
{"instruction": "Analyze this contract for risks",
 "input": "The lessee shall pay...",
 "output": "Key risks identified: 1) No cap on rent increases..."}

{"instruction": "Summarize the key terms",
 "input": "This agreement establishes...",
 "output": "Key terms: 1) Duration: 24 months..."}
```

| Data Requirement | Minimum | Recommended | Ideal |
|---|---|---|---|
| Total examples | 500 | 2,000 | 10,000+ |
| Input diversity | Varied lengths | Real-world distribution | Representative of production |
| Output quality | Human-reviewed | Expert-verified | Multiple reviewers |
| Format consistency | Same schema | Same schema + style guide | Style guide + quality scoring |

```python
# Data quality checks
def validate_dataset(examples: list[dict]) -> dict:
    issues = []
    for i, ex in enumerate(examples):
        if len(ex["output"]) < 10:
            issues.append(f"Example {i}: output too short")
        if len(ex["input"]) > 4096:
            issues.append(f"Example {i}: input exceeds context")
        if not ex["output"].strip():
            issues.append(f"Example {i}: empty output")
    return {"total": len(examples), "issues": issues, "pass_rate": 1 - len(issues)/len(examples)}
```

---

### Step 3: Fine-Tune with Unsloth

```python
from unsloth import FastLanguageModel
from trl import SFTTrainer

model, tokenizer = FastLanguageModel.from_pretrained(
    model_name="meta-llama/Llama-3.1-8B",
    max_seq_length=2048,
    load_in_4bit=True,
)

model = FastLanguageModel.get_peft_model(
    model, r=16,
    target_modules=["q_proj", "k_proj", "v_proj", "o_proj",
                     "gate_proj", "up_proj", "down_proj"],
    lora_alpha=16, lora_dropout=0,
)

trainer = SFTTrainer(
    model=model, tokenizer=tokenizer,
    train_dataset=dataset,
    dataset_text_field="text",
    max_seq_length=2048,
    args=TrainingArguments(
        per_device_train_batch_size=4,
        gradient_accumulation_steps=8,
        warmup_steps=50,
        num_train_epochs=3,
        learning_rate=2e-4,
        output_dir="./outputs",
    ),
)
trainer.train()
model.save_pretrained("./my-lora-adapter")
```

---

### Step 4: Evaluate Fine-Tuned Model

| Metric | Base Model | Fine-Tuned | Improvement |
|---|---|---|---|
| Domain accuracy | 60% | 89% | +29% |
| Format compliance | 45% | 95% | +50% |
| Hallucination rate | 12% | 4% | -8% |
| User preference | 30% | 85% | +55% |

---

### Step 5: Serve with vLLM

```bash
# Option A: Merge LoRA into base model, then serve
python merge_lora.py --base meta-llama/Llama-3.1-8B --adapter ./my-lora-adapter --output ./merged-model
vllm serve ./merged-model --host 0.0.0.0 --port 8000

# Option B: Multi-LoRA serving (serve multiple adapters)
vllm serve meta-llama/Llama-3.1-8B --enable-lora --lora-modules my-v1=./my-lora-adapter
```

---

### Step 6: Package and Launch

```dockerfile
FROM vllm/vllm-openai:latest
COPY ./merged-model /app/model
EXPOSE 8000
ENTRYPOINT ["vllm", "serve", "/app/model", "--host", "0.0.0.0", "--port", "8000"]
```

| Launch Asset | Purpose | Deadline |
|---|---|---|
| Model card on HF Hub | Credibility + discoverability | Week 4 |
| Gradio demo Space | User trial | Week 4 |
| API documentation | Developer integration | Week 4 |
| Blog post (launch) | Awareness | Week 6 |
| Product Hunt page | Launch visibility | Week 6 |

---

## Workbook

### EXERCISE
Fine-tune a model end-to-end: 1) Prepare 500+ training examples, 2) Fine-tune Llama-3.1-8B with Unsloth LoRA, 3) Evaluate on 20 test cases vs base model, 4) Deploy with vLLM, 5) Create an HF model card and demo Space.

### PLAN
Schedule your fine-tuning project: 1) Week 1: Data collection and cleaning, 2) Week 2: Fine-tuning experiments (try r=8, r=16, r=32), 3) Week 3: Evaluation and best model selection, 4) Week 4: Production deployment + safety guardrails, 5) Week 5: Beta testing with 10 users, 6) Week 6: Launch.

### DECISION
For most domain-specific products: Fine-tune Llama-3.1-8B with Unsloth LoRA (r=16, 4-bit QLoRA). This gives excellent domain adaptation at minimal cost. For higher quality: Use Llama-3.3-70B with QLoRA (requires 2+ A100s). Always evaluate against the base model on domain-specific tasks before deploying.

### CHECKLIST
- [ ] Training data collected, cleaned, and validated (500+ examples)
- [ ] Base model selected based on use case
- [ ] LoRA fine-tuning completed and evaluated
- [ ] Fine-tuned model outperforms base on domain tasks
- [ ] vLLM serving deployed and tested
- [ ] HF model card and demo Space published

### ACTION ITEM
1. Prepare 500+ training examples in Alpaca format
2. Fine-tune with Unsloth LoRA (r=16, 4-bit, 3 epochs)
3. Evaluate on 20 domain test cases — compare vs base model
4. Deploy the fine-tuned model with vLLM
5. Publish on HuggingFace Hub with a detailed model card
