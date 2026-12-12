# Plan — scale rarely-used apps to zero (Sablier) + Immich ML TTL

**Status: SHELVED (2026-12-12). Not being implemented.** Kept for the analysis, which is
the useful part. The Immich TTL pin was applied separately and stands on its own.
Prerequisite reading: [`2026-12-12-capacity-plan.md`](2026-12-12-capacity-plan.md).

## 0. Why this was shelved

The mechanism works, but on Kubernetes it only ever returns a waiting page — the `blocking`
strategy is unsupported on the k8s provider — so any consumer that is not a browser breaks.
Once each candidate was checked properly, almost nothing was left:

| app | blocker |
|---|---|
| collabora | Nextcloud fetches `/hosting/discovery` server-side |
| nextcloud | `nextcloud-cron` every 5 min, WebDAV/CalDAV clients, Collabora WOPI callbacks |
| trawl | called server-side by Prowlarr and agents |
| wyoming, emhass | called directly by Home Assistant |
| radar | `watch` on `*` — a continuous recorder, not a viewer |
| paperless | consumption/email paths need verifying |
| hister, shelfmark, it-tools, cyberchef, bentopdf, juleshuls | clean, but **~180 MiB total** |

So the honest trade is ~180 MiB — less than one Longhorn volume consolidation — in exchange for
a Traefik plugin, a new pod, a global Traefik restart (`allowEmptyServices`), and replica
exceptions in Argo for every app touched. Not worth it.

**What would revive this**: a genuinely browser-only app worth 300+ MiB, or Sablier gaining a
working blocking strategy on Kubernetes.

**Still available without Sablier**: a clock-based sleep for the office pair (Nextcloud +
Collabora, 23:30 → 06:30, ~700 MiB) — a CronJob, no new components, no Traefik changes.

## 1. Why this is worth doing

Idle apps cost real RAM. Current actuals, with CPU as the idle signal:

| app | actual | CPU | note |
|---|---|---|---|
| paperless (+redis) | 822 MiB | 12m | used when scanning |
| collabora | 591 MiB | **1m** | only while editing a document |
| trawl (+redis) | 491 MiB | 3m | used by agents / Prowlarr |
| wyoming (whisper+piper) | 921 MiB | 2m | called by Home Assistant |
| radar | 271 MiB | 2m | |
| emhass | 218 MiB | 2m | polled by Home Assistant |
| shelfmark | 126 MiB | 1m | |
| audiobookshelf | 86 MiB | 1m | |
| hister / bentopdf / cyberchef / it-tools / juleshuls | 6–26 MiB | ~1m | too small to bother |

Scaling paperless + collabora + trawl + radar + shelfmark + audiobookshelf to zero
when idle is **~2.4 GiB**, plus ~53 MiB of Longhorn engine per detached volume
(~2.7 GiB total). Larger than Velero, Garage and monitoring combined.

## 2. How Sablier actually works on Kubernetes (verified against the plugin docs)

- Plugin: `github.com/sablierapp/sablier-traefik-plugin`, **v1.6.0**, requires **Traefik ≥ 3.8**
  (use v1.5.1 on older Traefik). Plugin runs on Yaegi v2 in Traefik 3.8+.
- Static config:
  ```yaml
  experimental:
    plugins:
      sablier:
        moduleName: github.com/sablierapp/sablier-traefik-plugin
        version: v1.6.0
  ```
- **`providers.kubernetesIngress.allowEmptyServices: true` is mandatory.** Without it Traefik
  evicts the service when replicas hit 0, requests 404 before the middleware ever runs.
- Middleware targets either a `group` (preferred, via the `sablierapp.dev/group` +
  `sablierapp.dev/enable: "true"` labels) or explicit `names`
  (`deployment_<namespace>_<name>_<replicas>`, e.g. `deployment_collabora_collabora_1`).
- **Two strategies, and the difference decides which apps can use this:**
  - `dynamic` — browser navigations get a themed waiting page that polls until ready.
  - `blocking` — the request is *held* until the workload is ready, then proxied.
  - Auto mode uses `dynamic` for top-level browser loads and `blocking` for everything else.
  - **`blocking` is not supported on the Kubernetes provider** (Traefik pod-IP handling).
    On k8s, every request gets the waiting page — including server-to-server calls.
- `sessionDuration` (e.g. `30m`) keeps the app up after the last request. `failOpen: true`
  passes traffic through if Sablier itself is down.
- Cost: 1 Sablier pod (~30 MiB) + 1 Traefik plugin. Sablier's chart lives in its own namespace
  (`sablier`), service `sablier-sablier:10000`.

## 3. Collabora — the question you asked, answered

