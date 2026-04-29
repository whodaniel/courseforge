# Appendix B: Pricing Summary & Free Tier Limits

## Free Tiers

| Service | Free Allowance |
|---|---|
| **Google AI Studio** | Limited free quota for Gemini API calls |
| **Gemini CLI** | Quotas shared with Code Assist Standard edition |
| **Gemini App** | Free for personal use |
| **Google Cloud** | $300 free credits for new accounts (90 days) |
| **Cloud Run** | 2M requests/month, 360K GB-seconds memory |
| **BigQuery** | 10 GB storage, 1 TB queries/month |
| **Firebase** | Spark plan (generous free tier) |

---

## Gemini API Pricing (Approximate)

| Model | Input (per 1M tokens) | Output (per 1M tokens) |
|---|---|---|
| **Gemini 3.1 Pro** | ~$1.25 | ~$5.00 |
| **Gemini 3.1 Flash** | ~$0.075 | ~$0.30 |
| **Imagen 4** | ~$0.01-$0.04/image | — |
| **Veo 3.1** | ~$0.10-$0.50/video | — |

*Prices approximate as of April 2026. Check current pricing at https://cloud.google.com/generative-ai-pricing*

---

## Google Cloud AI Infrastructure Pricing

| Resource | On-Demand | 1-Year CUD | Spot |
|---|---|---|---|
| L4 GPU | ~$0.70/hr | ~$0.45/hr | ~$0.25/hr |
| A100 40GB GPU | ~$2.48/hr | ~$1.60/hr | ~$1.00/hr |
| A100 80GB GPU | ~$3.67/hr | ~$2.40/hr | ~$1.50/hr |
| H100 80GB GPU | ~$12.00/hr | ~$8.00/hr | ~$4.00/hr |
| TPU v5e | ~$1.20/hr | ~$0.80/hr | N/A |

---

## Agent Platform Pricing

| Component | Pricing Model | Approximate Cost |
|---|---|---|
| Agent Runtime | Per-execution + compute | Varies by usage |
| Memory Bank | Per-profile + storage | Varies |
| Agent Gateway | Per-request | Minimal |
| Model Armor | Per-request | Minimal |
| Agent Evaluation | Per-evaluated conversation | Minimal |
| Agent Simulation | Per-simulated conversation | Pay-per-use |
| BigQuery AI | Per-query + AI function calls | On-demand or flat-rate |

*For exact pricing, contact Google Cloud sales or use the pricing calculator.*

---

## Cost-Saving Tips

1. **Use Flash over Pro** — 10x cheaper, sufficient for 70%+ of tasks
2. **Self-host Gemma** — Zero per-token cost, you only pay compute
3. **Use Cloud Run scale-to-zero** — No traffic = no charge
4. **Spot instances for training** — Up to 91% discount
5. **Committed use discounts** — Up to 70% for steady workloads
6. **Generate embeddings in BigQuery** — Avoids separate API costs
7. **Free $300 credits** — Use for your first production deployment
