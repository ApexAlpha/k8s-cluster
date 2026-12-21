# Proposal — default-deny NetworkPolicies (not applied)

**Status: DEFERRED by owner (2026-12-11).** Nothing in this document has been applied. It is to be
delivered one namespace at a time — see §0 before starting.

**Update 2026-12-21:** execution continues in [`2026-12-21-hardening-wave2.md`](2026-12-21-hardening-wave2.md); this document remains the reference for the tier model, YAML blocks and gotchas. Since then `lea-louke` got full default-deny, `emhass` is partial, `nextcloud-redis` has a narrow rule, and `mcp` / `openclaw` / `monitoring` no longer exist.
**Date:** 2026-12-11 · **Scope:** every namespace with workloads, ingress and egress.
**Driver:** [`SECURITY-REVIEW-2026-12-11.md`](../SECURITY-REVIEW-2026-12-11.md) P0-3 — all current
policies are `Ingress`-only, 15 namespaces have none at all, and any compromised pod can reach the API
server, Postgres, Garage, etcd, the LAN and the internet.

---

## 0. Delivery model (owner's constraint, added 2026-12-11)

The blast radius of a wrong policy is "an app silently loses the network", so this is **not** a big-bang
apply. Rules for execution:

1. **One namespace per commit and per ArgoCD sync.** Never a wave at once, even though §5 groups them.
2. **Canary first: `it-tools`.** Nothing depends on it, it is TLS+SSO behind Traefik, and a failure is
   visible as one broken page. Do not proceed until it has run clean for a day.
3. **Observe 24 h between namespaces** for anything with a Job, a cron, or a backup path (media stack,
   cnpg, velero, cluster-backup) — those fail silently on a schedule, not on a page load.
4. **Per-namespace pre-flight** (fill in before writing the YAML):
   - list the pods and their probe ports: `kubectl -n <ns> get pods -o json | jq '.items[].spec.containers[].{name,livenessProbe,readinessProbe}'`
   - any `hostNetwork: true` pod? NetworkPolicy does not apply — say so in the commit and rely on the host
     firewall instead
   - which peers does it actually talk to? Derive from the existing network flows / app config, not from
     guesses; the `database` namespace's existing policies are the ground truth for PG clients
   - which ports must be reachable *from the node* (kubelet probes) — see §6 gotcha 1
5. **Rollback is one command**, so write it in the commit message:
   `kubectl delete netpol default-deny -n <ns>` (then revert the commit; Argo prunes the rest).
6. **Log each namespace** as done in this file (§8 below) with the date and what broke, so the next session
   does not re-derive it.

### Order of namespaces (revised for step-by-step delivery)

| Step | Namespace | Why this position |
|---|---|---|
| 1 | `it-tools` | canary: leaf UI, no peers, no jobs |
| 2 | `cyberchef`, `bentopdf`, `homepage`, `juleshuls` | same shape as the canary |
| 3 | `hermes`, `mcp`, `radar`, `hister`, `shelfmark` | add a PG dependency (egress rule) |
| 4 | `emhass`, `lea-louke`, `trawl`, `openclaw` | already have partial egress rules — reconcile, don't duplicate |
| 5 | `immich`, `audiobookshelf`, `paperless`, `searxng`, `vaultwarden`, `profilarr` | real user traffic, own auth |
| 6 | `media` | wide: 8 apps, hostPorts, 16 pods on the default SA |
| 7 | `frigate`, `wyoming`, `home-assistant` | cameras/mDNS; HA is hostNetwork, so partial only |
| 8 | `nextcloud`, `collabora` | WOPI callback between two namespaces — test an actual document edit |
| 9 | `authentik` | identity: a mistake locks you out of every SSO app |
| 10 | `database`, `garage`, `cluster-backup` | data plane; wait for a successful backup cycle after each |
| 11 | `argocd`, `cert-manager`, `cnpg-system`, `velero`, `system-upgrade` | controllers; breakage shows up as staleness |
| 12 | `kube-system`, `longhorn-system`, `metallb-system` | last, highest risk, most bespoke |

`blocky` is deliberately absent: its pods serve LAN DNS on `ETP: Local`, so policy ingress from
`192.168.1.0/24` on port 53 is the only rule it needs — add it whenever DNS is next touched.

## 1. What NetworkPolicy can and cannot do here

**Can:** isolate pod-to-pod traffic inside the cluster, in both directions, per namespace and per pod.

**Cannot — and this matters for accuracy:**

