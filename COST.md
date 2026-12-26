# Cost Estimate: AKS vs. Azure Container Apps (East US, 730 hours/month)

Estimated using the [Azure Pricing Calculator](https://azure.microsoft.com/en-us/pricing/calculator/) for running the `churn-api` service in production.

## 1. Azure Kubernetes Service (AKS) — 2 Small Nodes + Load Balancer + Monitoring

| Component | Specification | Est. Monthly Cost (USD) |
|---|---|---:|
| AKS Control Plane | Free Tier (no financial SLA; Standard Tier is +$73.00/mo) | $0.00 |
| Worker Nodes (×2) | 2 × `Standard_B2s` (2 vCPU, 4 GiB RAM each @ ~$0.0416/hr) | $60.74 |
| Managed OS Disks (×2) | 2 × Standard SSD E4/E6 (32–64 GiB per node) | $9.60 |
| Azure Load Balancer | Standard SKU (5 rules @ $0.025/hr + ~10 GB data) | $18.30 |
| Azure Monitor (Logs & Metrics) | Log Analytics (~5 GB/mo ingested @ ~$2.30/GB) + Prometheus | $11.50 |
| **Total (AKS Free Tier)** | | **~$100.14 / month** |
| **Total (AKS Standard SLA Tier)** | *(includes $73.00/mo control-plane SLA)* | **~$173.14 / month** |

## 2. Azure Container Apps (Consumption Plan, Scaled to Zero)

| Component | Specification | Est. Monthly Cost (USD) |
|---|---|---:|
| Compute & Memory (Free Grant) | 180,000 vCPU-s + 360,000 GiB-s + 2M requests / month | $0.00 |
| `churn-api` (0.5 vCPU, 0.5 GiB) | `minReplicas: 0` (scales to zero when idle; low/bursty traffic) | $0.00 |
| Ingress / HTTPS + Built-in Logs | Included with Consumption plan (basic log retention) | $0.00 |
| **Total (Container Apps, low/bursty traffic)** | *(beyond free grant: $0.000024/vCPU-s active, $0.000003/GiB-s)* | **$0.00 – $5.00 / month** |

## When Each Choice Wins

Azure Container Apps wins for single microservices, prototypes, and bursty or low-traffic ML APIs where scaling to zero eliminates paying for idle VMs and saves ~$95–$100/month. AKS wins when you run many services sharing the same cluster nodes (amortizing the fixed node, load balancer, and monitoring cost), need strict Kubernetes primitives like custom CRDs, Gateway API, service meshes, or GPU node pools, or require predictable high-throughput baseline capacity without cold-start latency. AKS also becomes the right choice when platform teams need full multi-cluster GitOps standardization (e.g., Argo CD, Prometheus/Grafana stack, PodSecurity enforcement) across an organization.

---

## 3. Lab 6 — Self-Hosted LLM Cost (`qwen2.5:3b`, Option B Cloud Size)

Formula: `cost per 1M tokens = price_per_hour ÷ (tokens_per_second × 3600) × 1,000,000`

Cloud-size reference price: **Azure Container Apps Consumption Plan** (`2 vCPU, 4 GiB RAM`) = **\$0.216 / hour** while running (`\$0` when scaled to zero).

| Environment | Model & Hardware | Size | Price / hr | Note |
|---|---|---|---:|---|
| Laptop (local) | `qwen2.5:3b` (CPU, `choose_model.py`) | 4 CPU / 15 GB host | \$0.00 (local) | Local dev/testing; skipped live pull on laptop due to 4.1 GB free disk & ~320 KB/s network; CI runs full `qwen2.5:3b` |
| Cloud-size (Option B / ACA) | `qwen2.5:3b` (Ollama baked in) | 2 vCPU, 4 GiB RAM | \$0.216 / hr | Typical CPU throughput ~3–8 tok/s → **~\$7.50–\$20.00 / 1M tokens** (`\$0.216 / (tok_s × 3600) × 1e6`) |

- **Cold start trade-off:** Scaling to zero costs \$0 while idle, but the first request waits for the container + model cold start (minutes on CPU when pulling/loading).
- **When a hosted API wins:** At low or bursty traffic, a hosted API (typically \$0.10–\$0.60 / 1M tokens for small models) is far cheaper and much faster than keeping a CPU-only 2 vCPU / 4 GiB container running (~ \$7.50–\$20 / 1M tokens at low CPU throughput), whereas self-hosting wins for strict data privacy/residency or very high sustained GPU utilization.


