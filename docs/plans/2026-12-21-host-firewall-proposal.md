# Host firewall proposal — 3-node k3s cluster

Status: **proposal only, nothing applied.** 2026-12-21.

## Goal

Add a host-level inbound firewall on `k3s-home` (192.168.1.228), `k3s-home-2` (192.168.1.203)
and `k3s-nuc` (192.168.1.230) so that only explicitly needed traffic reaches node IPs and
host-networked services. NetworkPolicies stay the tool for pod-to-pod traffic; this closes the
host plane that NetworkPolicy cannot see.

## Why NetworkPolicy is not enough

- NetworkPolicy does not apply to `hostNetwork` pods: `home-assistant` (8123), `media/plex`
  (32400, 32410, 32412-32414), the three `metallb-system/metallb-speaker` pods (7946, 9120).
- It does not cover host processes on the nodes (k3s apiserver 6443, etcd 2379/2380, kubelet
  10250, `ser2net` 2001 on the NUC, `rpcbind` 111, host `garage.service`, systemd-resolved).
- NodePorts and MetalLB VIPs are kube-proxy/pod traffic in the forward path; `hostPort` pods
  (frigate 8555, qbittorrent 51414, transmission 51413) are DNAT'd before reaching pods.
- The nodes currently have **no `nft` or `iptables` binaries installed at all** (Ubuntu
  24.04.5); `nftables` has to be installed before any rules can be loaded.

## Observed listeners (2026-12-21, `ss -tulpn` captured via the read-only `hermes` key)

### All nodes

| Port / proto | Owner | Needed from | Action in plan |
|---|---|---|---|
| 22/tcp | sshd | admin hosts only | allow from `ADMIN_HOSTS` |
| 111/udp+tcp | rpcbind | NFSv4 mounts in use (`vers=4.1`) do not need rpcbind | disable service or block from LAN |
| 6443/tcp | kube-apiserver (k3s) | nodes, pods (service DNAT), admin kubectl | allow nodes + pods CIDRs + ADMIN_HOSTS |
| 6444/tcp | k3s supervisor (localhost only) | local | no rule (bound 127.0.0.1) |
| 10250/tcp | kubelet | nodes, API/metrics | allow nodes + pods CIDRs |
| 2379-2380/tcp | etcd on node IPs (+ 2381/2382 localhost) | nodes only | allow `@nodes` only |
| 10248/10249/10256-10259/tcp | k3s internal health/metrics (localhost) | local | no rule |
| 9120/tcp, 7946/tcp+udp | metallb speaker (hostNetwork, memberlist) | nodes only | allow `@nodes` |
| 8472/udp | flannel VXLAN | nodes only | allow `@nodes` |
| 30112, 31030, 31438, 31531, 31801, 32139, 32196/tcp | k3s/kube-proxy HTTP health-check listeners for LoadBalancer `externalTrafficPolicy: Local` services (return 200; not used by MetalLB L2) | nobody external | block from LAN (or leave if unsure; harmless healthz) |
| 68/udp | systemd-networkd DHCP client | LAN DHCP | allow udp dport 68 |
| 53/udp+tcp (127.0.0.53/54) | systemd-resolved | local | no rule |

NodePorts are handled by kube-proxy DNAT and therefore hit the **forward** chain, not input:
blocky 30448/32613, home-assistant 30420, traefik 32369/31334, unifi-os 31462/31255/32692/31820.
They are reachable from the LAN today on every node IP unless the service sets
`allocateLoadBalancerNodePorts: false` (separate k8s change, recommended later).
MetalLB VIPs (.245-.254) are likewise DNAT/forward; they are not filtered by the host input chain.

### k3s-home (192.168.1.228) — extra host listeners
- `ser2net` not here; `rpcbind` yes; **`garage.service`** host unit (systemd, pid ~948, ports
  3900-3903) still running — duplicate of the in-cluster `garage` pod (`garage-s3.garage.svc` →
  10.42.1.99:3900, which CNPG uses). Candidate to stop/remove like the legacy UniFi package.
- Plex hostNetwork listeners (32400, 32410, 32412-32414, 1900/1901, 58840 etc.) — actually
  scheduled on k3s-nuc; check with `ss`/`kubectl` before tightening.

### k3s-home-2 (192.168.1.203) — extra host listeners
- Plex/Pod host listeners only; no special host daemon observed besides rpcbind.
- Hosts the only active NFS PVC mounts (`192.168.1.192`, NFSv4.1) — output traffic, no inbound
  rule needed except established/related.

