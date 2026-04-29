# Ch 27: HuggingFace Hub

## Subtitle: The AI Community Hub — 2.8M+ Models, Spaces, and Enterprise

---

### Why HuggingFace Hub

HuggingFace Hub is the center of the open-source AI ecosystem. It hosts 2.8M+ models, hosts demo applications in Spaces, provides inference APIs, and offers enterprise features. Building your HF presence is essential for distribution and credibility.

---

### Hub Overview

| Feature | Free | PRO ($9/mo) | Enterprise |
|---|---|---|---|
| Models | Unlimited public repos | + Private repos | + SSO, audit logs |
| Spaces | Basic CPU | Longer timeouts | Private Spaces |
| Inference API | Rate-limited | Higher limits | Dedicated endpoints |
| Storage | Limited | More | Unlimited |
| Collaborators | Limited | More | Unlimited |
| Support | Community | Priority | Dedicated |

---

### Publishing Models

```python
from huggingface_hub import HfApi

api = HfApi()

# Upload a fine-tuned model
api.upload_folder(
    folder_path="./my-finetuned-model",
    repo_id="myorg/my-awesome-model",
    repo_type="model"
)

# Upload LoRA adapter
api.upload_folder(
    folder_path="./lora-adapter",
    repo_id="myorg/my-lora-adapter",
    repo_type="model"
)
```

**Model card template:**
```markdown
---
license: apache-2.0
base_model: meta-llama/Llama-3.1-8B
tags:
  - text-generation
  - fine-tuned
  - legal-domain
---

# Legal-Llama-3.1-8B

## Model Description
Fine-tuned Llama-3.1-8B for legal document analysis.

## Intended Use
- Legal contract review
- Statute interpretation
- Case law summarization

## Limitations
- Not a substitute for legal advice
- English only
- May hallucinate legal citations

## Training Data
10K legal documents (contracts, statutes, case opinions)

## Evaluation
| Metric | Score |
|--------|-------|
| Legal NER F1 | 0.92 |
| Citation Accuracy | 0.87 |
| Hallucination Rate | 0.04 |
```

---

### Spaces — Demo Applications

```bash
# Create a Gradio Space
huggingface-cli repo create my-demo --type space --sdk gradio
```

```python
# app.py for a Gradio Space
import gradio as gr
from transformers import AutoModelForCausalLM, AutoTokenizer

model = AutoModelForCausalLM.from_pretrained("myorg/my-model")
tokenizer = AutoTokenizer.from_pretrained("myorg/my-model")

def generate(text, max_tokens=256):
    inputs = tokenizer(text, return_tensors="pt")
    outputs = model.generate(**inputs, max_new_tokens=max_tokens)
    return tokenizer.decode(outputs[0])

demo = gr.Interface(
    fn=generate,
    inputs=[gr.Textbox(label="Input"), gr.Slider(64, 1024, value=256, label="Max Tokens")],
    outputs=gr.Textbox(label="Output"),
    title="My Model Demo",
    description="Fine-tuned Llama for legal document analysis"
)

demo.launch()
```

| Space SDK | Best For | Hardware |
|---|---|---|
| Gradio | ML demos, quick prototypes | Free CPU, paid GPU |
| Streamlit | Data apps, dashboards | Free CPU |
| Docker | Custom applications, full control | Free CPU, paid GPU |
| Static | Documentation, portfolios | Free |

---

### Inference API & Endpoints

```python
# Free Inference API
from huggingface_hub import InferenceClient

client = InferenceClient(token="hf_...")
response = client.chat_completion(
    model="myorg/my-model",
    messages=[{"role": "user", "content": "Summarize this contract"}],
    max_tokens=256
)
```

| Tier | Rate Limit | Models | Use Case |
|---|---|---|---|
| Free | ~1,000 req/day | Most public models | Prototyping |
| PRO | ~10,000 req/day | Most public models | Development |
| Inference Endpoints | Dedicated | Any model | Production |

**Inference Endpoints (dedicated):**

| GPU | Price/Hour | Use Case |
|-----|-----------|----------|
| T4 | ~$0.06 | Small models (7B), dev/test |
| A10G | ~$0.40 | Medium models (7-13B) |
| A100 | ~$4.00 | Large models (70B+) |
| H100 | ~$8.00 | Fastest inference, largest models |

```python
# Create an Inference Endpoint
from huggingface_hub import create_inference_endpoint

endpoint = create_inference_endpoint(
    name="my-production-endpoint",
    repository="myorg/my-model",
    framework="pytorch",
    accelerator="gpu",
    instance_type="nvidia-a100",
    region="us-east-1",
    type="protected"
)
```

---

### HF Enterprise Features

| Feature | Description | Use Case |
|---|---|---|
| SSO/SAML | Single sign-on integration | Enterprise authentication |
| Audit logs | Track all org activity | Compliance |
| Private repos | Model/dataset/code access control | IP protection |
| Private Spaces | Internal demo applications | Internal tooling |
| BYOC | Bring your own cloud | Data sovereignty |
| Dedicated support | Priority assistance | Production issues |

---

### Building Your HF Presence

| Action | Priority | Impact |
|---|---|---|
| Publish models with detailed model cards | High | Credibility, discoverability |
| Create demo Spaces | High | User acquisition, testing |
| Star and engage with community models | Medium | Visibility, relationships |
| Write blog posts on HF | Medium | Thought leadership |
| Contribute to popular repos | Medium | Reputation |
| Join HF Discord and forums | Low | Community connection |

---

## Workbook

### EXERCISE
Create a HuggingFace presence: 1) Create a HF account and organization, 2) Upload a fine-tuned model with a detailed model card, 3) Create a Gradio Space demo, 4) Test the free Inference API on your model.

### PLAN
Build your HF distribution strategy: 1) Create an organization on HF Hub, 2) Publish all production models with model cards, 3) Create demo Spaces for each model, 4) Set up Inference Endpoints for production, 5) Enable model analytics, 6) Engage with the community.

### DECISION
For open-source distribution: Publish on HF Hub with Apache 2.0 (or your chosen license). For private models: Use HF Enterprise with private repos. For demos: Create Gradio Spaces with free CPU (upgrade to GPU for LLM demos). For production: Use Inference Endpoints or self-host with vLLM.

### CHECKLIST
- [ ] HuggingFace organization created
- [ ] Models published with detailed model cards
- [ ] Gradio Space demo created and working
- [ ] Inference API tested on your models
- [ ] Organization settings configured (visibility, access)
- [ ] Community engagement plan defined

### ACTION ITEM
1. Create a HF organization and upload your model
2. Write a comprehensive model card with evaluation results
3. Create a Gradio Space demo for your model
4. Test the free Inference API endpoint
5. Share your Space URL for community feedback
