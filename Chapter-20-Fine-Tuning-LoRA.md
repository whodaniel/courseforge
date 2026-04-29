# Ch 20: Fine-Tuning & LoRA

## Subtitle: When and How to Customize Models for Your Domain

---

### Fine-Tuning Decision Framework

```
Need model customization?
├─ New knowledge (facts, domain data)? → RAG (Ch 19)
├─ New behavior (style, format, task)? → Fine-tuning
├─ Both? → RAG + fine-tuning (complementary)
├─ Can prompting solve it? → Try prompting first (cheapest)
└─ Complex reasoning change? → Fine-tuning with RLHF/DPO
```

| Approach | Cost | Data Needed | Quality Gain | Time |
|---|---|---|---|---|
| Prompting | $0 | 0 examples | Baseline | Minutes |
| Few-shot prompting | $0 | 5-20 examples | +10-20% | Minutes |
| RAG | Low | Documents | +15-30% recall | Hours |
| LoRA fine-tuning | Medium | 1K-10K examples | +20-40% | Hours-Days |
| Full fine-tuning | High | 10K+ examples | +30-50% | Days-Weeks |
| RLHF/DPO | Very High | 10K+ ranked pairs | +40-60% | Weeks |

---

### Unsloth — 2x Faster Fine-Tuning

Unsloth accelerates LoRA fine-tuning with custom CUDA kernels:

```bash
pip install unsloth
```

```python
from unsloth import FastLanguageModel

model, tokenizer = FastLanguageModel.from_pretrained(
    model_name="meta-llama/Llama-3.1-8B",
    max_seq_length=2048,
    load_in_4bit=True,
)

model = FastLanguageModel.get_peft_model(
    model,
    r=16,
    target_modules=["q_proj", "k_proj", "v_proj", "o_proj",
                     "gate_proj", "up_proj", "down_proj"],
    lora_alpha=16,
    lora_dropout=0,
    use_gradient_checkpointing="unsloth",
)

from trl import SFTTrainer
trainer = SFTTrainer(
    model=model,
    tokenizer=tokenizer,
    train_dataset=dataset,
    dataset_text_field="text",
    max_seq_length=2048,
)
trainer.train()
model.save_pretrained("my-lora-adapter")
```

| Feature | Unsloth | Standard HuggingFace |
|---|---|---|
| Speed | 2x faster | Baseline |
| Memory | 60% less OOM | Standard |
| Supported models | Llama, Qwen, Gemma, Mistral | All HF models |
| 4-bit LoRA | Yes (optimized) | Yes (standard) |
| Flash attention | Auto-enabled | Manual setup |

---

### PEFT (HuggingFace) — LoRA & QLoRA

```python
from peft import LoraConfig, get_peft_model, TaskType

config = LoraConfig(
    task_type=TaskType.CAUSAL_LM,
    r=16,
    lora_alpha=32,
    lora_dropout=0.05,
    target_modules=["q_proj", "v_proj"],
    bias="none",
)

model = get_peft_model(base_model, config)
print(f"Trainable params: {model.print_trainable_parameters()}")
# Typically 0.1-1% of total parameters
```

| LoRA Parameter | Typical Value | Effect |
|---|---|---|
| r (rank) | 8, 16, 32, 64 | Higher = more capacity, more memory |
| lora_alpha | 2x r | Scaling factor (usually 2x rank) |
| lora_dropout | 0-0.1 | Regularization |
| target_modules | q/k/v/o_proj | Which layers to adapt |
| bias | "none" | Usually disable bias training |

---

### Axolotl — Training Framework

```yaml
# axolotl config.yml
base_model: meta-llama/Llama-3.1-8B
lora_rank: 16
lora_alpha: 32
lora_target_modules:
  - q_proj
  - v_proj
  - k_proj
  - o_proj
datasets:
  - path: my_dataset.jsonl
    type: alpaca
sequence_len: 2048
train_batch_size: 4
gradient_accumulation_steps: 8
learning_rate: 0.0002
num_epochs: 3
```

```bash
axolotl train config.yml
```

---

### TRL — RLHF & DPO

```python
from trl import DPOTrainer, DPOConfig

training_args = DPOConfig(
    output_dir="./dpo-model",
    per_device_train_batch_size=4,
    num_train_epochs=3,
    learning_rate=5e-7,
)

trainer = DPOTrainer(
    model=model,
    ref_model=ref_model,
    args=training_args,
    train_dataset=preference_dataset,
    tokenizer=tokenizer,
)
trainer.train()
```

---

### DeepSpeed — Distributed Training

```bash
pip install deepspeed
```

| ZeRO Stage | Memory Savings | Communication | Use Case |
|---|---|---|---|
| 1 | Optimizer states partitioned | Low | Single GPU, large model |
| 2 | + Gradients partitioned | Medium | Multi-GPU, 70B+ models |
| 3 | + Parameters partitioned | High | Multi-node, 70B+ models |

```bash
deepspeed --num_gpus=4 train.py --deepspeed ds_config.json
```

---

### torchtune — PyTorch Native

```bash
pip install torchtune
tune run lora_finetune_single_device --config llama3/8B_lora
```

---

### When to Fine-Tune vs RAG vs Prompting

| Scenario | Best Approach | Why |
|---|---|---|
| Domain-specific terminology | Fine-tune | Model learns domain vocabulary |
| Company-specific format/style | Fine-tune | Behavior change, not knowledge |
| Factual knowledge base | RAG | Knowledge changes frequently |
| Both style and knowledge | Fine-tune + RAG | Fine-tune for style, RAG for facts |
| Simple output format | Prompting | Cheapest, fastest |
| Safety/compliance | Fine-tune + guardrails | Deep behavior modification |

---

## Workbook

### EXERCISE
Fine-tune a Llama-3.1-8B model with LoRA using Unsloth: 1) Prepare a dataset of 500+ examples in your domain, 2) Configure LoRA with r=16, 3) Train for 3 epochs, 4) Compare fine-tuned vs base model on 20 test prompts.

### PLAN
Design your fine-tuning strategy: 1) Define the specific behavior you want to change (style, format, task), 2) Prepare training data (1K+ examples minimum), 3) Choose between LoRA (r=16) and QLoRA (4-bit + LoRA) based on GPU memory, 4) Train with Unsloth for speed, 5) Evaluate on held-out test set, 6) Merge adapter or serve separately with vLLM.

### DECISION
For most domain customization: Use Unsloth + LoRA (r=16, 4-bit QLoRA). This gives 90%+ of full fine-tuning quality at 10% of the cost. For style/format changes: LoRA is sufficient. For factual knowledge: RAG is better. For both: Fine-tune for style, add RAG for knowledge. For production serving: Merge LoRA weights or use vLLM's multi-LoRA serving.

### CHECKLIST
- [ ] Training data prepared (1K+ examples, cleaned, formatted)
- [ ] Fine-tuning vs RAG decision documented
- [ ] LoRA configuration selected (r, alpha, target modules)
- [ ] Training run completed with Unsloth
- [ ] Evaluated on held-out test set vs base model
- [ ] Serving strategy chosen (merged weights or multi-LoRA)

### ACTION ITEM
1. Prepare 500+ training examples in Alpaca or ShareGPT format
2. Fine-tune Llama-3.1-8B with Unsloth LoRA (r=16, 4-bit)
3. Evaluate on 20 domain-specific prompts — compare vs base model
4. Save the LoRA adapter and test serving with vLLM
5. Document quality improvement and cost of fine-tuning
