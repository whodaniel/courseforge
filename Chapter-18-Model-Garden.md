# Chapter 18: Model Garden

## 200+ Models Under One Roof

Model Garden is Agent Platform's model marketplace — a single destination to discover, test, customize, and deploy over 200 models from Google, Anthropic, Meta, and the open-source community.

---

## Model Categories

### Google First-Party Models

| Model | Type | Best For |
|---|---|---|
| **Gemini 3.1 Pro** | Multimodal LLM | Complex reasoning, agentic coding |
| **Gemini 3.1 Flash** | Multimodal LLM | Fast, cost-efficient tasks |
| **Nano Banana** | Multimodal (with image gen) | Inline image generation |
| **Imagen 4** | Image generation | Highest-fidelity images |
| **Veo 3.1** | Video generation | Cinematic video with native audio |
| **Lyria 3** | Audio generation | Music and sound design |
| **Chirp** | Speech model | Speech-to-text |
| **Gemma 4** | Open LLM | Self-hosted, on-device |

### Third-Party Models

| Model | Provider | Best For |
|---|---|---|
| **Claude Opus** | Anthropic | Complex reasoning, long documents |
| **Claude Sonnet** | Anthropic | Balanced quality and speed |
| **Claude Haiku** | Anthropic | Fast, lightweight tasks |
| **Llama 4** | Meta | Open-weight alternative |

### Open Models

| Model | Best For |
|---|---|
| **Gemma 4** | Open-weight, fine-tunable |
| **Llama variants** | Open-weight, community-supported |

---

## What You Can Do in Model Garden

| Action | Detail |
|---|---|
| **Discover** | Browse all 200+ models with specs and benchmarks |
| **Test** | Try models interactively in Agent Studio |
| **Customize** | Fine-tune models on your data |
| **Deploy** | Deploy to Agent Runtime endpoints |
| **Evaluate** | Compare models objectively with the evaluation service |
| **Monitor** | Track model performance over time |

---

## Model Selection Strategy

```
1. Start with Gemini 3.1 Pro for quality validation
2. If cost is a concern, test Gemini 3.1 Flash as a replacement
3. If Flash quality is sufficient → ship with Flash
4. If Pro quality is needed but cost is still a concern → 
   try Claude Sonnet or Haiku as alternatives
5. For image gen: Nano Banana for inline, Imagen 4 for standalone
6. For video: Veo 3.1
7. For self-hosted: Gemma 4
```

---

## Fine-Tuning in Model Garden

```python
# Fine-tune a model on your data
from vertexai.preview import ModelTuning

job = ModelTuning.create(
    base_model="gemini-3.1-flash",
    training_data="gs://your-bucket/fine-tune-data.jsonl",
    task="text-generation",
    hyperparameters={
        "learning_rate_multiplier": 1.0,
        "epochs": 4,
    },
)

# Deploy the tuned model
endpoint = job.deploy(display_name="my-tuned-flash")
```

---

## Model Evaluation Service

Don't guess which model to use — measure:

```python
# Compare models on your task
from vertexai.preview import ModelEvaluation

evaluation = ModelEvaluation.create(
    task="summarization",
    models=["gemini-3.1-pro", "gemini-3.1-flash", "claude-sonnet"],
    dataset="gs://your-bucket/eval-data.jsonl",
    metrics=["rouge", "bertscore", "human_preference"],
)

print(evaluation.results)
```

---

## Pro Tips

1. **Don't default to the most expensive model.** Test Flash first. It's sufficient for 70%+ of production tasks.

2. **Use the evaluation service, not vibes.** Your intuition about which model is "better" is often wrong for your specific task. Measure.

3. **Fine-tune Flash before upgrading to Pro.** A fine-tuned Flash often outperforms a generic Pro on narrow tasks, at a fraction of the cost.

4. **Multi-model is the norm.** Production systems typically use 2-5 models: Pro for complex reasoning, Flash for high-volume tasks, Imagen for images, etc.

---
## Workbook: Model Selection for Production

### EXERCISE: Model A/B Test

Pick your product's primary task. Test it with 3 different models:

| Model | Quality (1-5) | Latency | Cost/1K requests | Winner? |
|---|---|---|---|---|
| Gemini 3.1 Flash | | | | |
| Gemini 3.1 Pro | | | | |
| Claude Sonnet | | | | |

**Result:** My production model will be ____________ because ____________

### PLAN: Multi-Model Strategy

```
Primary model (80% of traffic): ________________
Secondary model (15% of traffic): ________________
Specialist model (5% of traffic): ________________

Fine-tuning plan:
  Model to fine-tune: ________________
  Dataset: ___________________________
  Expected quality improvement: _____%
```

### ACTION ITEM
- [ ] Run a model comparison for your primary use case
- [ ] Document your production model selection in `my-workbook/ch18-model-selection.md`
