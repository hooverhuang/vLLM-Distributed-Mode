# vLLM 多節點分散式推理部署

在 Kubernetes 環境中使用 vLLM 和 Ray 部署大型語言模型（LLM）的多節點分散式推理服務。

## 專案概述

本專案實現了 DeepSeek-R1-70B（140GB）模型在 2 節點 Kubernetes 集群上的 Pipeline Parallel 分散式推理部署，提供 OpenAI-compatible API 服務。

## 技術棧

- **推理框架**: vLLM v0.10.6
- **分散式計算**: Ray Cluster (Kubernetes)
- **容器編排**: Kubernetes
- **模型**: DeepSeek-R1-Distill-Llama-70B
- **並行策略**: Pipeline Parallel + Tensor Parallel

## 架構設計

\`\`\`
Ray Cluster 架構:
├── Head Node
│   └── Ray Head + vLLM API Server
├── Worker Node 1
│   └── Ray Worker + GPU (Pipeline Stage 0)
└── Worker Node 2
    └── Ray Worker + GPU (Pipeline Stage 1)
\`\`\`

**並行配置**:
- Pipeline Parallel Size: 2（2 個節點）
- Tensor Parallel Size: 1（每節點 1 GPU）

## 快速開始

### 前置需求

- Kubernetes 集群（支持 GPU）
- NVIDIA GPU 驅動與 CUDA
- kubectl 已配置
- HuggingFace Token

### 部署步驟

1. **創建 Secret**
\`\`\`bash
kubectl create secret generic hf-secret \
  --from-literal=HF_TOKEN=your_token \
  -n your-namespace
\`\`\`

2. **部署資源**
\`\`\`bash
kubectl apply -f k8s/
\`\`\`

3. **檢查狀態**
\`\`\`bash
kubectl get pods -n your-namespace | grep vllm-ray
kubectl exec -it deployment/vllm-ray-head -- ray status
\`\`\`

4. **測試 API**
\`\`\`bash
kubectl port-forward -n your-namespace svc/vllm-api 8000:8000
curl http://127.0.0.1:8000/v1/models
\`\`\`

## 目錄結構

\`\`\`
.
├── README.md
├── k8s/
│   ├── head-deployment.yaml
│   ├── worker-1-deployment.yaml
│   ├── worker-2-deployment.yaml
│   ├── head-service.yaml
│   └── api-service.yaml
└── docs/
    └── deployment-guide.md
\`\`\`

## 參考文檔

- [vLLM Distributed Serving](https://docs.vllm.ai/en/v0.7.2/serving/distributed_serving.html)
- [Ray Kubernetes Guide](https://docs.ray.io/en/latest/cluster/kubernetes/index.html)

## License

MIT