| Pod | Why netpol does not cover it |
|---|---|
| `media/plex`, `home-assistant/home-assistant` | `hostNetwork: true` — traffic enters the host netns, which the CNI does not police |
| `monitoring/*-node-exporter`, `metallb-system/metallb-speaker`, `velero/node-agent` | `hostNetwork: true` by design |
| `unifi/unifi-os` | privileged with `NET_ADMIN` + host cgroup mount; treat as host-level |
| Garage's S3 endpoints | verify: `ss -tlnp` shows `garage` bound on the node IPs (`3900/3902/3903`); if it is `hostNetwork`, only the host firewall protects it |
| NodePort / LB traffic (`.245`, `.253`, `.254`, `.250`, unifi IPs) | arrives via kube-proxy into the pod netns — **is** policed, so LB services need ingress rules like any other pod |
| kubelet probes | originate from the **node IP**, not a pod — see §6 gotcha 1 |

So this proposal closes the pod-to-pod path. Combined with the host firewall from P1-1, it covers the
whole surface; either alone leaves a hole.

---

## 2. Model: four tiers

Every namespace gets `default-deny` (both directions) plus a small, named set of allows.

| Tier | Namespaces | Ingress from | Egress to |
|---|---|---|---|
| **A — public, own auth** | `media`, `immich`, `nextcloud`, `collabora`, `vaultwarden`, `home-assistant`, `audiobookshelf`, `plex`(hostNet), `juleshuls`, `homepage`, `hermes`, `mcp`, `radar`, `hister`, `shelfmark`, `paperless`, `searxng`, `it-tools`, `cyberchef`, `bentopdf`, `openclaw`, `emhass`, `lea-louke`, `trawl`, `frigate`, `wyoming`, `profilarr`, `blocky`, `wireguard`, `unifi` | Traefik (`.245`) + LAN where the app needs raw ports | DNS, same-ns, `database:5432` if it uses PG, internet 443 if it calls out |
| **B — internal only** | `cluster-backup`, `nc-maintenance` | Traefik (maintenance), or nothing | DNS only (+ Garage for cluster-backup) |
| **C — data plane** | `database`, `garage` | named consumers only | DNS, S3/peers |
| **D — control plane** | `kube-system`, `argocd`, `cert-manager`, `cnpg-system`, `metallb-system`, `longhorn-system`, `velero`, `authentik`, `default`, `kube-node-lease`, `kube-public`, `system-upgrade` | narrow, per component | API server, peers, S3 |

---

## 3. Building blocks (the YAML)

Kubernetes has no shared/global policy object, so these blocks are repeated per namespace. Written as one
file per namespace: `homelab/netpols/<ns>.yaml`, plus a new `homelab/netpols/00-default-deny.yaml` that
contains the deny for every namespace in one place (cheap to review, easy to roll back).

### 3.1 Baseline: deny + DNS + same-namespace

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: {name: default-deny, namespace: <ns>}
spec:
  podSelector: {}
  policyTypes: [Ingress, Egress]
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: {name: allow-dns-egress, namespace: <ns>}
spec:
  podSelector: {}
  policyTypes: [Egress]
  egress:
    - to:
        - namespaceSelector: {matchLabels: {kubernetes.io/metadata.name: kube-system}}
          podSelector: {matchLabels: {k8s-app: kube-dns}}
      ports: [{port: 53, protocol: UDP}, {port: 53, protocol: TCP}]
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: {name: allow-intra-namespace, namespace: <ns>}
spec:
  podSelector: {}
  policyTypes: [Ingress, Egress]
  ingress:
    - from: [{podSelector: {}}]
  egress:
    - to: [{podSelector: {}}]
```

### 3.2 Ingress from Traefik (tier A)

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: {name: allow-traefik-ingress, namespace: <ns>}
spec:
  podSelector: {}            # or the specific app pod
  policyTypes: [Ingress]
  ingress:
    - from:
        - namespaceSelector: {matchLabels: {kubernetes.io/metadata.name: kube-system}}
          podSelector: {matchLabels: {app.kubernetes.io/name: traefik}}
        - ipBlock: {cidr: 192.168.1.0/24}      # kubelet probes + LAN-side callers, see §6.1
      ports: [{port: <appPort>, protocol: TCP}]
```

### 3.3 Database access (tier A → C)

```yaml
# in the client namespace
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: {name: allow-postgres-egress, namespace: <client>}
spec:
  podSelector: {}
  policyTypes: [Egress]
  egress:
    - to:
        - namespaceSelector: {matchLabels: {kubernetes.io/metadata.name: database}}
      ports: [{port: 5432, protocol: TCP}]
```

The existing `database` ingress policies already enumerate the eleven legitimate clients
(`authentik`, `hister`, `immich`, `lea-louke`, `media`, `monitoring`, `nextcloud`, `paperless`,
`vaultwarden`, plus `cnpg-system` for 5432/9187/8000) — keep them as-is, they are correct.

