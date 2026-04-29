# Ch 16: DSPy — Programming with Prompts

## Subtitle: Stop Writing Prompts — Start Programming Them

---

### Why DSPy

DSPy replaces manual prompt engineering with declarative programming. You define what you want (signatures), and DSPy optimizes how to get it (teleprompters). This yields prompts that outperform hand-crafted ones — and adapts automatically when you change models.

```bash
pip install dspy
```

---

### Core Abstractions

| Abstraction | Purpose | Analogy |
|---|---|---|
| **Signature** | Define input/output types | Function type signature |
| **Module** | Composable processing step | Neural network layer |
| **Teleprompter** | Automatic prompt optimizer | Training loop |
| **Metric** | Evaluation function | Loss function |

```python
import dspy

# Signature: define what, not how
class QASignature(dspy.Signature):
    """Answer questions with detailed reasoning."""
    question: str = dspy.InputField()
    answer: str = dspy.OutputField()

# Module: compose signatures into pipelines
class RAGModule(dspy.Module):
    def __init__(self):
        self.retrieve = dspy.Retrieve(k=5)
        self.generate = dspy.ChainOfThought(QASignature)

    def forward(self, question):
        context = self.retrieve(question).passages
        prediction = self.generate(context=context, question=question)
        return prediction
```

---

### Built-in Modules

| Module | Behavior | Use Case |
|---|---|---|
| `dspy.Predict` | Direct prediction from signature | Simple tasks |
| `dspy.ChainOfThought` | Adds reasoning before answer | Complex reasoning |
| `dspy.ReAct` | Interleaves thought + action + observation | Tool-using agents |
| `dspy.Retrieve` | Fetches passages from retriever | RAG |
| `dspy.ProgramOfThought` | Generates and executes code | Math, data analysis |
| `dspy.MultiChainComparison` | Compares multiple reasoning chains | Quality improvement |

---

### Teleprompters — Automatic Optimization

| Optimizer | Strategy | Cost | Quality |
|---|---|---|---|
| `BootstrapFewShot` | Generates demo examples | Low | Good |
| `BootstrapFewShotWithRandomSearch` | Searches over demo combinations | Medium | Better |
| `MIPROv2` | Optimizes instructions + demos | High | Best |
| `BootstrapFinetune` | Fine-tunes model on demos | High | Best for small models |

```python
# Define metric
def answer_accuracy(example, prediction, trace=None):
    return example.answer.lower() == prediction.answer.lower()

# Optimize with teleprompter
from dspy.teleprompt import BootstrapFewShot

optimizer = BootstrapFewShot(metric=answer_accuracy, max_bootstrapped_demos=4)
optimized_rag = optimizer.compile(RAGModule(), trainset=train_examples)

# The optimized module now has few-shot examples automatically
print(optimized_rag.generate.dumps())
```

---

### DSPy vs Manual Prompt Engineering

| Aspect | Manual Prompts | DSPy |
|---|---|---|
| Approach | Trial and error | Declarative + optimize |
| Model changes | Rewrite prompts | Re-optimize (automatic) |
| Reproducibility | Low (undocumented tweaks) | High (code-defined) |
| Scalability | Manual per-task | One optimizer per pipeline |
| Quality | Often plateaus | Typically higher with optimization |
| Learning curve | Low (anyone can write prompts) | Medium (new abstractions) |

---

### DSPy with Open Models

```python
# Configure DSPy with open models
lm = dspy.LM('ollama_chat/llama3.1', api_base='http://localhost:11434', api_key='')
# Or
lm = dspy.LM('together/meta-llama/Llama-3.3-70B-Instruct-Turbo', api_key=os.environ['TOGETHER_API_KEY'])

dspy.configure(lm=lm, rm=dspy.ColBERTv2(url='http://20cxi.westus2.cloudapp.azure.com:3000'))

# Same code works — DSPy optimizes for whatever model you configure
rag = RAGModule()
optimizer = BootstrapFewShot(metric=answer_accuracy, max_bootstrapped_demos=4)
optimized = optimizer.compile(rag, trainset=train_data)
```

---

### When DSPy Beats Manual Prompt Engineering

| Scenario | DSPy Advantage |
|---|---|
| Switching models frequently | Re-optimize instead of rewrite |
| Complex multi-step pipelines | Compose modules, optimize end-to-end |
| Large evaluation sets | Automatic bootstrapping of examples |
| Team collaboration | Code-defined, version-controlled prompts |
| Production reliability | Metric-driven optimization, reproducible |

| Scenario | Manual Might Be Better |
|---|---|
| One-off, simple prompts | DSPy overhead not justified |
| Creative writing | Hard to define evaluation metrics |
| Rapid prototyping | Manual is faster for initial exploration |
| Very small datasets | DSPy needs enough examples to optimize |

---

### Decision Tree

```
Should I use DSPy?
├─ Switching models often? → YES (auto-re-optimize)
├─ Complex multi-step pipeline? → YES (composable modules)
├─ Have evaluation data? → YES (metric-driven optimization)
├─ Simple single prompt? → MAYBE (overhead may not be worth it)
├─ Creative/artistic output? → NO (hard to define metrics)
└─ No evaluation data? → Collect data first, then use DSPy
```

---

## Workbook

### EXERCISE
Implement a RAG module in DSPy with `ChainOfThought`: 1) Define a signature for question answering, 2) Build a RAG module with retrieval + generation, 3) Optimize with `BootstrapFewShot` on 20 examples, 4) Compare optimized vs unoptimized answers on 10 test questions.

### PLAN
Integrate DSPy into your prompt workflow: 1) Identify 3 tasks currently using manual prompts, 2) Define signatures for each, 3) Build DSPy modules, 4) Collect training examples, 5) Define metrics, 6) Optimize with teleprompters, 7) Compare vs manual baselines.

### DECISION
For production RAG pipelines: Use DSPy with `ChainOfThought` + `BootstrapFewShot` — automatic optimization consistently beats manual prompts. For simple classification: Use `dspy.Predict` with a clear signature. For agent workflows: Use `dspy.ReAct` with tool definitions. For fine-tuning small models: Use `BootstrapFinetune` to generate training data.

### CHECKLIST
- [ ] DSPy installed and model configured
- [ ] Signatures defined for target tasks
- [ ] Modules composed into pipelines
- [ ] Training examples collected
- [ ] Metrics defined for evaluation
- [ ] Teleprompter optimization run and compared

### ACTION ITEM
1. Install DSPy and configure with an open model (Ollama or Together AI)
2. Define a signature for your most important task
3. Build a module using `ChainOfThought` or `ReAct`
4. Create 20 training examples and a metric function
5. Optimize with `BootstrapFewShot` and compare optimized vs baseline quality
