# Homelab infrastructure — reference and roadmap

**Last verified:** 2026-12-23 · **Security/capacity audit:** [SECURITY-REVIEW-2026-12-11.md](SECURITY-REVIEW-2026-12-11.md) · **Cluster:** k3s v1.37.4+k3s1 · **GitOps:** this repo (`homelab/`)

> **2026-12-23:** Both Proxmox-hosted VMs (`k3s-home` .228 and `k3s-home-2` .203) are retired. The cluster is four bare-metal NUCs: three etcd voters (`k3s-nuc`, `k3s-nuc-3`, `k3s-nuc-4`) and one worker-only agent (`k3s-nuc-2`). API endpoint is the kube-vip VIP `https://192.168.1.241:6443`. The Proxmox host remains only as the NFS/ZFS server until the separate desktop/NixOS window.
**Read this before** planning a node swap, a storage change, or anything described as "into production".

---

## 1. Topology

| Node | Kind | CPU/RAM | Role | Notes |
|---|---|---|---|---|
| `k3s-nuc` | bare-metal NUC | 16 GB, 2 NVMe | control-plane + etcd + worker | QuickSync; Plex/Frigate/Garage/Wyoming pinned here; etcd voter |
| `k3s-nuc-3` | bare-metal NUC | 14 GB | control-plane + etcd + worker | etcd voter |
| `k3s-nuc-4` | bare-metal NUC | 14 GB | control-plane + etcd + worker | etcd voter; HA/unifi/Nextcloud placement |
| `k3s-nuc-2` | bare-metal NUC | 7 GB | worker | agent only; no etcd; small node |

Etcd quorum is 3 voters on three physical NUCs. Losing any single NUC keeps quorum (2/3). The former
`k3s-home` and `k3s-home-2` VMs were removed from the cluster and stopped on 2026-12-23; their disks
remain preserved on the Proxmox host for rollback until final cleanup. Proxmox host `.192` still serves
the NFS/ZFS PVs; converting it to desktop/NixOS is a separate later window.

---

## 2. Storage

### 2.1 Layers

| Layer | Where | Used for |
|---|---|---|
| **Longhorn** (`longhorn`, cluster default SC) | node disks, 2 replicas, v1 engine | all app config/state volumes |
| **local-path** | pinned to one node | `database/postgres-shared-{1,2,3}` (one per NUC, by design — CNPG replicates), retained old config claims on `k3s-nuc` (`plex-config`, `audiobookshelf-data-local`, `frigate-data`), `wyoming` piper/whisper, `monitoring/storage-loki-0` |
| **NFS** (static PVs, `Retain`) | `192.168.1.192` — the Proxmox host / ZFS pool `HDD_ZFS` | media (20 Ti), garage backups (4 Ti), audiobooks (10 Ti), frigate recordings (1 Ti), shelfmark books (10 Ti) |
| **Static local PV** | `/mnt/nvme/garage-meta` on `k3s-nuc`, 100 Gi, `Retain` | Garage metadata on NVMe (deliberate) |

Longhorn settings that matter (`homelab/longhorn/*.yaml`):
`persistence.defaultClassReplicaCount: 2`, `defaultSettings.defaultReplicaCount {v1: "2", v2: "3"}`,
`replicaSoftAntiAffinity: false`, `preUpgradeChecker.jobEnabled: false`.
**Longhorn never retroactively changes replica counts** — existing volumes keep what they were born with.

### 2.2 Decision log — what lives where and why

