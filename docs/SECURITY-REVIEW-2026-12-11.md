# Security & capacity review — 2026-12-11

Cluster-wide inspection of resource usage, allocation, and security posture. Read-only audit; no changes
made by this review. Companion to [`INFRASTRUCTURE.md`](INFRASTRUCTURE.md).

**Verdict:** the cluster is functional and its storage/backup *mechanics* work, but it is **not** at a
"production" security baseline. Three findings are genuinely urgent (P0), the rest is a tractable
backlog. Severity here means "what a compromised or curious LAN device could achieve", not
compliance theatre.

---

## Part 1 — Resource usage and allocation

### 1.1 Capacity vs requests vs reality

| Node | CPU cap | CPU req | CPU lim | CPU now | Mem cap | Mem req | Mem lim | Mem now |
|---|---|---|---|---|---|---|---|---|
| `k3s-home` | 6 | 3435m (57%) | 21400m (356%) | 392m (6%) | 16.2 Gi | 7372Mi (45%) | 26.2 Gi (165%) | 10.0 Gi (63%) |
| `k3s-home-2` | 4 | 2330m (58%) | 17200m (430%) | 218m (5%) | 14.5 Gi | 6670Mi (44%) | 21.9 Gi (150%) | 8.7 Gi (60%) |
| `k3s-nuc` | 8 | 6100m (76%) | 47600m (595%) | 821m (10%) | 15.2 Gi | 11180Mi (71%) | 45.6 Gi (298%) | 9.0 Gi (58%) |

No node has MemoryPressure/DiskPressure, and there are **zero OOMKilled events**. But the shape is wrong
in two ways:

1. **Requests are inflated by a few big reservations**, so the scheduler believes the NUC is 76% full
   while it actually runs at 10% CPU / 58% memory. That is why pods go `Pending` for no visible reason.
2. **Limits are 3–6× the hardware.** CPU limits at 356–595% and memory limits at 150–298% mean every pod
   can burst into the node's memory until the kernel OOM killer picks a victim. Nothing prevents a
   runaway container from taking down etcd or HA.

### 1.2 Quality-of-service distribution

- 135 running pods: **0 Guaranteed**, 93 Burstable, **42 BestEffort** (no requests at all).
- BestEffort pods are concentrated in `longhorn-system` (27 of 30 pods without requests here) and
  `monitoring` (13). 30 pods have no limits whatsoever.
- `longhorn-system` running BestEffort is the upstream default but it is also the component whose
  eviction costs you volumes — it is worth giving Longhorn's managers real requests.
- No `ResourceQuota` and no `LimitRange` exists in **any** namespace, so a new app can request the whole
  node and nothing complains.

### 1.3 Storage

- Longhorn: **24 volumes, all at 2 replicas**, all `healthy`. Disk usage 33% (`k3s-home`),
  14% (`k3s-home-2`), 39% (`k3s-nuc`) — roughly 3.1 TiB free of ~4.4 TiB.
- `local-path`: 11 PVCs (postgres ×3, loki, radar, wyoming ×2, profilarr, and 3 unmounted rollback
  claims). Only 3 unmounted PVCs remain — the old orphan backlog is gone.
- **Longhorn has no backup target configured** (`backup-target` setting empty). Snapshots exist only on
  the nodes; there is no `Backup`/`BackupTarget` off-cluster. Volume-level protection today is
  Velero's kopia only.
- `monitoring/loki-0` still holds ~95 GB inside a 20 Gi `local-path` claim. local-path does not enforce
  quota, so this "works" — it is a 75 GB lie in every capacity calculation and it will not survive a
  migration. Removing the monitoring stack fixes it.
- No `VolumeSnapshotClass` / Longhorn `RecurringJob` for volume snapshots.

### 1.4 Allocation hygiene

| Issue | Evidence | Impact |
|---|---|---|
| No PDBs except CNPG | `kubectl get pdb -A` → only `postgres-shared` | a `drain` can take Traefik to 1 replica, HA to 0 |
| No HPA/VPA anywhere | — | fine at this scale, but nothing reacts to load |
| Overcommit at limits 3–6× | §1.1 | noisy-neighbour OOM risk |
| 201 containers, **149 without `runAsNonRoot: true`** | pods JSON | root inside container + a mount mistake = node compromise |
| `k3s-nuc` has `eviction-soft` thresholds, the other two don't | `/etc/rancher/k3s/config.yaml` | inconsistent eviction behaviour under pressure |
| Longhorn `guaranteed-instance-manager-cpu: 12` | setting | conservative; fine |

