# Tools Reference

The server exposes **23 tools** across 6 categories. Your AI assistant selects and calls
them automatically; you rarely name a tool directly.

Two limits apply to every tool and cannot be exceeded by a request:
`MCP_MAX_LOG_LINES` (default 500) and `MCP_MAX_QUERY_RANGE_HOURS` (default 24). Requests
above these are clamped down silently.

When a tool cannot do its job it returns an `error` field explaining why — a missing IAM
permission, an unconfigured backend, an unreachable endpoint. An empty result with no
`error` field means the data genuinely is not there.

---

## Logs

### `query_pod_logs`
Query logs for a pod or a regex pattern. Output is redacted (see [[Security]]).

| Parameter | Type | Default | Notes |
|---|---|---|---|
| `pod_name` | string | required | Name or regex, e.g. `payment-.*` |
| `namespace` | string | `default` | |
| `container` | string | — | Container filter |
| `timeframe_minutes` | int | `60` | 1–1440 |
| `limit` | int | `100` | Capped at `MCP_MAX_LOG_LINES` |

> *"Why did the checkout pod restart 10 minutes ago?"*

### `query_logs_custom`
Run a backend-native query: LogQL for Loki, Datadog search syntax, or CloudWatch Logs
Insights. Use when `query_pod_logs` is too coarse.

| Parameter | Type | Default |
|---|---|---|
| `query` | string | required |
| `timeframe_minutes` | int | `60` |
| `limit` | int | `100` |

> *"Find every OOM message across the prod namespace in the last hour"*

---

## Metrics

### `get_pod_metrics`
CPU, memory, restarts, or network for a pod.

| Parameter | Type | Default |
|---|---|---|
| `pod_name` | string | required |
| `namespace` | string | `default` |
| `metric_type` | enum | `cpu` — one of `cpu`, `memory`, `restarts`, `network_rx`, `network_tx` |

### `query_prometheus`
Raw PromQL, instant or range. **Requires the Prometheus backend** — returns an error on
Datadog or CloudWatch.

| Parameter | Type | Default |
|---|---|---|
| `query` | string | required |
| `range_query` | bool | `false` |
| `timeframe_minutes` | int | `60` |
| `step` | string | `1m` |

### `get_cluster_health`
Node count, pod counts by phase, and CPU/memory utilisation. Requires
kube-state-metrics for the pod counts.

---

## Traces

Both trace tools require `MCP_TEMPO_URL`.

### `get_trace`
Fetch a full distributed trace by ID.

| Parameter | Type |
|---|---|
| `trace_id` | string, required |

### `search_traces`
Search by service, operation, tags, or duration.

| Parameter | Type | Default |
|---|---|---|
| `service_name` | string | required |
| `operation` | string | — |
| `tags` | object | — |
| `min_duration_ms` | int | — |
| `timeframe_minutes` | int | `60` |
| `limit` | int | `20` |

---

## Analytics

These compose the tools above into higher-level answers.

### `analyze_logs`
Error categorisation, recurring-pattern detection, and recommendations over a log window.
Categories: error, timeout, connection, memory, auth, not_found, rate_limit, crash.

| Parameter | Type | Default |
|---|---|---|
| `service_name` | string | required |
| `namespace` | string | `default` |
| `timeframe_minutes` | int | `60` |

### `build_incident_timeline`
Merges logs, metrics, and traces into one chronological timeline.

| Parameter | Type | Default |
|---|---|---|
| `service_name` | string | required |
| `namespace` | string | `default` |
| `timeframe_minutes` | int | `60` |

Metric events are derived from the data: any non-zero restart count, and values beyond a
median/MAD threshold. An instant query yields a single data point with no distribution,
so no spike is claimed from one — you need range data for that.

> Before 1.2.0 this never emitted a metric event at all.

### `enrich_alert`
Full context for a firing alert: logs, metrics, traces, recent deployments, and suggested
follow-up queries.

| Parameter | Type | Default |
|---|---|---|
| `alert_name` | string | required |
| `service_name` | string | required |
| `namespace` | string | `default` |
| `timeframe_minutes` | int | `30` (max 60) |

