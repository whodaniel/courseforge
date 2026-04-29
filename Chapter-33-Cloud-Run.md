# Chapter 33: Cloud Run

## Serverless with On-Demand GPUs

Cloud Run is Google's fully managed serverless platform for running containerized applications — including AI models — with on-demand GPU access. It's the primary deployment target for apps built in AI Studio and a key option for production AI workloads.

---

## Key Features for AI Workloads

| Feature | Detail |
|---|---|
| **GPU support** | NVIDIA L4 and A100 GPUs available on-demand |
| **Scale-to-zero** | Pay only when your code is running |
| **One-click deploy from AI Studio** | Go from prototype to production in minutes |
| **Traffic splitting** | A/B test model versions with percentage-based routing |
| **Min instances** | Keep warm instances to avoid cold starts |
| **Autoscaling** | Handle any traffic level automatically |
| **VPC connector** | Access private resources (BigQuery, databases) |

---

## Deploying from AI Studio

```
1. Build your app in AI Studio
2. Click "Deploy to Cloud Run"
3. Configure:
   - Region
   - GPU allocation (if needed)
   - Min/max instances
   - Memory and CPU
4. Get a production URL in minutes
```

---

## GPU Selection

| GPU | Best For | Cost |
|---|---|---|
| **NVIDIA L4** | Inference for most models, cost-efficient | Lower |
| **NVIDIA A100** | Large model inference, fine-tuning, batch processing | Higher |
| **No GPU (CPU only)** | Small models, Gemma 2B, API proxy to Gemini | Lowest |

---

## Configuration Best Practices

```yaml
# Cloud Run service configuration for an AI app
apiVersion: serving.knative.dev/v1
kind: Service
metadata:
  name: my-ai-app
spec:
  template:
    metadata:
      annotations:
        autoscaling.knative.dev/minScale: "1"        # Keep 1 warm instance
        autoscaling.knative.dev/maxScale: "100"       # Scale up to 100
        run.googleapis.com/gpu-type: "nvidia-l4"      # L4 GPU
        run.googleapis.com/gpu-count: "1"             # 1 GPU per instance
    spec:
      containerConcurrency: 10                        # 10 concurrent requests
      timeoutSeconds: 300                             # 5 min timeout for long generation
      containers:
      - image: gcr.io/my-project/my-ai-app
        resources:
          limits:
            nvidia.com/gpu: 1
            memory: 16Gi
```

---

## Cost Optimization

| Strategy | How |
|---|---|
| **Scale to zero** | No traffic = no cost. Use for dev/staging. |
| **Min instances for prod** | Keep 1 warm instance to avoid cold-start latency |
| **Right-size GPU** | Use L4 unless you need A100. CPU-only for API proxies. |
| **Request-based billing** | You pay per request, not per hour. Ideal for spiky traffic. |
| **Committed use discounts** | For predictable, high-volume workloads |

---

## Cloud Run vs. GKE

| | **Cloud Run** | **GKE** |
|---|---|---|
| **Complexity** | Zero ops | Full Kubernetes management |
| **Scaling** | Automatic (0 to N) | Manual or HPA |
| **GPU access** | On-demand | Reserved or on-demand |
| **Best for** | Inference, API services, web apps | Training, batch processing, complex infra |
| **Cold start** | Possible (mitigate with min instances) | No (always running) |
| **Cost model** | Per-request + compute | Always-on compute |

```
Use Cloud Run when:
  ✓ You're deploying an inference API or web app
  ✓ Traffic is variable (scale to zero saves money)
  ✓ You want zero infrastructure management
  ✓ You deployed from AI Studio

Use GKE when:
  ✓ You're training models
  ✓ You need massive scale (15,000+ nodes)
  ✓ You have complex infrastructure requirements
  ✓ You need custom networking or storage configurations
```

---

## Pro Tips

1. **Start with Cloud Run.** Almost every AI application should start on Cloud Run. Only move to GKE if you hit Cloud Run's limits.

2. **Set min instances = 1 for production.** Cold starts on GPU instances take 30-60 seconds. Keep one warm instance for latency-sensitive workloads.

3. **Use Cloud Run as a Gemini API proxy.** If you just need to add authentication, rate limiting, and logging to Gemini API calls, deploy a thin proxy on CPU-only Cloud Run.

4. **Monitor GPU utilization.** If your GPU utilization is consistently low, consider CPU-only instances or a smaller GPU.

---
## Workbook: Deployment Configuration

### PLAN: Cloud Run Service Configuration
```
My app's Cloud Run config:
Region: _______________
GPU: none / L4 / A100
Min instances: ___ (1 for production, 0 for dev)
Max instances: ___
Memory: ___ Gi
CPU: ___ vCPU
Concurrency: ___ (10 for AI apps)
Timeout: ___ seconds (300 for long generation)
Estimated monthly cost: $________
```

### DECISION: Cloud Run vs. GKE
```
My workload:
Expected peak QPS: ___
Need for persistent storage? Y / N
Need for custom networking? Y / N
Training models? Y / N
Need >100 concurrent GPU instances? Y / N

If 0-1 YES → Cloud Run
If 2+ YES → GKE
```

### ACTION ITEM
- [ ] Document your deployment configuration in `my-workbook/ch33-deployment-config.md`
- [ ] Estimate your Cloud Run costs
