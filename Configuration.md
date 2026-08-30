# Configuration

All settings use the `MCP_` prefix and can be set as environment variables or through
Helm values. Every value listed here is real and read by the server.

## Environment Variables

### Telemetry backends

| Variable | Default | Description |
|----------|---------|-------------|
| `MCP_LOKI_URL` | `""` | Loki endpoint, e.g. `http://loki.monitoring:3100` |
| `MCP_LOKI_TIMEOUT` | `30` | Loki request timeout (seconds) |
| `MCP_PROMETHEUS_URL` | `""` | Prometheus endpoint |
| `MCP_PROMETHEUS_TIMEOUT` | `30` | Prometheus request timeout (seconds) |
| `MCP_TEMPO_URL` | `""` | Tempo endpoint (required for trace tools) |
| `MCP_TEMPO_TIMEOUT` | `30` | Tempo request timeout (seconds) |
| `MCP_ALERTMANAGER_URL` | `""` | Alertmanager endpoint (required for `get_alertmanager_history`) |

### Backend overrides

Setting either group takes precedence over Loki/Prometheus. Detection happens once at
startup and is reported in the pod log.

| Variable | Default | Description |
|----------|---------|-------------|
| `MCP_DATADOG_API_KEY` | `""` | Enables the Datadog backend |
| `MCP_DATADOG_APP_KEY` | `""` | Datadog application key |
| `MCP_DATADOG_SITE` | `datadoghq.com` | Use `datadoghq.eu` for the EU region |
| `MCP_CLOUDWATCH_LOG_GROUP` | `""` | Enables the CloudWatch backend |
| `MCP_CLOUDWATCH_REGION` | `""` | Region for the CloudWatch backend |

### AWS tools

| Variable | Default | Description |
|----------|---------|-------------|
| `MCP_AWS_REGION` | `us-east-1` | Region for CloudTrail, Config, ECR, RDS and ElastiCache tools |

### Limits and behaviour

| Variable | Default | Description |
|----------|---------|-------------|
| `MCP_ENABLE_SANITIZATION` | `true` | Redact PII and secrets in tool output — see [[Security]] |
| `MCP_MAX_LOG_LINES` | `500` | Hard cap on log lines per query |
| `MCP_MAX_QUERY_RANGE_HOURS` | `24` | Hard cap on any query's time range |
| `MCP_LOG_LEVEL` | `INFO` | `DEBUG`, `INFO`, `WARNING`, `ERROR` |
| `MCP_SERVER_NAME` | `k8s-telemetry-mcp` | Name advertised over MCP |

`MCP_MAX_LOG_LINES` and `MCP_MAX_QUERY_RANGE_HOURS` are ceilings, not defaults. A tool
asking for more is clamped down to these values.

## Helm values

```yaml
image:
  repository: ghcr.io/kubeopsai/k8s-telemetry-mcp
  tag: ""                 # defaults to the chart appVersion
  pullPolicy: IfNotPresent

config:
  lokiUrl: ""
  lokiTimeout: 30
  prometheusUrl: ""
  prometheusTimeout: 30
  tempoUrl: ""
  tempoTimeout: 30
  alertmanagerUrl: ""

  # Datadog — prefer an existing Secret so credentials stay out of your values file
  datadogExistingSecret: ""
  datadogApiKeySecretKey: "api-key"
  datadogAppKeySecretKey: "app-key"
  datadogApiKey: ""       # convenience path: generates a Secret for you
  datadogAppKey: ""
  datadogSite: "datadoghq.com"

  cloudwatchLogGroup: ""
  cloudwatchRegion: ""

  awsRegion: "us-east-1"

  enableSanitization: true
  maxLogLines: 500
  maxQueryRangeHours: 24
  logLevel: "INFO"

serviceAccount:
  create: true
  annotations: {}         # eks.amazonaws.com/role-arn here for IRSA

rbac:
  enabled: true           # needed by the Kubernetes API tools

networkPolicy:
  enabled: true
  egressRules:
    - to:
        - namespaceSelector:
            matchLabels:
              name: monitoring
      ports:
        - {protocol: TCP, port: 3100}   # Loki
        - {protocol: TCP, port: 9090}   # Prometheus
        - {protocol: TCP, port: 3200}   # Tempo
        - {protocol: TCP, port: 9093}   # Alertmanager
  dnsNamespaceSelector:
    kubernetes.io/metadata.name: kube-system
  allowAwsApiEgress: true  # set false if you do not use the AWS tools
  awsEndpointCidrs: []     # restrict AWS egress to specific CIDRs

resources:
  limits:   {cpu: 500m, memory: 256Mi}
  requests: {cpu: 100m, memory: 128Mi}
```

### Datadog credentials

Preferred — you own the Secret, and the value never appears in `helm get values`:

```bash
kubectl create secret generic my-datadog -n monitoring \
  --from-literal=api-key=... --from-literal=app-key=...

helm upgrade ... --set config.datadogExistingSecret=my-datadog
```

Passing `config.datadogApiKey` inline instead generates a Secret for you. Simpler for a
trial, but the value is then stored in the Helm release.

## IAM permissions for the AWS tools

Only needed if you use those five tools. Attach to the pod's role (IRSA on EKS).

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": [
      "cloudtrail:LookupEvents",
      "config:GetComplianceDetailsByResource",
      "config:DescribeComplianceByResource",
      "ecr:DescribeImages",
      "ecr:DescribeImageScanFindings",
      "inspector2:ListFindings",
      "rds:DescribeDBInstances",
      "pi:DescribeDimensionKeys",
      "pi:GetResourceMetrics",
      "elasticache:DescribeCacheClusters",
      "cloudwatch:GetMetricStatistics"
    ],
    "Resource": "*"
  }]
}
```

Each tool degrades to a clear error message naming the missing permission rather than
returning an empty result, so you can add permissions incrementally.

## Configuration that no longer exists

If you are upgrading from a release before 1.2.0, these were removed when the project
became open source. They are read by nothing and can be deleted from your values:

| Removed | Why |
|---|---|
| `MCP_AWS_MARKETPLACE_PRODUCT_CODE` / `config.marketplaceProductCode` | No licence check — the server is free |
| `MCP_MARKETPLACE_TIER` / `config.marketplaceTier` | No tiers; all 23 tools are always enabled |
| `MCP_LOCAL_DEV` | Only existed to bypass the licence check |
| `imagePullSecrets` for ECR | The image is public on GHCR |
