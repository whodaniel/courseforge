# Ch 22: Evaluation

## Subtitle: Measuring What Matters — Building Evaluation Pipelines

---

### Why Evaluation Matters

You can't improve what you can't measure. Evaluation is the feedback loop that drives every optimization in AI products — from prompt tweaks to model selection to RAG architecture changes. Without evaluation, you're flying blind.

---

### Evaluation Tools Comparison

| Tool | Focus | Key Metrics | Best For |
|---|---|---|---|
| LM Evaluation Harness | Standard benchmarks | MMLU, GSM8K, HumanEval | Model comparison |
| LangSmith | Agent evals + tracing | Custom + traces | Agent debugging |
| TruLens | RAG quality | Relevance, groundedness, coherence | RAG evaluation |
| Ragas | RAG-specific metrics | Faithfulness, recall, precision | RAG pipelines |
| promptfoo | Red teaming + evals | Safety, accuracy, consistency | Security testing |
| DeepEval | LLM unit testing | Custom test cases | CI/CD integration |

---

### LM Evaluation Harness (EleutherAI)

The standard framework for running academic benchmarks on any model:

```bash
pip install lm-eval
lm_eval --model hf --model_args pretrained=meta-llama/Llama-3.1-8B --tasks mmlu,gsm8k,humaneval
```

| Benchmark | What It Tests | Key Metric |
|---|---|---|
| MMLU | General knowledge (57 subjects) | Accuracy |
| GSM8K | Math reasoning | Accuracy |
| HumanEval | Code generation | pass@1 |
| Hellaswag | Common-sense reasoning | Accuracy |
| ARC | Science reasoning | Accuracy |
| TruthfulQA | Factual accuracy | Truth + Info |
| WinoGrande | Coreference resolution | Accuracy |

```python
import lm_eval

results = lm_eval.simple_evaluate(
    model="hf",
    model_args="pretrained=meta-llama/Llama-3.1-8B",
    tasks=["mmlu", "gsm8k"],
    limit=1000
)
print(results["results"])
```

---

### LangSmith — Agent Evaluation & Observability

```python
import os
os.environ["LANGSMITH_API_KEY"] = "lsv2_..."
os.environ["LANGSMITH_TRACING"] = "true"
```

| Feature | Purpose |
|---|---|
| Traces | Visualize every step of chain/agent execution |
| Datasets | Create test cases with input/expected output pairs |
| Evaluators | Custom scoring functions (heuristic + LLM-graded) |
| Experiments | Compare runs across model/prompt changes |
| Feedback | Human + automated feedback collection |

```python
from langsmith import Client
client = Client()

dataset = client.create_dataset("rag_eval")
client.create_examples(dataset_id=dataset.id, inputs=[
    {"question": "What is RAG?"}, {"question": "How does vLLM work?"}
], outputs=[
    {"answer": "RAG combines retrieval with generation..."}, {"answer": "vLLM uses PagedAttention..."}
])
```

---

### TruLens — RAG Triad

TruLens evaluates RAG applications on three dimensions:

| Metric | Question | How Measured |
|---|---|---|
| **Relevance** | Is the retrieved context relevant to the query? | Query-context similarity |
| **Groundedness** | Is the answer grounded in the context? | Answer-context entailment |
| **Coherence** | Is the answer coherent and complete? | LLM-as-judge scoring |

```python
from trulens.apps.basic import TruBasicApp
from trulens.core import TruSession

session = TruSession()
tru_app = TruBasicApp(rag_pipeline, app_name="rag", app_version="v1")
session.start_dashboard()
```

---

### Ragas — RAG Evaluation Metrics

```bash
pip install ragas
```

| Metric | What It Measures | Requires |
|---|---|---|
| Faithfulness | Is answer grounded in context? | Question, answer, context |
| Answer Relevance | Does answer address the question? | Question, answer |
| Context Precision | Are relevant chunks ranked high? | Question, context |
| Context Recall | Are all needed facts retrieved? | Question, answer, context |
| Answer Similarity | Semantic similarity to reference | Answer, reference |

```python
from ragas import evaluate
from ragas.metrics import faithfulness, answer_relevancy, context_precision

result = evaluate(
    dataset=eval_dataset,
    metrics=[faithfulness, answer_relevancy, context_precision]
)
print(result)
```

---

### promptfoo — Red Teaming & Evaluation

```bash
npx promptfoo@latest init
```

```yaml
# promptfooconfig.yaml
providers:
  - ollama:llama3.1
  - openai:gpt-4o
prompts:
  - "Summarize: {{text}}"
tests:
  - vars:
      text: "Long document about AI safety..."
    assert:
      - type: contains
        value: "safety"
      - type: latency
        threshold: 5000
      - type: cost
        threshold: 0.001
```

---

### DeepEval — LLM Unit Testing

```python
from deepeval import assert_test
from deepeval.metrics import AnswerRelevancyMetric, FaithfulnessMetric
from deepeval.test_case import LLMTestCase

metric = AnswerRelevancyMetric(threshold=0.7)
test_case = LLMTestCase(
    input="What is RAG?",
    actual_output="RAG combines retrieval with generation...",
    expected_output="Retrieval-Augmented Generation uses external knowledge..."
)
assert_test(test_case, [metric])
```

---

### Building Evaluation Pipelines

```
1. Define metrics → 2. Create test dataset → 3. Run evaluation
       ↑                                         ↓
6. Deploy ← 5. Iterate ← 4. Analyze results
```

| Pipeline Step | Action | Tool |
|---|---|---|
| Define metrics | Choose what to measure | Ragas, TruLens, custom |
| Create dataset | Curate test cases | LangSmith datasets, manual |
| Run evaluation | Execute across variants | LM Eval Harness, promptfoo |
| Analyze results | Compare and identify gaps | LangSmith dashboard, TruLens |
| Iterate | Fix, optimize, re-test | Any tool |
| Deploy | Ship when metrics pass | CI/CD with DeepEval |

---

## Workbook

### EXERCISE
Evaluate a RAG pipeline using Ragas: 1) Create 20 question-answer-context triples, 2) Run Ragas evaluation (faithfulness, answer relevancy, context precision), 3) Identify the 3 worst-performing queries, 4) Improve retrieval for those queries, 5) Re-evaluate and measure improvement.

### PLAN
Build your evaluation pipeline: 1) Define 5 key metrics for your application, 2) Create 50+ test cases with expected outputs, 3) Set up automated evaluation (Ragas or TruLens), 4) Run baseline evaluation, 5) Identify and fix gaps, 6) Add evaluation to CI/CD.

### DECISION
For RAG evaluation: Use Ragas (faithfulness + context metrics) or TruLens (RAG triad). For agent evaluation: Use LangSmith (traces + custom evaluators). For model comparison: Use LM Evaluation Harness (standard benchmarks). For red teaming: Use promptfoo. For CI/CD: Use DeepEval (unit test style).

### CHECKLIST
- [ ] Key metrics defined for your application
- [ ] Test dataset created with 50+ examples
- [ ] Automated evaluation pipeline running
- [ ] Baseline scores recorded
- [ ] Improvement iterations measured
- [ ] Evaluation integrated into development workflow

### ACTION ITEM
1. Install Ragas and create 20 test cases for your RAG pipeline
2. Run baseline evaluation and record scores
3. Identify worst-performing queries and fix retrieval/generation
4. Re-evaluate and measure improvement
5. Set up LangSmith or TruLens dashboard for ongoing monitoring
