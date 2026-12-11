# k8s-cluster

GitOps-managed Kubernetes homelab cluster using ArgoCD.

**Deep reference:** [`docs/INFRASTRUCTURE.md`](docs/INFRASTRUCTURE.md) — topology, storage decision log,
failure-domain analysis, known debt, and the roadmap to "production". Read it before planning structural
changes; this file is only the orientation summary.

## Infrastructure

**Domain:** `*.k8s.hu.ls`

**Nodes (flat LAN, all control-plane + etcd + worker):**
- `k3s-home` — KVM VM on the Proxmox host (192.168.1.228), 16 GB
- `k3s-home-2` — KVM VM on the *same* Proxmox host (192.168.1.203), 16 GB
- `k3s-nuc` — bare-metal NUC (192.168.1.230), 16 GB, Intel QuickSync

⚠️ `k3s-home` and `k3s-home-2` share one physical host: losing the Proxmox box loses etcd quorum.
Planned fix: one node per physical host (desktop VM + 2 NUCs), see the roadmap.

## Architecture

- **GitOps:** ArgoCD, automated sync with `prune: true` + `selfHeal: true` on every app
- **Ingress:** Traefik, LoadBalancer `192.168.1.245`, `externalTrafficPolicy: Local`, 2 replicas
- **Storage:** **Longhorn** is the default StorageClass (2 replicas). `local-path` is now only used by
  `database/postgres-shared-{1,2,3}` (by design), monitoring's loki, and a handful of node-bound configs.
  Bulk data lives on NFS static PVs exported from `192.168.1.192` (`/mnt/HDD_ZFS/nas_backup/…`).
- **Database:** CloudNativePG `postgres-shared`, **3 instances** (one per node), `local-path` storage
- **Secrets:** SealedSecrets only (`kubeseal`); nothing secret in plain YAML
- **DNS:** Blocky — two pinned Deployments, `.254` on `k3s-home`, `.253` on `k3s-nuc`
- **Auth:** Authentik (OIDC + forwardAuth middleware via Traefik). Exceptions: ArgoCD, UniFi,
  Vaultwarden, Home Assistant, Plex, Collabora (WOPI/WS)

## Directory Structure

```
/bootstrap/       # ArgoCD bootstrap (argo-app.yaml, root-app.yaml)
/homelab/{app}/   # Application manifests (one dir per app)
/argocd-install/  # ArgoCD installation manifests
/docs/            # INFRASTRUCTURE.md (reference), plans/
```

## Sync Wave Order

5: Operators (CNPG) → 10: Databases → 14-18: Storage (Garage/Traefik) → 20+: Apps → 25: Backups → 26: Upgrades

## Key Applications

- **Media:** Immich, Mediastack (Plex/Sonarr/Radarr/Prowlarr/qBittorrent/Transmission/Bazarr/Profilarr-v2)
- **Home:** Home Assistant, Wyoming (piper/whisper), Frigate, EMHASS
- **Documents:** Paperless-NGX, Nextcloud, Collabora
- **Utilities:** Vaultwarden, IT-Tools, CyberChef, SearXNG, Stirling-PDF (retired), Shelfmark, Hister
- **Infrastructure:** Traefik, CoreDNS, Blocky, MetalLB, Longhorn, Velero, system-upgrade-controller
- **Monitoring:** kube-prometheus-stack, Loki, Promtail, Grafana — **slated for removal**

## MetalLB

Pool: `192.168.1.245-192.168.1.254`
- `.245` — Traefik
- `.253` — blocky-nuc (k3s-nuc)
- `.254` — blocky-home (k3s-home)

## Garage (S3)

- S3 API in-cluster: `http://garage-s3.garage.svc.cluster.local:3900`
- S3 API external: `https://s3.k8s.hu.ls`
- Admin UI: `https://garage.k8s.hu.ls`
- Barman backups bucket: `s3://postgres-backups/`
- Pinned to `k3s-nuc`; **metadata on local NVMe** (`/mnt/nvme/garage-meta`), **data on NFS**

## Backups

- **Barman:** 02:00 to Garage (`s3://postgres-backups/`), WAL archiving continuous
- **Velero:** 23:00 daily, kopia fs-backup, TTL 72h, BSL `default` → Garage; excludes
  `kube-system kube-public kube-node-lease velero garage database`
- **rclone:** 04:00, Garage → parents' NAS (`86.82.52.4:22022`, root@) via SFTP, CronJob in
  `cluster-backup`. NAS path `/i-data/71a461ba/nfs/NFS_NAS/backup_k3s_cluster_garage`
- **Hetzner:** rclone-crypt, 60 days + monthly keeps

## Known Issues

See [`docs/INFRASTRUCTURE.md` §6](docs/INFRASTRUCTURE.md) — kept there so it doesn't rot in two places.
Top three right now: `kube-prometheus-stack` cannot `helm template` (monitoring is being retired), one
failed Velero backup from 2026-12-04 keeps the app `Degraded`, and Traefik's pod anti-affinity is only
*preferred*.

Full security & capacity audit: [docs/SECURITY-REVIEW-2026-12-11.md](docs/SECURITY-REVIEW-2026-12-11.md) — P0s: unauthenticated Longhorn UI, un-escrowed sealed-secrets key, no default-deny or egress policies.

## Commands

```bash
# Apply ArgoCD bootstrap
kubectl apply -f bootstrap/

# App sync status
kubectl -n argocd get applications -o wide

# CNPG status / backup
kubectl cnpg status postgres-shared -n database
kubectl -n database get backups.postgresql.cnpg.io -o wide

# Longhorn volumes + replica health
kubectl -n longhorn-system get volumes.longhorn.io -o custom-columns='NAME:.metadata.name,REPS:.spec.numberOfReplicas,ROBUST:.status.robustness,STATE:.status.state'

# Trigger a manual garage→NAS sync test
kubectl create job -n cluster-backup --from=cronjob/garage-to-nas test-backup
kubectl logs -n cluster-backup -l job-name=test-backup -f
```

## Notes

- Renovate handles dependency updates (weekends, automerge for homelab apps)
- Docker images pinned by digest for reproducibility
- `kubeseal` needs the control-plane kubeconfig: `kubeseal --kubeconfig /etc/rancher/k3s/k3s.yaml --format yaml`
- ArgoCD OCI Helm charts from ghcr.io need a `kubectl create secret` with
  `argocd.argoproj.io/secret-type=repository` — credential templates don't work reliably
- k3s upgrades: `system-upgrade-controller` plans, nightly window (kured removed)
- Migrating a volume to Longhorn: `k8s-mcp` skill → `references/longhorn-pvc-migration.md`