### 1.5 Recommendations (capacity)

1. Set `requests` on every workload; target **≤ 60% CPU and ≤ 70% memory requests** per node so there is
   room for a node to fail and its pods to move.
2. Drop CPU limits (or set them ≥ 4× requests) and set **memory limits ≈ 1.5–2× requests**. CPU limits in
   particular cause throttling in a homelab with no noisy neighbours worth policing.
3. Give `longhorn-system` (manager, instance-managers, CSI) real requests — they are the pods you least
   want evicted.
4. Add a `LimitRange` with sane defaults per namespace so new apps can't land BestEffort by accident.
5. Add a non-zero `ResourceQuota` per user-facing namespace (`media`, `immich`, `monitoring`) to cap blast
   radius.
6. After monitoring is removed (~3.4 GB RAM / ~3.5 cores of requests), re-run this table before sizing the
   new desktop VM at 12 GB.

---

## Part 2 — Security

### 2.1 P0 — fix before anything else

**P0-1 · Longhorn UI is on the internet-facing ingress with no authentication.** ✅ **FIXED 2026-12-11** (`ca939fd`)
`https://longhorn.k8s.hu.ls` returned **HTTP 200** without credentials. Cause: the Helm-chart ingress in
`homelab/longhorn/application.yaml` had a typo in the middleware annotation —
`traefik.ingress.kubernetes.io.router.middlewares` (dot) instead of
`traefik.ingress.kubernetes.io/router.middlewares` (slash). Traefik silently ignores unknown annotations, so
the app *looked* protected in Git and in review. Fixed in `ca939fd`; the live Ingress now carries the valid
key and `https://longhorn.k8s.hu.ls/` answers `302` to `auth.k8s.hu.ls`. **Still to do (P2):** a lint check
so a typo'd annotation can never silently pass again — assert the expected HTTP status in a smoke test.

**P0-2 · Sealed-secrets master key: the one export on disk is stale and partial.**
Sealed Secrets has **no passphrase** — sealing is RSA; `kubeseal` encrypts with the active public key and the
controller decrypts with the private key held in `kube-system` as `sealedsecrets.bitnami.com/sealed-secrets-key`
Secrets (10 present, rotated monthly; active since 2026-12-02). A password or password-manager entry only
helps if it contains that PEM.

Audit finding: `/home/jules/sealed_secret.yaml` on `k3s-home` **is** a real private-key export — but it holds
exactly **one** key, `sealed-secrets-keyxtwnb` created **2026-04-06**, which is *not* the active key. Anything
sealed since the first rotation (i.e. almost every manifest in the repo today) cannot be decrypted with it.
The file is also `-rw-rw-r--` in a home directory, so any local user can read cluster-wide secret material.
`/root/backup-secret-sealed.yaml` is a *sealed* object, i.e. useless for recovery by definition, and
`/home/jules/secrets-backup.yaml` is an empty list.

**Fix:** export **all** key Secrets once, verify by re-sealing and unsealing a throwaway secret with each,
then store an encrypted copy in the password manager and one offline (USB) — and `chmod 600` or delete the
home-directory copy. Record the procedure in `INFRASTRUCTURE.md`. Do not put keys in Git, and do not put them
in the same S3 bucket as the backups.

**P0-3 · Zero egress policy and 15 namespaces with no policy at all.**
Every NetworkPolicy in the cluster is **ingress-only** (`policyTypes: [Ingress]`), except two token egress
rules in `emhass`/`lea-louke`. Consequence: any compromised pod — including the many that run as root —
can reach the API server, the Postgres port, Garage, etcd, the LAN, and the internet. `argocd`,
`kube-system`, `velero`, `cnpg-system`, `cert-manager`, `blocky`, `collabora`, `cluster-backup`, `default`,
`juleshuls`, `nc-maintenance`, `metallb-system`, `system-upgrade` have **no NetworkPolicy objects at all**.
**Fix:** add a cluster-wide default-deny (`ingress` + `egress`) in a new `netpols/00-default-deny.yaml` per
namespace, then allow: DNS (53 → kube-dns), same-namespace, Traefik ingress on the app port, egress to
`database` for DB clients, and internet on 443 only where an app needs it. Start with `argocd`,
`kube-system` and the app namespaces — that's where the blast radius is.

