# 🚀 Novu Helm Chart

> 📣 A Helm chart to deploy **Novu**, the open-source notification infrastructure, on Kubernetes.

## 🛠️ Prerequisites

- Kubernetes **1.20+**
- Helm **3.7+**

## 📥 Installation

1. **Add the repository** 📚
   ```bash
   helm repo add nova-edge-charts oci://ghcr.io/nova-edge/charts
   helm repo update
   ```

2. **Install the chart** 🎉
   ```bash
   helm install novu nova-edge-charts/novu \
     --namespace novu \
     --create-namespace
   ```

3. **Verify** 🔍
   ```bash
   kubectl get pods -n novu
   ```

## 🗑️ Uninstallation

To remove all Novu resources:
```bash
helm uninstall novu -n novu
kubectl delete namespace novu
```

## ⚙️ Configuration

The following table lists the most commonly used parameters. For the full list, refer to [values.yaml](values.yaml).

| Parameter                        | Description                      | Default    |
|----------------------------------|----------------------------------|------------|
| `dashboard.replicaCount`               | 🚀 Number of dashboard pods            | `1`        |
| `api.replicaCount`               | 🔧 Number of API pods            | `1`        |
| `worker.replicaCount`            | 🏭 Number of worker pods         | `1`        |
| `ws.replicaCount`                | 🌐 Number of WebSocket pods      | `1`        |
| `global.env.mongodb.maxPoolSize` | 💾 MongoDB connection pool size  | `200`      |
| `global.env.mongodb.autoCreateIndexes` | 🔍 Build MongoDB indexes on boot | `true` |
| `global.env.secret.jwtSecret`    | 🔑 JWT signing secret            | *required* |
| `ingress.enabled`                | 🚪 Enable ingress                | `false`    |
| `ingress.annotations`            | 🏷️ Annotations shared by both Ingresses | `{}` |
| `ingress.dashboard.subdomain`     | Dashboard host and default TLS secret prefix | `dashboard` |
| `ingress.dashboard.annotations`        | 🎯 Extra annotations for the dashboard Ingress, merged over `ingress.annotations` | `{}` |
| `ingress.dashboard.tls.secretName`     | 🔒 TLS secret override for the dashboard host | `<ingress.dashboard.subdomain>.<ingress.tls.secretName>` |

### 🚪 Ingress

With `ingress.enabled`, the chart renders two Ingresses: `<fullname>` for `api.<host>` and `ws.<host>`, and `<fullname>-dashboard` for `<ingress.dashboard.subdomain>.<host>` (default `dashboard.<host>`). Set `ingress.dashboard.subdomain=web` to retain `web.<host>` and the default TLS secret `web.<ingress.tls.secretName>`; an explicit `ingress.dashboard.tls.secretName` takes precedence. Both get `ingress.annotations`; the dashboard one also gets `ingress.dashboard.annotations` (its keys win), so you can restrict only the dashboard by source IP while the API and websocket stay reachable from browsers:

```yaml
ingress:
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt
  dashboard:
    annotations:
      nginx.ingress.kubernetes.io/whitelist-source-range: "10.0.0.0/8"
```

## 🛢️ Persistence

By default, Novu uses ephemeral MongoDB and Redis. To enable persistence, configure `persistence` settings in [`values.yaml`](values.yaml).

### Redis upgrades and rollback

The chart uses `docker.io/library/redis:7.4.12-bookworm`. Redis 20.13.4 supplies the mounted startup and health scripts and configuration; they invoke `redis-server` and `redis-cli` from the official image. The existing UID 1001, `/data` mount, AOF configuration, secret, services, policies and PVC names remain in place. The image entrypoint is bypassed by the chart's explicit command. Before rollout, confirm this compatibility in staging as part of AI-11343.

Before upgrading, quiesce all Redis writers, then record the current chart revision, Redis image, PVC identity and a verified restorable backup or snapshot. Keep writers paused through the upgrade and compatibility verification so the backup covers all accepted writes. Record representative existing key names and values without exposing sensitive data. After upgrading staging, confirm the same PVC is mounted at `/data`, the Redis pod is ready, and an authenticated `redis-cli` can read those existing keys. Check Novu health and restart the pod, then repeat the authenticated reads and health checks to confirm persistence. Do not write credentials into shell history or logs.

For rollback, keep writers paused. If the newer Redis has written data that the previous image cannot read, stop Redis before restoring the verified pre-upgrade backup to its claim; otherwise retain the existing claim. If writes resumed after the backup, stop and reconcile those subsequent writes before restoring it. Roll back to the recorded chart revision with its original values and secret references, verify the mounted PVC and data, and confirm authentication and Novu health before resuming writes. Do not delete or replace the claim. If verification shows that migration, a replacement volume or weaker controls are necessary, stop and seek a separate decision before proceeding.