| Volume | Placement | Why |
|---|---|---|
| `media/*-config`, `bazarr`, `sonarr`, `radarr`, `prowlarr`, `qbittorrent`, `transmission` | Longhorn | survived local-path → Longhorn migration; nothing app-specific requires local disk |
| `plex-config` | Longhorn (20 Gi) | Plex pod is pinned to `k3s-nuc` for QuickSync, but its config no longer depends on that disk; also covered by Velero fs-backup |
| `audiobookshelf-data` | Longhorn (10 Gi) | same pattern; library itself is on NFS |
| `frigate-data` | Longhorn (2 Gi) | 412 KB of SQLite + config; recordings stay on NFS |
| `home-assistant-config` | Longhorn (10 Gi) | HA is `hostNetwork` + 1 replica; config must follow the pod, not the node |
| `immich-library` | **Longhorn (200 Gi, 2 replicas)** | deliberate: photos are app state and Velero-covered. Moving to NFS/ZFS was evaluated and **deferred** (would put thumbnails on HDD-over-1GbE). Revisit only with the ZFS pool's redundancy confirmed |
| `database/postgres-shared-{1,2,3}` | **local-path, one per node** | by design — CNPG handles replication; Longhorn would add a second replication layer |
| `garage-meta` | static local PV on nuc NVMe | metadata wants the fast disk |
| media/audiobooks/books/recordings | NFS | capacity + already replicated off-cluster |

### 2.3 Replica policy and how to change it

Check: `kubectl -n longhorn-system get volumes.longhorn.io -o custom-columns='NAME:.metadata.name,REPS:.spec.numberOfReplicas,ROBUST:.status.robustness'`
Target: **2 replicas on distinct nodes** (with the 3-physical-host layout that also means distinct chassis).

Raising: patch `spec.numberOfReplicas` — Longhorn rebuilds automatically.
**Lowering does not always prune on its own** (observed 2026-12-11 on `lea-louke-media`: spec went to 2,
three replica CRs stayed `running`). Fix: delete the surplus `replicas.longhorn.io` object after the
patch, then confirm `robustness=healthy`.

### 2.4 NFS behaviour ("can we buffer?")

PVs mount `nfsvers=4.1, hard, intr, rsize/wsize=1M, noatime, actimeo=60, timeo=600, retrans=2`.

- `hard` = the kernel retries forever: a short NFS outage **blocks and then resumes**, which is the
  built-in "buffer". For reboot-length outages apps do not crash — Plex `/identity` and Sonarr
  `/ping` don't touch the data mount, and Frigate has no probes.
- **There is no write-back cache at the PV layer in Kubernetes.** Durable buffering would mean a caching
  filesystem (JuiceFS with a local cache, backend S3) or app-level staging. Decision (2026-12-11):
  **don't build buffering**. All app state is on Longhorn/local-path, so an NFS outage costs
  availability of media, never integrity.
- Gotchas: `intr` is a no-op on NFSv4; a process blocked on a hard mount sits in D-state and cannot be
  killed, so `kubectl drain` **hangs** during an outage; pending dirty pages are lost if the node reboots.

---

## 3. Ingress, DNS, auth

| Piece | State | Notes |
|---|---|---|
| **Traefik** | 2 replicas across NUCs (`k3s-nuc` + `k3s-nuc-3`), `externalTrafficPolicy: Local`, LB `192.168.1.245`, `maxSurge 1 / maxUnavailable 0` | `podAntiAffinity` is only **preferred** → both replicas can land on one node after a reschedule. PDB added |
| **Blocky** | two Deployments, unpinned, required hostname `podAntiAffinity`: `blocky-home` (LB `.254`, now `k3s-nuc-2`) and `blocky-nuc` (LB `.253`, now `k3s-nuc-4`) | MetalLB L2 interfaces on NUC NICs (`enp89s0`, `eno1`, `enp100s0`); both DNS VIPs tested 2026-12-23 |
| **CoreDNS** | `kube-dns` endpoints spread across the four NUCs | healthy |
| **MetalLB** | L2, speakers on all four NUCs, pool `.245-.254`; L2Advertisement interfaces `enp89s0`, `eno1`, `enp100s0` | failover ~10–20 s |
| **Authentik** | OIDC for apps + forwardAuth middleware; exceptions: ArgoCD, UniFi, Vaultwarden, HA, Plex, Collabora | test account `Hermes` |
| **API endpoint** | external kubeconfigs point at **`https://192.168.1.241:6443`** (kube-vip VIP on NUC control-plane nodes) | tested from outside via VIP on 2026-12-23; TLS SAN includes `.241` and all NUC IPs |

