# Open issues / backlog

Last updated: 2026-12-28 (HA-on-Kata canaried + rolled back — Kata guest is loopback-only with hostNetwork (`be91bf3`/`6916faa`). Prior 2026-12-27 verification pass: #17 k3s stable confirmed on all four NUCs — closed; authentik + blocky-home gVisor canaries verified healthy; velero stale health reference cleared, remaining Dec 21 PartiallyFailed deferred. Earlier same day: emhass parked at 0 replicas `555681a`; PSA wave for hister/lea-louke/nc-maintenance/shelfmark/radar/emhass; blocky-home gVisor canary; authentik → gVisor via MAP; hermes non-root deferred — s6 boot needs root). Prior: 2026-12-23 (Proxmox VMs retired; four NUC cluster: 3 etcd voters + 1 worker; API VIP .241; metrics-server flannel netpol fix).
Status of the four P1 items from the review is in `docs/SECURITY-REVIEW-2026-12-21.md` / `docs/plans/2026-12-21-hardening-wave2.md`.

## P2 security hardening (remaining)

- **#10 PSA labels** — 2026-12-27 wave: `hister`, `lea-louke`, `nc-maintenance`, `shelfmark` get `enforce/audit/warn: restricted` via their `namespace.yaml` in git (all four verified restricted-compliant: non-root uids 65532/10001/101, APE false, drop ALL, seccomp RuntimeDefault; hister/lea-louke/nc-maintenance already on gVisor). `radar`: label **deferred** (owner, 2026-12-27) — chart-source app, no namespace manifest in git; ArgoCD `CreateNamespace=true` creates the ns bare, so a git-native label would need a multi-source or sibling namespace app (not built). `emhass` gets `enforce: baseline` + `audit/warn: restricted` (parked at 0 replicas; deployment still runs as root — see #11).
  Still unlabelled: `radar` (deferred), `cluster-backup`, `collabora`, `longhorn-system` (privileged infra — keep documented exceptions).
  Enforce `privileged` currently on: `frigate`, `home-assistant`, `media`, `metallb-system`, `system-upgrade`, `trawl`, `velero`, `unifi` (plus kube-* system namespaces).
  Gap: namespace labels for the ~20 older namespaces exist only in-cluster, not in git — fold them into each app's `namespace.yaml` when those apps are next touched.
- **#11 securityContext fields** — **done (easy batch):**
  - `homepage` (init + main containers: APE false, drop ALL, seccomp RuntimeDefault) — `a28e2316`
  - `trawl` (container: APE false, drop ALL, seccomp already) — `3d27c1b8`
  - `profilarr-v2` main container completed (patch `security-profilarr-parser.yaml`) — `df41983e`
  - `nc-maintenance` switched to `nginxinc/nginx-unprivileged:1.29-alpine` (uid/gid 101, port 8080, Service targetPort 8080, APE false, drop ALL, seccomp) — `438934ae`
  - `it-tools` non-root attempt **works**: uid/gid 101, APE false, drop ALL, seccomp, sysctl `net.ipv4.ip_unprivileged_port_start=0`, emptyDir for `/var/cache/nginx`, `/var/run`, `/tmp`; nginx on 80 under gVisor, pod 1/1 Ready, HTTP 302 — `61044a9c`
  - **Still open:** `emhass` (**parked 2026-12-27 at 0 replicas, `555681a`** — root SC moot until revived; image has no non-root user, venv lives under `/root`, so non-root needs an image rebuild), `garage` (root; meta/data ownership + restart risk; partial hardening possible), `frigate` (root, `/dev/dri` hostPath + hostPort 8555 — restricted impossible; partial only; test non-root uid 1000 + groups 44/993), `home-assistant` (root + hostNetwork — restricted impossible; add caps drop ALL + seccomp after test), `unifi-os` (privileged nested podman + cgroup hostPath — restricted impossible; migrate later or scoped caps via unihosted image).
- **gVisor canary (2026-12-27)** — `blocky-home` → `runtimeClassName: gvisor` via `patches/runtime-blocky-home.yaml`. Nodes resolve via Quad9 directly, so cluster DNS is unaffected; RollingUpdate + `:53` readiness probe should mean no DNS gap; blast radius = home-LAN clients on .254 (blocky-nuc on .253 stays runc as fallback). `authentik-server`/`authentik-worker` → gVisor 2026-12-27 via the `gvisor-by-default` MutatingAdmissionPolicy (Helm-chart app: no `runtimeClassName` values key; MAP injects at pod CREATE; both pods carry `app.kubernetes.io/name: authentik`; rollback = remove `authentik` from the MAP + delete pods). RuntimeClass `gvisor`: KVM platform since 2026-12-23, overhead 100m/64Mi. **Verified healthy 2026-12-27:** `blocky-home` 1/1 on gvisor (0 restarts, MetalLB .254 announced from k3s-nuc-4, no DNS-gap events); `authentik-server`/`authentik-worker` both gvisor on k3s-nuc-3, 1/1 Ready, 0 restarts, 0 error/warning log lines, embedded outpost ping 204, forwardAuth + OIDC redirects serving (302s) — note the rollout also carried the chart bump 2026.5.6 → 2026.11.1 (`299d5fa`), so version and runtime changed together.
- **Home Assistant on Kata: canaried 2026-12-28 — ROLLED BACK; Kata+hostNetwork is unusable on this cluster.** `be91bf3` added `runtimeClassName: kata-clh-runtime-rs` (+1.5Gi limit for guest overhead). The CLH guest came up **loopback-only**: `hostNetwork: true` ⇒ CNI is skipped ⇒ no CNI result ⇒ no tap/virtio-net attached to the VM; HA's zeroconf/ssdp/cloud all failed with `[Errno 19] No such device` and HA was unreachable (startup probe refused). Reverted in `6916faa`; HA healthy on runc (k3s-nuc-3, 192.168.1.135 — note the hostNetwork IP moves with the node on every Recreate rollout; `ha.k8s.hu.ls` / LB .250 are the stable handles). Remaining options: (a) stay on runc+hostNetwork — discovery/Matter keep working; shrink escape exposure via caps drop ALL + non-root (#11) + custom-component audit; (b) Kata **without** hostNetwork — guest gets a proper CNI network (the proven path: trawl/unifi/hermes) and UI via LB/ingress, but loses mDNS/SSDP auto-discovery, Matter and WoL; pre-configured IP-based devices mostly keep working; (c) revisit when Kata grows hostNetwork support. The 2026-12-27 evaluation's concern (3) ("VM networking for hostNetwork pods is where broadcast/multicast gets flaky") is confirmed in its strongest form — not flaky, absent.
- **hermes non-root: deferred (2026-12-27)** — not a manifests-only change. The image's s6 boot chain requires root: `/init` (s6-linux-init) must create its `/run/s6` tree (`/run` is root-owned 755), and `cont-init.d` (stage2-hook UID remap + `chown /opt/data`; reconcile `chown /run/service`) dies with EPERM under `rc.init -e` → crash loop. The workloads themselves already run non-root — gateway/cron/tool shells execute as `hermes:10000` via `s6-setuidgid`; root is supervisor-only. Fix path: upstream image change making the boot scripts root-conditional (`id -u` guard); afterwards `runAsNonRoot`/`runAsUser: 10000` becomes a one-line manifests change. The hermes PVC is already `hermes:hermes` (10000:10000) — no chown needed. Also: the vestigial `kata-clh-runtime` RuntimeClass (no `-rs` suffix) is already gone from the cluster (NotFound 2026-12-27).
- **#13 sealed-secrets retired keys** — 8 old keys (`…6s8s5`, `9fhnb`, `9mjsk`, `d4hrl`, `g8trz`, `wvbjl`, `xcd54`, `xtwnb`) still present; **owner says leave for now**; keep active `…4bjlx`.
- **#16 Traefik** — PDB added (`2e4fcae6`, minAvailable 1); CoreDNS PDB for `coredns-ha` added (`665a8621`, minAvailable 2 of 3). Remaining: LB service allocates NodePorts `31334`/`32369` (consider `allocateLoadBalancerNodePorts: false`), dashboard API enabled (not routed), `allowCrossNamespace=true` review. Blocky PDB deferred — `blocky-home`/`blocky-nuc` are pinned 1-replica deployments; needs DaemonSet/2-replica refactor first.
- **#17 k3s rc3 → stable — DONE (verified 2026-12-27).** All four NUCs report `v1.37.4+k3s1`; both system-upgrade plans (`server-plan`, `agent-plan`) `Complete: True`, `latestVersion: v1.37.4-k3s1`. The window fired; no version pin needed. (History: stable `v1.37.4+k3s1` published 2026-12-16 18:11 UTC; missing HTTPS egress fixed in `d140508e`; window 02:00–03:00 Europe/Amsterdam, concurrency 1, `postCompleteDelay: 5m`.)
- Audit policy still differs across nodes (3 md5s); audit `secrets` RequestResponse + no `secrets-encryption` (deferred with backup review); no ResourceQuota/LimitRange; no image scanning; `juleshuls:latest` accepted by owner.

## Backup redesign (owner review later)

- Current: Velero and CNPG (barmanObjectStore) write to in-cluster Garage v2.6 (`garage-s3.garage.svc:3900`, 132.8 GiB, plaintext on local-path meta + NFS .192 data); nightly `garage-to-hetzner` CronJob (23:40 Europe/Amsterdam) uses **rclone crypt** to Hetzner. Velero exports Secrets (all namespaces except kube-system, kube-public, kube-node-lease, velero, garage, database) — offsite copy is rclone-crypt encrypted, in-cluster Garage is not.
- Wanted: encryption before Hetzner while still offering S3 for Velero + CNPG. Options to decide: Garage has no SSE-KMS → client-side encryption/gateway in front, or encrypted volumes (LUKS/encrypted PVC) for Garage so S3 API stays unchanged; CNPG/S3 client-side gap to solve.
- Also: etcd snapshots are local-only (no offsite copy, no restore drill); backup alerting missing; host Garage data removed 2026-12-21 (cluster Garage pod only); CNPG weekly backup schedule OK. Velero/ArgoCD **Degraded — partially resolved 2026-12-27**: the stale health reference to the TTL-deleted `velero-daily-20261217230001` is cleared (application-controller restart + manual status patch; inventory confirmed clean — 7 current Backups, all `Completed` since 2026-12-23, 0 errors). The app is still Degraded for a real reason: `velero-daily-20261221230057` (PartiallyFailed, migration-day window) is still tracked and ArgoCD marks it Degraded. **Owner: leave for now (2026-12-27).** To clear for real later: delete that Backup CR (side effect: Velero also removes its partial snapshots from Garage) or add a health customization ignoring `Backup` resources.
- Authentik env `AUTHENTIK_REDIS__HOST=authentik-redis-master` resolves to nothing (no such Service/Pod) yet Authentik healthy — latent config issue, verify whether unused/local redis.

## NetworkPolicy gaps (live)

- No egress `default-deny-egress` in: `emhass`, `home-assistant`, `lea-louke`, `longhorn-system` (intentionally skipped), `unifi` (owner said leave). Add scoped egress for emhass/HA/lea-louke later.
- No ingress `default-deny-ingress` in: `database` (has allow-list ingress policies by design), `emhass`, `lea-louke`, `longhorn-system` (skipped).
- kube-system/kube-dns ingress allowed from all on TCP/UDP 53 by design; apiserver→webhook source is CNI pod gateway 10.42.0.0/16 (documented in netpols).

## Host / firewall / SSH

- Host firewall proposal `docs/plans/2026-12-21-host-firewall-proposal.md` **not applied**: nodes have no `nft`/`iptables` binaries; needs packages installed + allowlist/admin-IP decisions + canary on k3s-home-2. Host listeners still include `ser2net` on `k3s-nuc:2001` and `rpcbind :111` on nodes.
- Read-only SSH key `/root/.ssh/id_ed25519_hermes_ro` (user `hermes`) deployed on NUC nodes with sudo allowlist; `jules` password rotation pending. The old `k3s-home` VM (also the previous GitOps SSH control-plane checkout) is retired; GitHub `main` remains authoritative and the checkout was archived.

## Orphaned PVCs (retained, unmounted)

- Five deliberately retained unmounted claims: `media/transmission-config-longhorn` (1Gi Longhorn, retired
  2026-12-22, owner asked to keep), the three old local-path rollback claims `media/plex-config`,
  `audiobookshelf/audiobookshelf-data-local`, `frigate/frigate-data` (all on `k3s-nuc`), and
  `radar/radar-old-local-backup` (2Gi Longhorn snapshot of the old radar SQLite timeline). Full table,
  origin, cleanup gates and re-derive commands: `docs/ORPHANED-PVCS.md`.
- **2026-12-23:** `media/profilarr-v2-config-local` (local-path on `k3s-home`) was archived to
  `/mnt/HDD_ZFS/nas_backup/profilarr-v2-config-local-20261223.tar.gz` (SHA-256
  `6aad365e…af7fa79b`) and its claim/PV were removed; `media/profilarr-v2-config-longhorn` is active.
  Both VMs are retired; CNPG instances and local-path PVs now live only on the NUCs.
- **NetworkPolicy fix 2026-12-23:** `kube-system/allow-from-nodes` now includes the node flannel `/32`
  source IPs (`10.42.0.0/32`–`10.42.5.0/32`) in addition to LAN node IPs, fixing metrics-server
  aggregation across API servers after the move off `k3s-home`.

## Repo / app loose ends

- **Headlamp removed 2026-12-21** (leftover Deployment/Service/SA `headlamp-admin`, ClusterRole `headlamp-role`, CRB `headlamp-admin`; was unused, Radar is used instead). Not recreated.
- Legacy host-installed UniFi controller and legacy 2-node host Garage removed 2026-12-21 (host garage unit/bin/config/data deleted; ports 3900-3903 gone; in-cluster Garage + CNPG unaffected).
- UniFi stays on UOS 5.1.42 / Network 10.4.57 (privileged nested podman, bundled Mongo+Postgres) while USG is in service (Network ≤10.6). Network 11 requires UOS 6, drops USG, uses bundled PG14; external DB only via unsupported community socket-proxy + trust auth. Leave for now.
- ArgoCD SSO via Authentik provider `argo-cd` done (`41b3d0d8`); local admin break-glass retained; argocd components single replica (HA not done). ArgoCD ingress default-deny done (`2275ad84` + 10.42/16 webhook/… fix commits).
- ghcr pull-secret PATs stale; `juleshuls` image needs fresh PAT re-seal.
- Traefik 2 replicas with preferred anti-affinity + PDB; coredns-ha 3 replicas anti-affinity + PDB; velero app Degraded — stale Dec 17 reference cleared 2026-12-27, remaining cause = Dec 21 PartiallyFailed backup, deferred (see Backup section).
- kured remains privileged by design (enters host mount ns); longhorn-system egress intentionally skipped; homepage intentionally public; UniFi egress intentionally skipped.
