# Chapter 27: Evaluation & Testing

## Subtitle: Systematic Prompt Engineering, Evaluation, and Quality Assurance

---

## 27.1 Overview

The Claude Console (platform.claude.com) provides a comprehensive environment for prompt engineering, evaluation, and testing—enabling teams to develop, refine, and validate Claude-powered features before and after deployment.

## 27.2 Claude Console Capabilities

| Capability | Description |
|-----------|-------------|
| Prompt engineering | Auto-generate or improve existing prompts |
| Evaluation | Test model responses against real-world scenarios |
| Cookbooks | Pre-built guides and templates for common patterns |
| A/B testing | Compare different prompts side by side |
| Human evaluation | Structured workflows for human review |

## 27.3 Prompt Engineering Workflow

```
Define task
    │
    ▼
Auto-generate initial prompt (or write custom)
    │
    ▼
Test against evaluation dataset
    │
    ▼
Analyze results
    │
    ├── Passes criteria? → Deploy
    ├── Partial? → Iterate on prompt
    └── Fails? → Redesign prompt or switch model
```

## 27.4 Evaluation Methods

| Method | Best For | Automation Level |
|--------|----------|-----------------|
| LLM-as-judge | Scalable, consistent evaluation | Fully automated |
| Human evaluation | Nuanced, subjective quality | Manual + structured |
| Ground truth comparison | Objective accuracy testing | Fully automated |
| Regression testing | Ensuring changes don't break existing behavior | Fully automated |
| A/B testing | Comparing prompt variants | Semi-automated |

## 27.5 A/B Testing Framework

| Component | Detail |
|-----------|--------|
| Test setup | Define prompt variants (A and B) |
| Dataset | Use representative real-world inputs |
| Metrics | Define success criteria (accuracy, tone, format) |
| Sample size | Statistical significance requirements |
| Duration | Minimum run time for reliable results |

### A/B Test Decision Tree

```
A/B test results
    │
    ├── Variant A significantly better? → Deploy A
    ├── Variant B significantly better? → Deploy B
    ├── No significant difference? → Increase sample size or keep current
    └── Both fail criteria? → Redesign prompts
```

## 27.6 Pre-Built Cookbooks

| Cookbook | Use Case | Key Patterns |
|----------|----------|-------------|
| Customer support | Support ticket handling | Classification, routing, response generation |
| Content generation | Marketing copy, summaries | Tone control, format constraints |
| Data extraction | Structured data from unstructured text | Schema enforcement, validation |
| Code generation | Programming assistance | Language-specific patterns, testing |
| Analysis | Document analysis, research | Multi-step reasoning, citation |

## 27.7 Human Evaluation Workflows

| Step | Action | Detail |
|------|--------|--------|
| 1 | Define rubric | Create scoring criteria for each dimension |
| 2 | Select evaluators | Subject matter experts + diverse perspectives |
| 3 | Present outputs | Blind presentation of model responses |
| 4 | Collect scores | Structured scoring per rubric dimension |
| 5 | Analyze | Inter-rater reliability, aggregate scores |
| 6 | Iterate | Feed results back into prompt improvements |

## 27.8 Evaluation Metrics

| Metric | Measures | Collection Method |
|--------|----------|-------------------|
| Accuracy | Correctness of factual claims | Ground truth comparison |
| Relevance | Response addresses the prompt | Human rating or LLM-as-judge |
| Coherence | Logical flow and consistency | Human rating or LLM-as-judge |
| Format compliance | Adherence to output schema | Automated validation |
| Safety | Absence of harmful content | Automated + human review |
| Latency | Response time | Automated measurement |
| Cost | Token usage per response | Automated calculation |

## 27.9 Evaluation Dataset Best Practices

| Practice | Detail |
|----------|--------|
| Use real examples | Base test cases on actual user inputs |
| Cover edge cases | Include unusual, ambiguous, and adversarial inputs |
| Balance categories | Ensure representation across all input types |
| Version datasets | Track changes to evaluation sets over time |
| Avoid overfitting | Don't tune prompts to pass specific tests only |
| Regular refresh | Update datasets as use cases evolve |

---

## Workbook

### EXERCISE
Create an evaluation dataset of 20 test cases for your use case. Include: 10 typical inputs, 5 edge cases, and 5 adversarial inputs. Define scoring rubrics for at least 3 quality dimensions.

### PLAN
Design an evaluation pipeline for your Claude integration. Document: (1) Evaluation method per quality dimension, (2) Dataset creation and maintenance plan, (3) A/B testing protocol, (4) Human evaluation workflow.

### DECISION
Your team needs to evaluate a customer support bot. Should you use: (A) LLM-as-judge for speed, (B) Human evaluation for quality, or (C) A hybrid approach? Compare cost, speed, and reliability for each.

### CHECKLIST
- [ ] Claude Console access set up
- [ ] Evaluation dataset created and versioned
- [ ] Scoring rubrics defined for key dimensions
- [ ] A/B testing framework configured
- [ ] Human evaluation workflow documented
- [ ] Regression testing pipeline established
