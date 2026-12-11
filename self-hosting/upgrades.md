# Upgrades

* A release is a version of the **whole platform** (`vX.Y.Z`). The Helm chart version equals the platform version, and all images
  of a release are tagged with it.
* **Upgrade policy** *(decision pending)*: upgrade one minor version at a time (N → N+1). Skipping minor versions is not supported.
  Patch versions can be skipped.
* Database migrations run automatically when the services start.
* Agents check the platform version when they connect and refuse to run against a platform that is older than they support.
  The compatibility matrix is published with each release (`COMPATIBILITY.md` in the agent repository).

Procedure:
1. Read the release notes and `UPGRADING.md` of the target version.
2. Back up MongoDB, Neo4j and your object storage.
3. `helm upgrade hcloud ./hcloud -f values.prod.yaml -f secrets.prod.yaml` with the new chart.
4. Watch `kubectl get pods` until all pods are ready, then update agents.
