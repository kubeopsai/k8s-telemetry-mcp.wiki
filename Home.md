# K8s Telemetry MCP Server

**Give your AI assistant read-only access to your Kubernetes cluster's observability stack.**

Connect Amazon Q, Claude, Kiro, Cursor, or any MCP-compatible assistant to Loki,
Prometheus, Tempo, the Kubernetes API, and a set of AWS services — via one Helm install.

Free and open source under the Apache License 2.0. No licence key, no product code, no
subscription. 23 tools across 6 categories.

## Wiki Pages

- [[Getting Started]] — installation and assistant setup
- [[Tools Reference]] — all 23 tools with parameters and examples
- [[Configuration]] — environment variables and Helm values
- [[Security]] — redaction, RBAC, NetworkPolicy, container hardening
- [[Troubleshooting]] — common issues and fixes
- [[Support]] — how to get help

## Quick Start

```bash
helm repo add k8s-telemetry-mcp https://kubeopsai.github.io/k8s-telemetry-mcp
helm repo update

helm install k8s-telemetry-mcp k8s-telemetry-mcp/k8s-telemetry-mcp \
  --namespace monitoring --create-namespace \
  --set config.lokiUrl=http://loki.monitoring:3100 \
  --set config.prometheusUrl=http://prometheus-server.monitoring:9090 \
  --set config.tempoUrl=http://tempo.monitoring:3200
```

Then point your assistant at it — see [[Getting Started]].

## How It Works

```
You ──► AI Assistant (Amazon Q / Claude / Kiro / Cursor)
              │
              ▼  MCP tool calls over stdio, via kubectl exec
        K8s Telemetry MCP Server  (pod in your cluster)
              │
        ┌─────┼──────┬───────┬──────────┬──────┐
        ▼     ▼      ▼       ▼          ▼      ▼
      Loki  Prom   Tempo  Alertmanager K8s API AWS
```

The server runs as a pod inside your cluster. Your assistant connects with
`kubectl exec`, so there is no ingress, no exposed port, and no API key to manage. Your
telemetry never leaves your cluster except to whichever model provider your assistant
is already using.

## Requirements

- Kubernetes 1.24+ with `kubectl` configured
- Helm 3.x
- At least one telemetry backend: Loki + Prometheus (+ Tempo), or Datadog, or CloudWatch

## Automating This

These tools answer questions when someone types them. If you want the same
investigation to run automatically when Alertmanager fires at 3 AM and land in Slack as
a root-cause analysis, that is [KubeOpsAI Agent](https://kubeopsai.net) — a separate,
commercial product. Everything documented in this wiki is free.
