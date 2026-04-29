# Appendix A: Model Comparison Matrix

## Subtitle: Comprehensive Model Specifications, Modalities, and Benchmarks

---

## A.1 Model Specifications

| Property | Haiku 4.5 | Sonnet 4.6 | Opus 4.7 | Opus 4.6 |
|----------|-----------|-----------|----------|----------|
| Type | Fast, efficient | Balanced | Maximum capability | Previous frontier |
| Context window (in) | 200K tokens | 1M tokens | 1M tokens | 1M tokens |
| Max output tokens | 64K | 64K | 128K | 128K |
| Input cost | $1/M tokens | $3/M tokens | $5/M tokens |
| Output cost | $5/M tokens | $15/M tokens | $25/M tokens |
| Prompt caching input | $0.10/M tokens | $0.30/M tokens | $0.50/M tokens |
| Batch input | $0.50/M tokens | $1.50/M tokens | $2.50/M tokens |
| Batch output | $2.50/M tokens | $7.50/M tokens | $12.50/M tokens |
| Strength | Speed, cost | Versatility, balance | Complex reasoning |

## A.2 Modality Support

| Modality | Haiku 4.5 | Sonnet 4.6 | Opus 4.7 |
|----------|-----------|-----------|----------|
| Text input | Yes | Yes | Yes |
| Text output | Yes | Yes | Yes |
| Image input | Yes | Yes | Yes |
| PDF input | Yes | Yes | Yes |
| Extended thinking | Yes | Yes | Yes |
| Tool use | Yes | Yes | Yes |
| Code execution | Yes | Yes | Yes |
| Web search | Yes | Yes | Yes |
| Streaming | Yes | Yes | Yes |

## A.3 Feature Support Matrix

| Feature | Haiku 4.5 | Sonnet 4.6 | Opus 4.7 | Opus 4.6 |
|---------|-----------|-----------|----------|----------|
| Prompt caching | Yes | Yes | Yes | Yes |
| Batch processing | Yes | Yes | Yes | Yes |
| System prompts | Yes | Yes | Yes | Yes |
| Multi-turn conversation | Yes | Yes | Yes | Yes |
| Structured outputs (JSON) | Yes | Yes | Yes | Yes |
| Citations | Yes | Yes | Yes | Yes |
| Files API | Yes | Yes | Yes | Yes |
| Vision | Yes | Yes | Yes | Yes |
| Extended thinking | Yes (budget_tokens) | Yes (adaptive + budget) | Yes (adaptive only) | Yes (adaptive + budget) |
| Adaptive thinking | No | Yes | Yes | Yes |
| Context editing | Yes | Yes | Yes | Yes |

## A.4 Model Selection Decision Tree

```
What is your primary need?
├── Speed & cost efficiency
│   └── Haiku 4.5
│       ├── Classification, extraction, routing
│       ├── High-volume, low-complexity tasks
│       └── Real-time with tight latency budgets
├── Balanced performance & cost
│   └── Sonnet 4.6
│       ├── General-purpose applications
│       ├── Summarization, writing, analysis
│       └── Most production workloads
└── Maximum capability
    └── Opus 4.7
        ├── Complex multi-step reasoning
        ├── Research and synthesis
        ├── High-stakes decisions requiring best accuracy
        └── Tasks where quality trumps cost
```

## A.5 Benchmark Quick Reference (Opus 4.7)

| Benchmark | Domain | Opus 4.7 Performance |
|-----------|--------|---------------------|
| MMLU | General knowledge | Top-tier |
| HumanEval | Code generation | High |
| MATH | Mathematical reasoning | High |
| GPQA | Graduate-level science | Strong |
| ARC-AGI | Abstract reasoning | Leading |
| IFEval | Instruction following | Strong |

### Benchmark Details by Model

| Benchmark | Domain | Haiku 4.5 | Sonnet 4.6 | Opus 4.7 |
|-----------|--------|-----------|-----------|----------|
| MMLU | General knowledge | Good | Very High | Top-tier |
| HumanEval | Code generation | Good | High | High |
| MATH | Mathematical reasoning | Moderate | High | High |
| GPQA | Graduate-level science | Moderate | Strong | Strong |
| IFEval | Instruction following | Good | Strong | Strong |

Note: Benchmark scores are directional. Always evaluate on your specific use case.

## A.6 Latency Comparison

| Metric | Haiku 4.5 | Sonnet 4.6 | Opus 4.7 |
|--------|-----------|-----------|----------|
| Time to first token | Fastest | Fast | Moderate |
| Tokens per second | Highest | High | Moderate |
| Best for real-time | Yes | Yes (moderate volume) | No (complex tasks only) |
| Recommended tier | Standard | Standard/Priority | Priority |

### Latency Decision Guide

| Latency Requirement | Recommended Model | Rationale |
|--------------------|------------------|-----------|
| < 500ms first token | Haiku | Fastest time-to-first-token |
| < 1s first token | Haiku or Sonnet | Both acceptable; Sonnet for quality |
| < 2s first token | Any model | Quality becomes the differentiator |
| No real-time requirement | Any model (Batch if async) | Optimize for cost over speed |

## A.6 Cost-Performance Trade-offs

| Scenario | Haiku Cost | Sonnet Cost | Opus Cost | Quality Difference |
|----------|-----------|-------------|-----------|-------------------|
| 1M requests, simple classification | $6 | $18 | $30 | Minimal for simple tasks |
| 100K requests, complex analysis | $0.60 | $1.80 | $3.00 | Significant for complex tasks |
| 10K requests, research synthesis | $0.06 | $0.18 | $0.30 | Opus clearly better |
| Real-time chat (low latency) | Best | Good | Slower | Speed vs. quality trade-off |

## A.7 Model Routing Recommendations

| Request Type | Route To | Rationale |
|-------------|---------|-----------|
| Intent classification | Haiku | Simple, fast, cheap |
| Sentiment analysis | Haiku | Well-solved problem |
| Entity extraction | Haiku | Pattern matching task |
| Email drafting | Sonnet | Needs nuance, not maximum capability |
| Code review | Sonnet | Good balance of speed and quality |
| Document Q&A | Sonnet | Reliable with citations |
| Research report | Opus | Complex synthesis required |
| Strategic analysis | Opus | Multi-step reasoning needed |
| Legal review | Opus | High-stakes accuracy critical |

---

## Workbook

### EXERCISE
For your top 5 use cases, map each to the optimal model using the decision tree above. Calculate the monthly cost difference between using Opus for everything vs. optimal routing.

### DECISION
Your application has 3 endpoints: /classify (high volume, simple), /summarize (medium volume, moderate complexity), /analyze (low volume, high complexity). Which model for each? What's the cost ratio vs. using Sonnet for all three?

### ACTION ITEM
Run the same prompt through Haiku, Sonnet, and Opus. Compare: quality, latency, and cost. Document which model provides the best value for your specific task.