DNS chain: LAN clients → Blocky (LB IPs) → upstreams. Nodes themselves may use public resolvers so
bootstrap doesn't depend on the cluster. **DHCP must list every Blocky LB IP**, otherwise "3 replicas"
buys nothing for clients configured with one address.

---

## 4. Backups and recovery

| What | How | Target |
|---|---|---|
| Cluster objects + volumes | Velero `velero-daily` 23:00, `defaultVolumesToFsBackup: true`, kopia incremental | Garage S3 (BSL `default`) → whose data is on **NFS** |
| Excluded namespaces | `kube-system, kube-public, kube-node-lease, velero, garage, database` | |
| Excluded volumes | `media-data`, `audiobooks` (annotation `backup.velero.io/backup-volumes-excludes`) | |
| PostgreSQL | CNPG + Barman → Garage S3, gzip WAL compression, 3 instances | Garage → NFS |
| Off-site | Hetzner rclone-crypt (60 d + monthly), Garage 7 d; Pi at parents' house | |

Cross-dependency to remember: **Garage is the backup target for both Velero and CNPG WAL**, and its data
sits on the NFS export of the Proxmox/desktop host. An NFS outage = no backups and WAL accumulation
(720 MB WAL, 0 archive failures, ~18 GB headroom per 20 Gi instance as of 2026-12-11 — hours are fine,
days are not).

---

## 5. Failure-domain analysis

### Before 2026-12-23 — Proxmox host down (historical)

| Effect | Why |
|---|---|
| **Cluster API dead** | 2 of 3 etcd members gone → no quorum |
| Media playback stops, recordings stop | NFS lives on that host |
| Velero + CNPG WAL archiving fail | Garage data on that host |
| DNS: LAN keeps working **only** if clients also use `.253` | `.254` (blocky-home) has no endpoints |
| Plex/Frigate/Authentik/ArgoCD pods still run on the NUC | but there is no control plane to manage them |

### Current — one NUC down

Quorum survives (2/3). Remaining risks and fixes are §7.2–7.7. The Proxmox host still hosts NFS/ZFS, so its loss affects NFS-backed media/backups but not etcd quorum.

---

## 6. Known debt (verified 2026-12-11; migration status 2026-12-23)

