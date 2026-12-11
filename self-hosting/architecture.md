# Architecture

```
            Browser / CLI / Agent
                     │ HTTPS
        ┌────────────▼─────────────┐
        │ Edge: bundled Traefik,   │  TLS, routing, optional rate limiting
        │ or your Ingress/Gateway  │
        └────────────┬─────────────┘
   ┌─────────────────┼──────────────────────────────────────┐
   │ frontend (nginx, static SPA)                           │
   │ idp        accounts, organizations, OAuth/OIDC, licenses│
   │ high5      workflows (Waves), executions, watch folders │
   │ mothership agent connections (WebSocket)               │
   │ cosmo      media sharing/review (optional)              │
   │ dali       images/avatars   shorts   short links        │
   │ mailer     e-mail (SMTP, Mailjet or Resend)             │
   │ auditor    audit log        fuse-scheduler/worker  jobs │
   │ cron       scheduled internal calls   collector  logs   │
   │ ai         AI assistant (optional)                      │
   └───────┬──────────┬───────────┬──────────┬──────────────┘
        MongoDB     Redis       NATS      Neo4j (cosmo)    + S3-compatible object storage
```

* All backend services read one configuration file (`config.yaml`) from the Kubernetes Secret `hcloud-config`.
* Services talk to each other over cluster-internal HTTP and NATS.
* Agents run in your network next to the systems they automate (file servers, MAMs, ...) and connect outbound to `mothership`.
* Workflow nodes and catalogs come from a Wave Registry (static JSON files). By default the public MoovIT registry is used;
  you can host your own (see the `hcloud-wave-registry` repository).
