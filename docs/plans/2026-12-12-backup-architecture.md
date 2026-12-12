# Backup architecture — drop Velero and Garage, keep Git + CNPG + Longhorn

**Status: proposal, not applied.** Do this after the new node is joined (see
[`2026-12-12-capacity-plan.md`](2026-12-12-capacity-plan.md), step 1).

## 1. Verified current state (2026-12-12)

| component | reality |
|---|---|
| Velero | 48 per-namespace BSLs (`argocd-default`, `media-default`, …), one kopia repo per namespace at `kopia/<ns>/`, ~3,000 items/night, 7-day TTL. Pods: server 169 MiB on nuc, 3 × node-agent 40/46/38 MiB, plus ~48 kopia maintenance jobs/day |
| Garage | 1 pod on nuc, v2.6.0, 141 MiB, **20,417 objects**, buckets `postgres-backups` (3,844 objects / 3.25 GiB) and `velero-backups`. PVC `garage-data` **4 TiB on `nfs-garage`** (5 GiB actually used) + `garage-meta-local` 100 GiB |
| CNPG | `barmanObjectStore → s3://postgres-backups/` at `garage-s3…:3900`, `ContinuousArchiving=True`, last base 2026-12-05, retention 7d, `ScheduledBackup postgres-shared-weekly` Sat 23:20 |
| Hetzner | `nbg1.your-objectstorage.com`, bucket `clusterbackup`, prefixes `postgres/` (17,275 objects / 14.9 GiB), `velero/`, `*-monthly/` |
| nightly job | `cluster-backup/garage-to-hetzner` 23:40 CET: `rclone copy` both buckets into crypt remotes, prune >60d, monthly snapshot on the 1st |

Recoverability of the offsite archive is **verified**, not assumed: a WAL pulled from
`garage:postgres-backups` and from `hcrypt-postgres:` decrypts to the same sha256
(`ff92bbf0…`), and Hetzner holds 4 base backups against local 2 (60d vs 7d retention).
Garage's internal chunking never reaches the archive — rclone copies S3 objects.

## 2. Decision

- **Drop Velero.** Manifests live in Git (including SealedSecrets), databases are CNPG's
  job, and volume data will be Longhorn's. Velero's unique value — restoring resources
  without Git — is unused. Reclaims ~293 MiB of pods and 48 BSLs + 48 daily jobs.
- **Drop Garage.** It exists only as an S3 endpoint for Velero and CNPG. With Velero gone
  it is a 141 MiB pod and a **4 TiB NFS claim for 5 GiB of data**.
- **Keep**: Git (manifests), CNPG barman (Postgres), rclone crypt archive (offsite), and
  add Longhorn recurring backups (volume data).

Target data flow:

```
manifests   Git → ArgoCD
Postgres    CNPG barman ──────────────► S3 target ──► Hetzner (60d + monthly)
volumes     Longhorn recurring backup ─► S3 target ──► Hetzner (60d + monthly)
```

## 3. The one decision left: encryption at rest

Hetzner Object Storage supports **SSE-C only** — no SSE-S3, no SSE-KMS, no default
encryption (docs: `docs.hetzner.com/storage/object-storage/faq/general/`). Neither CNPG's
barman (in-tree or plugin) nor Longhorn sends SSE-C headers, so writing to Hetzner
**directly means plaintext objects** at rest, protected only by bucket ACLs and TLS.

Three ways to resolve it:

| option | offsite encryption | in-cluster cost | notes |
|---|---|---|---|
| **A. Direct to Hetzner** | none (plaintext) | 0 | simplest; DB dumps contain credential hashes, sessions, Immich metadata |
| **B. MinIO in-cluster + existing rclone crypt mirror** | client-side, as today | ~150 MiB, local-path PVC (≤50 GiB), no 4 TiB NFS claim | keeps the current data flow unchanged, just replaces Garage with something far lighter; MinIO is a plain S3 target so CNPG/Longhorn config barely changes |
| **C. Keep Garage, shrink it** | client-side | 141 MiB, local-path 50 GiB | drops the 4 TiB claim only; keeps the component you want gone |