### 2.2 P1 — fix before calling it "production"

**P1-1 · No host firewall.** `nft list ruleset` and `iptables -S` are empty on all three nodes. Listening
on the LAN: etcd `2379`/`2380` (TLS + client-cert required, but reachable), kubelet `10250`, kube-apiserver
`6443`, `rpcbind` on `111` (all nodes), `ser2net` on `:2001` (NUC — serial console exposed with no auth),
Garage `3900/3902/3903` on the node IPs, node-exporter `9100` on every node. **Fix:** a host firewall
(`ufw`-style allowlist: 22 from the admin subnet, 6443/2379/2380/10250 from the three node IPs only, 80/443
+ 53 + the MetalLB pool where needed), and bind `ser2net` to localhost or firewall it. Also note the
`rx 9070 XT` desktop will host the NFS export — same reasoning applies there.

**P1-2 · SSH accepts passwords on the control-plane VM.** `k3s-home` still has
`PasswordAuthentication yes` (the other two are key-only). That is also how this session logs in, so the
password is in shell history and in a Hermes note. **Fix:** key-only auth everywhere, a dedicated
non-sudo-optional user or sudo NOPASSWD scope, and rotate the password used by automation.

**P1-3 · Pod Security Admission is mostly off.** 11 namespaces have **no PSA labels at all**
(`longhorn-system`, `collabora`, `headlamp`, `radar`, `hister`, `shelfmark`, `lea-louke`, `emhass`,
`cluster-backup`, `nc-maintenance`); 10 more `enforce: privileged`. Only `bentopdf` and `juleshuls` enforce
`restricted`. **Fix:** label everything `audit: restricted`, `warn: restricted` (safe, no breakage), then
raise `enforce` per namespace as workloads get `runAsNonRoot`, `seccompProfile: RuntimeDefault`,
`allowPrivilegeEscalation: false`, `capabilities.drop: [ALL]`. `k3s-system`, `longhorn-system`,
`metallb-system` legitimately need privileged — label them explicitly so the exception is visible.

**P1-4 · Seccomp is unset on 128 pods.** `seccompProfile` missing means the runtime default is not applied.
**Fix:** add `securityContext.seccompProfile.type: RuntimeDefault` at pod level — one line per app, huge
reduction in kernel attack surface.

**P1-5 · 149 of 201 containers do not declare `runAsNonRoot`.** Most media containers legitimately need
root to chown their volume (the `fix-run-permissions` init container pattern), but that should be scoped to
init containers. **Fix:** `runAsNonRoot: true` + a numeric `runAsUser` for the main container; keep the
chown init container as root with `capabilities: {drop: [ALL], add: [CHOWN]}` and
`allowPrivilegeEscalation: false`.

**P1-6 · Over-broad RBAC.**
- `hermes-agent` ServiceAccount is bound to **cluster-admin** and is reachable from an in-cluster pod that
  serves a web UI. That is a deliberate convenience but it is the single largest single-hop compromise path
  in the cluster.
- `helm-gateway-api-crd` ServiceAccount still has cluster-admin — a leftover from a Helm install, no owner.
- `radar`'s ClusterRole can **`get` secrets cluster-wide**; Radar is exposed through Authentik, so any
  authenticated user can read every secret in the cluster through it.
- `headlamp` (ClusterRole with `pods/exec`) is exposed at `admin.k8s.hu.ls` behind SSO — exec into any pod
  = cluster compromise, for every user who can log into Authentik.
- 47 pods run on the `default` ServiceAccount with a mounted token (16 in `media`).
- 2 legacy `kubernetes.io/service-account-token` secrets remain.

**Fix:** delete the dead `helm-*` binding; scope `radar` to the namespaces it actually shows; either drop
`pods/exec` from `headlamp` or make it admin-group-only; add `automountServiceAccountToken: false` to
every pod that doesn't talk to the API (that is nearly all of them); remove the legacy token secrets.

