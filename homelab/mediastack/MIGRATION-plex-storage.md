# Plex config storage

Plex now uses `plex-config-longhorn`: a 20 GiB ReadWriteOnce claim on the
`longhorn` StorageClass. Two healthy replicas on `k3s-nuc` and `k3s-home-2`
(volume `pvc-42a41f93-2b9e-417d-bc10-2288bee2139e`). The Deployment still pins to
`k3s-nuc` for QuickSync hardware transcoding; Longhorn only removes the volume's
dependence on that node's disk.

## Verification

Plex was stopped through GitOps (`replicas: 0`, commit 70b3b11) before copying.
A one-shot Job on `k3s-nuc` (sync-wave 999, `activeDeadlineSeconds: 1800`)
mounted the source PVC read-only and copied the tree to Longhorn. It verified
SHA256 content, UID/GID, modes, mtimes, symlink targets and source stability:
45,597 entries (30,379 files, 15,211 directories, 7 symlinks), 5,631,873,037
file bytes, matching manifest SHA256
`a4afb035c0694209f08df3f999d19354c7d01e8a06c1edb158603d196e1a6b6c`.

The source snapshot taken before the app was stopped showed 30,384 files /
5,839,433,022 bytes; Plex removes transient cache/log files on clean shutdown,
which explains the difference. `Library/Application Support/Plex Media Server/
Preferences.xml` survived the copy, so the server identity was preserved —
startup logged "Server already claimed" and `GET /identity` returned 200.

Cutover (commit 7e31613) changed only the volume's `claimName` and `replicas`.
The app came back on `k3s-nuc` with `/config` at 5.4 G and no SQLite errors.
The first start after cutover took under 45 s, well inside the liveness probe's
60 s initial delay. If a future library grows enough that startup trips the
probe, add a `startupProbe` rather than relaxing the liveness probe.

## Retained rollback source

`plex-config` (local-path, PV `pvc-8297b894-043c-4ab8-8538-b76def712509`, on
`k3s-nuc`) remains Bound and declared in `plex.yaml`, unused by the Deployment,
with `Prune=false,Delete=false`. Its PV has `reclaimPolicy: Delete`, so deleting
the claim destroys the retained source. Explicit owner approval is required for
later cleanup. This is a pre-cutover copy, not a live mirror: anything Plex
writes after cutover exists only on Longhorn.

Do not delete the Longhorn claim during a rollback.

## Out of scope

`media-data` (20 Ti, `nfs-media`) is unchanged. The monitoring stack is being
retired, so Loki's local-path claim was deliberately left alone.
