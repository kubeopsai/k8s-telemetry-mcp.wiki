# Support

K8s Telemetry MCP Server is free and open source under the Apache License 2.0. Support is
community best-effort — there is no paid support tier for this project and no SLA.

## How to Get Help

| Channel | Use for |
|---------|---------|
| [GitHub Issues](https://github.com/kubeopsai/k8s-telemetry-mcp/issues) | Bugs, feature requests, questions |
| [GitHub Discussions](https://github.com/kubeopsai/k8s-telemetry-mcp/discussions) | Setup help, usage patterns |
| support@kubeopsai.net | Security reports (please do not file these publicly) |

Start with [[Troubleshooting]] — it covers the issues that come up most often.

## What to Expect

This is maintained by a very small team. Realistically:

- Issues are usually acknowledged within a few business days
- Security reports are prioritised over everything else
- Clear reproductions get fixed far faster than vague ones
- Feature requests are read and considered, but not promised

Business hours are Monday–Friday, roughly 09:00–18:00 CET.

Earlier versions of this page listed paid support tiers with response-time SLAs. Those
applied to a commercial version of this server that no longer exists. There is no paid
support offering for this project.

## Reporting a Bug

Please include:

1. **Version** — from the startup log:
   ```bash
   kubectl logs -n monitoring -l app.kubernetes.io/name=k8s-telemetry-mcp | head -5
   ```
2. **Which tool failed**, and the prompt or arguments that triggered it
3. **The full error** returned by the tool
4. **Your backend** — Loki/Prometheus/Tempo, Datadog, or CloudWatch
5. **Your assistant** — Amazon Q, Claude Desktop, Kiro, Cursor, other
6. **Kubernetes version** and how the cluster was provisioned (EKS, GKE, kind, …)

For a tool returning wrong or empty data, the raw JSON it returned is the single most
useful thing you can attach.

## What Is In Scope

- Bugs in the server, its tools, or the Helm chart
- Incorrect, empty, or misleading tool output
- Installation and configuration problems with the chart
- Documentation that is wrong or missing

## What Is Out of Scope

- Setting up or operating Loki, Prometheus, Tempo, Datadog, or CloudWatch
- Your cluster's configuration, networking, or IAM
- Kubernetes versions below 1.24
- Forks or local modifications
- Your AI assistant's own behaviour, model quality, or billing

## Contributing

Pull requests are welcome. Before opening one:

```bash
pip install -e ".[dev]"
ruff check k8s_telemetry_mcp/ tests/
pytest
```

CI runs the same checks on Python 3.11 and 3.12, plus `helm lint` and a Docker build.
New tools and behavioural changes need tests — several past bugs shipped precisely
because a module had no coverage.

## Commercial Product

If you need this investigation to run automatically on alerts rather than on demand,
[KubeOpsAI Agent](https://kubeopsai.net) is the commercial product and comes with paid
support. It is a separate offering; nothing in this wiki depends on it.