**P1-7 · Secrets hygiene.**
- **No encryption at rest**: k3s runs without `--secrets-encryption`, so every Secret sits in etcd as
  base64. Combined with unencrypted etcd snapshots on disk (`/var/lib/rancher/k3s/server/db/snapshots`,
  five files, ~135 MB each, root-only but unencrypted) this is the weakest link in a disk-theft scenario.
- The audit policy logs **`secrets` at `RequestResponse`** — the audit log therefore contains secret
  *bodies*, and promtail ships `/var/log/k3s/audit.log` to Loki. Once monitoring is gone that stops, but the
  history in Loki already contains it.
- 12 namespaces pass secrets via `env:` (12 in `media` alone) — visible in `kubectl describe pod`, in crash
  output and in `/proc`.
- 23 `dockerconfigjson` pull secrets, one per namespace, holding ghcr PATs that are ~80 days stale.

**Fix:** add `secrets-encryption: true` to the server config (rolling restart, one node at a time);
change the audit rule to `level: Metadata` for secrets; mount credentials as files where the app supports
it; consolidate pull secrets to a single namespace-scoped copy per namespace is unavoidable, but rotate
them and record the rotation.

**P1-8 · Exposure surface is larger than the "Authentik for everything" policy.**
37 Ingress objects; **18 have no Authentik middleware**. Legitimate exceptions (own login):
`home-assistant`, `vaultwarden`, `plex`, `immich`, `nextcloud`/`collabora`, `authentik` itself,
`garage-s3` (S3 signature auth). **Not** legitimate:

| Host | Status | Problem |
|---|---|---|
| `longhorn.k8s.hu.ls` | 200 | see P0-1 |
| `argo.k8s.hu.ls` | 200 | admin UI, no SSO, admin password = cluster-admin |
| `home.k8s.hu.ls` | 200 | Homepage dashboard, **no authentication at all** |
| `admin.k8s.hu.ls` | 302 → Authentik | OK, but grants `pods/exec` to any Authentik user |
| `radarr.k8s.hu.ls/api`, `sonarr.k8s.hu.ls/api` | — | dedicated `*-api` Ingress with **no middleware**, so the API path bypasses Authentik (app API key still required) |
| `abs.k8s.hu.ls` | 200 | Audiobookshelf: own login only; policy says SSO |
| `unifi.k8s.hu.ls` | 200 | UniFi controller: own login only, controls DHCP/DNS |

