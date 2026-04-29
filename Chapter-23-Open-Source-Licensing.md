# Ch 23: Open Source Licensing

## Subtitle: What You Can and Can't Do — A License Decision Framework

---

### Why Licensing Matters

Open-source AI models don't all use the same license. Some restrict commercial use, some cap revenue, and some add attribution requirements. Choosing the wrong model for your product can create legal risk. Understanding licenses is a business decision, not just a technical one.

---

### License Comparison

| License | Commercial Use | Modifications | Distribution | Patent Grant | Copyleft | Key Restrictions |
|---|---|---|---|---|---|---|
| **Apache 2.0** | Full | Yes | Yes | Yes | No | Must include license + notices |
| **MIT** | Full | Yes | Yes | No | No | Must include license |
| **Llama Community** | Yes (with cap) | Yes | Yes | No | No | 700M MAU cap, attribution |
| **Gemma Terms** | Yes (with terms) | Yes | Yes | No | No | Google-specific restrictions |
| **NVIDIA License** | Yes (with terms) | Yes | Yes | No | No | Commercial restrictions apply |
| **CC BY 4.0** | Full | Yes | Yes | No | No | Must give credit |
| **CC BY-NC 4.0** | No (non-commercial) | Yes | Yes | No | No | Commercial use prohibited |

---

### Apache 2.0 — The Gold Standard

- Full commercial use, no restrictions
- Patent grant protects users
- Must include original license and copyright notices
- Must state changes made to files
- Models: Qwen2.5, BGE-M3, nomic-embed-text, Chroma, Qdrant, Milvus

**What you can do**: Use in any product, modify, distribute, sublicense, sell
**What you must do**: Include license, include notices, state changes

---

### MIT License — Simple and Permissive

- Full commercial use, no restrictions
- Simpler than Apache 2.0 (no patent grant)
- Must include license text
- Models: Many embedding models, some tools

**What you can do**: Use in any product, modify, distribute, sublicense, sell
**What you must do**: Include license text
**Risk**: No patent protection (unlike Apache 2.0)

---

### Llama Community License — The Revenue Cap

- Commercial use allowed up to 700M monthly active users
- Above 700M MAU: Must request a license from Meta
- Attribution required ("Built with Llama")
- Cannot use Meta trademarks
- Models: Llama 3.1, Llama 3.3, Llama 4

**Key calculation**: MAU = users who interact with your product in a calendar month. If your product serves end-users who interact with the Llama model output, each end-user counts.

```
Your product has 700M MAU?
├─ Under 700M → Full commercial use, just add attribution
└─ Over 700M → Contact Meta for enterprise license
```

---

### Gemma Terms — Google's Restrictions

- Commercial use permitted with conditions
- Cannot use outputs to train competing models
- Must comply with Google's acceptable use policy
- Cannot reverse-engineer the model
- Models: Gemma 2, Gemma 3, EmbeddingGemma

---

### NVIDIA License — Commercial with Restrictions

- Commercial use permitted
- Cannot redistribute model weights directly
- Specific use-case restrictions (e.g., no weapons development)
- Models: Nemotron, Llama Guard (via Meta)

---

### Decision Framework

```
Choosing a model by license?
├─ Need unrestricted commercial use?
│  ├─ Yes → Apache 2.0 models (Qwen2.5, BGE-M3, Chroma)
│  └─ Under 700M MAU? → Llama Community License also works
├─ Non-commercial research only? → Any license works
├─ Need patent protection? → Apache 2.0 only
├─ Need to redistribute model weights? → Apache 2.0 or MIT
├─ Building a competing model? → Avoid Gemma (restrictions on competing)
└─ Government/defense use? → Check NVIDIA and Llama restrictions
```

---

### License Compatibility Matrix

| Can I combine... | Apache 2.0 | MIT | Llama | Gemma |
|---|---|---|---|---|
| With Apache 2.0? | Yes | Yes | Yes | Check terms |
| With MIT? | Yes | Yes | Yes | Check terms |
| With Llama? | Yes | Yes | Check MAU cap | Check terms |
| With Gemma? | Check terms | Check terms | Check terms | Check terms |

---

### Compliance Checklist for Production

| Requirement | Apache 2.0 | MIT | Llama | Gemma |
|---|---|---|---|---|
| Include license file | Yes | Yes | Yes | Yes |
| Include copyright notice | Yes | Yes | Yes | Yes |
| State changes | Yes | No | No | No |
| Attribution in product | No | No | Yes ("Built with Llama") | Check terms |
| MAU tracking | No | No | Yes | No |
| Patent grant | Yes | No | No | No |

---

## Workbook

### EXERCISE
Audit your current (or planned) AI stack: 1) List every model, framework, and library, 2) Look up each license, 3) Identify any restrictions that affect your product, 4) Document your compliance requirements, 5) Flag any models that need replacement due to license incompatibility.

### PLAN
Build a license compliance plan: 1) Create an inventory of all AI dependencies, 2) Record each license type, 3) Map compliance requirements (attribution, MAU tracking, redistribution), 4) Set up automated license checking in CI/CD, 5) Review quarterly as new models are added.

### DECISION
For maximum freedom: Choose Apache 2.0 models exclusively (Qwen2.5, BGE-M3, Chroma, Qdrant). For Llama models: Safe for most companies (700M MAU cap is very high). For Gemma: Review Google's terms carefully before commercial deployment. Always include license files and required attributions in your product.

### CHECKLIST
- [ ] All AI dependencies inventoried with license types
- [ ] Compliance requirements documented per license
- [ ] Attribution requirements met ("Built with Llama" if applicable)
- [ ] MAU tracking implemented if using Llama models
- [ ] License files included in distribution
- [ ] Quarterly license review scheduled

### ACTION ITEM
1. Create a spreadsheet listing every model, library, and framework you use
2. Look up each license and record key restrictions
3. Implement required attributions (e.g., "Built with Llama")
4. Set up MAU tracking if you use Llama models
5. Add license compliance check to your CI/CD pipeline