Recommendation: **B**. It preserves the encryption you deliberately set up, removes the
4 TiB NFS claim, and costs less RAM than Velero+Garage today. Choose A only if you accept
plaintext offsite backups.

## 4. Longhorn backup prerequisites

- `backup-target` is currently **unset** and there are **zero** `backups.longhorn.io` CRs —
  the feature has never run here.
- Set `backup-target` + `backup-target-credential-secret`, keep `backup-compression-method: lz4`.
- Set **`allow-recurring-job-while-volume-detached: true`** — currently `false`, which
  silently skips any volume whose pod is not running.
- 24 volumes / 523 GiB of claims. Immich alone claims 200 GiB, Nextcloud 100, Paperless 80;
  the first full backup uploads everything actually used, then only changed blocks.
- Schedule by class: daily for config volumes (home-assistant, vaultwarden, unifi, media
  configs, hister, shelfmark, emhass, lea-louke), weekly for the big ones (immich,
  nextcloud, paperless, audiobookshelf).
- `restore-volume-recurring-jobs: false` is fine — restored volumes start without jobs.

## 5. Migration order (each step independently reversible)

1. **Stand up the S3 target** (MinIO or Hetzner) + credentials secret; verify a write/read
   round-trip from inside the cluster.
2. **Longhorn**: set backup target, enable detached-volume backups, add recurring jobs for
   `home-assistant` + `vaultwarden` only.
3. **Restore drill**: `fromBackup` into a scratch namespace, mount, diff contents against
   the live volume. Nothing else proceeds until this passes.
4. **Schedule the rest** of the volumes by class; watch `robustness` and the backup CRs for
   a week.
5. **CNPG**: point `spec.backup.barmanObjectStore` at the new target, take an on-demand base
   backup immediately, verify `ContinuousArchiving=True` + `LastBackupSucceeded=True` +
   that the WAL stream in the new location is continuous. The old archive stays in
   `clusterbackup/postgres/` until its 60d window expires — no history is lost.
6. **Velero**: delete the `velero-daily` schedule, take one final backup, verify a
   namespace restore into a scratch namespace, then remove the Velero app (server +
   48 BSLs + node-agent DaemonSet) and the `cluster-backup` rclone CronJob if the new target
   is Hetzner-direct (it stays if MinIO is used).
7. **Garage**: delete namespace, PVCs (releases the 4 TiB NFS claim), sealed secrets,
   bucket refs, then drop it from `rclone.conf`.
8. **Docs**: update `docs/INFRASTRUCTURE.md` §storage and the capacity plan.

## 6. What this reclaims

| item | reclaim |
|---|---|
| Velero server + 3 node-agents | ~293 MiB |
| Garage pod | 141 MiB |
| 48 kopia maintenance jobs | churn + API load, ~48 pod creations/day |
| `garage-data` PVC | **4 TiB NFS claim** (5 GiB used) |
| `garage-meta-local` PVC | 100 GiB local-path claim |
| Argo applications | `velero`, `garage`, `cluster-backup` |

Net: ~430 MiB of RAM, 4.1 TiB of storage claims, and two fewer stateful services to keep
alive at 03:00.

## 7. Risks

- **Longhorn backups are crash-consistent**, same as kopia file-level. SQLite-style state
  (Vaultwarden, Home Assistant `.storage`) is not app-quiesced. Vaultwarden has its own
  export; accept the rest.
- **First backup of Immich/Nextcloud/Paperless is a full upload** over the uplink
  (measured archive upload: ~20 MiB/s).
- **CNPG endpoint switch creates a new backup chain.** The old chain must be retained until
  the new one has a base backup + continuous WAL, or PITR before the switch is lost.
- **Plaintext** if option A: bucket ACLs are the only control at Hetzner.
