# Installation

This installs helmut.cloud on an empty cluster under your own domain.

## 1. Prerequisites

* A cluster meeting the [system requirements](system-requirements.md), `kubectl` and `helm` 3.
* A MongoDB replica set and an S3 bucket (with access key).
* A DNS record for your domain, e.g. `cloud.example.com`, pointing at your ingress / load balancer.

## 2. Get the chart

Download the chart archive of the release you want from the GitHub release page of `hcloud-helm`, or check out the release tag.

## 3. Create your values

Put non-secret settings in `values.prod.yaml` and credentials in `secrets.prod.yaml`. **Never commit the secrets file.**

```yaml
# values.prod.yaml
platformVersion: 1.0.0
imageRegistry: registry.example.com/helmut-cloud   # where the platform images are
regionId: eu-1
urls:
  regionTemplate: https://%s.cloud.example.com
  appBase: https://cloud.example.com
  frontend: https://cloud.example.com
cors:
  allowedOrigins: [https://cloud.example.com]
ingress:
  enabled: true
  className: nginx
  hosts: [cloud.example.com]
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt
  tls:
    - secretName: hcloud-tls
      hosts: [cloud.example.com]
trustedProxies: [10.0.0.0/8]
telemetry:
  enabled: false
license:
  baseUrl: ""        # offline FREE license, no call to the MoovIT license server
```

```yaml
# secrets.prod.yaml (keep out of Git, e.g. in a secret manager)
idp:
  secret: <random 64 chars>
  guestHmacSecret: <random 64 chars>
  # defaultHcloudPats: Helm replaces lists as a whole. Copy the COMPLETE list from the chart's values.yaml
  # (entries byos_pat, internal_communication, ... with description and scopes) and fill `pat` of every
  # entry with hlmc_p_ + 32 random hex chars. Entries left empty are skipped by the idp.
high5:
  secret: <random 64 chars>
database:
  mongodb:
    uri: mongodb://user:password@mongo-0.mongo:27017/high5?replicaSet=rs0
  neo4j:
    password: <random>
messagebus:
  nats:
    user: hcloud
    pass: <random>
storage:
  endpoint: https://s3.example.com
  key: <access key>
  secret: <secret key>
  bucket: hcloud
  region: us-east-1
mailer:
  activeMailService: smtp
  config:
    host: smtp.example.com
    port: 587
    user: <user>
    pass: <password>
    sender: '"helmut.cloud" <noreply@example.com>'
imageCredentials:          # only for a private registry
  registry: registry.example.com
  username: <user>
  password: <token>
```

Alternatively create the Secret `hcloud-config` yourself and set `config.existingSecret` (see `hcloud/README.md` in the chart).

## 4. Install

```bash
helm upgrade --install hcloud ./hcloud -n hcloud --create-namespace -f values.prod.yaml -f secrets.prod.yaml
kubectl -n hcloud get pods
```

## 5. Frontend

The frontend image serves the web app and reads its configuration at container start:

```bash
docker run -p 8080:8080 \
  -e HCLOUD_REGION_ID=eu-1 -e HCLOUD_REGION_NAME="Europe" \
  -e HCLOUD_REGION_SERVER=https://eu-1.cloud.example.com \
  -e HCLOUD_FEATURE_FLAGS=false \
  <registry>/hcloud-frontend:<version>
```

or mount a complete `/etc/helmut/config.json`. See the README of `hcloud-frontend-next`.

## 6. First login

Open `https://cloud.example.com`, register the first user and create an organization.
With `license.baseUrl: ""` every organization runs on the built-in FREE license (see [Configuration](configuration.md#licensing)).

## 7. Connect an agent

Install the agent and point it at your platform URL (see the agent documentation). Behind a proxy, set `HTTPS_PROXY`/`NO_PROXY`
or the `network` block of the agent config.