1. **`kube-prometheus-stack` cannot sync** — `helm template` fails: *"prometheusOperator.tls.enabled is true, but neither the certgen job…"*. Monitoring stack is slated for removal; until then this app is stuck in `ComparisonError`.
2. **Loki holds ~95 GB inside a 20 Gi claim** on local-path (local-path doesn't enforce quota). If ever migrated, the claim must be ~120 Gi or the history must be truncated.
3. **`velero` Application reports Degraded** because of `velero-daily-20261204230050` (phase `Failed`, Dec 4) plus one stale `Error` pod from a metabase kopia-maintain job. Delete the dead backup CR to clear the inherited health.
4. **Radar's `timeline.db` is 752 MB for 247k rows** — 64% is SQLite freelist (117,473 free pages, `auto_vacuum=0`). Live data ≈ 240 MB. An offline `VACUUM` + `retention: 48h` shrinks it; the claim is 1 Gi so Longhorn would enforce it on migration.
5. ~~UniFi controller, Collabora and Trawl pinned to `k3s-home`~~ **Resolved 2026-12-23:** all moved off the VM; `unifi-os` on `k3s-nuc-3`, `trawl` on `k3s-nuc-4`, `collabora` at `replicas: 0`.
6. **Plex, Frigate, Garage, Wyoming are pinned to `k3s-nuc`** — Garage's *pod* is there but its data is on NFS, so Garage is not actually protected by that pin.
7. ~~Home Assistant on `k3s-home-2`~~ **Resolved 2026-12-23:** HA is on `k3s-nuc-4` (`hostNetwork: true`); `ha.k8s.hu.ls` is stable; emhass allowlist covers all final NUC node IPs.
8. **Traefik anti-affinity is preferred, no PDB** (§3).
9. ~~External kubeconfigs point at `k3s-home`~~ **Resolved 2026-12-23:** Hermes kubeconfig now uses `https://192.168.1.241:6443`.

---

## 7. Roadmap to production

### 7.0 Done — 2026-12-11 (storage consolidation)
Plex, Audiobookshelf and Frigate config volumes migrated to Longhorn with verified copies
(`MIGRATION-*-storage.md` in each app dir); 17 dead PVCs + 3 dead namespaces + NeuVector removed;
`lea-louke-media` reduced to 2 replicas; `media-stack` unblocked by fixing a corrupted
`secretName: wildca...-tls` that broke server-side diffing. Commits `1de1f2d`, `2199022`, `4fd52e8`,
`7d7de5d`, `3f40c83`, `ba26d5d`, `574e09f`, `e1981ff`, `06ea32f`, `a0fec12`.
Detailed plans: `~/.hermes/plans/2026-12-11_*` on the Hermes host.

### 7.1 Third physical node — **done 2026-12-23**
1. Join the new NUC as an **agent**, migrate workloads off `k3s-home-2`, then remove it (etcd → 3 members on 3 physical hosts).
2. Re-spread Longhorn replicas so no volume has both copies on the same chassis (per-node anti-affinity becomes per-host anti-affinity with 1 node per host).
3. Move Frigate to the new NUC (QuickSync), freeing the old NUC.

### 7.2 DNS + ingress hardening (no hardware needed)

> **NetworkPolicy default-deny is deferred (2026-12-11).** It will be delivered one namespace at a time,
> canary `it-tools` first, per `docs/plans/2026-12-11-netpol-default-deny-proposal.md` §0. Until then the
> **host firewall (§7.2 item below / backlog item 3) is the compensating control**: it removes the LAN and
> internet paths for a compromised pod, while pod-to-pod traffic stays open.

- Blocky: **remove `nodeSelector`**, run 3 replicas with **required** `podAntiAffinity` on hostname; DHCP advertises all LB IPs; consider running Blocky outside k8s (one per NUC as a system service) if DNS must survive the cluster being fully down.
- Traefik: **required** anti-affinity, **PDB `minAvailable: 2`**, then 3 replicas.
- Verify: kill one node, confirm `ha.k8s.hu.ls`, an OIDC login and `dig @<each LB IP>` still answer.

### 7.3 Control-plane reachability — **done 2026-12-23**
kube-vip API VIP **`192.168.1.241`** is live and verified; Hermes kubeconfig points to it; TLS SAN covers all final NUC IPs.

### 7.4 Desktop conversion (gate: hardware)
- OS: prefer a ZFS-friendly, kernel-pinned install (NixOS) over rolling (CachyOS) because this box serves the whole cluster's NFS; either way pin kernel↔ZFS, keep `/boot` recoverable, keep the pool off the root disk.
- Contract to preserve: NFS server `192.168.1.192` and the five export paths **unchanged** (PVs are static `spec.nfs`; changing either means editing every PV).
- Run ZFS + NFS as system services independent of the graphical session; **disable suspend/hibernate**.
- VM for the cluster: 12 GB is enough **once monitoring is removed** (monitoring ≈ 3.4 GB: Prometheus 2.1 G + Grafana 0.5 G + rest); 16 GB if there's room.
- Retirement order: bring up the desktop VM → join → migrate → drain `k3s-home-2` → only then wipe Proxmox.

### 7.5 Local AI on the RX 9070 XT
Keep the GPU **on the host**, no passthrough. Facts to plan against (ROCm 7.x, verified 2026-12-11):
- Card is RDNA4 **gfx1201**, on ROCm's support list for 7.0.x+ on Ubuntu 24.04/22.04 and RHEL 9.6 — **16 GB VRAM** is the real limit (~14B at Q5–Q6, ~24B–32B only with heavy quantisation/offload).
- llama.cpp: supported (ROCm 7.0.0 / 6.4.x per the compatibility matrix); Vulkan backend is the fallback with no ROCm install. `GPU_TARGETS=gfx1201` if building manually.
- vLLM: gfx1201 is in the ROCm device map; expect "partially supported" edges. Ollama supports the 9070 series on Linux with ROCm v7.
- Practical: run inference **on the desktop host** (systemd unit or Docker with `/dev/kfd` + `/dev/dri`), and let the cluster reach it over HTTP/MCP. Serving it *inside* k8s would put LLM workloads on a node that reboots for gaming, and the GPU is on the host anyway.
- Beware `LD_LIBRARY_PATH`/ROCm library discovery: llama.cpp silently falls back to CPU if `libamdhip64` isn't found — always verify with `--list-devices`.

### 7.5b Secrets sealing — decided 2026-12-11

Sealed Secrets **auto-rotates its keypair every 30 days** and keeps every old key, so any escrow export
silently goes stale for anything sealed afterwards. Decision: **rotation is off** (`keyrenewperiod: "0"`),
all 64 live SealedSecrets are sealed with the single key `sealed-secrets-key4bjlx`
(cert sha256 `2F:A8:E0:8E:…:12:5A:8D`, valid to 2036-11-29), and that key's cert+private key live in the
password manager.

- Escrowed copy is the **only** thing that recovers app credentials on a rebuild: restore the key Secret
  into `kube-system` *before* the controller starts, or it generates a fresh key.
- New secrets must be sealed against that cert: `kubeseal --cert sealing-key.crt` (works offline too).
- Progressive plans: re-seal procedure and pitfalls in the `k8s-security-hardening` skill,
  `references/sealed-secrets-keys.md`.
- DIY, still open: delete the 8 retired key secrets (backlog item 2) and paste the restore commands into
  §4 of this file (backlog item 15).

### 7.6 Cleanup pass
Monitoring stack removal (loki 95 GB, Prometheus, Grafana, Alertmanager, promtail/canaries ≈ 3.4 GB
RAM); Radar DB `VACUUM`; dead backup CR; `radar`/`wyoming`/`profilarr-v2` config volumes to Longhorn or
explicitly accepted as node-bound; orphan namespace sweep.

### 7.7 "Production" readiness checklist
- [ ] etcd: 3 members, 3 physical hosts, snapshots verified.
- [ ] Every critical app: volume replicas on ≥2 hosts, PDB where >1 replica, resource requests set.
- [ ] DNS: ≥2 independent resolvers per client, tested by killing a node.
- [ ] Ingress: ≥2 replicas on distinct hosts, PDB, tested by killing a node.
- [ ] API: reachable via VIP or documented fallback, tested with the desktop VM off.
- [ ] Backups: restore drill done (**not just "backup completed"**), including one CNPG point-in-time restore and one Velero volume restore.
- [ ] Alerts for: node NotReady, PVC >80%, Longhorn degraded volume, failed Velero backup, WAL archiving failures, cert expiry.
- [ ] Documented, repeatable upgrade path (k3s via system-upgrade-controller, images via Renovate, Longhorn chart).
- [ ] Secrets: SealedSecrets in Git only; ghcr PAT rotation procedure written down.
- [ ] Recovery runbook: Proxmox/desktop gone → what to do, in what order.

---

## 8. Operating notes

- **Migrating a PVC to Longhorn** (proven pattern, used 4×): see the `k8s-mcp` skill reference
  `references/longhorn-pvc-migration.md`. Short version: new Longhorn claim → stop app via GitOps
  (`replicas: 0`) → one-shot Job on the source node that copies and verifies a SHA256 tree manifest →
  flip `claimName` → keep the old claim as `Prune=false,Delete=false` rollback source.
- **Pruning orphans:** a claim with `Prune=false` in its live annotations will never be pruned after its
  manifest is deleted — strip the annotation first. PVCs without an Argo `tracking-id` annotation are
  never pruned at all; delete them by hand.
- **Argo can be blocked by an invalid field:** a `ServerSideApply` dry-run diff error (e.g. a malformed
  `secretName`) puts the app in `ComparisonError`/`Unknown` and silently stops pruning. Read
  `.status.conditions` before assuming "OutOfSync" means "a claim needs deleting".
- **drain during an NFS outage hangs** (D-state). Drain before/after, never during.
