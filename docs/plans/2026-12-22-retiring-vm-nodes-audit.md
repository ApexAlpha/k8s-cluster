> **Status: completed 2026-12-23.** `k3s-home` and `k3s-home-2` were retired from the cluster and stopped; etcd has 3 voters on physical NUCs (`k3s-nuc`, `k3s-nuc-3`, `k3s-nuc-4`), with `k3s-nuc-2` worker-only. This audit is historical; see `docs/INFRASTRUCTURE.md` for current topology.

# Retiring k3s-home and k3s-home-2 — dependency audit

Verified live 2026-12-22, before the bare-metal NUCs arrive. Both VMs are embedded-etcd servers and sit
on the same Proxmox host; losing that host loses 2 of 3 voters today.

## Blockers (must resolve before either VM is removed)

1. **API endpoint and TLS SANs are pinned to k3s-home (.228).**
   - External kubeconfigs (including Hermes `kubectl`) use `https://192.168.1.228:6443`.
   - `/etc/rancher/k3s/config.yaml` on `k3s-home-2` and `k3s-nuc` sets `server: https://192.168.1.228:6443`.
   - `tls-san` on all servers lists only `192.168.1.228`, `.230`, `.203` (no `.196`, no VIP).
   - Fix one of: a stable API VIP (kube-vip/keepalived), or a new server endpoint; add all new node IPs
     + VIP to `tls-san` and roll servers one by one; update every node's `server:` and all kubeconfigs.
2. **etcd quorum + failure domain.** Join new physical servers one at a time and remove old members
   carefully; never run 4 voters permanently; never lose the Proxmox host while two voters live on it.
   Plan the order: add new server(s) → verify `/healthz/etcd` and membership → remove `k3s-home-2`
   member, then `k3s-home` member, then node objects/VM. Keep snapshots + token for rollback.
3. **CNPG local-path instances on both nodes.**
   - `postgres-shared-1` (`k3s-home`) is the current **primary**; `postgres-shared-3` (`k3s-home-2`);
     `postgres-shared-2` is on `k3s-nuc` and stays. Both local-path PVs are node-bound.
   - Do a CNPG switchover to `postgres-shared-2` first, then replace each VM-hosted instance through
     CNPG's supported instance/placement mechanism so new instances land on NUCs with fresh local-path
     PVCs. Wait for streaming/replication healthy before removing the old instance/PVC. Do not edit PV
     affinity or copy live data directories. (The Dec-19 migration plan only covered `-3`; `-1` also
     needs replacement before `k3s-home` retires.)
4. **NFS dependency on 192.168.1.192 is outside the cluster.**
   All five NFS PVs point at `192.168.1.192`: media-data 20T, audiobookshelf-audiobooks 10T,
   shelfmark-books 10T, frigate-media 1T, garage-data 4T (Velero target). Confirm .192 stays powered
   and exported through the retirement; if .192 is the Proxmox host being retired, the exports must move
   first. NFS outage during a drain leaves D-state processes.
5. **Longhorn replicas on the retiring VMs.**
   Replica objects now: `k3s-home` 22, `k3s-home-2` 11, `k3s-nuc` 19 (52 objects; 24 attached volumes,
   ~148 GiB actual data, 2 replicas each). Before draining, add a Longhorn disk path + `allowScheduling`
   on each new NUC (plan D1 for `k3s-nuc-2`; do the same on the others; verify capacity, 25% minimal
   available). Set `node-drain-policy` is `block-if-contains-last-replica` and the per-node
   `instance-manager` PDBs allow **0** disruptions, so plain `kubectl drain`/`kubectl delete node` will
   stall; use Longhorn replica eviction/rebuild (one volume at a time), verify every volume stays
   healthy on ≥2 nodes after each step, then remove the node. Rebuilds compete for network/disk —
   watch throughput and health.
6. **11 NetworkPolicy files hardcode the old API-server node IPs (.228/.203/.230).**
   `homelab/netpols/egress/{argocd,cert-manager,cnpg-system,database,homepage,kube-system,metallb-system,radar,system-upgrade,velero}.yaml`
   and `homelab/emhass/allow-to-home-assistant.yaml` list those IPs as allowed destinations. Add the new
   node IPs (or point at a stable API VIP) in the same window that introduces them; otherwise
   controller/webhook egress silently breaks when the old nodes disappear. Home Assistant's own
   allow-list (emhass) depends on HA's hostNetwork node IP, which will change with placement.

