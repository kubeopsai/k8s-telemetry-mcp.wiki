# Getting Started

## Prerequisites

- Kubernetes 1.24+ with `kubectl` configured and pointing at the target cluster
- Helm 3.x
- At least one telemetry backend reachable from the cluster:
  - [Grafana Loki](https://grafana.com/oss/loki/) plus a log shipper (Promtail, Fluent Bit, or Fluentd) — Loki does not collect logs by itself
  - [Prometheus](https://prometheus.io/)
  - [Grafana Tempo](https://grafana.com/oss/tempo/) (optional, for trace tools)
  - or [Datadog](#datadog), or [CloudWatch](#cloudwatch)

No AWS Marketplace subscription, product code, or registry credentials are needed. The
image is public on GHCR.

## Step 1 — Install via Helm

```bash
helm repo add k8s-telemetry-mcp https://kubeopsai.github.io/k8s-telemetry-mcp
helm repo update

helm install k8s-telemetry-mcp k8s-telemetry-mcp/k8s-telemetry-mcp \
  --namespace monitoring --create-namespace \
  --set config.lokiUrl=http://loki.monitoring:3100 \
  --set config.prometheusUrl=http://prometheus-server.monitoring:9090 \
  --set config.tempoUrl=http://tempo.monitoring:3200
```

> **Label your observability namespace.** The chart ships a NetworkPolicy that permits
> egress only to a namespace labelled `name: <namespace>`. Kubernetes does not apply
> that label automatically, and without it every query is blocked:
>
> ```bash
> kubectl label namespace monitoring name=monitoring
> ```
>
> Alternatively, disable the policy with `--set networkPolicy.enabled=false`.

## Step 2 — Verify

```bash
kubectl get pods -n monitoring -l app.kubernetes.io/name=k8s-telemetry-mcp
kubectl logs -n monitoring -l app.kubernetes.io/name=k8s-telemetry-mcp
```

The log line on a healthy start reports the version and which backends were detected:

```
k8s-telemetry-mcp v1.2.0 ready for exec sessions — logs=LokiClient, metrics=PrometheusClient, traces=TempoClient
```

`logs=none` or `metrics=none` means that backend's URL was not set — recheck the values
you passed in Step 1.

### What the pod is actually running

The MCP protocol here runs over **stdio**, and your assistant starts its own server
process through `kubectl exec`. The pod's own process is a lightweight host
(`k8s-telemetry-mcp-host`) that keeps the pod alive for those exec sessions and answers
the health probes. That is expected — the pod is not itself serving requests.

## Step 3 — Configure Your AI Assistant

> **Prerequisite:** your assistant runs `kubectl exec` on your machine. `kubectl` must
> be on your `PATH` and your active kubeconfig context must point at the cluster where
> the server is installed.

**Amazon Q Developer** — `~/.aws/amazonq/mcp.json`:

```json
{
  "mcpServers": {
    "k8s-telemetry": {
      "command": "kubectl",
      "args": ["exec", "-i", "-n", "monitoring", "deploy/k8s-telemetry-mcp", "--", "k8s-telemetry-mcp"]
    }
  }
}
```

**Claude Desktop / Kiro / Cursor** — the equivalent MCP config file for your client:

```json
{
  "mcpServers": {
    "k8s-telemetry": {
      "command": "kubectl",
      "args": ["exec", "-i", "-n", "monitoring", "deploy/k8s-telemetry-mcp", "--", "k8s-telemetry-mcp"]
    }
  }
}
```

Restart your assistant after saving. It will discover all 23 tools automatically. See
[[Tools Reference]] for the full list.

## Step 4 — Start Asking Questions

```
"Why did the payment pod crash in the last hour?"
"Show me CPU and memory for the api-gateway service"
"Is the checkout service meeting its 99.9% SLO this week?"
"Which namespace is consuming the most resources?"
"Who deleted the payment-service deployment?"
"Why is my pod pending? Show me the Kubernetes events."
"What deployments went out in the last 30 minutes?"
"Which ECR images have critical vulnerabilities?"
```

## Alternative Backends

### Datadog

Setting a Datadog API key makes Datadog the log and metric backend, overriding Loki and
Prometheus.

```bash
kubectl create secret generic my-datadog -n monitoring \
  --from-literal=api-key=<DD_API_KEY> \
  --from-literal=app-key=<DD_APP_KEY>

helm upgrade --install k8s-telemetry-mcp k8s-telemetry-mcp/k8s-telemetry-mcp \
  --namespace monitoring \
  --set config.datadogExistingSecret=my-datadog \
  --set config.datadogSite=datadoghq.com
```

Use `datadoghq.eu` for the EU region. Trace tools still require Tempo.

### CloudWatch

```bash
helm upgrade --install k8s-telemetry-mcp k8s-telemetry-mcp/k8s-telemetry-mcp \
  --namespace monitoring \
  --set config.cloudwatchLogGroup=/aws/containerinsights/my-cluster/application \
  --set config.cloudwatchRegion=us-east-1
```

The pod's IAM role needs `logs:StartQuery`, `logs:GetQueryResults`, and
`cloudwatch:GetMetricStatistics`. On EKS, attach it via IRSA:

```bash
--set serviceAccount.annotations."eks\.amazonaws\.com/role-arn"=arn:aws:iam::123456789012:role/my-role
```

## AWS Tools (optional)

Five tools query AWS directly: `query_cloudtrail`, `get_resource_history`,
`get_resource_compliance`, `get_image_vulnerabilities`, and `get_database_insights`.
They need AWS credentials on the pod (IRSA is the usual route on EKS) and the relevant
read permissions — see [[Configuration]].

If you do not use them, tighten the NetworkPolicy by removing the outbound HTTPS rule
they require:

```bash
--set networkPolicy.allowAwsApiEgress=false
```

## Uninstall

```bash
helm uninstall k8s-telemetry-mcp -n monitoring
```
