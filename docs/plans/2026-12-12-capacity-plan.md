# Capacity plan — fitting the cluster into 8 + 16 + 12 GB

**Status: proposal, not applied.** Sequence: get the new node joined first, then work through A→D.
Measured 2026-12-11 on the old 16 + 15.5 + 15.2 GiB cluster. Companion to
[`../SECURITY-REVIEW-2026-12-11.md`](../SECURITY-REVIEW-2026-12-11.md) (which owns the security backlog).

## 0. The problem in one line

Actual usage **19.5 GiB**, claims **24.6 GiB**, memory limits **93.7 GiB on 45.6 GiB of hardware**. The
target cluster is 36 GB raw (~32.5 GiB allocatable). Usage fits; claims and limits do not.

| node | mem cap | requests | % | limits | % | actual | % |
|---|---|---|---|---|---|---|---|
| k3s-home | 15.8 GiB | 9.1 | 57% | 32.9 | 208% | 8.5 | 54% |
| k3s-home-2 | 14.5 GiB | 5.0 | 34% | 14.8 | 102% | 3.7 | 26% |
| k3s-nuc | 15.3 GiB | 10.6 | 70% | 46.0 | **301%** | 7.3 | 48% |

CPU: 749m used of 18 cores (4%), 11.9 cores claimed (66%).

## 1. Budget for the target hardware

Keep requests ≤ 65% of allocatable so a dead node's pods can land on the survivors.

| node | raw | allocatable | 65% budget |
|---|---|---|---|
| 16 GB NUC (existing) | 16 | ~14.5 GiB | 9.4 GiB |
| 12 GB VM (desktop) | 12 | ~10.8 GiB | 7.0 GiB |
| 8 GB NUC (new) | 8 | ~7.2 GiB | 4.7 GiB |
| **total** | 36 GB | ~32.5 GiB | **21.1 GiB** |

Post-A/B this lands at ~19.0 GiB requests → ~2 GiB of slack. No app deletions required.

## 2. Workstreams

### A. Remove the monitoring stack — 3.4 GiB actual / 2.8 GiB claims, 16 pods

prometheus (2.0 GiB), grafana (0.56), loki, promtail, alertmanager, canaries. Already agreed for removal;
prerequisite for the request rebalance and for sizing the desktop VM at 12 GB. Delete
`homelab/monitoring/`, drop the kustomization entry, delete the namespace (takes the 95 GB Loki claim with it).

### B. Right-size 13 over-claimed pods — 2.9 GiB of claims, no behaviour change

Rule: request ≈ 1.5 × measured, rounded up to 32 MiB, minimum 128 MiB. `k3s` 1.37 supports in-place pod
resize, so CPU changes need no restart.

| namespace/pod | now | proposed | measured |
|---|---|---|---|
| database/postgres-shared-2 | 1024 | 608 | 400 |
| database/postgres-shared-3 | 1024 | 608 | 397 |
| media/plex | 512 | 128 | 50 |
| nextcloud/nextcloud | 512 | 192 | 108 |
| shelfmark/shelfmark | 512 | 192 | 128 |
| velero/velero | 512 | 288 | 174 |
| argocd/repo-server | 256 | 128 | 42 |
| argocd/server | 256 | 128 | 41 |
| blocky/blocky-home | 256 | 128 | 31 |
| blocky/blocky-nuc | 256 | 128 | 37 |
| cnpg-system/operator | 256 | 128 | 61 |
| hister/hister | 256 | 128 | 26 |
| media/transmission | 256 | 128 | 31 |

Also: cap **memory limits** so the sum per node stays near 1.2× capacity. Today `k3s-nuc` allows 46 GiB of
limits on 15.3 GiB — one runaway container OOM-kills its neighbours instead of itself.

### C. Longhorn — 2.36 GiB, and what is tunable

Measured on `k3s-nuc` (14 engines, 832 MiB pod): **744 MiB anonymous heap**, 16 MiB page cache. So it is real
memory, not reclaimable cache, and it is **not tunable**: the instance-manager has no memory request/limit, no
`GOGC`/`GOMEMLIMIT`, and Longhorn exposes no per-engine sizing. `data-engine-memory-size` is v2/SPDK only
(2 GiB hugepages, pinned poller cores — v2 is off and should stay off).

Cost model: **~75 MiB base per node + ~53 MiB per attached volume on that node**.

| Action | Effect |
|---|---|
| Consolidate the 8 media config volumes into one volume with subPaths | **−370 MiB** + 14 replica processes. Requires all media pods on one node (Plex already pins to `k3s-nuc`) |
| New 8 GB node: `allowScheduling: false` on its Longhorn disk | no replicas, no rebuild traffic, no volume disk there. **Pod scheduling stays enabled** — a pod on that node still attaches its volume and reads from replicas over the network (~180 MiB instance-manager + ~53 MiB/attached volume) |
| Keep replicas on the two big nodes (2 copies) | losing one big node leaves volumes degraded-but-serving until it returns; that is the accepted homelab trade |
| Retire unused volumes | 53 MiB each; nothing idle today (24 attached of 24) |

