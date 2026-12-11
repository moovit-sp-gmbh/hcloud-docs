# System requirements

These numbers come from the resource limits in the Helm chart defaults. They have not been validated by load tests yet.

## Kubernetes

| | Evaluation | Production |
|---|---|---|
| Kubernetes | 1.29 or newer | 1.29 or newer |
| Nodes | 1 | 3 or more (spread replicas) |
| CPU (sum of limits) | ~8 vCPU with `ignoreResources: true` | ~23 vCPU limits, 3 × 8 vCPU nodes recommended |
| Memory | 16 GiB | ~28 GiB limits, 3 × 16 GiB nodes recommended |
| Storage | 50 GiB | sized for your media/object data, plus database volumes |
| Ingress | bundled Traefik (needs ports 80/443 on nodes) or any Ingress controller / Gateway API implementation | same |
| Load balancer | – | cloud LB or MetalLB on-premises |

## External services you provide

| Service | Required | Notes |
|---|---|---|
| MongoDB 7+ (replica set) | yes | not bundled; managed service or operator, see `docs/DATABASES.md` |
| S3-compatible object storage | yes | AWS S3, MinIO, Backblaze, Ceph, ... |
| SMTP server | yes, for e-mails | or Mailjet / Resend |
| DNS name + TLS certificate | yes | cert-manager with ACME, or your own certificate / private CA |
| Container registry access | yes | to pull the platform images |
| Redis, NATS, Neo4j | bundled | can be replaced by external instances |

## Agents

The agent runs on macOS, Windows or as a Docker container (Linux). It needs outbound HTTPS to your platform URL and supports
HTTP(S) proxies and custom CAs (see the agent's `docs/CONFIGURATION.md`).
