# Chapter 6: Gemma 4

## The Open Model

Gemma 4 is Google's most advanced open model to date — frontier-level reasoning and coding in weights you can download, modify, and run anywhere.

---

## What "Open" Means Here

| Right | Status |
|---|---|
| Download weights | Yes |
| Run locally | Yes |
| Fine-tune | Yes |
| Modify architecture | Yes |
| Commercial use | Yes (check current license terms) |
| Distribute derivatives | Yes (under same license) |
| Access training data | No |

Gemma is **open-weight**, not open-source in the strictest sense. You get the model weights and can do essentially anything with them, but you don't get the training data or code.

---

## When to Choose Gemma 4

```
Choose Gemma 4 when:
  ✓ You need on-device inference (mobile, edge, embedded)
  ✓ You operate in air-gapped / no-internet environments
  ✓ You need full control over inference infrastructure
  ✓ Data sovereignty requires local processing
  ✓ You want to fine-tune on proprietary data without API calls
  ✓ You're building a product where per-token API costs don't scale
  ✓ You need to audit the model internals for compliance
```

---

## Gemma 4 Variants

Gemma 4 ships in multiple sizes. Choose based on your hardware and quality requirements:

| Size | Parameters | Best For | Min Hardware |
|---|---|---|---|
| **Gemma 4 2B** | 2B | Mobile, edge, micro-services | 4GB RAM |
| **Gemma 4 9B** | 9B | On-device quality tasks | 8GB RAM |
| **Gemma 4 27B** | 27B | Server-side, fine-tuning base | 16GB+ GPU |
| **Gemma 4** | Largest | Maximum open-weight quality | Multi-GPU |

---

## Access Points

| Platform | Use Case |
|---|---|
| **Kaggle** | Quick experimentation, notebooks |
| **AI Studio** | Prompt and test in browser, deploy to Cloud Run |
| **HuggingFace** | Download weights, community integrations |
| **Agent Platform Model Garden** | Production deployment on Google Cloud |
| **Local** | Ollama, llama.cpp, vLLM, or any GGUF/ONNX runtime |

---

## Deployment to Cloud Run from AI Studio

Gemma models can be deployed directly from AI Studio to Cloud Run with one click — no infrastructure management needed:

```
1. Open AI Studio → Select Gemma model
2. Click "Deploy to Cloud Run"
3. Configure GPU allocation
4. Get a production endpoint in minutes
```

---

## Fine-Tuning Gemma 4

For custom domains, fine-tuning Gemma gives you a model that knows your specific vocabulary, style, and patterns:

```python
# Via Agent Platform
from vertexai.preview import ModelTraining

job = ModelTraining.create(
    base_model="gemma-4-27b",
    dataset="gs://your-bucket/training-data.jsonl",
    task="text-generation",
    hyperparameters={
        "learning_rate": 2e-5,
        "epochs": 3,
        "batch_size": 8,
    },
)

# Deploy the fine-tuned model
endpoint = job.deploy(endpoint_display_name="gemma-4-custom")
```

---

## Gemma vs. Gemini — Decision Framework

```
Do you need the absolute best quality available?
  YES → Gemini 3.1 Pro
  NO ↓

Do you need to run offline / on-device / air-gapped?
  YES → Gemma 4
  NO ↓

Do you need to fine-tune on proprietary data without API calls?
  YES → Gemma 4
  NO ↓

Are per-token API costs a concern at your scale?
  YES → Gemma 4 (self-hosted, marginal cost = compute only)
  NO ↓

Default → Gemini 3.1 Pro (highest quality, no infra overhead)
```

---

## Pro Tips

1. **Gemma 4 27B is the sweet spot** for most self-hosted use cases — near-frontier quality at manageable resource requirements.
2. **Use Gemma for data-privacy features.** Market your product as "your data never leaves your device" by running Gemma locally.
3. **Fine-tune for domain specificity.** A fine-tuned Gemma 4 27B will outperform a generic Gemini 3.1 Pro on narrow domain tasks.
4. **Combine with Gemini via cascading.** Use Gemma locally for quick/cheap tasks, escalate to Gemini Pro for complex reasoning — this hybrid pattern optimizes both cost and quality.

---

## Workbook: Self-Hosted vs. API Decision

### DECISION: Do You Need Gemma?

```
Answer for your product:

Do you need offline/air-gapped operation?           Y / N
Do you need to fine-tune on proprietary data?        Y / N
Will you exceed $500/month in API costs?             Y / N
Do you need to guarantee data never leaves your infra? Y / N
Do you have GPU infrastructure (or budget for it)?   Y / N

If 2+ YES → Gemma is worth evaluating
If 0-1 YES → Stick with Gemini API
```

### PLAN: If Using Gemma, Which Size?

```
My target deployment environment: ___________________
Available GPU memory: _________ GB
Expected concurrent users: _________

Gemma 4 variant: __________ (2B / 9B / 27B / largest)
Why: _______________________________________________

Fine-tuning needed? Y / N
If yes, on what data: ______________________________
```

### EXERCISE: Test Gemma Locally

If you have local GPU or want to test in AI Studio:

```
Model tested: gemma-4-_____b-it
Prompt: ____________________________________________
Response quality (1-5): ____
Latency: ____
Compared to Gemini 3.1 Flash quality: ____

Is the quality sufficient for my use case? Y / N
```

### ACTION ITEM

- [ ] If considering self-hosting: test Gemma 4 27B in AI Studio and compare to Flash
- [ ] Document your API vs. self-host decision in `my-workbook/ch06-self-host-decision.md`
