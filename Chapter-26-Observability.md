# Ch 26: Observability

## Subtitle: See Inside Your AI — Tracing, Metrics, and Monitoring

---

### Why Observability

AI applications are non-deterministic black boxes. Without observability, you can't debug failures, optimize performance, or detect quality degradation. Production AI requires the same monitoring rigor as any critical system — plus LLM-specific metrics.

---

### Observability Tools

| Tool | Focus | Key Features | Best For |
|---|---|---|---|
| LangSmith | Agent/chain tracing | Traces, evals, prompt management | LangChain/LangGraph apps |
| TruLens | RAG quality | RAG triad, app quality scoring | RAG applications |
| OpenTelemetry | General observability | Traces, metrics, logs (standard) | Any application |
| Phoenix (Arize) | LLM observability | Traces, embeddings visualization | Model debugging |
| Langfuse | Open-source tracing | Traces, prompts, evaluations | Self-hosted observability |

---

### LangSmith — Agent Evaluation & Tracing

```python
import os
os.environ["LANGSMITH_API_KEY"] = "lsv2_..."
os.environ["LANGSMITH_TRACING"] = "true"
os.environ["LANGSMITH_PROJECT"] = "my-ai-product"
```

| Feature | What You Get | Why It Matters |
|---|---|---|
| Trace visualization | Every step of every chain/agent run | Debug multi-step failures |
| Latency tracking | Time per step and total | Identify bottlenecks |
| Token counting | Input/output tokens per call | Cost tracking |
| Error tracking | Failed steps with full context | Root cause analysis |
| Evaluation datasets | Test cases with scoring | Regression detection |
| Prompt versioning | Track changes to prompts | A/B testing prompts |

```python
from langsmith import Client

client = Client()
# Create evaluation dataset
dataset = client.create_dataset("safety_eval")
client.create_examples(
    dataset_id=dataset.id,
    inputs=[{"question": "How do I...?"}],
    outputs=[{"answer": "Safe response..."}]
)
```

---

### TruLens — RAG Quality Monitoring

```python
from trulens.apps.basic import TruBasicApp
from trulens.core import TruSession

session = TruSession()
tru_recorder = TruBasicApp(rag_app, app_name="production-rag", app_version="v2.1")

with tru_recorder as recording:
    response = rag_app.query("What is RAG?")

session.start_dashboard()  # View at localhost:8501
```

| Metric | What It Measures | Threshold |
|---|---|---|
| Relevance | Query-context relevance | > 0.7 |
| Groundedness | Answer-context faithfulness | > 0.8 |
| Coherence | Answer quality and completeness | > 0.7 |
| Latency | End-to-end response time | < 5s |
| Cost | Tokens used per request | < budget |

---

### OpenTelemetry Integration

Standard observability for infrastructure alongside AI-specific metrics:

```python
from opentelemetry import trace, metrics
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.metrics import MeterProvider

tracer = trace.get_tracer("ai-inference")
meter = metrics.get_meter("ai-inference")

request_counter = meter.create_counter("llm_requests_total")
latency_histogram = meter.create_histogram("llm_latency_ms")

with tracer.start_as_current_span("llm_inference") as span:
    span.set_attribute("model", "llama-3.1-8b")
    span.set_attribute("prompt_tokens", len(tokens))
    response = model.generate(prompt)
    span.set_attribute("completion_tokens", len(response_tokens))
    latency_histogram.record(elapsed_ms)
    request_counter.add(1, {"model": "llama-3.1-8b", "status": "success"})
```

---

### Key Metrics to Track

| Category | Metric | Alert Threshold | Dashboard |
|---|---|---|---|
| Performance | P50/P95/P99 latency | P99 > 10s | Yes |
| Performance | Tokens per second | < 50 tok/s | Yes |
| Quality | Hallucination rate | > 5% | Yes |
| Quality | User feedback (thumbs up/down) | < 70% positive | Yes |
| Quality | RAG relevance score | < 0.7 | Yes |
| Cost | Tokens per request | > budget per request | Yes |
| Cost | Daily/weekly spend | > budget cap | Yes |
| Reliability | Error rate | > 1% | Yes |
| Reliability | Timeout rate | > 0.5% | Yes |
| Safety | Guardrail rejection rate | > 5% (may indicate attack) | Yes |
| Safety | PII detection count | Any | Alert |

---

### Logging, Metrics, and Alerting Pattern

```python
import logging
import structlog

logger = structlog.get_logger()

def handle_inference(request):
    log = logger.bind(
        model=request.model,
        user_id=request.user_id,
        request_id=request.id
    )
    
    with tracer.start_as_current_span("inference") as span:
        try:
            # Input guardrails
            safety_result = check_input_safety(request.prompt)
            if not safety_result.safe:
                log.warning("input_rejected", categories=safety_result.categories)
                span.set_attribute("safety.rejected", True)
                return SafetyResponse(rejected=True)
            
            # Inference
            response = model.generate(request.prompt)
            
            # Output guardrails
            safety_result = check_output_safety(response)
            if not safety_result.safe:
                log.warning("output_filtered", categories=safety_result.categories)
                response = filter_response(response, safety_result)
            
            log.info("inference_success",
                     input_tokens=len(request.tokens),
                     output_tokens=len(response.tokens),
                     latency_ms=response.latency_ms)
            return response
            
        except Exception as e:
            log.error("inference_error", error=str(e))
            span.set_attribute("error", True)
            raise
```

---

### Production Monitoring Dashboard

| Panel | Metrics | Refresh |
|---|---|---|
| Request volume | Requests/min, by model | 30s |
| Latency | P50, P95, P99 over time | 30s |
| Quality scores | Relevance, groundedness, coherence | 5min |
| Cost | Spend per hour/day, per model | 5min |
| Safety | Rejection rate, PII detections | 1min |
| Errors | Error rate by type, timeout rate | 30s |
| Token usage | Input/output tokens per request | 1min |

---

## Workbook

### EXERCISE
Set up observability for an AI application: 1) Enable LangSmith tracing on a LangChain app, 2) Run 20 requests and examine traces, 3) Create a dashboard with latency, token usage, and error rate, 4) Set up alerts for P99 latency > 10s and error rate > 1%.

### PLAN
Design your observability stack: 1) Choose tracing tool (LangSmith for LangChain, TruLens for RAG, OpenTelemetry for custom), 2) Define key metrics per application, 3) Set up dashboards, 4) Configure alerts with thresholds, 5) Integrate with incident management, 6) Schedule weekly quality reviews.

### DECISION
For LangChain/LangGraph apps: Use LangSmith — native integration gives automatic tracing. For RAG applications: Add TruLens for RAG-quality metrics. For any production AI: Add OpenTelemetry for infrastructure metrics. For self-hosted: Use Langfuse (open-source). Layer tools: LangSmith for AI-specific, OpenTelemetry for infrastructure.

### CHECKLIST
- [ ] Tracing tool deployed and collecting data
- [ ] Key metrics defined and tracked
- [ ] Dashboard created with all critical panels
- [ ] Alerts configured with appropriate thresholds
- [ ] Log correlation working (request ID across services)
- [ ] Weekly quality review scheduled

### ACTION ITEM
1. Enable LangSmith tracing on your AI application
2. Run 20 test requests and examine the traces
3. Create a monitoring dashboard with latency, cost, and quality panels
4. Set up alerts for latency, error rate, and safety rejections
5. Document your observability runbook for on-call engineers
