# Self-hosting helmut.cloud

helmut.cloud can be run on your own Kubernetes cluster, under your own domain, without any MoovIT infrastructure.
This section is for operators. It covers:

* [Architecture](architecture.md) – components and how they talk to each other
* [System requirements](system-requirements.md) – cluster size, versions, external services
* [Installation](installation.md) – install the Helm chart on an empty cluster
* [Configuration reference](configuration.md) – all settings you will touch
* [Upgrades](upgrades.md) – release model and upgrade policy
* [Operations and responsibilities](operations.md) – backups, monitoring, security updates

The Helm chart repository (`hcloud-helm`) contains the detailed chart documentation:
`hcloud/README.md` (secrets), `docs/EDGE.md` (ingress, TLS, proxies), `docs/DATABASES.md`, `UPGRADING.md`, `RELEASING.md`.

> Status: draft, written for the first open-source release (HCLOUD-5380). It describes the platform **after** the HCLOUD-5356
> pull requests (helm, backend-core, idp, mailer, high5) are merged. Values marked *(decision pending)* may still change.