SubPath caveat: isolation is per-manifest, not kernel-enforced — `..` from a subPath lands in the container
root (verified), but any pod mounting the PVC without a subPath sees everything. Fine for media configs;
never share a volume with Vaultwarden/Authentik/Paperless.

### D. PostgreSQL — 1.84 GiB → ~1.0 GiB

Measured on the primary: `memory.current 1106 MiB` = **shmem 665 MiB** (shared_buffers=1GB, fully populated),
**anon 237 MiB** (75 backends), slab 41, pagetables 22. Dataset is **1041 MB across 27 databases** (immich 442,
authentik 174). Cache hit ratio 99.91%.

Proposed patch to `homelab/cnpg/cluster/postgres-shared.yaml` (NOT applied — needs a restart window):

```yaml
spec:
  resources:
    requests: {cpu: 100m, memory: 640Mi}
    limits:   {memory: 1.5Gi}
  postgresql:
    parameters:
      shared_buffers: 256MB          # was 1GB
      max_connections: "100"         # was 300 (75 in use, 3 active)
      work_mem: 8MB                  # was 16MB
      maintenance_work_mem: 64MB     # was 128MB
      max_parallel_workers: "4"      # was 32
      max_worker_processes: "8"      # was 32
      effective_cache_size: 1GB      # was 3GB (planner hint)
```

- `shared_buffers` and `max_connections` are postmaster parameters → **rolling restart**, standbys first, then
  a switchover for the primary: a few seconds of write unavailability. Do it when nothing is importing.
- Expected: primary ~1.1 GiB → ~550 MiB, standbys 446/397 → ~250 each. Requests 3 GiB → 1.9 GiB.
- **Do not** switch the pooler to `transaction` mode: it saves ~70 MiB and breaks prepared statements in
  Sonarr/Radarr (Npgsql) and Immich (Kysely) unless pgbouncer ≥1.21 runs `max_prepared_statements`.
- Keep 3 instances: that is what keeps the DB alive through a node loss.

### E. App trims — owner's call, ~2 GiB available

Ranked by actual memory; only these justify a decision:

| app | MiB | note |
|---|---|---|
| unifi | 1415 | controller, keep |
| postgres | 1905 | keep, see D |
| frigate | 893 | keep |
| wyoming (whisper+piper) | 885 | only worth it if voice is actually used |
| paperless | 816 | |
| immich | 742 | |
| home-assistant | 621 | pinned by policy |
| collabora | 591 | only if editing documents in Nextcloud |
| trawl | 485 | 1m CPU — unclear owner |
| radar | 268 | |

Deleting `wyoming` + `collabora` + `trawl` ≈ 2 GiB; everything else is 20–130 MiB and saves nothing.

## 3. Placement map (target)

| node | request budget | contents |
|---|---|---|
| 16 GB NUC | 9.4 GiB | media stack (16 pods, ~1.9), Plex (QSV, pinned), Frigate (0.9), exportarr, Wyoming |
| 12 GB VM | 7.0 GiB | PostgreSQL (1.9), Authentik (0.6), ArgoCD (0.5), Immich (0.9), Paperless, Collabora, Trawl |
| 8 GB NUC | 4.7 GiB | daemonsets (~1.2: Longhorn CSI, MetalLB, kube-router, Velero node-agent, Traefik) + Blocky, Radar, Hister, Shelfmark, Homepage, it-tools, cyberchef |

The 8 GB node is the failover target, so keep its requests low: on a big-node loss ~2 GiB of pods must fit there.

## ４. Node OS notes (new Ubuntu minimal installs)

- Ubuntu Server minimal is fine: ~250–400 MiB idle. The 100–200 MiB difference to Debian/Alpine is **less than
  one instance-manager** — not the lever that matters, and Debian keeps better ZFS/NFS tooling parity.
- Strip what you don't need on each node: `snapd` (~100–150 MiB + periodic IO), `cloud-init` after first boot,
  `unattended-upgrades` (or pin it to a window), `apport`, `motd-news`, `ModemManager`, `multipathd` if absent.
  That is ~200–250 MiB of idle RAM for ten minutes of work.
- Set kubelet reservations explicitly so the scheduler sees honest numbers:
  `kubelet-arg: ["kube-reserved=cpu=200m,memory=256Mi", "system-reserved=cpu=200m,memory=512Mi",
  "eviction-hard=memory.available<200Mi"]` (scale down on the 8 GB node if needed).
- Swap stays off; zram is tempting on 8 GB but it masks pressure and adds latency — fix the claims instead.
- Keep the three nodes on the same kernel line; today `k3s-nuc` is one revision behind.

## 5. Sequence and verification

1. Join the new node; verify `kubectl get nodes` = 3 physical hosts, etcd 3/3, Longhorn healthy.
2. Set `allowScheduling: false` on the new node's disk only.
3. A (monitoring removal) → verify `kubectl top nodes` drops ~3.4 GiB and all apps still Healthy.
4. B (right-size) → verify no `Evicted`/`OOMKilled`, node requests ≤65%.
5. D (Postgres) in a quiet window → verify `kubectl cnpg status` healthy, replication caught up, no failed WAL.
6. C (volume consolidation) last, one app at a time, old claims retained as rollback.
