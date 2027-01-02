# transmission

Transmission BitTorrent client (LinuxServer.io, `lscr.io/linuxserver/transmission`)
with the [Flood](https://github.com/johman10/flood-for-transmission) web UI.
Rendered through the [`common`](../common) library chart.

Requires **`common` >= 0.5.0** for the LoadBalancer Service fields.

## Controller — StatefulSet

transmission owns a **writable RWO Longhorn `/config` volume**, so per the homelab
bright-line rule it is a **StatefulSet** with a `volumeClaimTemplate`
(`config-transmission-0`), not a Deployment. The original was a Deployment +
RollingUpdate on that RWO volume — the multi-attach flap this fixes.

The **downloads** live on a separate **static RWX NFS** PV/PVC (`transmission-data`,
`nfs-share` → `unvr-pro:/private`), mounted alongside via `subPath` (`/downloads`,
`/watch`). It is shared storage, not a per-replica owned volume, so it stays a
static PV/PVC — the chart renders both. (This mixed "VCT + static NFS RWX" shape is
the pattern paperless will reuse.)

> **Migration = regenerate, not migrate.** The `config` PVC is renamed
> (`transmission-config` → `config-transmission-0`) and the old one is pruned on
> cutover. The initContainer re-downloads the Flood UI and re-copies `settings.json`
> from the Secret on every start, so only transmission's **active-torrent session
> state** is lost — you re-add active torrents. The **downloaded data on NFS is
> untouched** (same `transmission-data` PVC + `Retain` PV).

## LoadBalancer services (why 0.5.0 and 0.7.0)

Two MetalLB `LoadBalancer` Services share one IP per address family
(`metallb.io/allow-shared-ip`), split TCP (peer + rpc) / UDP (peer), with
`externalTrafficPolicy: Local` to preserve the peer source IP. `common.service`
gained optional `loadBalancerIP` + `externalTrafficPolicy` in 0.5.0 to render
these — standard Service fields, so they stay in the chart rather than an escape
hatch. transmission is reached at the LB IP (no Traefik IngressRoute).

Since 0.7.0 (`ipFamilyPolicy` + `ipFamilies`) both Services are dual-stack, IPv4
primary. MetalLB cannot take two addresses in `spec.loadBalancerIP`, so both are
pinned with the `metallb.io/loadBalancerIPs` annotation instead.

**RPC over IPv6:** `rpc-bind-address` is `::`. libevent binds without
`IPV6_V6ONLY`, so the socket accepts both families, and IPv4 clients may show
up in v4-mapped form (`::ffff:10.x`). The allow-list
(`rpc-whitelist`) therefore lists both forms plus the IPv6 LAN prefix.
Transmission matches these as plain wildcard strings, not CIDRs. IPv6
**egress** stays fully blocked by the NetworkPolicy; only inbound IPv6 is
added, and replies to it pass because the policy is stateful.

## Security

Everything runs as uid 1113, the owner of the files on the NFS share, with a read-only
root filesystem and no capabilities. The Transmission project publishes no image, so
this uses LinuxServer.io's, but not its start script: that needs root, or a `/run`
owned by the container's user, which Kubernetes doesn't offer. `command` starts the
daemon directly instead, and `settings.json` sets everything the script would derive
from `PUID`, `WHITELIST`, `HOST_WHITELIST`, `PEERPORT`, `USER` and `PASS`. The
initContainer uses busybox' own `wget` and `unzip`, so it installs nothing.

## Configuration

`transmission-config` ConfigMap (TZ, web UI path) via `envFrom`; the RPC
`USER`/`PASS` from the ExternalSecret, used by the probes only. The full `settings.json` is rendered by the
ExternalSecret (ESO templates the credentials into it) and seeded into `/config` by
the initContainer. The notification script (torrent-done → Apprise) is a chart
ConfigMap file mounted 0755. Both ConfigMaps are chart-owned, so `checksum/config`
rolls the pod on change.

## Migration notes

Verified byte-identical against the original: both ConfigMaps' data (incl. the
notification script), the ExternalSecret spec (`settings.json` + refs), **both
LoadBalancer Services**, the NFS PV and the `transmission-data` PVC, and the whole
pod spec (initContainer + main container). Intentional deltas only:
Deployment→StatefulSet, `config` static PVC→volumeClaimTemplate, ConfigMap
hash→static (+`checksum/config`), image quoting, standard label blocks.

## Verify locally

```bash
helm dependency build charts/transmission
helm lint charts/transmission
helm template transmission charts/transmission | kubeconform -strict -ignore-missing-schemas
```
