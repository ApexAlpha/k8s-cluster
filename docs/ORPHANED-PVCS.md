# Orphaned PVCs (retained, unmounted)

Last verified: 2026-12-22 (live check against the cluster and the pushed `main` tree).

Definition: a **Bound PersistentVolumeClaim with no running workload mounting it**, deliberately
kept as a rollback source after a storage migration or app retirement. Every entry below is still
declared in Git and carries `argocd.argoproj.io/sync-options: Prune=false,Delete=false` in its live
metadata, so removing its manifest does **not** delete the claim (see `INFRASTRUCTURE.md` §8,
"Pruning orphans"). Deleting one is a separate, explicitly approved cleanup step.

| Namespace | Claim | Size / class | PV location | Declared in | Why retained | Cleanup gate |
|---|---|---|---|---|---|---|
| `media` | `transmission-config-longhorn` | 1Gi Longhorn (2 replicas) | replicated (Longhorn) | `homelab/mediastack/longhorn-claims.yaml` | Transmission retired 2026-12-22 (commit `8d11586`); config kept in case qBittorrent lacks settings or a rollback is wanted | Owner said keep 2026-12-22; delete after the qBittorrent cutover is confirmed, or when the 1Gi replica space is needed |
| `media` | `plex-config` | 10Gi local-path | `k3s-nuc` (`/var/lib/rancher/k3s/storage/...`) | `homelab/mediastack/plex.yaml` | Pre-Longhorn Plex config; replaced by `plex-config-longhorn` (`MIGRATION-plex-storage.md`) | Old-claim rollback no longer needed once `plex-config-longhorn` is proven + backed up |
| `audiobookshelf` | `audiobookshelf-data-local` | 10Gi local-path | `k3s-nuc` | `homelab/audiobookshelf/pvc.yaml` | Pre-Longhorn Audiobookshelf data; replaced by the Longhorn claim (`MIGRATION-abs-storage.md`) | Same: confirm new volume healthy/restorable, then delete |
| `frigate` | `frigate-data` | 10Gi local-path | `k3s-nuc` | `homelab/frigate/pvc.yaml` | Pre-Longhorn Frigate SQLite/config; replaced by `frigate-data-longhorn` (`MIGRATION-frigate-storage.md`) | Same |
| `media` | `profilarr-v2-config-local` | 1Gi local-path | `k3s-home` | `homelab/mediastack/profilarr-v2.yaml` | Pre-Longhorn Profilarr config; migrated 2026-12-22 to `profilarr-v2-config-longhorn` (copy verified: 2178 entries, 474,330,226 bytes, manifest_sha256 `21091ebe3a0de3e61ae5d782480f120716a48a6e27fd80ae8087281d648c724f`) | Old-claim rollback no longer needed once the Longhorn volume is validated + backed up |
| `radar` | `radar-old-local-backup` | 2Gi Longhorn | replicated (Longhorn) | `homelab/radar/pvc-backup-longhorn.yaml` | Verified backup of the old radar SQLite timeline made before replacing the chart-managed PVC `radar` (1 file, 752,197,632 bytes, manifest_sha256 `c059f2400f4859881dcac69eb04677f204ecbdec0d7ec33cbb1a5fd8c4d5eccb`); the original local-path `radar` claim was deleted during migration, so this Longhorn copy is the rollback source | Delete after radar runs on the new Longhorn volume and is validated (owner approval) |

Notes:

- The three local-path claims are node-bound to `k3s-nuc` and use `reclaimPolicy: Delete`. They are
  not part of any running pod; losing that node loses the data, and deleting the claim deletes the PV.
- **Not orphans:** `wyoming/piper-data` and `wyoming/whisper-data` are unmounted only because their
  Deployments are intentionally `replicas: 0`; the claims stay mounted by the workload when it is
  re-enabled.
- All six are unrelated to backup coverage; a retained claim is not a backup.

## Re-derive live

```bash
kubectl get pvc -A -o json | jq -r '
  .items[] | [.metadata.namespace, .metadata.name, .status.phase,
              .spec.storageClassName, .spec.resources.requests.storage,
              (.metadata.annotations["argocd.argoproj.io/sync-options"] // "-")] | @tsv'
# and compare claim names against volumes in pod specs:
kubectl get pods -A -o json | jq -r '.items[].spec.volumes[]? | .persistentVolumeClaim.claimName // empty' | sort -u
```

## Cleanup (requires explicit approval)

1. Confirm the claim is still unmounted and, for local-path claims, that the migration document's
   rollback window has passed.
2. Delete the live PVC directly (`kubectl -n <ns> delete pvc <name>`); `Prune=false,Delete=false`
   means a Git-only removal will leave it behind, and its `Delete` reclaim policy then removes the PV.
3. Remove the manifest entry from Git (`homelab/mediastack/longhorn-claims.yaml`, `plex.yaml`,
   `homelab/audiobookshelf/pvc.yaml`, or `homelab/frigate/pvc.yaml`), commit through the
   authoritative control-plane checkout, push, and confirm Argo stays `Synced`.
