# cake-order

Public cake-ordering web app (`asztalosgyula/cake-order`, anitatortai.hu). Rendered
through the [`common`](../common) library chart.

Requires **`common` >= 0.6.0** (`jobs`, `cronJobs`, `database`).

## Dependencies

- **PostgreSQL (required).** The chart provisions the app's database on the shared
  **CNPG** cluster — a `Database` (`cake-order-db`) on cluster `postgres` in the
  `databases` namespace — via the `database:` values block. The managed role
  `cake-order` and its password (`cake-order-postgres-password` 1Password item) are
  provisioned on the cluster. Set `database: {}` + repoint `DB_HOST` to use your own.
- **External Secrets Operator + 1Password Connect** back the three ExternalSecrets
  (postgres / app / tunnel).

## Public access & ingress (optional)

Public traffic reaches cake-order **only** through the `cloudflared` tunnel
(outbound-only; no inbound ports, no exposed home IP). The internal LAN route is a
Traefik `IngressRoute` with the chart's own `cake-order-headers` middleware (no
Authentik — abuse control is in the app; see below). Both are optional at the
chart level: `ingressRoute.enabled: false` drops the LAN route;
`cloudflared.enabled: false` drops the tunnel.

## Headers middleware — no CSP, no Referrer-Policy

`default-headers` sets its own, much looser Content-Security-Policy
(`'unsafe-inline' 'unsafe-eval' https:`) and a Traefik headers middleware
**overwrites** the matching response headers the app sends. cake-order sends a
strict, self-only CSP (plus the Turnstile and Umami origins when configured) and
`Referrer-Policy: no-referrer`, so the chart renders its own `cake-order-headers`
Middleware instead: `default-headers` minus the CSP and Referrer-Policy, with
`X-Frame-Options: DENY` (matching the app's `frame-ancestors 'none'`) and without
the obsolete `X-XSS-Protection`. It keeps HSTS, `nosniff` and
`X-Forwarded-Proto: https`.

Never add a CSP here — change it in the app (`app/main.py`, `_build_csp()`).
The public tunnel path doesn't pass through Traefik, so the app's headers reach
visitors there anyway; this middleware only matters on the LAN route.

## Scope: chart vs. post-install

As of `common` 0.6.0 the chart renders **every mandatory resource**; only the
PrometheusRule stays in `apps/cake-order/post-install/`.

| In the chart | how |
|---|---|
| app Deployment (+ gallery-prep initContainer), Service, IngressRoute | core |
| `cake-order-headers` `Middleware` (`traefik` ns) | `middlewares:` |
| NFS gallery PV + PVC | core |
| postgres / app / tunnel ExternalSecrets | `externalSecrets:` |
| ServiceMonitor | core |
| migrate `Job` (PreSync) · purge `CronJob` | `common` `jobs:` / `cronJobs:` |
| CNPG `Database` (`databases` ns) | `common` `database:` |
| `cloudflared` tunnel `Deployment` | **per-chart template** `templates/cloudflared.yaml` |
| two `NetworkPolicy` objects | **per-chart template** `templates/networkpolicy.yaml` |
| PrometheusRule | `post-install/` |

### Why cloudflared and the NetworkPolicies are per-chart templates

These are the **escape hatch** (`common`'s bright line). `cloudflared` is a *second*
workload with its own identity (`cake-order-cloudflared`, its own selector,
`replicas: 0` until go-live) — `common` models one controller, so a generic contract
doesn't fit, and at N=1 it isn't worth one. The two default-deny `NetworkPolicy`
objects are a bespoke security "DMZ" (a security-review go/no-go), also N=1. Both
live in `charts/cake-order/templates/` and lean on `common`'s name/label helpers.
Its image lives in **values** (`cloudflared.image`, Renovate-annotated) — a
hardcoded tag in a template would escape the customManager.

## Notable details

- **Gallery initContainer.** `prepare-gallery` (ImageMagick) copies the NAS photos
  into a pod-local emptyDir at startup, renames them to their EXIF capture date and
  builds thumbnails. It needs a writable `/tmp`, so it alone runs
  `readOnlyRootFilesystem: false` — hence the `no-read-only-root-fs` waiver; the main
  container keeps a read-only rootfs.
- **Turnstile egress.** The app's NetworkPolicy allows HTTPS (443) to
  Cloudflare's published IP ranges only, for Turnstile Siteverify. The ranges
  are listed in `templates/networkpolicy.yaml`; refresh them from
  cloudflare.com/ips if Cloudflare ever changes them (the app fails open, so a
  stale list silently disables Turnstile rather than breaking the form).
- **No spurious TargetDown.** The migrate/purge Job pods carry
  `app.kubernetes.io/name` but not `app`, so they never enter the Service endpoints
  (common 0.6.0). This is the fix for the `TargetDown` alert the old post-install
  manifests produced.

## Migration notes

Cut over from post-install to the chart under `common` 0.6.0. The Database renders
byte-identical (bar the standard label block); the migrate Job / purge CronJob only
the accepted deltas (stripped comments, explicit `imagePullPolicy`, container name,
dropped `app:` pod label). cloudflared + the NetworkPolicies render faithfully from
the per-chart templates.

## Verify locally

```bash
helm dependency build charts/cake-order
helm lint charts/cake-order
helm template cake-order charts/cake-order | kubeconform -strict -ignore-missing-schemas -skip IngressRoute
kube-linter lint ../ArgoCD/apps/cake-order/post-install
```
