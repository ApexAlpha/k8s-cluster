# Frigate config storage

Frigate now uses `frigate-data-longhorn`: a 2 GiB ReadWriteOnce claim on the
`longhorn` StorageClass, two healthy replicas (volume
`pvc-c8a21715-b741-4efd-8c0a-13c5a120101d`). It is mounted at `/config` and holds
only Frigate's SQLite state and config — recordings live on the separate
`frigate-media` NFS claim (`192.168.1.192:/mnt/HDD_ZFS/nas_backup/data/camera`).

The claim shrank from 10 Gi to 2 Gi: the source held 412 K total (frigate.db
184 K, backup.db 164 K, config.yml, plus an empty `model_cache/`).

## Verification

Frigate was stopped through GitOps (`replicas: 0`, commit ba26d5d) before
copying. A one-shot Job on `k3s-nuc` (sync-wave 999, `activeDeadlineSeconds:
300`) copied and verified 14 entries (13 files, 1 directory), 393,174 file bytes,
manifest SHA256 `c57d04aa7f81bfaca11211a59e1cf962941bbe08a3d8d6f84564793a3f80cb3c`,
including both `.db` files.

After cutover (commit 574e09f) the Pod started on `k3s-nuc` with the new claim
mounted at `/config`; the Application reports `Synced/Healthy` and the pod 1/1.

Frigate stays pinned to `k3s-nuc` (`nodeSelector` + `/dev/dri` hostPath for
QuickSync decoding). The Longhorn claim only means the config no longer depends
on that node's local disk: moving the workload to another node is a
`nodeSelector` change plus a node with a working `/dev/dri`.

## Retained rollback source

`frigate-data` (local-path, PV on `k3s-nuc`) remains Bound and declared in
`pvc.yaml` with `Prune=false,Delete=false`, unused by the Deployment. Deleting
it destroys the retained copy (`reclaimPolicy: Delete`) — owner approval needed.

## Known issue, unrelated to storage

At cutover the cameras behind `192.168.1.189:554` were unreachable ("no route to
host", also from the Hermes host), and `/api/events` returned an empty list.
Frigate runs, but has no streams until that host is back. Do not attribute this
to the storage migration.
