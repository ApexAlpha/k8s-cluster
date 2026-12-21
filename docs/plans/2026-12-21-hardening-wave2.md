# Plan — hardening wave 2: seccomp default, Plex → MetalLB, egress default-deny, gVisor

**Status:** active (2026-12-21)
**Scope:** k3s cluster (3 nodes, `k3s-home` .228 / `k3s-home-2` .203 / `k3s-nuc` .230) and the GitOps repo.
**Companion docs:**
[`2026-12-11-netpol-default-deny-proposal.md`](2026-12-11-netpol-default-deny-proposal.md) — tier model, YAML building blocks, gotchas (still the reference; this plan supersedes its delivery order and carries the current state).
`../SECURITY-REVIEW-2026-12-11.md` — findings referenced in the audit.

## Decisions (2026-12-21)

1. **`seccomp-default=true`** on all nodes — **DONE** (see §1).
2. **Plex** — implementation **shelved** until ≥2 QuickSync NUCs exist (then: drop `hostNetwork`, publish 32400 on MetalLB **192.168.1.251**, no GDM/DLNA). Reference steps in §2.
3. **Opt-in sandbox runtime** — **gVisor** first (not Kata / Firecracker). Kata is deferred until after the physical-NUC migration and only if a workload fails gVisor compatibility or a VM-grade boundary is wanted (see §4).
4. **Egress default-deny** — deliver **one namespace per commit**, canary `it-tools`, steps in §3.

## Status board

| Step | What | State |
|---|---|---|
| 1 | `seccomp-default=true` on all 3 nodes | **DONE** 2026-12-21 |
| 2 | Plex off `hostNetwork` → MetalLB `192.168.1.251` | **SHELVED** 2026-12-21 — wait for ≥2 QuickSync NUCs so Plex can float |
| 3 | Egress default-deny, Waves A → D, one namespace/commit | **Waves A + B DONE** 2026-12-21 (17 ns); waves C/D open |
| 4 | gVisor node install + RuntimeClass + pilot | **DONE** 2026-12-21 (3 nodes, RuntimeClass, it-tools pilot); VAP + more workloads open |

---

## 1. `seccomp-default=true` — DONE (2026-12-21)

**Change.** Added `- "seccomp-default=true"` to the existing `kubelet-arg` list in `/etc/rancher/k3s/config.yaml` on each node (backup `config.yaml.bak-seccomp<timestamp>` beside it), one node at a time, then `systemctl restart k3s`.

**Verified.**
- All three nodes `Ready`; k3s journal shows `Running kubelet ... --seccomp-default=true`.
- Runtime probe: a pod **without** `seccompProfile` pinned to each node reports `Seccomp: 2` / `Seccomp_filters: 1` in `/proc/self/status`.
- ⚠️ kubelet `/configz` still reports `seccompDefault: false` even though the flag is active — **do not use `/configz` for this field**, use the `/proc/self/status` probe.
- `root-homelab` Synced/Healthy afterwards.

**Explicit-profile audit (same day).**
- 82 explicit `seccompProfile` declarations across Deployments / StatefulSets / DaemonSets / CronJobs / Jobs — **all `RuntimeDefault`**. No `Unconfined`, no `Localhost` profiles anywhere.
- Nothing opts out. The only containers that still run unfiltered are privileged ones (always Unconfined): Longhorn `engine-image` (18 containers), kured (3), unifi (1).
- Keep explicit `RuntimeDefault` in manifests — required by PSA `restricted`, and portable if node config changes.
- Workloads without a declaration now inherit `RuntimeDefault` via the kubelet default when next recreated (existing containers are unchanged until then).

**Watch (next ~24 h).** Restart logs of workloads that had no explicit profile and may hit a blocked syscall: `frigate`, `home-assistant`, `homepage`, `it-tools`, `nc-maintenance`, `garage`, `profilarr-v2`, cert-manager `reflector`; infra Longhorn, Velero, MetalLB, kube-system. Privileged pods are unaffected.

**Rollback (per node).** Restore `config.yaml.bak-seccomp<ts>`, remove the line, `systemctl restart k3s`.

---

## 2. Plex: `hostNetwork` → MetalLB (pre-step before `media` egress) — **SHELVED (2026-12-21)**

> **Shelved at owner's request:** wait until at least two QuickSync-capable NUCs exist so Plex can float between them instead of being pinned to `k3s-nuc`. `media` egress (wave C) stays blocked for Plex only — `hostNetwork` pods are outside NetworkPolicy. Steps below remain the reference.

**Current** (`homelab/mediastack/plex.yaml`): `hostNetwork: true` + `dnsPolicy: ClusterFirstWithHostNet`; hostPorts 32400/TCP and GDM 32410/32412/32413/32414/UDP; env `ADVERTISE_IP=http://192.168.1.230:32400`; hostPath `/dev/dri`; ClusterIP Service `plex:32400`; Ingress `plex.k8s.hu.ls`; pinned to `k3s-nuc`.
**MetalLB pool** `192.168.1.245–254`: in use `.245` traefik, `.246–.249` unifi, `.250` home-assistant, `.253/.254` blocky → **.251** and .252 free; use **.251**.