### 3.4 Internet egress, scoped

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: {name: allow-internet-443, namespace: <ns>}
spec:
  podSelector: {}
  policyTypes: [Egress]
  egress:
    - to:
        - ipBlock:
            cidr: 0.0.0.0/0
            except:
              - 10.0.0.0/8        # pod/service CIDR + any VPN
              - 10.42.0.0/16      # pod CIDR
              - 10.43.0.0/16      # service CIDR
              - 192.168.1.0/24    # LAN
              - 169.254.0.0/16
      ports: [{port: 443, protocol: TCP}, {port: 80, protocol: TCP}]
```

Only grant this to namespaces that actually talk to the internet: `media` (indexers, metadata), `immich`
(push notifications), `authentik` (outposts/federation), `cert-manager` (ACME), `argocd` (Git/ghcr),
`nextcloud`, `searxng`, `frigate`, `emhass`, `openclaw`, `hermes`, `mcp`, `shelfmark`, `hister`,
`paperless`, `wyoming`. Deny it by default everywhere else.

### 3.5 Special cases

**`kube-system`** — the highest-risk namespace to lock down, so split by component:
- `kube-dns`: ingress 53/UDP+TCP from every namespace; egress 53 to upstream resolvers (`ipBlock` of the
  resolvers Blocky forwards to, or `0.0.0.0/0` on 53 with the LAN excluded), plus API 6443.
- `traefik`: ingress 80/443 from `0.0.0.0/0` **but** only via the MetalLB pool on the LAN, realistically
  `ipBlock: 192.168.1.0/24`; egress to every app namespace on app ports (a `namespaceSelector: {}` egress
  with port restrictions), egress to `authentik:9000` for forwardAuth, egress to `kube-dns`.
- `metrics-server`, `sealed-secrets-controller`: ingress from API server (443/8080), egress to API.
- `headlamp`: ingress from traefik only.
- Leave `kube-proxy`/`kubelet`/`apiserver` (host processes) alone.

**`longhorn-system`**:
- `instance-manager`: ingress 10000-10003 TCP+UDP from `namespaceSelector: longhorn-system` (rebuild/replica
  traffic is node-to-node, so also an `ipBlock` of the three node IPs `/32`).
- `longhorn-manager`: egress to API 6443 + ingress from `longhorn-system` on 9500.
- `csi-plugin` (privileged, hostPath): ingress from kubelet — `ipBlock: 192.168.1.0/24` on 10250 egress
  from the node; in practice leave the CSI DaemonSet unrestricted and note why.
- `longhorn-admission-webhook`: ingress 9502 from the API server (`ipBlock` node IPs).

**`database`** — keep the 11 existing ingress policies; add egress to `garage:3900` (WAL archive) and DNS.

**`garage`** — ingress 3900 from `database`, `velero`, `cluster-backup`, `longhorn-system` (backup target
if enabled), and from `kube-system/traefik` (external S3 host); egress to DNS and its peers.

**`velero`** — ingress 8085 from `kube-system/traefik` only (UI is not exposed today — keep it that way);
egress to API 6443, `garage:3900`, external S3 443, and to `longhorn-system` if using snapshots.

**`cert-manager`** — ingress 443 on the webhook from the API server; egress 443 to Let's Encrypt + 53.

**`authentik`** — ingress 9000/9443 from `kube-system/traefik` (forwardAuth and OIDC callbacks) and from
`0.0.0.0/0` only if you ever need external outposts; egress to `database:5432`, `authentik` redis 6379,
DNS, 443 internet.

**`argocd`** — ingress 80/443 from `kube-system/traefik`; egress to API 6443, 443 to GitHub/ghcr/charts
(repo-server), DNS. Redis and repo-server get same-namespace only.

**`monitoring`** (if it survives the cleanup, else skip) — egress to every namespace on the metrics ports;
ingress 9090/3100 from `kube-system/traefik` only.

**`frigate`** — ingress 8554 from `ipBlock: 192.168.1.0/24` (cameras); egress to HA 8123 via `home-assistant`
namespace, 443 internet for notifications, DNS.

**`nc-maintenance`** — ingress from Traefik only; egress DNS only.

---

## 4. Per-namespace checklist

For every namespace in tier A/B, apply exactly these names, in this order, in one commit:

1. `default-deny` (both directions)
2. `allow-dns-egress`
3. `allow-intra-namespace`
4. `allow-traefik-ingress` (port = the app's Service port)
5. `allow-postgres-egress` (only if it uses the shared PG)
6. `allow-internet-443` (only if it calls out)
7. app-specific peer rules (e.g. `immich` → `immich-redis:6379`, `media` → `plex:32400`,
   `nextcloud` → `collabora:9980`)

Namespace label used by the selectors: `kubernetes.io/metadata.name` — set automatically by the API server
since 1.21, so no extra labelling is needed.

---

## 5. Rollout — five waves, each verifiable

| Wave | Namespaces | Why first | Verify |
|---|---|---|---|
| 1 | `hermes`, `mcp`, `radar`, `hister`, `shelfmark`, `it-tools`, `cyberchef`, `bentopdf`, `openclaw`, `emhass`, `lea-louke`, `trawl`, `homepage`, `juleshuls` | leaf apps, no DB dependency beyond PG, instantly visible if broken | page loads through SSO; pod logs free of connection errors |
| 2 | `media`, `immich`, `audiobookshelf`, `paperless`, `searxng`, `vaultwarden`, `nextcloud`, `collabora`, `wyoming`, `frigate`, `profilarr` | real traffic, media stack talks to many peers | Sonarr/Radarr "Test" buttons, Immich upload, Nextcloud+Collabora edit, Frigate camera feed |
| 3 | `authentik`, `database`, `garage`, `cluster-backup` | identity + data plane; a mistake here logs everyone out or stops backups | OIDC login round-trip; `kubectl cnpg status`; one manual Garage→S3 sync |
| 4 | `argocd`, `cert-manager`, `cnpg-system`, `velero`, `system-upgrade` | controllers; breakage shows up as stale sync, not an outage | `argocd app sync` a no-op change; cert renewal dry-run; a Velero backup completes |
| 5 | `kube-system`, `longhorn-system`, `metallb-system` | last, highest blast radius, most bespoke | DNS from a pod, Longhorn volume attach after pod restart, LB IP still owned |

Between waves: run the negative test — `kubectl run nettest -n <ns> --rm -it --image=nicolaka/netshoot --
sh -c 'nc -zv -w2 postgres-shared-rw.database 5432; nc -zv -w2 1.1.1.1 443; nc -zv -w2 10.43.0.1 443'`
and confirm the expected mix of open/closed.

**Rollback:** every policy is additive except `default-deny`; `kubectl delete netpol default-deny -n <ns>`
restores the previous behaviour in seconds. Since it is GitOps, revert the commit *and* delete the live
`default-deny` if Argo's prune lag is unacceptable during an incident.

---

## 6. Gotchas, in the order they will bite

1. **Kubelet probes come from the node.** With `default-deny` ingress, liveness/readiness probes from the
   node IP can be dropped (k3s uses kube-router; behaviour depends on the CNI's node-traffic handling).
   Symptom: pods flap `Unhealthy` with no application error. Mitigation: include
   `ipBlock: {cidr: 192.168.1.0/24}` on the probe port — ugly but effective — or switch probes to a port
   the policy allows. Test with one namespace before wave 2.
2. **`externalTrafficPolicy: Local` services** (Traefik, Blocky, UniFi) still need ingress rules on the pod
   port; kube-proxy DNATs into the pod netns, so the source IP is the *client* IP, not the node. The
   `192.168.1.0/24` allow covers it; do not assume "it's a LoadBalancer, so it's exempt".
3. **CNPG's operator needs 8000/9187** from `cnpg-system`, and the pooler 5432 intra-namespace — both
   already covered by the existing `database` policies, do not remove them.
4. **Longhorn replica traffic is node-to-node on 10000-10003**, not pod-to-pod names. Use
   `namespaceSelector: longhorn-system` *plus* an `ipBlock` with the three node IPs, or volume rebuilds
   stall in `degraded` and you will blame disk instead of policy.
5. **`--providers.kubernetescrd.allowCrossNamespace=true`** in Traefik means a namespace can publish
   another namespace's Service. Netpol will not distinguish those flows (Traefik is the source for both).
   Fix the Traefik setting as well, or this whole exercise has a bypass.
6. **Empty `podSelector: {}` in a `to:` clause matches the whole cluster.** Easy to write by accident —
   the egress rule then allows everything. Always pair a `namespaceSelector` with a `podSelector` when you
   mean "one workload".
7. **kube-dns label drift**: k3s labels CoreDNS `k8s-app=kube-dns`; the HA CoreDNS Deployment here is
   `coredns-ha`. If you select on `k8s-app: kube-dns` you may miss pods. Select on the namespace plus
   port 53 instead, or label both.
8. **`monitoring` currently scrapes everything.** If it is removed before this lands, delete those rules
   from the plan rather than carrying dead policy.

---

## 7. Effort

Wave 1–2: ~3 h (mostly writing 60-ish repetitive objects — generate them from a template with a script
rather than by hand). Wave 3: ~1 h. Wave 4: ~1 h. Wave 5: ~2 h with careful testing.
Total ≈ 1 working day, plus a week of observation.

---

## 8. Progress log

| Date | Namespace | Result / notes |
|---|---|---|
| — | — | not started (deferred) |

---