## Workloads pinned to the retiring nodes

- **`blocky/blocky-home`** — `nodeSelector kubernetes.io/hostname: k3s-home`; serves LoadBalancer
  `192.168.1.254:53` (`externalTrafficPolicy: Local`). Repin to a NUC before draining, or DNS VIP .254
  goes dead (only .253 on `k3s-nuc` remains).
- **`trawl/trawl`** — pinned to `k3s-home`; update nodeSelector (and note future Kata consideration).
- **`collabora/collabora`** — pinned to `k3s-home`, replicas 0; update when re-enabled.
- No other Deployments/StatefulSets pin to the old hostnames. `k3s-nuc` pins stay: `plex`, `frigate`,
  `garage`, `blocky-nuc`, `wyoming-*`, `wyoming-chatterbox`.
- `unifi-os` (privileged, `/sys/fs/cgroup` hostPath) currently runs on `k3s-home` but has no node pin
  and uses Longhorn PVCs; it will reschedule — verify cgroup hostPath path and nested podman after failover.
- `home-assistant` (`hostNetwork`, hostPort 8123, per docs previously on `k3s-home-2`) reschedules;
  its node IP changes, so its dependants' egress netpols must be updated.
- Single-replica ordinary apps on the two VMs will move automatically (brief interruptions expected);
  ArgoCD application controller currently on `k3s-home-2` is an emptyDir StatefulSet and reschedules.
- CSV/interface audio-free; no hostPath/device workloads on the two VMs except unifi's cgroup path.

## Storage left on local-path

After the 2026-12-22 profilarr-v2 and radar migrations, the only **mounted** local-path claims on the
retiring nodes are CNPG `postgres-shared-1` and `postgres-shared-3` (see blocker 3). Other local-path
PVs (`garage-meta-nvme`, `wyoming/*`, Plex/Frigate/Audiobookshelf retained rollback claims) live on
`k3s-nuc`, which stays. The old `radar` local-path claim was deleted during its migration; a verified
Longhorn backup is retained as `radar/radar-old-local-backup`.

## New-node provisioning prerequisites discovered

- **gVisor runtime on every new node:** almost every app has `runtimeClassName: gvisor` and the
  `gvisor-by-default` MPA injects it for nextcloud/radar. New nodes must have the `runsc` binary +
  containerd shim (existing nodes: `/usr/bin/runsc` release-20261221.0, handler `runsc`) configured
  before scheduling workloads, or those pods fail. Include this in the node bootstrap just like
  iSCSI/NFS.
- Longhorn host prereqs (plan A4): open-iscsi 2.1.11 (not 2.1.12), `iscsid`, `nfs-common`,
  `iscsi_tcp`/`dm_crypt`, `br_netfilter`/`overlay`, shared mount propagation, multipath check.
- k3s join config must target the final API endpoint (not `.228`), include its IP in `tls-san` on all
  servers, and node IPs must be reserved in UniFi DHCP/wired. `tls-san` changes are rolling restarts —
  update before joining.
- Coredns NodeHosts regenerates with node changes; the 11 netpol files above do not.
- External kubeconfig(s) and docs/INFRASTRUCTURE.md API endpoint need updating when the endpoint moves.

## Operational notes

- Maintenance windows: 02:00–03:00 Europe/Amsterdam k3s SUC, 04:00–06:00 kured; keep node-retirement
  work out of both. Kured/system-upgrade DaemonSet/Plans pick up new nodes automatically.
- PDBs: `database/postgres-shared-primary` and Longhorn `instance-manager-*` currently allow 0
  disruptions; handle CNPG switchover and Longhorn eviction explicitly rather than forcing drains.
- Velero is still reported Degraded in `docs/OPEN-ISSUES.md`; verify backup health before destructive
  steps.
- After retirement: update `docs/INFRASTRUCTURE.md` (API endpoint, node list), remove/retire old node
  references in netpols, and verify Longhorn health, CNPG 3/3, etcd 3 members on 3 physical hosts.