Do the steps in this order:

1. **LB Service + advertise address (GitOps, one commit).**
   In `homelab/mediastack/plex.yaml` change the `plex` Service to:
   ```yaml
   apiVersion: v1
   kind: Service
   metadata:
     name: plex
     namespace: media
     annotations:
       metallb.universe.tf/loadBalancerIPs: "192.168.1.251"
   spec:
     type: LoadBalancer
     externalTrafficPolicy: Cluster
     selector: { app: plex }
     ports:
       - name: plex
         port: 32400
         targetPort: 32400
   ```
   and set deployment env `ADVERTISE_IP=http://192.168.1.251:32400`.
   Sync; verify `kubectl -n media get svc plex` shows `192.168.1.251`. (Plex is still hostNetwork at this point, so nothing breaks yet.)

2. **Plex app settings (manual, in the UI; stored in the config PVC).**
   Settings → Network: **Custom server access URLs** = `http://192.168.1.251:32400` (optionally also `https://plex.k8s.hu.ls`); **LAN Networks** = `192.168.1.0/24`; disable **Enable local network discovery (GDM)**. (GDM and DLNA are not used; two clients will use the IP / plex.tv advertisement.)

3. **Switch pod to pod networking + add the LAN ingress allow (GitOps, one commit).**
   - Deployment: remove `hostNetwork`, `dnsPolicy`, all `hostPort` entries and the 4 GDM UDP ports; keep containerPort 32400, `/dev/dri`, probes, securityContext. (`strategy: Recreate` stays.)
   - **Required because `media` already has `default-deny-ingress`**: in the same commit add an ingress policy allowing LAN clients to 32400, e.g. `allow-plex-lan` in `media`: `from: ipBlock 192.168.1.0/24`, ports TCP 32400. (Traefik ingress path is already covered by `allow-from-traefik`.)
   - Sync; verify pod Ready and `Seccomp: 2`.

4. **Verify.**
   - From LAN: `curl -I http://192.168.1.251:32400/identity` answers; a Plex client connects on `192.168.1.251:32400`; `https://plex.k8s.hu.ls` through Traefik + SSO-exempt ingress still works; a QuickSync transcode test runs on `k3s-nuc`.
   - Negative: LAN client hitting the pod IP (10.42.x.x) fails — the LB IP is the advertised path.

5. **Rollback.** Revert the two commits (hostNetwork returns, GDM ports return); the LB Service can stay harmlessly.

6. **Then in wave C (`media`)** add Plex egress: DNS + internet 443 (plex.tv, metadata). Until wave C, `media` egress is open.

---

## 3. Egress default-deny — step by step

### Rules (do not skip)

1. **One namespace per commit and per Argo sync.** Canary: `it-tools`. Observe 24 h between namespaces with Jobs/CronJobs/backup paths.
2. **Additive + atomic:** each namespace commit adds an `egress/<ns>.yaml` file containing `default-deny-egress` **and** its allow policies together, plus one line in `homelab/netpols/kustomization.yaml` (`- egress/<ns>.yaml`). Existing ingress policies (`default-deny-ingress`, `allow-from-traefik`, `allow-intra-namespace`) stay untouched.
3. **New policy names:** `default-deny-egress` (policyTypes: `[Egress]`) so rollback is separate from the ingress deny.
   **Rollback:** `kubectl delete netpol default-deny-egress -n <ns>` and revert the commit.
4. **Pre-flight each namespace** (fill in before writing YAML): pods and probe ports; any `hostNetwork` pod (policy won't apply — say so); actual peers from app config / existing ingress policies (the `database` namespace's ingress policies are the ground truth for PG clients); note that kubelet probes are ingress-origin, not egress.
5. **DNS rule for every namespace** (select both CoreDNS deployments; all 4 pods carry `k8s-app: kube-dns` today):
   ```yaml
   apiVersion: networking.k8s.io/v1
   kind: NetworkPolicy
   metadata: { name: allow-dns-egress, namespace: <ns> }
   spec:
     podSelector: {}
     policyTypes: [Egress]
     egress:
       - to:
           - namespaceSelector: { matchLabels: { kubernetes.io/metadata.name: kube-system } }
             podSelector: { matchLabels: { k8s-app: kube-dns } }
         ports: [{ port: 53, protocol: UDP }, { port: 53, protocol: TCP }]
   ```
   Pairs with:
   ```yaml
   apiVersion: networking.k8s.io/v1
   kind: NetworkPolicy
   metadata: { name: default-deny-egress, namespace: <ns> }
   spec:
     podSelector: {}
     policyTypes: [Egress]
   ```
6. **Postgres rule** (only for PG clients — current DB ingress allowlist: `authentik`, `hister`, `immich`, `lea-louke`, `media`, `nextcloud`, `paperless`, `vaultwarden` + `cnpg-system`):
   ```yaml
   apiVersion: networking.k8s.io/v1
   kind: NetworkPolicy
   metadata: { name: allow-postgres-egress, namespace: <ns> }
   spec:
     podSelector: {}
     policyTypes: [Egress]
     egress:
       - to:
           - namespaceSelector: { matchLabels: { kubernetes.io/metadata.name: database } }
         ports: [{ port: 5432, protocol: TCP }]
   ```