Recent deployments are included because a bad rollout is the most common cause of a
firing alert. Requires the chart RBAC.

> Before 1.2.0 the metrics and deployments sections were always empty.

### `get_resource_costs`
Cost attribution by namespace with optimisation suggestions. **Requires Prometheus.**

| Parameter | Type | Default |
|---|---|---|
| `namespace` | string | — (all namespaces) |
| `timeframe_minutes` | int | `60` |

Estimates use flat rates of $0.05/core-hour CPU and $0.01/GB-hour memory, intended for
**relative** comparison only — see AWS Cost Explorer for authoritative figures. Based on
observed usage, not requests or limits.

### `check_slo_status`
Error budget, burn rate, and SLO compliance. **Requires Prometheus**, and expects
`http_requests_total` and `http_request_duration_seconds_bucket` with a `service` label.

| Parameter | Type | Default |
|---|---|---|
| `service_name` | string | required |
| `namespace` | string | `default` |
| `availability_target` | float | `0.999` |
| `latency_target_ms` | float | `500.0` |
| `latency_percentile` | float | `0.99` |
| `window_hours` | int | `24` (max 720) |

**Reading the output.** `burn_rate` is the observed error ratio divided by the ratio the
SLO permits: `1.0` means the budget is being consumed exactly as fast as the SLO allows,
`0.5` means half that, `3.0` means three times faster than sustainable. It does not
depend on `window_hours`.

Budget statuses:

| Status | Meaning |
|---|---|
| `healthy` | burn rate ≤ 1 |
| `elevated` | 1 < burn rate ≤ 2 |
| `warning` | 2 < burn rate ≤ 10 |
| `critical` | burn rate > 10, or a 100% target with any errors |
| `exhausted` | burn rate ≥ 1 measured over the full 30-day period |
| `insufficient_traffic` | the window permits fewer than 1 error, so the budget is not meaningful |
| `no_data` | no `http_requests_total` for this service |

> Before 1.2.0 burn rates were inflated by roughly 30x at the default window, healthy
> low-traffic services were reported as `exhausted`/`critical`, and the response could
> contain a critical budget alongside an overall status of `healthy`.

---

## Kubernetes

All five need the chart's `ClusterRole` (`rbac.enabled=true`, the default).

### `get_k8s_events`
Events for a namespace or pod — the tool that answers OOMKilled, Pending, and
CrashLoopBackOff questions.

| Parameter | Type | Default |
|---|---|---|
| `namespace` | string | required |
| `pod_name` | string | — |
| `event_type` | enum | — `Warning` or `Normal` |
| `timeframe_minutes` | int | `60` |
| `limit` | int | `100` |

### `get_recent_deployments`
What was rolled out in the last N minutes, with images and replica readiness.

| Parameter | Type | Default |
|---|---|---|
| `namespace` | string | required |
| `timeframe_minutes` | int | `60` |

### `get_node_pressure`
Node `MemoryPressure`, `DiskPressure`, `PIDPressure`, and eviction status.

### `get_scaling_history`
Live HPA status plus scaling-related events. Longer history needs kube-state-metrics.

| Parameter | Type | Default |
|---|---|---|
| `namespace` | string | `default` |
| `deployment_name` | string | — |
| `timeframe_minutes` | int | `60` |

### `get_alertmanager_history`
Recent alerts and active silences. Requires `MCP_ALERTMANAGER_URL`.

| Parameter | Type | Default |
|---|---|---|
| `service_name` | string | — |
| `namespace` | string | — |
| `timeframe_minutes` | int | `60` |

---

## AWS

All five need AWS credentials on the pod and the read permissions listed in
[[Configuration]]. Each returns a clear error naming the missing permission rather than an
empty result.

### `query_cloudtrail`
Search CloudTrail events.

| Parameter | Type | Default |
|---|---|---|
| `keyword` | string | — |
| `event_name` | string | — |
| `username` | string | — |
| `resource_name` | string | — |
| `timeframe_minutes` | int | `60` |
| `limit` | int | `50` (max 50) |

