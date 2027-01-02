# apprise

[Apprise API](https://github.com/caronc/apprise-api) (official image) — the
homelab's notification fan-out hub. Services POST to it and it dispatches to
Telegram / email / Discord / Pushover by tag. Ships a `mailrise` sidecar so
appliances that can only send **email** reach the same fan-out. Rendered through
the [`common`](../common) library chart.

Requires **`common` >= 0.6.0** (uses `extraContainers`, `ingressRoute` `pathPrefix`,
and the corrected `middlewares: []` semantics). The `mailrise` `IngressRouteTCP` is
a per-chart escape-hatch template, not a `common` feature.

## Controller

**Deployment.** Everything it holds lives in emptyDirs; config comes from a
Secret and a ConfigMap. No owned PVC, no node-local hardware.

## Two containers

| Container | Role |
|---|---|
| `apprise` | The API. HTTP on :8000, `/status` health, `/metrics` for Prometheus. |
| `mailrise` | SMTP server on :8025. Accepts a mail, looks the sender up in `mailrise.conf`, and re-posts it into apprise with the matching tag. |

The sidecar is reached from outside the cluster through an **`IngressRouteTCP`**
(`mailrise`), rendered by a per-chart escape-hatch template — see "Scope boundary".

Both containers run non-root (uid 1000 and 999) with a read-only root filesystem and
no capabilities. `APPRISE_WORKER_COUNT` is 1 because the image otherwise starts one
worker per CPU, each with its own copy of the app in memory. Reminders are off: they
are stored in `/config`, which is an emptyDir here, so they would be lost with the pod.

`mailrise` has no pinned release tag on Docker Hub, so it must use `:latest` —
which is why the Deployment carries a `latest-tag` waiver, and why the image is
deliberately outside Renovate's control (Renovate cannot track a floating tag).
Its `imagePullPolicy` is therefore **`Always`**, not the chart's usual
`IfNotPresent`: with a floating tag, the pull policy is the only thing that makes
the node actually re-pull a new release rather than serve its first cached
`:latest` forever.

## The auth-critical route table

Two routes on one host, ranked by priority — and **one of them must have no
authentication**:

| Route | Priority | Middlewares |
|---|---|---|
| `Host(…) && PathPrefix(/notify)` | 25 | **none** |
| `Host(…)` | 10 | authentik + default-headers |

`/notify` is the **machine-facing API**. Every notification
producer in the cluster — ddns-updater, flexget, grafana, alertmanager, restic,
watchtower, unattended-upgrades, transmission — POSTs there with no browser
session. Putting authentik forward-auth in front of it would 302 each producer
to a login page and silently break notifications cluster-wide. The catch-all
route is the human-facing UI and *does* get the default middlewares.

This app is the reason `common` 0.4.0 exists:

- **`pathPrefix`** — the match was previously hardcoded to `Host(…)` alone, so
  the routes could not be distinguished.
- **`middlewares: []` now really means none.** Helm's `default` treats an empty
  list as empty, so `[] | default (authentik, default-headers)` returned the
  defaults — the documented "set `[]` to drop auth" silently did the opposite.
  `hasKey` distinguishes an absent key from an explicitly empty one.
  `tests/test-toggles.sh` asserts both directions, and was verified to fail
  against the old template.

Higher priority wins in Traefik, so the prefix route must outrank the catch-all.

Because the API has no login, `APPRISE_CONFIG_LOCK` keeps anyone from reading or
changing the notification URLs (they hold tokens and passwords), and
`APPRISE_STATELESS_MODE: disabled` refuses messages to addresses the caller brings.
Senders must use `/notify/apprise` with a tag.

## Scope boundary

The `mailrise` `IngressRouteTCP` is rendered by the chart as a **per-chart
escape-hatch template** (`templates/ingressroutetcp.yaml`, values `ingressRouteTCP:`).
`IngressRouteTCP` is deliberately **not** modelled in `common` — mailrise is its only
homelab consumer (N=1) and apprise works without it — so it lives in the chart but
not the library. `apps/apprise/post-install/` now keeps only:

| Object | Why it's out of the chart |
|---|---|
| `PrometheusRule` (`apprise-rules`) | Auxiliary observability asset — the standing scope-boundary rule. |

## Generic chart vs. deployment values

This chart's [`values.yaml`](values.yaml) holds generic example config: a single
Telegram URL in the ExternalSecret template and `apprise.example.com`. The
deployment config lives in `apps/apprise/values.yaml` with the real fan-out table
(Telegram, iCloud SMTP, Discord, Pushover) and all nine 1Password references.

## Migration notes

Verified identical against the pre-migration manifests: the **IngressRoute spec**
(including the route table above), the **Service spec**, the **ServiceMonitor
spec**, and the **entire mailrise sidecar**. Remaining deltas:

- ServiceMonitor renamed `apprise-exporter` → `apprise`, matching nut-exporter and
  unbound. Expect a brief metrics gap at cutover.
- The Service, IngressRoute, ExternalSecret and ConfigMap gain the standard
  five-label block — the hand-written manifests carried none. Cosmetic; none of
  them is selected by label.
- `mailrise.conf` changes from a `|-` to a `|` block scalar, so the ConfigMap
  value gains one trailing newline. The file content is otherwise byte-identical.
  Harmless for a YAML config, and not worth a chomp-control knob in `common`.
- The pod template gains `checksum/config`. The original `mailrise-config` was a
  plain manifest, not a `configMapGenerator`, so it had **no** hash and edits did
  **not** roll the pod. Now they do — a deliberate improvement, not a regression.

## Values

| Key | Default | Description |
|-----|---------|-------------|
| `name` | `apprise` | App name — drives resource names, labels, namespace. |
| `image.repository` | `caronc/apprise` | Main container image. |
| `image.tag` | `2.5.0` | Image tag — single source of truth; Renovate-managed. |
| `controller.type` | `deployment` | Stateless ⇒ Deployment. |
| `controller.annotations` | 1 kube-linter waiver | latest-tag, for mailrise. |
| `serviceAccount.create` | `false` | Runs under the namespace `default` SA. |
| `podSecurityContext` | uid/gid/fsGroup 1000, non-root | Main container; mailrise sets its own user. |
| `securityContext` | read-only rootfs, no capabilities | Main container. |
| `podAntiAffinity` | `true` | At most one replica per node. |
| `ports` | `http` 8000 | Main container port. |
| `env` | TZ + `APPRISE_*` settings | Plain env vars, no envFrom. |
| `configMaps` | `mailrise-config` | SMTP-sender → apprise-tag routing table. |
| `externalSecrets` | `apprise-config` | 1Password refs → `apprise.yml` (the notification URLs). |
| `resources` | 160–256Mi, 10m | Main container. |
| `readinessProbe` / `livenessProbe` | httpGet `/status` :8000 | Health checks. |
| `volumes` / `volumeMounts` | 3 emptyDirs + secret + configMap | `attachments`, `config`, `tmp`. |
| `extraContainers` | `mailrise` sidecar | SMTP :8025 → apprise. |
| `services` | `apprise` ClusterIP :8000, :8025 | Service list. |
| `ingressRoute` | 2 routes (see above) | Unauthenticated API prefix + guarded UI. |
| `ingressRouteTCP` | `mailrise` (HostSNI(`*`) → :8025) | Per-chart escape-hatch template: SMTP TCP router on the `mailsecure` entryPoint. |
| `serviceMonitor.enabled` | `true` | Scrapes `/metrics` on the http port. |
| `persistentVolumeClaims` / `persistentVolumes` | `[]` | None. |

## Verify locally

```bash
helm dependency build charts/apprise
helm lint charts/apprise
helm template apprise charts/apprise | kubeconform -strict -ignore-missing-schemas -skip IngressRoute,IngressRouteTCP
bash tests/test-toggles.sh     # asserts the middlewares/pathPrefix semantics
bash tests/diff-charts.sh      # regression vs the last proven render
```
