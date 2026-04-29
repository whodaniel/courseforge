# Chapter 35: AI Infrastructure

## TPUs, GPUs, & Cost Optimization

Google Cloud offers the widest range of AI-optimized compute options across TPUs, GPUs, and CPUs from NVIDIA, Intel, AMD, Arm, and Google's own silicon.

---

## The Hardware Menu

| Accelerator | Type | Best For | Price-Performance |
|---|---|---|---|
| **Google TPU v5e** | Google silicon | Gemini inference, fine-tuning | Best for Gemini models |
| **Google TPU v5p** | Google silicon | Large-scale training | Highest throughput for Google models |
| **NVIDIA H100 80GB** | GPU | Largest model training | Highest single-GPU performance |
| **NVIDIA A100 40/80GB** | GPU | Training and inference | Proven workhorse |
| **NVIDIA L4 24GB** | GPU | Inference, fine-tuning | Best cost-efficient inference |
| **AMD MI300X** | GPU | Alternative GPU option | Growing ecosystem |

---

## Cost Optimization Strategies

### Strategy 1: Right-Size Your Compute
```
Task: Gemma 4 2B inference
→ CPU-only Cloud Run instance ($0.02/vCPU-hour)
→ NOT H100 GPU ($3.00/GPU-hour)

Task: Gemini 3.1 Pro fine-tuning
→ A100 80GB ($3.67/GPU-hour)
→ NOT L4 (insufficient VRAM)

Task: Production Gemini inference at scale
→ TPU v5e (best price-perf for Google models)
→ NOT H100 (overkill, more expensive)
```

### Strategy 2: Spot/Preemptible Instances
For non-critical workloads (batch processing, training, experimentation):
- **Spot VMs** — Up to 91% discount, can be preempted
- **Preemptible VMs** — Up to 80% discount, always terminated after 24h

### Strategy 3: Committed Use Discounts
For predictable, steady-state workloads:
- **1-year commitment** — Up to 57% discount
- **3-year commitment** — Up to 70% discount

### Strategy 4: Cascading Architecture
```
                    User Request
                         │
                    ┌────▼────┐
                    │ Router  │ (CPU-only, cheap)
                    └────┬────┘
                         │
              ┌──────────┼──────────┐
              │          │          │
         ┌────▼───┐ ┌───▼────┐ ┌──▼───┐
         │  Flash │ │  Pro   │ │Imagen│
         │ (L4,$) │ │ (A100) │ │(L4,$)│
         │ simple │ │ complex│ │images│
         └────────┘ └────────┘ └──────┘

80% of requests → Flash (cheap)
15% of requests → Pro (expensive, but only when needed)
5% of requests → Imagen (specialized)
```

### Strategy 5: Scale-to-Zero for Dev/Test
```
Dev/staging environments:
- Cloud Run scale-to-zero during off-hours
- GKE scale-down to 0 worker nodes
- Only pay when actively testing
```

---

## Pricing Comparison (Approximate)

| Resource | On-Demand | 1-Year CUD | Spot |
|---|---|---|---|
| L4 GPU | ~$0.70/hr | ~$0.45/hr | ~$0.25/hr |
| A100 80GB GPU | ~$3.67/hr | ~$2.40/hr | ~$1.50/hr |
| H100 80GB GPU | ~$12.00/hr | ~$8.00/hr | ~$4.00/hr |
| TPU v5e | ~$1.20/hr | ~$0.80/hr | N/A |
| Cloud Run (CPU) | ~$0.024/vCPU-hr | N/A | N/A |

*Prices are approximate. Check current Google Cloud pricing for exact figures.*

---

## Pro Tips

1. **Use the pricing calculator.** Before committing to any architecture, model your expected costs at https://cloud.google.com/products/calculator

2. **Start cheap, scale expensive.** Validate with L4/CPU, then upgrade to A100/H100 only when you've proven the workload needs it.

3. **TPUs for Google models, GPUs for everything else.** TPUs are co-designed with Gemini — they offer the best price-performance for Google's own models.

4. **Monitor GPU utilization.** If your GPUs are sitting idle, you're wasting money. Autoscale down when possible.

---
## Workbook: Infrastructure Cost Planning

### PLAN: GPU/TPU Selection
```
My primary workload: inference / training / both
Expected scale: ___ concurrent requests / ___ training hours per month
Primary accelerator: _______________
Why: ________________________________________________
Monthly compute budget: $________
Cost optimization strategies I'll use:
□ Spot/preemptible instances for training
□ Committed use discounts for inference
□ Scale-to-zero for dev/staging
□ Right-size GPU selection
□ Cascading (Flash for 80%, Pro for 20%)
```

### ACTION ITEM
- [ ] Run your numbers through https://cloud.google.com/products/calculator
- [ ] Document your infrastructure plan in `my-workbook/ch35-infrastructure-plan.md`