CloudTrail accepts **one** lookup attribute per call. Passing several applies the most
specific one, in the order `event_name` → `username` → `resource_name` → `keyword`, and
returns `applied_filter`, `ignored_filters`, and a `filter_note`. `keyword` matches the
event name **exactly** (`DeleteBucket`), not as free text.

> *"Who deleted the payment-service deployment?"*

### `get_resource_history`
Full audit trail for one AWS resource.

| Parameter | Type | Default |
|---|---|---|
| `resource_id` | string | required — ID or ARN |
| `timeframe_days` | int | `90` |
| `limit` | int | `50` |

ARNs are reduced to the bare resource name CloudTrail indexes, handling `type/name` and
`type:name` forms and ignoring trailing numeric version qualifiers. The name actually
searched is returned as `searched_resource_name` so you can spot a bad guess and retry.

### `get_resource_compliance`
AWS Config compliance — drift and non-compliant rules. Useful when an incident follows an
infrastructure change rather than a code deploy.

| Parameter | Type |
|---|---|
| `resource_type` | string, e.g. `AWS::EC2::SecurityGroup` |
| `resource_id` | string |

### `get_configuration_history`
What actually changed on a resource, with field-level before/after diffs. CloudTrail
records that an API call happened; AWS Config records the resulting state, so this is the
tool that tells you a security group's ingress went from `10.0.0.0/8` to `0.0.0.0/0`.

| Parameter | Type | Default |
|---|---|---|
| `resource_type` | string | required — e.g. `AWS::EC2::SecurityGroup` |
| `resource_id` | string | required — e.g. `sg-0123456789abcdef0` |
| `timeframe_hours` | int | `24` (max 720) |
| `limit` | int | `20` (max 100) |

Requires AWS Config to be enabled and `config:GetResourceConfigHistory`. Each change
carries a `config_item_id` and capture time so it can be cited, plus `relationships` —
the resources AWS Config considers connected, which is factual adjacency rather than an
inference.

Diff paths are dotted with bracketed list indices, e.g.
`ipPermissions[0].ipRanges[0]`. The first snapshot in a window is reported as
`baseline`, not as a change, because there is no earlier state to compare against.

> *"What changed on sg-0abc123 before the outage?"*

### `get_image_vulnerabilities`
ECR findings via Inspector v2, falling back to ECR basic scan with a `warning` when
Inspector is not enabled.

| Parameter | Type | Default |
|---|---|---|
| `repository_name` | string | required |
| `image_tag` | string | `latest` |
| `severity_filter` | array | — `CRITICAL`, `HIGH`, `MEDIUM`, `LOW` |

### `get_database_insights`
RDS Performance Insights or ElastiCache metrics. Falls back to CloudWatch metrics with a
`warning` when Performance Insights is disabled.

| Parameter | Type | Default |
|---|---|---|
| `db_identifier` | string | required |
| `db_type` | enum | `rds` or `elasticache` |
| `timeframe_minutes` | int | `60` |

> **Note:** `top_sql_by_load[].sql_text` returns up to 500 characters of real SQL and is
> **not** redacted. Query literals can contain personal data. See [[Security]].

---

## Summary

| Category | Tools |
|---|---|
| Logs | `query_pod_logs`, `query_logs_custom` |
| Metrics | `get_pod_metrics`, `query_prometheus`, `get_cluster_health` |
| Traces | `get_trace`, `search_traces` |
| Analytics | `analyze_logs`, `build_incident_timeline`, `enrich_alert`, `get_resource_costs`, `check_slo_status` |
| Kubernetes | `get_k8s_events`, `get_recent_deployments`, `get_node_pressure`, `get_scaling_history`, `get_alertmanager_history` |
| AWS | `query_cloudtrail`, `get_resource_history`, `get_resource_compliance`, `get_configuration_history`, `get_image_vulnerabilities`, `get_database_insights` |

23 tools. All read-only.

---

## Automating the correlation

These tools answer questions one at a time. Assembling their output into an ordered,
evidence-cited chain of events — "this change, by this principal, at this time, caused
this symptom" — is what [KubeOpsAI](https://kubeopsai.net) does with them, and that part
is commercial. The tools themselves are free, and nothing here depends on it.
