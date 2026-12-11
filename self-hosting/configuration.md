# Configuration reference

The chart renders all backend settings into the Secret `hcloud-config` (`config.yaml`). The most important values:

## Platform and URLs
| Value | Default | Meaning |
|---|---|---|
| `platformVersion` | `1.0.0` | platform release, exposed unauthenticated at `GET /api/account/v1/platform/version` and checked by agents |
| `regionId` | – | id of this installation/region |
| `urls.regionTemplate` | `https://%s.app.helmut.cloud` | public API URL, `%s` = `regionId` |
| `urls.appBase` | `https://app.helmut.cloud` | public web app URL (share pages) |
| `urls.frontend` | `''` (helmut.cloud default) | frontend URL used in emails, OAuth redirects and as passkey domain (`frontend.url`) |
| `urls.avatarFallback` | MoovIT CDN | default avatar image |
| `urls.wavePublic` | public MoovIT registry | Wave Registry base URL |
| `imageRegistry` | MoovIT registry | registry/prefix for all images |
| `cors.allowedOrigins` | `[]` (any origin, current behaviour) | browser origins allowed to call the API |
| `autoApprovedEmailDomains` | `[]` (helmut.cloud default list) | sign-ups from these email domains are approved without manual review |

## Edge, TLS and proxies
| Value | Default | Meaning |
|---|---|---|
| `ingress.*` | disabled | standard Kubernetes Ingress (`className`, `hosts`, `tls`, `annotations`) |
| `gateway.*` | disabled | Gateway API `HTTPRoute` (`parentRefs`, `hostnames`) |
| `traefik.redirectHttpToHttps` | `true` | bundled Traefik redirects HTTP to HTTPS |
| `trustedProxies` | `[]` | proxy CIDRs whose `X-Forwarded-For` is trusted, rendered as `trustProxy` (real client IP for rate limiting and audit logs) |

Details: `docs/EDGE.md` in the chart.

## Security
| Value | Default | Meaning |
|---|---|---|
| `config.existingSecret` | `''` | use your own Secret instead of rendering `hcloud-config` |
| `imageCredentials.*` | empty | pull secret for a private registry |
| `security.podSecurityContext` / `security.containerSecurityContext` | non-root, read-only rootfs, drop ALL | pod/container hardening; per service `images.<svc>.securityContext` |
| `rateLimit` | `{}` = off | Redis-based limits of the idp, see [Rate limits](#rate-limits) |
| `idp.defaultHcloudPats[].pat` | empty | service PATs used between services; entries without `pat` are skipped. Generate your own (`hlmc_p_` + 32 hex chars) |

## Databases
| Value | Default | Meaning |
|---|---|---|
| `database.mongodb.uri` | – | MongoDB connection string (required) |
| `database.redis.uri` | bundled | Redis; `redis.enabled: false` to use an external one |
| `database.neo4j.*` | bundled | Neo4j for cosmo |

## Rate limits
The idp can limit login, TOTP, forgot password, registration, password reset, token issuance and passkey endpoints.
Turn it on with `rateLimit.enabled: true`; it also needs `trustedProxies`, because without the real client IP all clients
would share the proxy address. Per bucket: `rateLimit.<bucket>.windowSeconds`, `perIp`, `perIdentifier` (e.g. email,
counted per client IP, so nobody can lock another user out). If Redis is down, requests are let through.

```yaml
rateLimit:
  enabled: true
  login: { windowSeconds: 60, perIp: 300, perIdentifier: 20 }
```

Not covered yet: the share password endpoint of cosmo.

## Mail
`mailer.activeMailService`: `smtp`, `mailjet` (default) or `resend`. SMTP uses `mailer.config.host/port/secure/user/pass/sender`.
With SMTP, template mails are sent as a plain HTML rendering of their fields (no provider templates).

## Licensing
helmut.cloud is licensed under FSL-1.1-MIT. Organization licenses are loaded from `license.baseUrl` (unset = MoovIT license
bucket). For an installation without the MoovIT license server set it to an empty string: no outbound call is made and every
organization gets the built-in FREE license (same quota as the public free license; override with `license.freeQuota`).

```yaml
license:
  baseUrl: ""
```

Commercial tiers are available from MoovIT.

## Telemetry
`telemetry.enabled` (default `false`). When disabled, no telemetry URL is configured and nothing is sent.

## Frontend
Environment variables of the frontend container: `HCLOUD_REGION_ID`, `HCLOUD_REGION_NAME`, `HCLOUD_REGION_SERVER`,
`HCLOUD_RECAPTCHA_SITE_KEY`, `HCLOUD_FEATURE_FLAGS`, `HCLOUD_CONFIG_PREFER_URL`, or a mounted `/etc/helmut/config.json`.
