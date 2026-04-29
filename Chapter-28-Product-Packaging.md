# Ch 28: Product Packaging

## Subtitle: Containerize, Version, and Ship Your AI Product

---

### Docker Containers for Model Serving

Docker is the standard packaging format for AI inference services. It ensures reproducibility across environments:

```dockerfile
# Dockerfile for vLLM inference
FROM vllm/vllm-openai:latest

COPY ./model_config.yaml /app/config.yaml
COPY ./lora_adapters/ /app/adapters/

EXPOSE 8000

ENTRYPOINT ["vllm", "serve", "meta-llama/Llama-3.1-8B-Instruct", \
    "--host", "0.0.0.0", "--port", "8000", \
    "--quantization", "awq", \
    "--max-model-len", "8192", \
    "--enable-prefix-caching"]
```

```bash
# Build and run
docker build -t my-ai-service:latest .
docker run --gpus all -p 8000:8000 my-ai-service:latest
```

| Container Pattern | Description | Use Case |
|---|---|---|
| Single model container | One model per container | Simple deployments |
| Multi-LoRA container | Base model + multiple adapters | Multi-tenant serving |
| RAG pipeline container | Model + vector DB + embeddings | Full RAG stack |
| Sidecar pattern | Inference + guardrails separate | Safety-critical apps |

---

### API Design: OpenAI-Compatible vs Custom

| Approach | Pros | Cons | When to Use |
|---|---|---|---|
| **OpenAI-compatible** | Drop-in replacement, existing SDKs, easy migration | Limited to chat/completions patterns | Most products |
| **Custom API** | Full flexibility, domain-specific endpoints | More SDK work, no existing tooling | Domain-specific features |
| **Hybrid** | OpenAI-compat core + custom extensions | Best of both, more code | Products with unique features |

```python
# OpenAI-compatible (via vLLM serve) — zero custom API code
# Client uses standard openai SDK
from openai import OpenAI

client = OpenAI(base_url="http://localhost:8000/v1", api_key="empty")
response = client.chat.completions.create(
    model="myorg/my-model",
    messages=[{"role": "user", "content": "Hello"}]
)
```

```python
# Custom API with FastAPI
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI()

class LegalAnalysisRequest(BaseModel):
    contract_text: str
    analysis_type: str  # "risk", "compliance", "summary"
    jurisdiction: str = "us"

@app.post("/v1/analyze-contract")
async def analyze_contract(request: LegalAnalysisRequest):
    result = await legal_pipeline.analyze(
        contract=request.contract_text,
        analysis_type=request.analysis_type,
        jurisdiction=request.jurisdiction
    )
    return result
```

---

### SDK Design Patterns

| Language | Pattern | Library |
|---|---|---|
| Python | Synchronous + async, typed | httpx, pydantic |
| TypeScript | Promise-based, typed | fetch, zod |
| REST | OpenAPI spec generated | FastAPI automatic docs |

```python
# Python SDK pattern
class MyAIClient:
    def __init__(self, api_key: str, base_url: str = "https://api.myproduct.com"):
        self._client = httpx.Client(base_url=base_url, headers={"Authorization": f"Bearer {api_key}"})

    def analyze(self, text: str, analysis_type: str = "general") -> AnalysisResult:
        response = self._client.post("/v1/analyze", json={"text": text, "type": analysis_type})
        response.raise_for_status()
        return AnalysisResult(**response.json())

    async def analyze_async(self, text: str, analysis_type: str = "general") -> AnalysisResult:
        async with httpx.AsyncClient(base_url=self._base_url) as client:
            response = await client.post("/v1/analyze", json={"text": text, "type": analysis_type})
            return AnalysisResult(**response.json())
```

---

### CI/CD with GitHub Actions

```yaml
# .github/workflows/ai-deploy.yml
name: AI Service CI/CD

on:
  push:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Run evaluation tests
        run: |
          pip install deepeval ragas
          python -m pytest tests/eval/ --threshold=0.7
      - name: Run safety tests
        run: python -m pytest tests/safety/

  build:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Build Docker image
        run: docker build -t my-ai-service:${{ github.sha }} .
      - name: Push to registry
        run: |
          docker tag my-ai-service:${{ github.sha }} registry.myorg.com/my-ai-service:latest
          docker push registry.myorg.com/my-ai-service:latest

  deploy:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - name: Deploy to production
        run: kubectl rollout restart deployment/my-ai-service
```

---

### Versioning Strategies

| Component | Version Scheme | Example | When to Bump |
|---|---|---|---|
| API | Semantic versioning | v1.2.3 | Breaking/feature/fix |
| Model | Date-based | 2024.01.15 | Every fine-tune |
| Docker image | Git SHA + latest | `abc1234`, `latest` | Every build |
| LoRA adapter | Model version + adapter | `llama3.1-v2-lora-v1` | Every LoRA update |
| SDK | Semantic versioning | 0.3.0 | API changes |

```bash
# Tag strategy
docker tag my-ai-service:latest my-ai-service:v1.2.0
docker tag my-ai-service:latest my-ai-service:v1.2
docker tag my-ai-service:latest my-ai-service:v1
```

---

## Workbook

### EXERCISE
Package your AI service: 1) Write a Dockerfile for your inference service, 2) Implement an OpenAI-compatible API endpoint using vLLM, 3) Add a custom domain endpoint with FastAPI, 4) Set up GitHub Actions CI/CD with evaluation tests, 5) Tag and push your Docker image.

### PLAN
Design your packaging strategy: 1) Choose API approach (OpenAI-compatible, custom, or hybrid), 2) Write Dockerfile(s) for each service, 3) Set up CI/CD with evaluation gates, 4) Define versioning scheme, 5) Create SDK for your top 2 client languages, 6) Document deployment process.

### DECISION
For most AI products: Start with vLLM's OpenAI-compatible API (zero custom code). Add custom domain endpoints for unique features. Package in Docker with explicit GPU requirements. Use semantic versioning for API, date-based for models. Gate deploys on evaluation scores.

### CHECKLIST
- [ ] Dockerfile written and tested for inference service
- [ ] API endpoint(s) defined (OpenAI-compat + custom if needed)
- [ ] CI/CD pipeline configured with evaluation gates
- [ ] Versioning scheme defined and documented
- [ ] SDK created for primary client language
- [ ] Deployment documentation written

### ACTION ITEM
1. Write a Dockerfile for your vLLM inference service
2. Test the Docker container locally with GPU
3. Set up GitHub Actions with evaluation test gates
4. Define your versioning scheme and tag your first release
5. Create a Python SDK client for your API