### k3s-nuc (192.168.1.230) — extra host listeners
| Port / proto | Owner | Needed from | Action |
|---|---|---|---|
| 8123/tcp + hostPort | home-assistant (hostNetwork) | LAN (browser, device integrations) + Traefik pod | allow LAN 192.168.1.0/24 |
| 32400/tcp, 32410, 32412-32414/udp | Plex (hostNetwork) | LAN clients (+ optionally WAN? no) | allow LAN 192.168.1.0/24 |
| 1900/udp, 5353/udp, 1901 | HA/Plex discovery/mDNS | LAN | allow LAN (multicast/SSDP) or drop if unused |
| 18555/tcp (go2rtc), 8555 hostPort | frigate pod (hostPort = forward/DNAT) | LAN if using WebRTC direct | allow LAN 8555/tcp+udp if needed; 18555 only if direct go2rtc access is used |
| 2001/tcp on 192.168.1.230 (127.0.0.1 also) | ser2net serial console | admin host only | allow `ADMIN_HOSTS` only, or disable |
| 3900-3903 | **host `garage.service`** (duplicate) | — | same decision as k3s-home; prefer removing host unit |
| 6054, 60506, 53348, 8123 | python3 (frigate / HA support) | LAN only if used | allow LAN or block; verify |
| 111 | rpcbind | unused (NFSv4) | disable |

## Design

- Tool: **nftables** (`apt install nftables`; Ubuntu 24.04). Do not use ufw's implicit rules.
- One table `inet nodefw`, chain `input` with `type filter hook input priority 0; policy drop;`.
  Leave the `forward` and `output` chains untouched (kube-proxy/MetalLB/CNI NAT lives in other
  tables and in forward; dropping input must not alter pod networking).
- Sets: `nodes = { 192.168.1.228, 192.168.1.203, 192.168.1.230 }`,
  `admin = { 192.168.1.188 }` (Hermes host; add admin workstation/VLAN explicitly),
  `lan = 192.168.1.0/24`, `pod_cidr = 10.42.0.0/16`, `svc_cidr = 10.43.0.0/16`.
- Skeleton (stored as `/etc/nftables.d/10-nodefw.nft`, included from `/etc/nftables.conf`):

```nft
table inet nodefw {
  set nodes { type ipv4_addr; elements = { 192.168.1.228, 192.168.1.203, 192.168.1.230 } }
  set admin { type ipv4_addr; elements = { 192.168.1.188 } }

  chain input {
    type filter hook input priority 0; policy drop;

    iifname "lo" accept
    ct state established,related accept
    ct state invalid drop

    # IPv4 ICMP + IPv6 neighbour discovery (if IPv6 stays enabled)
    ip protocol icmp accept
    icmpv6 type { nd-neighbor-solicit, nd-neighbor-advert, nd-router-advert, nd-router-solicit } accept

    # Admin access
    ip saddr @admin tcp dport 22 accept
    ip saddr @admin tcp dport 2001 accept        # ser2net, if kept

    # Cluster node plane (trust boundary inside the cluster)
    ip saddr @nodes accept
    # Cluster pods -> API/kubelet (service DNAT lands on node :6443 / :10250)
    ip saddr 10.42.0.0/16 tcp dport { 6443, 10250 } accept
    ip saddr 10.43.0.0/16 tcp dport { 6443, 10250 } accept
    # save DHCP client
    udp dport 68 accept

    # LAN -> hostNetwork workloads (adjust per node/port list above)
    ip saddr 192.168.1.0/24 tcp dport { 8123, 32400 } accept
    ip saddr 192.168.1.0/24 udp dport { 32410, 32412, 32413, 32414, 5353, 1900 } accept
    ip saddr 192.168.1.0/24 tcp dport { 8555 } accept
    ip saddr 192.168.1.0/24 udp dport { 8555 } accept

    # DMZ-less friendly: rate-limited ICMPv4 ping from LAN
    # (duplicate of icmp accept above; drop if you do not want LAN ping)

    # default: drop and log (rate-limited)
    limit rate 5/second log prefix "nodefw-drop: " level info
  }
}
```

- The `@nodes` "accept all" rule is intentionally broad first pass (etcd client/peer, kubelet,
  flannel VXLAN, MetalLB memberlist, internal k3s ports). A later pass can enumerate
  `6443, 2379-2380, 10250, 7946 tcp/udp, 8472 udp`; do not do that in the first rollout.
