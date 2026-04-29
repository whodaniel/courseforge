# Appendix B: Licensing Quick Reference

## What You Can and Can't Do With Each License

---

### License Summary Table

| License | Commercial Use | Modify | Redistribute | Patent Grant | Copyleft | Key Restriction |
|---|---|---|---|---|---|---|
| Apache 2.0 | Yes | Yes | Yes | Yes | No | Must include license + notices |
| MIT | Yes | Yes | Yes | No | No | Must include license |
| BSD-3 | Yes | Yes | Yes | No | No | Must include license, no endorsement |
| CC BY 4.0 | Yes | Yes | Yes | No | No | Must give credit |
| CC BY-NC 4.0 | No | Yes | Yes | No | No | Non-commercial only |
| Llama Community | Yes (under 700M MAU) | Yes | Yes | No | No | 700M MAU cap, attribution |
| Gemma Terms | Yes (with conditions) | Yes | Yes | No | No | No competing models, AUP |
| NVIDIA License | Yes (with conditions) | Yes | Limited | No | No | No redistribution, use-case limits |
| GPL 3.0 | Yes | Yes | Yes | Yes | Yes | Must share source code |
| AGPL 3.0 | Yes | Yes | Yes | Yes | Yes | Must share source (network use) |

---

### Apache 2.0 — Detailed

**You CAN:**
- Use commercially in any product
- Modify the model/code
- Distribute original or modified versions
- Sublicense
- Use patents covered by the license

**You MUST:**
- Include a copy of the Apache 2.0 license
- Include all copyright notices
- State changes made to files
- Include NOTICE file if one exists

**You CANNOT:**
- Use trademarks of the licensor
- Hold the licensor liable
- Remove or alter license notices

**Models with Apache 2.0**: Qwen2.5 family, BGE-M3, nomic-embed-text, Chroma, Qdrant, Milvus, snowflake-arctic-embed, mxbai-embed-large

---

### MIT License — Detailed

**You CAN:**
- Use commercially in any product
- Modify the model/code
- Distribute original or modified versions
- Sublicense

**You MUST:**
- Include a copy of the MIT license

**You CANNOT:**
- Hold the licensor liable
- No patent grant (unlike Apache 2.0)

**Models with MIT**: BGE-M3, Phi-4, DeepSeek-R1, FAISS

---

### Llama Community License — Detailed

**You CAN:**
- Use commercially (if under 700M MAU)
- Modify the model
- Distribute the model
- Create derivative works

**You MUST:**
- Include "Built with Llama" attribution
- Comply with acceptable use policy
- Track monthly active users

**You CANNOT:**
- Exceed 700M MAU without Meta's permission
- Use Meta trademarks
- Violate the acceptable use policy

**Models with Llama License**: Llama-3.1, Llama-3.2, Llama-3.3, Llama-4, Llama Guard 3

**MAU Calculation**: Count unique end-users who interact with Llama model outputs in a calendar month. If your product has 700M users who each see at least one Llama-generated response per month, you need a Meta license.

---

### Gemma Terms — Detailed

**You CAN:**
- Use commercially (with conditions)
- Modify the model
- Distribute the model

**You MUST:**
- Comply with Google's acceptable use policy
- Include Gemma terms with distributions

**You CANNOT:**
- Use outputs to train competing foundation models
- Reverse-engineer the model
- Violate the acceptable use policy
- Use in ways that harm people

**Models with Gemma Terms**: Gemma 2, Gemma 3, EmbeddingGemma, ShieldGemma

---

### Decision Tree

```
What's your use case?
├─ Unrestricted commercial product?
│  ├─ Under 700M MAU? → Apache 2.0 or Llama Community (both work)
│  └─ Over 700M MAU? → Apache 2.0 models only (Qwen2.5, BGE-M3)
├─ Internal / non-commercial? → Any license works
├─ Need to redistribute model weights? → Apache 2.0 or MIT
├─ Building a competing model? → Avoid Gemma (output restrictions)
├─ Government / defense? → Check Llama and NVIDIA restrictions
├─ Healthcare / HIPAA? → Any license, but check AUP
└─ Academic research? → Any license works, CC BY-NC acceptable
```

---

### Compliance Checklist

| Requirement | Apache 2.0 | MIT | Llama | Gemma | NVIDIA |
|---|---|---|---|---|---|
| Include license file | Yes | Yes | Yes | Yes | Yes |
| Include copyright notice | Yes | Yes | Yes | Yes | Yes |
| State changes | Yes | No | No | No | No |
| Product attribution | No | No | Yes ("Built with Llama") | No | No |
| MAU tracking | No | No | Yes | No | No |
| Acceptable use policy | No | No | Yes | Yes | Yes |
| Patent grant | Yes | No | No | No | No |

---

### License Compatibility for Combined Works

| Can I combine... | With Apache 2.0? | With MIT? | With Llama? | With Gemma? |
|---|---|---|---|---|
| Apache 2.0 code | Yes | Yes | Yes | Review terms |
| MIT code | Yes | Yes | Yes | Review terms |
| Llama model output | Yes | Yes | Track MAU | Review terms |
| Gemma model output | Review terms | Review terms | Review terms | Review terms |
| GPL 3.0 code | Yes | Yes | Incompatible | Incompatible |
| Proprietary code | Yes | Yes | Yes (under MAU cap) | Review terms |