Collabora is **not** a purely browser-facing app, and that breaks the on-demand model:

| path | direction | what happens if Collabora is at 0 replicas |
|---|---|---|
| browser → `collabora.k8s.hu.ls` (the editor iframe) | user → Traefik | waiting page, then wakes — fine |
| Nextcloud → `/hosting/discovery` | **server → Traefik** | gets the waiting page HTML, not discovery XML → richdocuments reports "cannot connect to Collabora" |
| Collabora → Nextcloud `/index.php/apps/richdocuments/wopi/...` | container → Nextcloud | only starts once Collabora is up; fine |

richdocuments fetches discovery server-side in PHP and caches it in appconfig, so behaviour
depends on whether the cache is warm when you click. That is a flaky UX, not a design.

**Recommendation: don't put Collabora behind on-demand wake-up.** Two workable options:

1. **Scheduled window** (preferred): Collabora up 07:00–23:00, scaled to 0 overnight via a
   CronJob (`kubectl scale deploy/collabora --replicas=0|1`) or kube-green's `SleepInfo`.
   Predictable, no server-side surprise while you're actually working, still frees 591 MiB
   for eight hours a night.
2. **Accept a failed first click.** Scale to 0, test whether a warm discovery cache makes the
   first document open work; if it does, Sablier is fine and the waiting page appears inside
   the iframe only on the first click of the day. Verify before committing to it.

## 4. Pilot order

1. **Infrastructure**: deploy Sablier (own namespace, Helm), enable the Traefik plugin and
   `allowEmptyServices` (this restarts Traefik — brief LB blip, do it outside backup windows).
2. **First app: `hister`** (26 MiB, browser-only, no server-side consumers). Validates the whole
   chain — middleware, waiting page, scale-up, session expiry — with almost nothing at risk.
3. **Second: `shelfmark`** (126 MiB) — browser-only.
4. **Collabora**: scheduled sleep per §3, not Sablier.
5. **Then** the rest of the list, one at a time, watching for server-side consumers:
   - `trawl` — **Prowlarr and agents call it server-side**; a waiting page breaks scrapes.
     Leave it on, or schedule it, but do not put it behind on-demand wake-up.
   - `wyoming` — Home Assistant calls it directly (not via Traefik). Schedule or leave on.
   - `emhass` — polled by HA. Leave on.
   - `paperless` — has consumption/email paths; verify before scaling.
   - `radar` — **not a viewer, a recorder.** Its ClusterRole grants `watch` on `*` and it
     writes a SQLite timeline (`--timeline-retention=168h`), so scaling to 0 leaves holes in
     the 7-day history — including the nightly kured reboots it exists to record. Keep it up.

## 5. ArgoCD will revert a scale-down

Every app has `selfHeal: true`. Required on each scalable Application:

```yaml
spec:
  ignoreDifferences:
    - {group: apps, kind: Deployment, jsonPointers: ["/spec/replicas"]}
  syncPolicy:
    syncOptions:
      - RespectIgnoreDifferences=true   # without this, a sync re-applies replicas: 1
```

`ignoreDifferences` alone stops selfHeal from reverting, but an explicit sync still applies
the manifest's `replicas`. Both are needed.

## 6. Risk list

- **Classify by RBAC, not by UI.** An app that looks like a dashboard may be a continuous
  consumer: `radar` holds `watch` on `*` and records a rolling timeline, so it must stay up
  even though nothing "uses" it most of the time. Check for `watch` verbs before assuming an
  app is read-on-demand.


- **Cold start**: 10–30 s (image cached, plus Longhorn attach for PVC-backed apps).
- **Mobile apps** hitting a sleeping app get the waiting page, not JSON — audiobookshelf's
  mobile client would break where the web UI only pauses.
- **Server-side consumers** are the main trap: any app called by another service rather than
  by a browser cannot use on-demand wake-up on Kubernetes.
- **Single Sablier pod** — if it's down, waking fails; set `failOpen: true` so traffic passes
  to the (possibly scaled-to-zero) backend instead of returning 500.

## 7. Immich ML TTL — finding

`MACHINE_LEARNING_MODEL_TTL` **default is already 300 s** (unload after 5 min idle, poll every
10 s). The ML pod currently sits at **181 MiB**, i.e. models are already being unloaded — the
~700 MiB figure appears only while models are loaded during uploads/searches. So the "0.8 GiB"
I quoted earlier is not lying around; it is the loaded-state peak.

The manifest now pins `MACHINE_LEARNING_MODEL_TTL=300` explicitly so it cannot drift with an
upstream default change. If you want the post-upload tail shorter, set 120 or 60 — model reload
is 1–3 s.