**Fix:** put ArgoCD behind Authentik OIDC (it's the highest-value target after Longhorn), protect Homepage
or stop exposing it, decide per-app whether own-login is acceptable and write that decision down, and
restrict the `*/api` bypass to the LAN/VPN or add a source-range middleware rather than leaving it open.

**P1-9 · Traefik misconfigurations.**
- `podAntiAffinity` is only **preferred** — both replicas can land on one node after a reschedule.
- No PDB — a `drain` takes ingress to a single replica.
- `--providers.kubernetescrd.allowCrossNamespace=true` — any namespace that can create an IngressRoute can
  publish *another* namespace's Service (e.g. `database`) through the shared ingress.
- `--api.dashboard=true` with the dashboard on `:8080` in the pod; not routed, but reachable in-cluster.
- `externalTrafficPolicy: Local` on the LB — correct for real client IPs, but it means a node without a
  Traefik pod can't serve, which interacts with the anti-affinity problem.

**Fix:** required anti-affinity on hostname, PDB `minAvailable: 2`, then 3 replicas (one per physical host);
consider turning `allowCrossNamespace` off once you confirm no app relies on it.

**P1-10 · ArgoCD is a single point and a fat target.** One replica of `argocd-server`, `repo-server`,
`redis`; no NetworkPolicy in the namespace; repo-server carries `*` on `*`. Any pod in the cluster can
reach it. **Fix:** netpol (ingress from Traefik only, egress to GitHub/ghcr + DNS), Authentik OIDC,
`replicas: 2` for server, and a documented break-glass admin.

### 2.3 P2 — worth doing, not urgent

- **k3s is running a release candidate** (`v1.37.3-rc1+k3s1`) on all three nodes. Move to a stable patch
  release on the system-upgrade-controller plan.
- **Audit policies differ between nodes** (952 bytes on `k3s-home`, ~620 on the others) — same cluster should
  have the same policy; keep it in Git and copy it in.
- **No `protect-kernel-defaults`** on the kubelet; `k3s-nuc` is a kernel behind (6.8.0-151 vs 6.8.0-155) and
  needs a reboot to apply.
- **No admission policy engine** (no Kyverno/Gatekeeper): nothing enforces "no `:latest`", "no privileged",
  "requests required". One image (`ghcr.io/apexalpha/juleshuls-website:latest`) is still floating.
- **No image scanning** in the pipeline (no Trivy in CI, no registry scanning).
- **`nc-maintenance/maintenance-catchall` is HTTP-only** (`tls: false`) — the only unencrypted route.
- **Node-exporter `9100` and Garage `3900/3902/3903` are on the node IPs**, not just in-cluster.
- **Info disclosure via `healthCheckNodePort`** (from `externalTrafficPolicy: Local`): ports 30112, 31030,
  31438, 31531, 31801, 32139, 32196 answer with `{"service":{namespace,name},"localEndpoints":N}` on every
  node. Harmless, but it is unauthenticated metadata on the LAN — the host firewall in P1-1 closes it.
- **Postgres**: `ssl=on` and cert auth for replication/pooler (good), but `host all all all
  scram-sha-256` lets any pod attempt passwords. Tighten to the app namespaces once default-deny egress is
  in. No `pgaudit`.
- **`default` namespace** has 3 secrets and a PVC but no workloads — sweep it.
- **`kube-system` holds a `helm.sh/release.v1` secret** (chart values, possibly credentials) — treat as a
  secret source when escrowing.

---

## Part 3 — Backup (knowingly incomplete; included as asked)

### 3.1 Current state, measured

| Layer | Implementation | Gap |
|---|---|---|
| Kubernetes objects + volumes | Velero `velero-daily` 23:00, kopia fs-backup, 3147 items, `Completed` + **1 warning** each | single BSL, TTL **168h**, target is Garage → whose data is on the NFS export of the box being rebuilt |
| PostgreSQL | CNPG Barman → `s3://postgres-backups/`, **weekly** base, WAL gzip continuous, retention **7d**, no encryption | 7 days of history; no PITR drill ever performed |
| etcd | k3s local snapshots every 12h, 5 kept, ~135 MB, unencrypted, on the same node disk | not off-cluster, not encrypted, not verified |
| Off-site | rclone Garage → parents' NAS 04:00; Hetzner rclone-crypt 60d + monthly | both copy the *Garage* copy; a Garage corruption propagates to both |
| Longhorn | no backup target configured | volume snapshots are node-local only |

Failure to reason about: the whole chain terminates in one place — Garage — and Garage's data is on the
same host whose NFS export everything depends on. A single event (desktop SSD dies, or a bad
`rm -rf`/ransomware) can take the primary **and** both replicas of the backup.

### 3.2 Target design with an external S3 provider

Assume an external S3 endpoint (Hetzner Object Storage, Backblaze B2, Cloudflare R2, Wasabi, iDrive e2) with
**versioning + object lock** available. Separate buckets, separate least-privilege credentials, one
credential per producer — never reuse the Garage keys.

```
external S3 (offsite, versioned, object-lock on the immutable bucket)
├── k8s-velero/          ← Velero kopia repo + manifests        (retention 90d, object lock 30d)
├── k8s-cnpg/            ← CNPG base + WAL, SSE, retention 30d
├── k8s-etcd/            ← k3s --etcd-s3 snapshots, every 6h
└── k8s-immutable/       ← weekly full copy, object lock COMPLIANCE 90d
```

1. **Velero → external S3.** New BSL with its own credentials; keep Garage as BSL #2 for fast local
   restores (Velero supports multiple BSLs; schedule the same backup to both, or use `--storage-location`
   per schedule). Raise TTL to 30 days for the daily and add a weekly with 90 days.
2. **CNPG → external S3.** `barmanObjectStore` destination pointing at `k8s-cnpg/`, `retentionPolicy: 30d`,
   `wal.compression: gzip`, and **`encryption: aes256` with a secret** (store that secret in the sealed-
   secrets escrow, not only in the cluster). Add a weekly `ScheduledBackup` plus 6-hourly WAL.
3. **etcd off-cluster.** k3s supports native S3 snapshot upload:
   `--etcd-s3 --etcd-s3-endpoint … --etcd-s3-bucket k8s-etcd --etcd-s3-skip-ssl-verify=false` with
   `${ETCD_S3_ACCESS_KEY}` from a root-only env file. 6-hourly, retain 30. This is the one backup that
   recovers a *broken control plane* — Velero cannot.
4. **Sealed-secrets keys** → password manager + offline USB (P0-2). Not S3, not Git.
5. **Delete the duplicate path.** Pick one: either Garage→parents' NAS or Garage→Hetzner. Two copies of the
   same object store is not 3-2-1, it is 1-1-1 with extra steps. Keep the off-site copy *from the cluster*,
   not from Garage.
6. **Verify, don't trust.** A backup that has never been restored is a rumour:
   - Monthly: `velero restore create --from-backup <latest> --namespace-mappings media:scratch` on one
     non-critical app; confirm the volume content.
   - Quarterly: CNPG PITR into a throwaway cluster at `-P1h`, `SELECT count(*)` on a known table.
   - Quarterly: etcd restore into a scratch VM, `kubectl get nodes` answers.
   - Every run: a `CronJob` that fails loudly (ntfy/healthchecks.io dead-man switch) if the newest Velero
     backup is > 26h old, if `status.warnings > 0` twice in a row, or if WAL archiving has been failing for
     > 30 min. This replaces "someone looks at Grafana", especially once monitoring is removed.
7. **RPO/RTO to write down:** objects ≤ 24h, Postgres ≤ 5 min (WAL), etcd ≤ 6h, media/immich photos ≤ 24h
   via kopia. RTO: single app ≈ 30 min (restore ns), whole cluster ≈ 2–3 h (new node + etcd restore +
   ArgoCD sync + Velero volume restore), assuming the external S3 is reachable.
8. **Cost sanity check:** Postgres ≈ 6 GB compressed base + WAL, Velero fs-backup of app configs/immich
   ≈ tens of GB. At ~€5/TB/month that is **single-digit euro per month** — the cheapest reliability you will
   buy in this project.

### 3.3 Backup-specific security notes

- The Velero BSL secret and the CNPG backup secret currently live only in the cluster; if the cluster dies
  you cannot read the backups you still have permission to read. Escrow both (encrypted) with the sealed-
  secrets keys.
- Object lock (compliance mode) on the weekly bucket is what defeats ransomware/deletion — without it,
  "offsite" only protects against disk failure, not against a compromised cluster with backup credentials.
- Backups contain **all secrets**, including the ones you are trying to escrow. Encryption at rest at the
  provider (SSE) is the minimum; client-side encryption (rclone-crypt or Velero's kopia with a passphrase
  held outside the cluster) is better.

---

## Part 4 — Remediation backlog

Status as of **2026-12-11 (end of day)**. Commits are on `main` of this repo.

### Done

| Item | Evidence |
|---|---|
| **P0-1** Longhorn UI served unauthenticated | `ca939fd` — annotation key corrected to `traefik.ingress.kubernetes.io/router.middlewares`; verified externally: `302 → auth.k8s.hu.ls` |
| **P0-2** Sealed-secrets not recoverable | Rotation disabled (`keyrenewperiod: "0"`, `9ab2fdf`). Every SealedSecret — 41 repo manifests plus 3 that existed only live — re-sealed onto `sealed-secrets-key4bjlx` (`fd94f0e`, `e5cf25a`, `459833a`). Live sweep: **64/64 unseal with that single key**; cluster-wide Secret-data fingerprint unchanged, so nothing restarted. Key exported (cert + private key) and stored in the password manager. |
| SealedSecrets stored as JSON inside `.yaml` files | 2 manifests normalised to YAML (`459833a`) |
| `nextcloud-oidc` existed only in the cluster | manifest added to Git + kustomization (`459833a`); now Argo-managed |
| **P0-3** NetworkPolicy design | `docs/plans/2026-12-11-netpol-default-deny-proposal.md` — written, **not applied** |
| ArgoCD change lag explained | no webhook + `timeout.reconciliation` unset (180 s) means `Sync` before the poll re-applies the *old* revision; a hard refresh is what moves `.status.sync.revision` |

### Open

| # | Item | Sev | Effort | Gate |
|---|---|---|---|---|
| 1 | Apply the default-deny NetworkPolicies — **deferred by owner**, to be done step by step (one namespace per change, reviewed before each wave) | P0 | 1 day | owner's pace |
| 2 | Delete the 8 retired sealing keys (`xtwnb 9mjsk wvbjl xcd54 g8trz d4hrl 9fhnb 6s8s5`) | P0 | 5 min | ~2-week grace period on `4bjlx` |
| 3 | Host firewall on all 3 nodes; remove/bind `ser2net`; close `rpcbind` | P1 | 2 h | before production |
| 4 | Key-only SSH; rotate the automation password | P1 | 30 min | before production |
| 5 | ArgoCD behind Authentik OIDC + 2 replicas + NetworkPolicy | P1 | 2 h | before production |
| 6 | Remove the dead `helm-*` cluster-admin binding; scope `radar`'s secret access; gate `headlamp` `pods/exec` | P1 | 1 h | before production |
| 7 | `automountServiceAccountToken: false` on app pods (47 pods on the default SA today) | P1 | 1 h | before production |
| 8 | `seccompProfile: RuntimeDefault` + `runAsNonRoot` sweep (149 of 201 containers) | P1 | 4–6 h | before production |
| 9 | PSA labels `audit/warn: restricted` across the 11 unlabelled namespaces | P1 | 2 h | before production |
| 10 | Default-deny **egress** cluster-wide + explicit allows | P1 | 1 day | after item 1 |
| 11 | `secrets-encryption: true`; audit rule → `Metadata` for secrets | P1 | 1 h + restarts | before production |
| 12 | Traefik required anti-affinity + PDB + 3 replicas | P1 | 30 min | when the 3rd physical host lands |
| 13 | External S3 as BSL for Velero + CNPG + etcd; retention + object lock | P1 | 4–6 h | before production |
| 14 | Restore drills (Velero volume, CNPG PITR, etcd) + backup dead-man switch | P1 | 1 day | before production |
| 15 | Write the secrets/DR runbook into `INFRASTRUCTURE.md` §4 (key restore steps, escrow location, fingerprint) | P1 | 30 min | now |
| 16 | `argocd-cm`: set `timeout.reconciliation: 60s` to close the 3-minute blind window | P2 | 10 min | now |
| 17 | Requests/limits rebalance; `LimitRange` + `ResourceQuota` per namespace | P2 | 4 h | before production |
| 18 | Longhorn backup target — or an explicit recorded decision not to have one | P2 | 1 h | — |
| 19 | Ingress smoke test that asserts HTTP status per host, so a typo'd middleware annotation cannot pass review again | P2 | 1 h | after item 1 |
| 20 | Stable k3s release instead of `-rc1`; align the three audit policies; kernel on `k3s-nuc` | P2 | 2 h | maintenance window |
| 21 | Admission policy (Kyverno) for `:latest`, missing requests, privileged pods | P2 | 1 day | after cleanup |
| 22 | Image scanning (Trivy) for images built here | P2 | 4 h | after cleanup |
| 23 | Investigate the `ghcr-secret-propagation` ApplicationSet `ErrorOccurred` condition (message reads "all applications generated successfully") | P2 | 30 min | — |
| 24 | Remove the monitoring stack (prerequisite for the request rebalance and for a 12 GB desktop VM) | P2 | 2 h | after the desktop conversion |

**If only one weekend exists:** 3, 5, 13, 14 — the "someone on the LAN can own this" and "everything is
gone and the backups cannot be read" paths. Item 1 (netpol) is deliberately deferred and sequenced later;
until it lands, item 3 (host firewall) is the compensating control for the same exposure — a pod that can
reach the LAN or the internet is the risk, and the firewall removes the LAN and internet half of it even
though pod-to-pod stays open. Everything else is hardening, not survival.

---

## Appendix — how this was measured

`kubectl describe node` (allocated resources), `kubectl top`, pod JSON parsing for QoS/requests/limits/
securityContext/volume types, `kubectl get pvc/pv/netpol/ingress/ingressroute/sa/clusterrolebinding/secret`
JSON parsing, `openssl x509` on every `kubernetes.io/tls` secret, live HTTPS probes against
`192.168.1.245` with `--resolve` per host, `ss -tlnp` + `nft list ruleset` + `iptables-save` on each node
over SSH, `cat /etc/rancher/k3s/{config.yaml,audit-policy.yaml}` on all three servers, and
`sshd -T` on all three. Nothing was modified.
