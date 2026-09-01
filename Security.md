# Security

This page describes what the server actually does, including the limits of each control.
If you are evaluating it for a regulated environment, the caveats matter as much as the
guarantees.

## Read-only

All 23 tools are read-only. There are no write, delete, or mutation operations anywhere
in the codebase — no `kubectl apply`, no scaling, no restarts, no AWS write calls. The
server can tell you what happened; acting on it stays with you.

## No inbound network surface

Communication is over stdio. Your assistant starts a server process with `kubectl exec`,
so there is no ingress, no Service on a public port, no load balancer, and no API key or
bearer token to manage or rotate. Authorisation is your existing Kubernetes RBAC: whoever
can `kubectl exec` into the pod can use the tools.

That last point is worth stating plainly — **`exec` access to this pod is equivalent to
read access to your telemetry.** Restrict it as you would any other privileged verb.

## Kubernetes RBAC

The chart creates a `ClusterRole` with read-only access, cluster-wide:

| API group | Resources | Verbs |
|---|---|---|
| `""` (core) | `events`, `nodes` | `get`, `list` |
| `apps` | `deployments`, `replicasets` | `get`, `list` |
| `autoscaling` | `horizontalpodautoscalers` | `get`, `list` |

No `watch`. No wildcards. No `secrets`, no `pods/exec`, no `pods/log`, and no write verbs
of any kind. Pod logs are read from Loki, CloudWatch, or Datadog — never through the
Kubernetes API.

Four tools need this role: `get_k8s_events`, `get_scaling_history`, `get_node_pressure`,
and `get_recent_deployments`. If you do not need them, install with
`--set rbac.enabled=false` for the strictest posture.

Two honest caveats:

- The role is **cluster-scoped**, so it can read event messages in every namespace, and
  event messages sometimes contain application text. A per-namespace `Role` would be
  tighter; the chart does not currently offer that granularity.
- `KubernetesClient.get_pod_status()` exists in the library and needs `get,list` on
  `pods`. It is **not** exposed as an MCP tool and the chart does not grant that
  permission, so it is unreachable in a default install.

## Redaction of PII and secrets

Enabled by default; controlled by `MCP_ENABLE_SANITIZATION`.

Tool output is passed through a set of regular expressions that replace matches with
`[REDACTED_<TYPE>]`:

| Type | Catches |
|---|---|
| AWS access key IDs | `AKIA…`, `ASIA…`, `ABIA…`, `ACCA…` |
| AWS secret keys | Only when preceded by `aws_secret_access_key=`, `secret_access_key=`, or `aws_secret=` |
| Generic API keys | `api_key=`, `apikey=`, `access_token=`, `auth_token=` followed by 20+ chars of `[A-Za-z0-9_-]` |
| Passwords | `password=`, `passwd=`, `pwd=`, `secret=` |
| JWTs | The `eyJ….eyJ….sig` shape |
| Bearer tokens | `Bearer <token>` |
| Database URIs | `postgres://`, `mongodb://`, `mysql://`, `redis://`, `amqp://` |
| Kubernetes Secret manifests | `data:` / `stringData:` blocks |
| Email addresses, US SSNs, credit card numbers, US phone numbers | |
| RFC 1918 private IPs | `10.x`, `172.16–31.x`, `192.168.x` |
| OTLP span attributes | Values whose sibling `key` matches `password`, `secret`, `token`, `api_key`, `credential` |

### What this does not do

This is a best-effort regex scrubber, not a guarantee. Specifically:

- **Modern credential formats are not covered.** GitHub tokens (`ghp_…`), Slack tokens
  (`xoxb-…`), Stripe keys (`sk_live_…`), GCP service-account JSON, and PEM private-key
  blocks all pass through.
- **Bare secrets are missed.** A 40-character AWS secret key with no `aws_secret_access_key=`
  label in front of it does not match. Neither does an API key shorter than 20 characters,
  or one containing `+`, `/`, or `=`.
- **False positives destroy data.** The phone-number pattern matches any
  `NNN-NNN-NNNN`-ish sequence, so it will redact some IDs, timestamps, and latency
  figures. Redaction is irreversible and unannotated: neither you nor the model is told
  that anything was replaced.
- **Private-IP redaction can hinder debugging.** Pod IPs are in `10.x`, so correlating
  connection errors across pods becomes harder. Consider whether this control earns its
  cost in your environment.
- **Coverage is per-source.** Redaction is applied to log lines, Kubernetes event and
  condition messages, trace payloads, Alertmanager annotations, and CloudTrail fields.
  It is **not** applied to Prometheus label values, ECR finding descriptions, AWS Config
  output, or RDS Performance Insights — including `top_sql_by_load[].sql_text`, which
  returns up to 500 characters of real SQL and is a plausible place for literal PII to
  appear in a `WHERE` clause.

Treat this as defence in depth that reduces accidental exposure, not as a compliance
boundary. If you need a guarantee, keep secrets out of logs at the source.

## NetworkPolicy

The chart ships a `NetworkPolicy` with:

- **Ingress: none.** Nothing needs to reach the pod.
- **Egress:** the observability namespace on 3100 / 9090 / 3200 / 9093, DNS to
  `kube-system`, and — when `networkPolicy.allowAwsApiEgress` is true — outbound HTTPS.

That last rule is broad by necessity: NetworkPolicy cannot express "AWS endpoints" by
name. Two ways to tighten it:

```bash
# You do not use the five AWS tools
--set networkPolicy.allowAwsApiEgress=false

# You front AWS with VPC endpoints
--set networkPolicy.awsEndpointCidrs[0]=10.0.0.0/16
```

The egress rules select the observability namespace by the label `name: <namespace>`,
which you must apply yourself:

```bash
kubectl label namespace monitoring name=monitoring
```

## Container hardening

- Runs as a non-root user (`mcp`, uid 1001)
- `readOnlyRootFilesystem: true`, with an `emptyDir` at `/tmp`
- `allowPrivilegeEscalation: false`
- All Linux capabilities dropped
- Multi-stage build; no build toolchain in the runtime image
- Base image `python:3.11-slim`

The image contains ordinary Python source. Earlier revisions of this page claimed
bytecode-only distribution; that was never true and there is nothing to gain from it in
an Apache-2.0 project.

## Where your data goes

The server reads from your telemetry backends and returns results to the assistant that
invoked it, over stdio on your machine. It makes no outbound calls of its own beyond the
backends you configure and, for the AWS tools, the AWS APIs.

Your assistant then sends those results to whichever model provider it uses. That hop is
governed by your agreement with that provider, not by this project. If your telemetry
must not reach a third-party model, run a local or self-hosted model in your assistant.

## Reporting a vulnerability

Email **support@kubeopsai.net** rather than opening a public issue. Include reproduction
steps and the affected version. You will get an acknowledgement within five business
days — see [[Support]] for what that commitment realistically means.
