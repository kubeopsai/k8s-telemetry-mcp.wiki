# Troubleshooting

## Pod Not Starting

**Symptom:** Pod exits immediately or stays in `CrashLoopBackOff`.

```bash
kubectl describe pod -n monitoring -l app.kubernetes.io/name=k8s-telemetry-mcp
kubectl logs -n monitoring -l app.kubernetes.io/name=k8s-telemetry-mcp
```

**Common causes:**

| Log message | Fix |
|-------------|-----|
| `MCP_AWS_MARKETPLACE_PRODUCT_CODE is not set` | Set `config.marketplaceProductCode` in Helm values |
| `License check failed` | Verify product code is correct and EKS node role has `aws-marketplace:RegisterUsage` permission |
| `ImagePullBackOff` | Re-create the ECR pull secret — the token may have expired |

**IAM permission required on EKS node role:**
```json
{
  "Effect": "Allow",
  "Action": "aws-marketplace:RegisterUsage",
  "Resource": "*"
}
```

## Cannot Connect to Loki / Prometheus / Tempo

```bash
# Check service URLs
kubectl get svc -n monitoring

# Test connectivity from inside the pod
kubectl exec -it -n monitoring deploy/k8s-telemetry-mcp -- \
  curl -s http://loki:3100/ready
```

Check that `MCP_LOKI_URL`, `MCP_PROMETHEUS_URL`, and `MCP_TEMPO_URL` match the actual service names and ports in your cluster.

## Logs Returning Empty Results

`query_pod_logs` and `analyze_logs` return empty results when Loki has no data.

**Loki does not collect logs on its own** — you need a log shipper pushing logs into it.

```bash
# Check if a shipper is running
kubectl get pods -n monitoring | findstr /i "promtail fluent"
```

If nothing is returned, install Promtail:
```bash
helm upgrade --install promtail grafana/promtail \
  --namespace monitoring \
  --set config.lokiAddress=http://loki:3100/loki/api/v1/push
```

Then verify Loki has data:
```bash
curl "http://loki:3100/loki/api/v1/query?query={namespace=\"default\"}"
```

## SLO Status Shows `no_data`

`check_slo_status` returns `no_data` when Prometheus has no `http_requests_total` metrics for the service.

Your application needs to emit Prometheus metrics. Options:
- Add a Prometheus client library to your service
- If using Istio, enable metrics collection
- Verify Prometheus has a scrape config for your service:
  ```bash
  kubectl get servicemonitor -n <your-namespace>
  ```

## AI Assistant Not Discovering Tools

1. Verify the pod is running: `kubectl get pods -n monitoring`
2. Test the stdio connection manually:
   ```bash
   echo '{"jsonrpc":"2.0","id":1,"method":"tools/list"}' | \
     kubectl exec -i -n monitoring deploy/k8s-telemetry-mcp -- k8s-telemetry-mcp
   ```
3. Confirm the user running the AI assistant has `kubectl exec` permission on the deployment.

## Tier Limit Exceeded Error

If you see `Tier limit exceeded`, your subscription tier only allows a limited number of namespaces (Standard = 3). Either:
- Upgrade to Professional or Enterprise
- Set `MCP_MARKETPLACE_TIER=professional` if you have a Professional subscription but the wrong tier is configured
