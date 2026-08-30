# Troubleshooting

## Pod Not Starting

```bash
kubectl describe pod -n monitoring -l app.kubernetes.io/name=k8s-telemetry-mcp
kubectl logs -n monitoring -l app.kubernetes.io/name=k8s-telemetry-mcp
```

| Symptom | Cause and fix |
|---|---|
| `ImagePullBackOff` | The image is public on GHCR. If you are overriding `image.repository` to a private registry, check the pull secret. Otherwise remove any leftover `imagePullSecrets` from your values. |
| `CrashLoopBackOff`, log shows an import or `ModuleNotFoundError` | The image is broken. Report it with the version from the log. |
| `CrashLoopBackOff` with no log output | Check `kubectl describe` for an OOMKill; raise `resources.limits.memory`. |
| Container exits immediately, last log is a Python traceback | The startup self-check failed deliberately so the problem is visible. The traceback names the cause. |

> **Upgrading from before 1.2.0?** If you still pass `config.marketplaceProductCode` or
> `imagePullSecrets` for ECR, remove them. There is no licence check any more — a pod
> failing with `MCP_AWS_MARKETPLACE_PRODUCT_CODE is not set` means you are running an
> old image.

## Every Tool Returns a Connection Error

The most common cause is the NetworkPolicy blocking egress because the observability
namespace is not labelled:

```bash
kubectl get ns monitoring --show-labels
```

If `name=monitoring` is absent, the policy blocks every query:

```bash
kubectl label namespace monitoring name=monitoring
```

To confirm it is the policy, temporarily disable it:

```bash
helm upgrade k8s-telemetry-mcp k8s-telemetry-mcp/k8s-telemetry-mcp \
  -n monitoring --reuse-values --set networkPolicy.enabled=false
```

## Cannot Reach Loki / Prometheus / Tempo

```bash
kubectl get svc -n monitoring

kubectl exec -it -n monitoring deploy/k8s-telemetry-mcp -- \
  python -c "import httpx; print(httpx.get('http://loki.monitoring:3100/ready', timeout=5).text)"
```

Check the startup log line — it reports which backends were detected. `logs=none` means
`MCP_LOKI_URL` was never set, which is a values problem rather than a connectivity one.

Note that service names differ by chart. The Prometheus community chart usually creates
`prometheus-server`, not `prometheus`.

## Logs Return Empty Results

**Loki does not collect logs on its own** — something has to ship them.

```bash
kubectl get pods -n monitoring | grep -Ei "promtail|fluent|alloy"
```

If nothing matches, install a shipper:

```bash
helm upgrade --install promtail grafana/promtail \
  --namespace monitoring \
  --set config.clients[0].url=http://loki.monitoring:3100/loki/api/v1/push
```

Then confirm Loki has data at all:

```bash
kubectl exec -n monitoring deploy/k8s-telemetry-mcp -- python -c "
import httpx
r = httpx.get('http://loki.monitoring:3100/loki/api/v1/label/namespace/values', timeout=10)
print(r.json())"
```

## A Tool Returns an Empty List — Is That Real?

Empty results are meaningful, and the tools are written to distinguish the cases. A tool
that lacks permission returns an `error` field naming the missing permission, for example
`Ensure the service account has 'get,list' on 'events'`. A genuinely empty result has no
`error` field.

If you get an empty result with no error, the data really is absent for that window.
Widen `timeframe_minutes` before assuming a bug.

## Kubernetes API Tools Not Working

`get_k8s_events`, `get_scaling_history`, `get_node_pressure`, and
`get_recent_deployments` need the chart's RBAC.

```bash
kubectl get clusterrole k8s-telemetry-mcp
kubectl get clusterrolebinding k8s-telemetry-mcp

helm upgrade k8s-telemetry-mcp k8s-telemetry-mcp/k8s-telemetry-mcp \
  -n monitoring --reuse-values --set rbac.enabled=true
```

## `check_slo_status` Says `no_data`

Prometheus has no `http_requests_total` for that service. The tool expects
`http_requests_total` and `http_request_duration_seconds_bucket` with a `service` label —
the Prometheus client-library convention. Instrument the service, or use a service mesh
that emits them.

## `check_slo_status` Says `insufficient_traffic`

