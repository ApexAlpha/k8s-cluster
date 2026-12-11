# Audiobookshelf storage

Audiobookshelf now uses `audiobookshelf-data-longhorn`: a 10 GiB ReadWriteOnce
claim on the `longhorn` StorageClass, two healthy replicas on `k3s-nuc` and
`k3s-home-2` (volume `pvc-19489f2a-b69d-4297-b7a3-cc017df395d5`). The `data`
volume is still mounted twice, at `/config` (subPath `config`) and `/metadata`
(subPath `metadata`).

## Verification

Audiobookshelf was stopped through GitOps (`replicas: 0`, commit 81ab055)
before copying. A one-shot Job on `k3s-nuc` (sync-wave 999,
`activeDeadlineSeconds: 600`) copied and verified 2,119 entries (1,480 files,
639 directories), 140,202,681 file bytes, manifest SHA256
`37d2bfa5bff864e64af676561ddb26a307decff591fc7bcb8e7bf9fc4d396fa2`, including
`config/absdatabase.sqlite` (the library database and listening progress).

After cutover (commit a0fec12) the Pod started on `k3s-home-2` — a different
node from the local-path source, which proves the volume is portable. `GET
/ping` returned `{"success":true}` and logs showed a clean start with no
database errors.

## Incident during the copy

The first copy Job was synced into the wrong namespace: the job template was
derived from `media/lh-copy-transmission` and its `namespace: media` field was
not part of the substitution list, so the Job landed in `media` while mounting
`audiobookshelf-*` claims that do not exist there. It stayed `Pending` (no
events, no volume) until the Job was deleted and the namespace corrected in
commit c2fabde. No copy ran against the wrong claim and no data was touched.
When reusing that template, substitute **every** field: name, `namespace`,
`migration-for` label, nodeSelector, both claim names and the deadline.

## Retained rollback source

`audiobookshelf-data-local` (local-path, PV on `k3s-nuc`, 138 M, 3 assertions of
`config/` + `metadata/`) remains Bound, declared in `pvc.yaml` with
`Prune=false,Delete=false`, and unused by the Deployment. Deleting it destroys
the retained source (`reclaimPolicy: Delete`) — explicit owner approval needed.

`audiobookshelf-audiobooks` (10 Ti, `nfs-audiobooks`) is unchanged and remains
excluded from Velero volume backups.