## 📦 Image Tags

| Component | Default Image Tag   |
|-----------|---------------------|
| dashboard | `3.19.0`            |
| api       | `3.19.0`            |
| worker    | `3.19.0`            |
| ws        | `3.19.0`            |

## 📑 Schema Validation

Helm (>=3.7) automatically validates your custom values against `values.schema.json` on `helm install`, `helm upgrade` and `helm lint`.

**Editor support:** To get autocompletion & live errors, either:

- **Add a schema hint** at the top of `charts/novu/values.yaml`:
  ```yaml
  # yaml-language-server: $schema=./values.schema.json
  ```

- **Map the schema URL** in your IDE (VS Code, JetBrains, etc.) to `charts/novu/values.yaml`.

## 👥 Maintainers

| Name            | Email                         |
|-----------------|-------------------------------|
| Ugo Mignon      | ugo.mignon@gameverse.app      |
| Jordan Labrosse | jordan.labrosse@gameverse.app |

## 📄 License

This chart is licensed under the **MIT License**. See [LICENSE](../../LICENSE).

## Upgrading 2.1.0 → 3.19

Chart 0.3.0 targets server 3.19.0. Follow the [migration and rollout runbook](../../docs/UPGRADE-3.19-RUNBOOK.md) before deploying; migrations and index reconciliation must finish while writers are stopped. This is a scheduled data upgrade with coordinated Mongo/Redis backup and restore rehearsal.

Rename `web` values to `dashboard` and `ingress.web` to `ingress.dashboard`. The frontend image is `ghcr.io/novuhq/novu/dashboard`, port 4000; the Deployment, Service and Ingress names use `dashboard`. The host and default TLS secret prefixes default to `dashboard`; set `ingress.dashboard.subdomain=web` to keep the existing address and certificate secret. Provision DNS/TLS and carry over IP restrictions before pruning old web resources. API/WS service identities and ports remain unchanged.

Set `global.env.apiRootUrl` and `global.env.frontBaseUrl` (the new dashboard URL) to browser-reachable origins. `global.env.websocketUrl` defaults to empty: with ingress enabled it derives `https://ws.<ingress.host>` (HTTP without TLS); without ingress it uses `http://localhost:<ws.port>` for local access. Set an explicit browser-reachable websocket origin for other routing; explicit values take precedence. The dashboard receives only the two runtime VITE hostnames and uses its image entrypoint. REACT_APP variables, widget values, env-config.js and the pnpm startup command are removed. The image's inline configuration needs exact CSP hashes; see the runbook for generation and CORS changes.

`global.env.safeOutboundAllow` wires NOVU_SAFE_OUTBOUND_ALLOW to API and worker, defaulting to empty. List the exact FQDNs of all required private outbound destinations, including the bridge and private SMTP. EU staging requires `staging-audit-log-service-service.audit-log-service.svc.cluster.local,mailpit.novu.svc.cluster.local`; retain both exceptions for workflow execution and SMTP delivery; replace any existing `.svc.cluster.local` environment override before rollout; retain the existing bridge path and signing key. Explicit CE/v2 flags, logging and disabled New Relic settings are configurable under `global.env`; API compatibility flags are under `api`. Mongo min/max pools now both apply (10/200 by default). EU staging explicitly uses 10/50. Review per-process and aggregate pool sizing, checkout waits/timeouts and Mongo capacity before production promotion; do not inherit staging sizing without load evidence. Worker explicitly listens on 3004, with internal API routing. All applications have startup, readiness and liveness probes; dashboard resources now honor values.

Keep existing JWT, encryption and Novu keys, provider credentials, database/Redis Secret refs and PVCs. Auto-index creation on boot defaults to enabled; the pinned EU staging Application disables it and holds worker replicas at zero until migration/index verification. Configuration/Secret checksum rollouts remain enabled. No automatic migration hooks or additional bridge/studio/database services are installed. Review the runbook's single-process image evidence and staging trial resource budgets before promotion.

The [rendered Deployment diff](../../docs/UPGRADE-3.19-RENDER-DIFF.md) records image, port and effective environment changes against the pinned 2.1 chart.

Image tags remain empty in values and follow Chart.appVersion. Renovate is enabled for this fork only for Novu Docker images, checks the API image's appVersion annotation and groups Novu Docker updates weekly without automerge. Verify all four image tags/digests exist and repeat migration/consumer review for each proposed server update.

Review ownership: the PRODA Web App Squad (owners of Activity Centre, the only Novu bridge and inbox consumer) reviews every Renovate Novu PR within a week, runs the runbook's migration and consumer checks before approving, and schedules the EU staging → US staging → production rollout with the platform team, who own the cluster, Mongo backups and maintenance windows. Unreviewed Renovate PRs are not left open past the next weekly batch.