Not an error. At a 99.9% target, a window with 100 requests permits 0.1 errors, which is
too small a budget to reason about — a single failure would read as "100% consumed".
Widen `window_hours`, or lower `availability_target` for a low-traffic service.

> Releases before 1.2.0 reported this case as an **exhausted, critical** error budget
> even with zero errors, and inflated every burn rate by roughly 30x at the default
> 24-hour window. If burn rates or budget statuses look implausible, upgrade to 1.2.0+.

## `query_cloudtrail` Ignored One of My Filters

Expected, and now reported. CloudTrail's `LookupEvents` accepts exactly one lookup
attribute per call, so when you pass several the tool applies the most specific and
returns `applied_filter`, `ignored_filters`, and a `filter_note` explaining what was
dropped. Issue separate queries for the other filters.

Also note `keyword` matches the CloudTrail **event name exactly** (`DeleteBucket`), not
as free text.

> Releases before 1.2.0 returned `{"events": [null, null, ...]}` from
> `query_cloudtrail` and `get_resource_history`. If you see nulls, upgrade.

## AI Assistant Not Discovering Tools

1. Confirm the pod is running and ready.
2. Test the stdio handshake by hand:
   ```bash
   echo '{"jsonrpc":"2.0","id":1,"method":"tools/list"}' | \
     kubectl exec -i -n monitoring deploy/k8s-telemetry-mcp -- k8s-telemetry-mcp
   ```
   You should get JSON listing 23 tools. If this works but your assistant does not, the
   problem is in the assistant's config, not the server.
3. Check `kubectl` is on the `PATH` **of the process running the assistant** — a desktop
   app does not always inherit your shell's `PATH`.
4. Confirm your kubeconfig's current context points at the right cluster, and that your
   user has `create` on `pods/exec` in that namespace.

## `get_alertmanager_history` Returns an Error

Set the endpoint — it is empty by default:

```bash
helm upgrade k8s-telemetry-mcp k8s-telemetry-mcp/k8s-telemetry-mcp \
  -n monitoring --reuse-values \
  --set config.alertmanagerUrl=http://alertmanager.monitoring:9093
```

Also add port 9093 to the NetworkPolicy egress rules if you customised them.

## `get_scaling_history` Has No History

The tool returns live HPA status plus scaling-related events from the last window. Longer
history needs kube-state-metrics:

```bash
helm install kube-state-metrics prometheus-community/kube-state-metrics -n monitoring
```

## AWS Tools Fail

All five need credentials on the pod and the matching read permissions — see
[[Configuration]]. On EKS use IRSA:

```bash
helm upgrade k8s-telemetry-mcp k8s-telemetry-mcp/k8s-telemetry-mcp \
  -n monitoring --reuse-values \
  --set serviceAccount.annotations."eks\.amazonaws\.com/role-arn"=arn:aws:iam::123456789012:role/my-role
```

They also need outbound HTTPS, which the NetworkPolicy permits only when
`networkPolicy.allowAwsApiEgress=true` (the default).

Specific fallbacks that are working as intended:

- **`get_database_insights`** falls back to basic CloudWatch metrics when Performance
  Insights is disabled, and says so in a `warning` field. Enable Performance Insights on
  the RDS instance for slow-query data.
- **`get_image_vulnerabilities`** falls back to ECR basic scan when Inspector v2 is not
  enabled, also with a `warning`. Enable it with `aws inspector2 enable --resource-types ECR`.

## Costs Look Wrong in `get_resource_costs`

The figures are deliberately approximate — flat rates of $0.05/core-hour and
$0.01/GB-hour, for **relative** comparison between namespaces. They are not a billing
source; use AWS Cost Explorer for that. They also reflect observed usage, not requests or
limits, so a namespace that reserves far more than it uses looks cheap here.

> Releases before 1.2.0 roughly doubled every figure by summing cAdvisor's per-container
> series together with its pod-level aggregate.

## Getting More Detail

```bash
helm upgrade k8s-telemetry-mcp k8s-telemetry-mcp/k8s-telemetry-mcp \
  -n monitoring --reuse-values --set config.logLevel=DEBUG
```

`DEBUG` also switches the log format from JSON to plain text, which is easier to read
during a live investigation. Turn it back down afterwards.