7. **Internet rule** (scoped, excludes LAN/cluster ranges; copy `lea-louke`'s working `allow-elevenlabs-public-https`):
   ```yaml
   apiVersion: networking.k8s.io/v1
   kind: NetworkPolicy
   metadata: { name: allow-internet-https, namespace: <ns> }
   spec:
     podSelector: {}
     policyTypes: [Egress]
     egress:
       - to:
           - ipBlock:
               cidr: 0.0.0.0/0
               except:
                 - 10.0.0.0/8
                 - 10.42.0.0/16
                 - 10.43.0.0/16
                 - 172.16.0.0/12
                 - 192.168.0.0/16
                 - 127.0.0.0/8
                 - 169.254.0.0/16
                 - 100.64.0.0/10
         ports: [{ port: 443, protocol: TCP }]   # add 80 only if the app needs it
   ```
8. **Namespaces with no ingress policy at all** (`juleshuls`, `nc-maintenance`, `collabora`, `trawl`; plus infra) get ingress default-deny + Traefik allow in the same wave as their egress policy. Do not add `default-deny-ingress` to a namespace in a separate step from its `allow-from-traefik`.
9. **Test after every sync** (one-shot pod in the namespace, e.g. `nicolaka/netshoot`):
   - `nslookup postgres-shared-pooler.database.svc.cluster.local` → resolves (DNS ok)
   - expected peer: `nc -zv -w2 <peer-host> <port>` → open
   - expected deny: `nc -zv -w2 1.1.1.1 443` (or `10.43.0.1 443`) → timeout/refused
   - app functional test through Traefik + Authentik; check pod logs for connection errors; well-being of background jobs for 24 h where relevant.

### Wave A — trivial (DNS only / DNS + PG / DNS + API)

| # | Namespace | Egress rules to add | Ingress changes | What breaks if incomplete |
|---|---|---|---|---|
| 1 | `it-tools` **canary** | DNS only | — | nothing expected (static UI); page load proves DNS rule labels |
| 2 | `cyberchef` | DNS only | — | nothing expected |
| 3 | `bentopdf` | DNS only | — | nothing expected |
| 4 | `juleshuls` | DNS only | add `default-deny-ingress` + `allow-from-traefik` | static site; page 404/blocked only if ingress rules wrong |
| 5 | `nc-maintenance` | DNS only | add `default-deny-ingress` + `allow-from-traefik` | maintenance/error pages fail; also affects Traefik middleware responses if broken |
| 6 | `vaultwarden` | DNS + PG | — | login/DB down (missing PG rule); SMTP/push if ever configured |
| 7 | `hister` | DNS + PG | — | index/lists fail, DB connection errors |
| 8 | `paperless` | DNS + PG | — | DB errors; mail fetching / external integration if enabled |
| 9 | `radar` | DNS + **kube-apiserver 443** (`ipBlock 10.43.0.1/32` TCP 443; verify CNI translation, fallback node IPs :6443) | — | dashboard live data stops; API calls fail |

### Wave B — one extra rule beyond DNS

| # | Namespace | Extra egress | Verify / risk |
|---|---|---|---|
| 10 | `searxng` | internet 80+443 (`allow-internet-https` + 80) | all searches fail if 443/80 missing; test a query |
| 11 | `immich` | PG + internet 443 + **intra-ns egress** (`allow-intra-namespace` is Ingress-only today; add Egress rule for redis 6379 / ML 3003) | upload, thumbnails, ML, mobile push; biggest silent failure is intra-ns egress |
| 12 | `emhass` | reconcile existing `allow-to-home-assistant` (DNS + HA 8123); add internet 443 if solar/weather forecast calls are used; add `default-deny-egress` | sensors/optimization calls; verify HA control and forecast |
| 13 | `shelfmark` | DNS + `media` namespace :80 (prowlarr) + internet 443 | book search; `media` already allows ingress from shelfmark; client-side egress must be added |
| 14 | `audiobookshelf` | DNS + internet 443 (SQLite — not a PG client) | metadata lookup fails; playback local still works |
| 15 | `homepage` | inspect widget config first; allow widget endpoints (internal + external 443) + DNS | widgets show error states silently; check page after |
| 16 | `wyoming` | DNS; 443 if models download at first start | fresh pod model pull fails; test with a new pod |
| 17 | `trawl` | DNS + internet 443 (verify config); add ingress default-deny (+ existing allow-from-prowlarr / allow-from-shelfmark) | search failures; ingress deny missing today |

**Decision 2026-12-21:** vaultwarden icon proxy stays blocked (icons not needed); emhass gets forecasts/data from HA (no own internet egress needed — built-in open-meteo/solcast providers would need 443; use csv/list runtime params via HA).

### Wave C — app-side cross-namespace / special

- `media` — 8 apps, PG, indexers/metadata, torrent UDP; Plex after §2 (shelved); prefer per-workload policies; Plex egress DNS + 443 when it moves off hostNetwork.
- `frigate` — egress to LAN cameras (RTSP 554, UDP), HA 8123, internet 443 (notifications); needs LAN `ipBlock` rule.
- `nextcloud` + `collabora` — WOPI both directions (nextcloud → collabora:9980, collabora → nextcloud:8080), PG, internet 443; `collabora` has no netpols today; test a real document edit.
- `authentik` — PG + redis (intra-ns egress) + internet 443; a mistake locks out every SSO app → do carefully, after Wave A/B.
- `blocky` — upstream DNS (53/853) + LAN serving; special (host-like ETP Local).
- `wireguard` — UDP egress to peers; special.
- `hermes` — internet + API; verify its callers.

### Wave D — data plane + controllers + system namespaces

- Data plane: `database` (DNS + `garage:3900`), `garage`, `velero` (garage + external S3 443 + API), `cluster-backup`.
- Controllers: `argocd`, `cert-manager`, `cnpg-system`, `system-upgrade`, `metallb-system`, `kube-system` per proposal §3.5.
- `longhorn-system`: **optional / low value** — its pods are privileged/node-level (CSI plugin, instance-manager, engine) and the chart already ships ingress policies (`restrictInternalTraffic: true`); egress default-deny would need API 443/6443, DNS, intra-ns, node-IP ipBlocks for 8500-8504/9500-9503/10000-30000/8000 and risks volume attach/rebuild traffic for little security gain. Leave out unless a deliberate defense-in-depth pass targets `longhorn-manager` only.

### Non-policy-coverable
`home-assistant` (`hostNetwork`), `unifi` (privileged/host-level), and Plex until §2 is done. Host firewall is the layer there.

### Deltas vs the 2026-12-11 proposal
- `mcp`, `openclaw`, `monitoring` namespaces no longer exist.
- `lea-louke` already has full default-deny + DNS / PG / ElevenLabs egress.
- `emhass` partial (`allow-to-home-assistant`, `isolate-bootstrap`); `nextcloud-redis` has a narrow Ingress+Egress rule.
- `collabora`, `juleshuls`, `nc-maintenance`, `trawl`, `blocky`, infra namespaces have **no** ingress default-deny — add where in scope.
- CoreDNS: `coredns` and `coredns-ha` pods all carry `k8s-app: kube-dns` today (label selector valid).

### Carried gotchas (proposal §6)
Kubelet probes come from the node IP (ingress only); `externalTrafficPolicy: Local` LB traffic still needs pod-port ingress; Longhorn replica traffic 10000–10003 is node-to-node; Traefik `allowCrossNamespace` bypass; never leave an empty `podSelector: {}` in a `to:` clause by accident; kube-dns label drift.

---

## 4. gVisor — install + pilot (chosen sandbox runtime)

**Decision:** gVisor (`runsc`) through a `RuntimeClass`. No Kata / Firecracker now — Kata revisited after the physical-NUC migration only if a workload fails gVisor compatibility or a VM-grade boundary is required. No image changes: a pod opts in via `runtimeClassName: gvisor`.

### 4.1 Node install (one-time, all 3 nodes, one at a time)
Prereq check done: k3s containerd imports `/var/lib/rancher/k3s/agent/etc/containerd/config-v3.toml.d/*.toml`; gVisor uses the `systrap` platform, no `/dev/kvm` required (it happens to exist but is not needed).

```bash
sudo apt-get update && sudo apt-get install -y apt-transport-https ca-certificates curl gnupg
curl -fsSL https://gvisor.dev/archive.key | sudo gpg --dearmor -o /usr/share/keyrings/gvisor-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/gvisor-archive-keyring.gpg] https://storage.googleapis.com/gvisor/releases release main" | sudo tee /etc/apt/sources.list.d/gvisor.list
sudo apt-get update && sudo apt-get install -y runsc
runsc --version
```

Drop-in handler file `/var/lib/rancher/k3s/agent/etc/containerd/config-v3.toml.d/runsc.toml`:
```toml
[plugins.'io.containerd.cri.v1.runtime'.containerd.runtimes.runsc]
runtime_type = "io.containerd.runsc.v1"
```
Then `sudo systemctl restart k3s` (one node at a time); verify runtime registered (`sudo crictl info | grep -c runsc`).
**Rollback:** remove drop-in + restart k3s (apt package can stay).

### 4.2 RuntimeClass (GitOps)
```yaml
apiVersion: node.k8s.io/v1
kind: RuntimeClass
metadata:
  name: gvisor
handler: runsc
overhead:
  podFixed:
    cpu: 100m
    memory: 64Mi
```
(Add to a GitOps-managed location, e.g. `homelab/runtimeclasses/` + root kustomization.)

### 4.3 Pilot (one leaf namespace — `it-tools` unless it is mid-change)
1. Add `runtimeClassName: gvisor` to the Deployment pod template (rolling restart).
2. Verify: pod Ready, logs clean, probes pass, Traefik + auth page loads; inside container `dmesg | head` shows gVisor boot; on node `sudo runsc --root /run/containerd/runsc/k8s.io list` shows the sandbox; measure host memory (`ps` for `runsc-sandbox`/gofer) against ~30–60 MiB expectation.
3. Rollback: remove `runtimeClassName` line.

### 4.4 Optional enforcement (per sandboxed namespace)
A `ValidatingAdmissionPolicy` requiring `runtimeClassName: gvisor` for pods in the namespace, and forbidding `hostNetwork`/`hostPID`/`hostIPC`/`hostPath`/`privileged` there. Without it, a manifest that forgets the field silently runs runc.

### 4.5 Candidate workloads later
**Can sandbox (after per-app test):** it-tools, cyberchef, bentopdf, searxng, vaultwarden, homepage, radar, hister, juleshuls, lea-louke, trawl, paperless, nextcloud, immich-server, …
**Not sandboxable:** privileged / host-network / device / hostPath pods — `unifi`, `home-assistant`, `plex` (`/dev/dri`; gVisor supports only NVIDIA/TPU devices via nvproxy), `frigate` (`/dev/dri`), `kured`, Longhorn CSI/engine, velero node-agent, metallb speakers, system-upgrade; privileged containers are unsupported by gVisor.

**Memory expectations:** gVisor ~30–60 MiB per idle sandbox (+ grows with workload) — see RuntimeClass overhead above. (For reference if Kata is ever revisited: ~180–300 MiB per idle pod, RuntimeClass overhead ~320Mi/250m, VM sized from pod limits; on bare-metal NUCs no nested-virt penalty.)

---

## 5. Execution order (next actions)

1. ~~**§2 Plex → MetalLB**~~ — **shelved** until ≥2 QuickSync NUCs exist.
2. **§3 Wave A** in order, one commit each: `it-tools` (canary → wait), `cyberchef`, `bentopdf`, `juleshuls`, `nc-maintenance`, `vaultwarden`, `hister`, `paperless`, `radar`.
3. **§3 Wave B**: `searxng`, `immich`, `emhass`, `shelfmark`, `audiobookshelf`, `homepage`, `wyoming`, `trawl`.
4. **§4 gVisor**: install on 3 nodes → RuntimeClass → `it-tools` pilot → optional admission policy.
5. **§3 Wave C/D** later: `media`, `frigate`, `nextcloud`+`collabora`, `authentik`, `blocky`, `wireguard`, data plane, controllers, `kube-system`.

Rough effort: §2 ~30–45 min + verify; Wave A ~15 min/ns; Wave B ~20–30 min/ns; gVisor install + pilot ~1–2 h.


---

## 6. Progress log — 2026-12-21 (execution)

### Wave A — DONE (9 namespaces)
| Namespace | Rules added | Commit |
|---|---|---|
| `it-tools` (canary) | `default-deny-egress`, `allow-dns-egress` | `53f8df5` |
| `cyberchef` | + DNS | `0d826b5` |
| `bentopdf` | + DNS | `99c6fdb` |
| `juleshuls` | + ingress `default-deny-ingress`, `allow-from-traefik`; egress DNS | `251460b` |
| `nc-maintenance` | + ingress `default-deny-ingress`, `allow-from-traefik`; egress DNS | `22ddddc` |
| `vaultwarden` | egress DNS + `allow-postgres-egress` | `c61fc1e` |
| `hister` | egress DNS + `allow-postgres-egress` | `13a2c2d` |
| `paperless` | egress DNS + PG + `allow-intra-namespace-egress` (redis) | `676da5d` |
| `radar` | egress DNS + `allow-kube-apiserver-egress` (10.43.0.1/32:443 + node IPs:6443) | `f8f80f1` |

### Wave B — DONE (8 namespaces; emhass no-op)
| Namespace | Rules added | Commit |
|---|---|---|
| `searxng` | egress DNS + `allow-internet-web` (80/443) | `3f7c999` |
| `immich` | egress DNS + PG + intra-ns egress (redis/ML) + internet 443 | `79848c2` |
| `emhass` | **no change** — already default-deny via `isolate-bootstrap` (Ingress+Egress, no rules) + `allow-to-home-assistant` (DNS + HA 8123); logs clean | — |
| `shelfmark` | egress DNS + media (prowlarr) + internet 443; port fix see lesson 1 | `2fa310d`, `8fc777b` |
| `audiobookshelf` | egress DNS + internet 443 | `7b08ee0` |
| `homepage` | egress DNS + internet 443 + `allow-dashboard-targets` (Traefik pod + VIP 192.168.1.245, Plex node 192.168.1.230:32400, media/audiobookshelf/frigate namespaces portless) | `8d87d4e` |
| `wyoming` | egress DNS (deployments scaled 0) | `bb60c2d` |
| `trawl` | ingress default-deny + `allow-intra-namespace`; egress DNS + intra-ns + internet 80/443 | `3d9c764`, `b1e7855` |

**Verification per namespace:** DNS resolution works; allowed peers connect (PG 5432, redis/ML, API 443, internet where allowed); internet denied where not allowed; app URL returns the same status as before (302 to Authentik or 200); pod logs show no new connection errors (the homepage ETIMEDOUT lines were from 07:13Z, before the change).

### gVisor — DONE (install + RuntimeClass + pilot)
- All 3 nodes: `runsc` release-20261221.0 from the gVisor apt repo (`/usr/bin/runsc`, `/usr/bin/containerd-shim-runsc-v1`), drop-in `/var/lib/rancher/k3s/agent/etc/containerd/config-v3.toml.d/runsc.toml`, `systemctl restart k3s` one node at a time. `crictl info` shows runtimes `runc`, `runhcs-wcow-process`, `runsc` on all three.
- RuntimeClass `gvisor` (handler `runsc`, overhead `64Mi`/`100m`) — commit `a0ce62e`.
- Pilot `it-tools`: `runtimeClassName: gvisor` added — commit `0fdb4a3`. Result: pod Running 1/1, 0 restarts, `/proc/version` = `4.19.0-gvisor`, node `runsc list` shows the sandbox, probes 200, Traefik 302, app `Synced/Healthy`. Rollback: remove the field.
- Note: the child Argo Application `it-tools` must refresh after root-homelab syncs the parent change to take effect (parent Application CR → child sync).

### Lessons / gotchas discovered during execution
1. **kube-router matches egress policy ports after Service DNAT (targetPort).** A rule restricting egress to `prowlarr.media.svc:80` blocked traffic because the pod port is 9696 (`8fc777b`). For ClusterIP destinations, leave `ports` off the egress rule (or use the container/target port); the destination namespace's ingress policy provides the port-level restriction.
2. **Adding `default-deny-ingress` to a namespace that never had policies also cuts intra-namespace traffic.** `trawl` needed `allow-intra-namespace` (Ingress) for app→redis (`b1e7855`).
3. **Egress enforcement has a startup race.** kube-router installs a pod's firewall chain after the pod IP appears; a freshly started pod can egress unfiltered for ~a second (k3s issue #14711, still open). Test pods must `sleep 5` before probing; short-lived Job/CronJob pods can race it.
4. **kubelet `/configz` does not reflect `--seccomp-default=true`** (still shows `false`); verify with `/proc/self/status` inside a profile-less pod (`Seccomp: 2`).
5. **Traefik hostname egress in homepage:** widget URLs point at `*.k8s.hu.ls` (Traefik VIP 192.168.1.245) and at `*.svc` names — allow both the Traefik pod (namespace/podSelector, portless) and the VIP, plus the direct Plex node IP:32400 which is in the configmap.
6. **vaultwarden icon proxy now blocked:** it fetches site favicons from the internet (e.g. `watch.plex.tv/favicon.ico`); with DNS+PG only, new icons fail. Add `allow-internet-https` if icons should keep working, or accept missing icons/use an external icon service.
7. **root-homelab sync stalled mid-wave B** on an unrelated `nextcloud-cron` CronJob health failure (`CronJob has not completed its last execution successfully`). Clearing the operation (`{"operation":null}`), hard refresh, then sync to the commit unblocked it. nextcloud-cron has intermittent failing Job runs (pre-existing; jobs failed 11h and 4h earlier, then succeeded again at 11:15Z) — investigate separately.
8. Wave B commits' messages carry "(wave A)" text due to the helper default; contents are correct.

### Open items after this log
- Wave C/D (media, frigate, nextcloud+collabora, authentik, blocky, wireguard, hermes, database/garage/velero/cluster-backup, controllers, kube-system/longhorn/metallb).
- gVisor: optional ValidatingAdmissionPolicy for sandbox namespaces; move further workloads after per-app checks; measure memory of it-tools sandbox.
- Plex hostNetwork → MetalLB: **shelved** until ≥2 QuickSync NUCs exist.
- emhass: confirm no solar/weather forecast internet call is needed (logs clean; currently no internet egress allowed).
- vaultwarden icon decision; nextcloud-cron failing Jobs investigation.


## Status 2026-12-21

- **Wave C (app-side):** egress default-deny applied for `media` (per-pod internet rules: *arr/bazarr/prowlarr/profilarr 80+443, qbittorrent/transmission all-port internet, prowlarr→trawl 8191), `frigate` (LAN 192.168.1.0/24 + 443), `nextcloud` (+ collabora ns, Traefik pod, PG, redis, 443, ingress from collabora), `collabora` (dd ingress + allow-from-traefik; replicas=0 so inert), `wireguard`, `hermes` (no running workloads). **Pending owner notice: `blocky`, `authentik`.**
- **Wave D (data plane / controllers / system):** egress default-deny applied for `database` (DNS+garage+intra+API), `garage` (DNS), `velero` (DNS+garage+intra+API+443), `cluster-backup` (DNS+garage+443), `argocd` (DNS+API+intra+443+Traefik pod), `cert-manager` (DNS+API+intra+443), `cnpg-system` (DNS+API+intra+database), `system-upgrade` (DNS+API+intra), `metallb-system` (DNS+API+intra), `kube-system` (in-cluster CIDRs + node IPs + VIP + coredns 53 upstream + traefik LAN). `longhorn-system` skipped per owner decision.
- **Lessons:** egress to MetalLB VIP/Traefik from a pod is DNATed before policy eval → must allow the Traefik pod (namespace kube-system, podSelector app.kubernetes.io/name=traefik) in addition to the VIP ipBlock. Node-local traffic is always allowed by NetworkPolicy (API/VIP reachability tests from pods vary by node placement).
- **gVisor (runtimeClassName: gvisor, verified `/proc/version` 4.19.0-gvisor + app HTTP):** it-tools (pilot), cyberchef, bentopdf (2/2), vaultwarden, hister, searxng, homepage, lea-louke, paperless (main pod, 3 containers), audiobookshelf, shelfmark, immich-server. All Running true, 0 restarts, same HTTP codes as before.
- **gVisor skipped:** `juleshuls`, `nc-maintenance` — not in Argo (no child Application; deployments orphaned from GitOps, re-adopt before changing); `nextcloud`, `radar` — Helm charts (nextcloud 9.4.6, radar 1.23.1) do not expose `runtimeClassName`; `trawl` deferred (browser); `paperless-redis`, `immich-redis`, `immich-machine-learning` left on runc intentionally. Note: kustomize patches in `homelab/nextcloud/kustomization.yaml` target Helm-rendered Deployments and silently match nothing.


## Status 2026-12-21 (later)

- **Argo orphan fix (`be134c3`):** `juleshuls`, `nc-maintenance`, `collabora` re-added to `homelab/kustomization.yaml`; `resources-finalizer.argocd.argoproj.io` added to their Application manifests. Root synced; all three apps re-adopted existing workloads and are Synced/Healthy. Root cause was `439f280` (Longhorn commit, 2026-09-02) overwriting `homelab/kustomization.yaml` from a stale copy. `juleshuls` & `nc-maintenance` then moved to gVisor (`e6125541`, `1d4142ac`); `collabora` left on runc (replicas 0).
- **MutatingAdmissionPolicy (`e1a38fac`):** `gvisor-by-default` + binding in `homelab/gvisor-default/`. Applies to pod CREATE in namespaces `nextcloud`/`radar` when pod label `app.kubernetes.io/name` is `nextcloud` or `radar` (covers nextcloud app + nextcloud-cron, excludes nextcloud-redis), skipping if runtimeClassName set, hostNetwork/hostPID/hostIPC, privileged container, hostPath volume, or annotation `homelab/sandbox: runc`. `failurePolicy: Ignore`. Verified via server dry-run + rollout restarts; nextcloud/radar pods and a manual nextcloud-cron job all run on gVisor, HTTP/health OK.
- **Redis:** `paperless-redis` (`63539407`) and `immich-redis` (`d8dd5e7d`) moved to gVisor; verified Running/Ready/0 restarts, apps OK (paperless celery reconnected after the Recreate blip).
- **immich-machine-learning research:** shivering-isles/infrastructure-gitops commit `7be1b90fb7...` adds a shared gvisor kustomize Component (patches Deployment/StatefulSet/CronJob) to the whole immich app → all immich pods including ML run on gVisor there. No issue reports found against gVisor+immich ML. Still pending a real inference test (upload/smart search) before migrating our ML pod.
- **Kata note:** trawl (Camoufox/Firefox browser + JS from internet) is a Kata candidate: needs per-node containerd runtime (kata-qemu or kata-clh/fc) + /dev/kvm (currently nested virt on Proxmox VMs; cleaner after physical NUC move), per-pod overhead ~130Mi (clh/fc/dragonball) to ~320Mi+250m (qemu-runtime-rs), slower start; declare RuntimeClass overhead.


## Status 2026-12-21 (final)

- **immich-machine-learning → gVisor** (`5755ce30`): pod Running/Ready 0 restarts, kernel 4.19.0-gvisor, ML cache initialised; immich /api/server/ping = pong. User will run an inference test (upload/smart search) later. All immich pods now on gVisor (server, ML, redis).
- **blocky** (`ec20dbd7`, egress NetPol file `homelab/netpols/egress/blocky.yaml`): ingress default-deny + allow-dns-clients (UDP/TCP 53 from 0.0.0.0/0) + allow-from-traefik (UI 4000); egress default-deny + kube-dns + upstream DNS 53 (except LAN/cluster) + internet 443 (blocklists). Verified: LAN queries resolve via .253/.254 (logs show 192.168.1.131/.188 clients), doubleclick.net → 0.0.0.0, customDNS k8s.hu.ls → .245, blocky.k8s.hu.ls 302 → Authentik; nettest: cluster DNS OK, 9.9.9.9:53 OK, https 443 OK, API blocked.
- **authentik** (`21a0b09e`, egress NetPol file `homelab/netpols/egress/authentik.yaml`): egress default-deny + kube-dns + PG (database:5432) + intra-ns + internet 443 + Traefik pod/VIP. Ingress policies unchanged. Verified: /-/health/ready 200 & live 200, OIDC discovery 200, forwardAuth 302, photos 200, server/worker no new errors.
- **Note:** AUTHENTIK_REDIS__HOST points to `authentik-redis-master`, which resolves nowhere in the cluster (no Service/pod); authentik readiness/SSO green, left untouched — investigate separately if desired.
- **Kata:** same shape as gVisor (containerd runtime handler + RuntimeClass + per-pod selection), but runs a real microVM per pod via KVM (/dev/kvm) — install on every schedulable node (or RuntimeClass nodeSelector); defer until physical NUCs (no nested virt).


## Post-NUC-migration follow-ups (TODO)

_Wait until the cluster runs on the physical NUCs (bare-metal KVM, no nested virt)._

- [ ] **gVisor KVM platform** — switch gVisor from `systrap` to the **KVM platform** on bare metal (`runsc --platform=kvm`; gVisor docs: best on bare metal, `systrap` is better inside VMs). Plan: per-node k3s containerd drop-in gets a `runsc-kvm` handler (or the existing `runsc` handler is switched in place); add `RuntimeClass gvisor-kvm` (handler `runsc-kvm`, same 64Mi/100m overhead or measured) so workloads opt in, or flip the default once benchmarked. Prereq: `/dev/kvm` accessible to containerd on every node. Benchmark syscall-heavy pods before/after (trawl, nextcloud, immich-machine-learning); keep the current `gvisor` (systrap) RuntimeClass as fallback. Pods must be recreated to pick the new runtime/handler.
- [ ] **Kata Containers for trawl** — evaluate/install Kata Containers on the bare-metal nodes (`kata-deploy` or per-node containerd runtime handler + guest kernel/rootfs; handler `kata-qemu` or `kata-clh`/`kata-fc`), new `RuntimeClass kata` (declare overhead: ~130Mi for clh/fc/dragonball, ~320Mi + 250m for qemu-runtime-rs; needs `/dev/kvm`). Target workload: `trawl` (`ghcr.io/germondai/trawl` + redis sidecar) — internet-facing JS browser (Camoufox/Firefox), best VM-boundary candidate; currently 4Gi/4 CPU, may need a bump for the VM. Test path: deploy trawl pod with `runtimeClassName: kata`, check `/health`, run a real Prowlarr scrape (Cloudflare solver tier), compare cost/behavior against gVisor (and against gVisor-KVM platform) before switching; rollback = remove runtimeClassName / revert commit.


## P2 batch 2026-12-21 (afternoon)

- **SA automount (`22a32d40`):** default ServiceAccounts in `hister`, `juleshuls`, `nc-maintenance`, `trawl`, `unifi` set `automountServiceAccountToken: false` via `homelab/default-sa-automount.yaml`. Workloads in hister/juleshuls/nc-maintenance/trawl restarted; token volumes gone; HTTP checks OK. `unifi-os` pod left running on old token until next restart (SA already false). `homepage` kept its token (has ClusterRoleBinding `homepage`).
- **Dead CRB:** deleted `ClusterRoleBinding helm-kube-system-gateway-api-crd` and SA `kube-system/helm-gateway-api-crd`; not recreated (HelmChart `gateway-api-crd` still present in kube-system but did not re-create).
- **Ingress default-deny (`P2-15`):** per-namespace commits: cluster-backup `8feb69e6` (dd-ingress only), system-upgrade `04180448` (dd only), velero `9234b067` (dd only), cnpg-system `414868ab` (dd + nodes→9443 webhook), cert-manager `6a20473e` (dd + nodes→10250 webhook), metallb-system `9e048fa1` (dd + nodes→9443 webhook), argocd `2275ad84` (dd + traefik + intra), kube-system `66f64d65` (dd + kube-dns 53 ingress from all + traefik 80/443 ingress from all + nodes ingress all ports + intra).
  - Verified: velero pods/logs clean; CNPG cluster Healthy + webhook dry-run OK; cert-manager certs Ready + dry-run Certificate OK + webhook logs clean; MetalLB webhook dry-run OK + VIP 302; ArgoCD 200 + OIDC settings + radar hard-refresh Synced; kube-system `kubectl top nodes` OK, kubeseal --fetch-cert OK, Traefik app 302, pod DNS+https OK, Traefik logs clean; 65 apps Synced except velero Degraded (old 12-17 backup).
  - Rollback: `kubectl -n <ns> delete netpol default-deny-ingress` restores ingress immediately (temporary; root-homelab selfHeal re-applies in ~1-3 min) or `git revert <sha> && git push` on ~/k8s-cluster for durable rollback.
- **Sealed-secrets retired keys:** intentionally left (owner decision).
- **P2 open:** PSA labels (10), pod securityContext fields (11), Traefik PDB/NodePort (16), hygiene (17).

- **Fix (late):** initial webhook allow rules listed only node IPs; apiserver→pod webhook traffic arrives from the CNI gateway (10.42.x.1). Added `10.42.0.0/16` to `allow-apiserver-webhook` in cnpg-system (`a7a67397`), cert-manager (`321bd095`), metallb-system (`c5665338`). Verified all three webhooks with dry-run; Argo apps back to Synced/Healthy.