- IPv6: nodes only use link-local; either disable IPv6 on the node interfaces (simplest) or
  mirror the rules in an `inet` chain for v6; the skeleton allows only ND and drops the rest.
- Kube-proxy/MetalLB are not affected by input filtering because service traffic is DNATed in
  `prerouting`/`forward`; pod egress is already governed by NetworkPolicy.
- Do not enable `nftables.service` with a stock empty `/etc/nftables.conf`; keep the nodefw
  snippet loaded by a small `systemd` oneshot unit and include it in `/etc/nftables.conf`.

## Rollout procedure (safe, one node at a time)

1. **Pre-flight (read-only):** snapshot `sudo ss -tulpn` on each node to `/tmp/ss-before.txt`; record
   Proxmox console access for all 3 nodes (rollback path if SSH/API breaks).
2. **Install nftables** on all 3 (`sudo apt-get install -y nftables`); verify `nft list tables`
   is empty/none; no service changes yet.
3. **Stage rules** in `/etc/nftables.d/10-nodefw.nft` and a unit `nodefw.service` (oneshot
   `nft -f`), but do not enable it.
4. **Canary on `k3s-home-2`** (least services):
   - load with auto-revert:
     ```
     sudo systemd-run --on-active=180s --unit=nodefw-revert /bin/sh -c 'nft flush table inet nodefw'
     sudo nft -f /etc/nftables.d/10-nodefw.nft
     ```
   - in parallel (new terminal) verify: `kubectl get nodes --request-timeout=5s`,
     `kubectl -n kube-system get pods`, `curl -sk https://tools.k8s.hu.ls/` (302), DNS from a
     LAN host via `dig @192.168.1.253 example.com`, ssh `hermes@192.168.1.203` key login,
     existing NFS mount I/O, `kured`/metric-server still healthy; `kubectl -n argocd get app`.
   - if all good: `sudo systemctl stop nodefw-revert.timer` (cancel) and enable `nodefw.service`.
   - if anything fails: wait for auto-revert, or immediate `sudo nft flush table inet nodefw`;
     record which rule blocked it from the dropped log.
5. **Repeat on `k3s-home`**, checking API/etcd quorum (3 nodes), Argo sync, UI; then **`k3s-nuc`**
   (HA/Plex/frigate/UniFi/MetalLB traffic checks).
6. **Persist:** `systemctl enable nodefw.service`; put the exact nft file + unit in the repo as
   documentation (nodes are not GitOps-managed; apply manually or later via Ansible).
7. **Validation after all nodes:** external host app probe matrix (same as security review),
   `dig @.253/.254`, `curl https://unifi.k8s.hu.ls/` (200), HA 8123, Plex 32400, Plex clients
   stream, qBittorrent/transmission peers, frigate WebRTC 8555, wireguard (if any), Velero/CNPG
   backups next night, kured next 04:00 reboot.

## Rollback

- Immediate: `sudo nft flush table inet nodefw` (no reboot needed; fails open).
- Remove the `nodefw.service` unit / comment the include in `/etc/nftables.conf`; reboot node
  returns to current state (no firewall). Keep Proxmox console as out-of-band path.

## Decisions needed before implementing

1. `ADMIN_HOSTS` set for SSH/ser2net (Hermes host 192.168.1.188 + your workstation IP/VLAN?).
2. Keep or disable `ser2net` on the NUC (`:2001` serial console) and `rpcbind` on all nodes
   (NFSv4 only → safe to disable; no NFSv3 mounts found).
3. Host `garage.service` on `k3s-home` + `k3s-nuc` is still active and duplicates the cluster
   Garage pod (`garage-s3.garage.svc` → pod 10.42.1.99). Remove the host unit (like legacy
   UniFi) or keep? It currently listens on 3900-3903 on node IPs.
4. Plex direct ports: 32400 only, or also GDM 32410/32412-32414 + DLNA 1901 for LAN discovery?
5. Plex/HA on LAN need `8123`/`32400`; confirm no other hostNetwork ports are in use.
6. `ddclient`/DHCP: allow UDP 68 from LAN (assumed yes).
7. IPv6: disable on nodes or mirror rules. (Nodes currently only link-local.)
8. Later k8s change: set `allocateLoadBalancerNodePorts: false` on LoadBalancer services so
   NodePorts 30xxx-32xxx disappear from node IPs (they are forward-chain DNAT today).
9. Should the healthCheckNodePort listeners (30112 etc.) be blocked or left? They are harmless
   kube-proxy HTTP 200 endpoints; blocking is safe with MetalLB L2.
