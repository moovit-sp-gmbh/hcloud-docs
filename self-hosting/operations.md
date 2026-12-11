# Operations and responsibilities

*(decision pending: final split between MoovIT support and customer operations)*

| Area | Self-hosted installation | Notes |
|---|---|---|
| Kubernetes cluster, nodes, networking | you | |
| MongoDB, object storage | you | backups and restore tests included |
| Redis, NATS, Neo4j (bundled) | you | Redis holds no persistent data; Neo4j needs a persistent volume in production |
| E-mail delivery | you | SMTP server or provider account |
| DNS, TLS certificates | you | cert-manager recommended |
| Monitoring and logging | you | services expose health endpoints and Prometheus metrics; logs are JSON on stdout |
| Platform updates and security patches | MoovIT publishes releases and advisories, you install them | see `SECURITY.md` |
| Agents | you install and update them | |

## Health and metrics
Each backend service exposes a health endpoint (used by the chart's probes) and a Prometheus metrics endpoint under
`/api/<service>/internal/v1/metrics`; pods carry `prometheus.io/*` annotations. Do not expose `internal` paths publicly
(`exposeInternalEndpoints: false`).

## Support information
For support cases collect: platform version, `kubectl get pods -o wide`, logs of the affected services and the Helm values
without secrets.
