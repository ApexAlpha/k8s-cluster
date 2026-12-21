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
| 3 | Egress default-deny, Waves A → D, one namespace/commit | TODO |
| 4 | gVisor node install + RuntimeClass + pilot | TODO |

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

### Wave C — cross-namespace / stateful / special (later)

- `media` — 8 apps, PG, indexers/metadata, torrent UDP; Plex after §2; prefer per-workload policies; includes `allow-plex-lan` already added in §2, Plex egress DNS + 443.
- `frigate` — egress to LAN cameras (RTSP 554, UDP), HA 8123, internet 443 (notifications); needs LAN `ipBlock` rule.
- `nextcloud` + `collabora` — WOPI both directions (nextcloud → collabora:9980, collabora → nextcloud:8080), PG, internet 443; `collabora` has no netpols today; test a real document edit.
- `authentik` — PG + redis (intra-ns egress) + internet 443; a mistake locks out every SSO app → do carefully, after Wave A/B.
- `blocky` — upstream DNS (53/853) + LAN serving; special (host-like ETP Local).
- `wireguard` — UDP egress to peers; special.
- `hermes` — internet + API; verify its callers.
- Data plane: `database` (DNS + `garage:3900`), `garage`, `velero` (garage + external S3 443 + API), `cluster-backup`.
- Controllers: `argocd`, `cert-manager`, `cnpg-system`, `system-upgrade`, `longhorn-system`, `metallb-system`, `kube-system` per proposal §3.5.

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
