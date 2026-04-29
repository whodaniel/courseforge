# Chapter 34: GKE

## Massive Scale Training & Inference

Google Kubernetes Engine (GKE) is the platform for large-scale AI workloads that exceed Cloud Run's capabilities — supporting clusters of up to 15,000 nodes with diverse hardware accelerators.

---

## When You Need GKE

```
You need GKE when:
  ✓ You're training models (not just inference)
  ✓ You need 100+ GPU instances simultaneously
  ✓ You have complex multi-container architectures
  ✓ You need custom networking (multi-region, VPC)
  ✓ You require reserved GPU capacity
  ✓ Your workloads need persistent storage
  ✓ You're running distributed training jobs
```

---

## GKE for AI: Key Features

| Feature | Detail |
|---|---|
| **15,000 node clusters** | Largest managed Kubernetes clusters available |
| **Diverse accelerators** | NVIDIA H100, A100, L4, TPUs, AMD MI300 |
| **GKE Autopilot** | Fully managed — Google handles node provisioning |
| **Dynamic workload scheduling** | Queue, prioritize, and schedule GPU workloads |
| **Rapid node startup** | GPU nodes available in seconds |
| **Image streaming** | Pull container images on-demand, faster startup |
| **GCSFuse** | Mount Cloud Storage buckets directly to pods |

---

## Configuration Patterns

### Inference Cluster
```yaml
# GKE Autopilot inference deployment
apiVersion: apps/v1
kind: Deployment
metadata:
  name: gemini-inference
spec:
  replicas: 10
  template:
    spec:
      containers:
      - name: inference
        image: gcr.io/my-project/inference-server
        resources:
          limits:
            nvidia.com/gpu: 1
            memory: 32Gi
          requests:
            nvidia.com/gpu: 1
            memory: 32Gi
      nodeSelector:
        cloud.google.com/gke-accelerator: "nvidia-l4"
```

### Training Job
```yaml
# Distributed training job
apiVersion: kubeflow.org/v1
kind: PyTorchJob
metadata:
  name: model-training
spec:
  pytorchReplicaSpecs:
    Master:
      replicas: 1
      template:
        spec:
          containers:
          - name: pytorch
            image: gcr.io/my-project/trainer
            resources:
              limits:
                nvidia.com/gpu: 8
                memory: 128Gi
          nodeSelector:
            cloud.google.com/gke-accelerator: "nvidia-h100-80gb"
    Worker:
      replicas: 7
      template:
        spec:
          containers:
          - name: pytorch
            image: gcr.io/my-project/trainer
            resources:
              limits:
                nvidia.com/gpu: 8
```

---

## GPU Selection Guide

| GPU | VRAM | Best For |
|---|---|---|
| **NVIDIA L4** | 24GB | Inference, fine-tuning small models |
| **NVIDIA A100** | 40GB/80GB | Large model inference, training |
| **NVIDIA H100** | 80GB | Largest model training, fastest inference |
| **TPU v5** | N/A | Google-designed AI workloads, best price/performance for Gemini |

---

## GKE Autopilot vs. Standard

| | **Autopilot** | **Standard** |
|---|---|---|
| **Node management** | Fully managed by Google | You manage node pools |
| **GPU availability** | On-demand, may have wait times | Reserved capacity available |
| **Pricing** | Per-pod, per-resource | Per-node (you pay for the whole node) |
| **Best for** | Most AI inference workloads | Training with reserved GPUs |

---

## Pro Tips

1. **Use Autopilot for inference, Standard for training.** Autopilot removes ops overhead. Standard gives you reserved GPU capacity for predictable training workloads.

2. **Use GCSFuse for model weights.** Store model weights in Cloud Storage and mount them via GCSFuse — avoid baking large files into container images.

3. **Right-size your GPU selection.** H100 is overkill for inference. L4 is underpowered for large model training. Match the GPU to the task.

4. **Use dynamic workload scheduling for training.** Queue training jobs and let GKE schedule them when GPU capacity is available — more efficient than over-provisioning.

---
## Workbook: GKE Planning (If Needed)

### PLAN: GKE Cluster Configuration
(Only if Chapter 33 decision = GKE)
```
Cluster type: Autopilot / Standard
Primary use: training / inference / both
Node count: ___
GPU type: _______________
GPU count per node: ___
Reserved capacity needed? Y / N
  → If yes: ___ A100/H100 GPUs reserved
```

### ACTION ITEM
- [ ] If using GKE: document your cluster configuration in `my-workbook/ch34-gke-config.md`
- [ ] If using Cloud Run: skip this chapter, note in your workbook why
