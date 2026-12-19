# Network

## SSH config

Canonical config is `~/etc/ssh/config` (XDG). `~/.ssh/config` is a thin shim
that only `Include`s two files, in order:

```ssh
~/.orbstack/ssh/config   # OrbStack-managed `orb` host for local Linux VMs
~/etc/ssh/config         # the real config — edit this one
```

Global defaults: `AddKeysToAgent yes`, `StrictHostKeyChecking accept-new`.

### Hosts

| Alias                       | User          | Host / IP          | Port | Key          |
|-----------------------------|---------------|--------------------|------|--------------|
| `oct`                       | `axcelott`    | `oct.dupunk.to`    | 22   | `sweet`      |
| `nov`                       | `axcelott`    | `nov.dupunk.to`    | 22   | `sweet`      |
| `dec`                       | `axcelott`    | `dec.dupunk.to`    | 22   | `sweet`      |
| `feb`                       | `axcelott`    | `feb.dupunk.to`    | 22   | `sweet`      |
| `du`                        | `gitwastaken` | `100.113.201.50`   | 22   | `sweet`      |
| `gh`                        | `git`         | `github.com`       | 22   | `github`     |
| `cb`                        | `git`         | `codeberg.org`     | 22   | `github`     |
| `s11`                       | `robinb`      | `94.124.122.11`    | 22   | `sweet`      |
| `s09`                       | `rboers`      | `94.124.122.9`     | 22   | `sweet`      |
| `s06`                       | `robinb`      | `94.124.122.6`     | 22   | `sweet`      |
| `cobblestone.11networks.nl` | `axcelott`    | `94.124.124.41`    | 22   | `11networks` |
| `mango.maakotheek.nl`       | `maakadmin`   | (default)          | 3872 | `maakotheek` |
| `maakotheek.nl`             | `maakadmin`   | (default)          | 7158 | `maakotheek` |

`nov` and `du` are the **same machine** (`november`, Tailscale `100.113.201.50`),
just different login users: `nov` for interactive shell, `du` for git over SSH.

Tailscale IPs are in the `100.x.x.x` range. bHosted shared servers are in `94.124.122.x`,
and private servers in `94.124.124.x`.

Keys live in `~/.ssh/`: `sweet` (the main personal key, used for all Tailnet +
the `94.124.122.x` boxes), `github`, `11networks`, `maakotheek`, `solis`.

Some `*.dupunk.to` names resolve through `dnz` (see below), so if a node's `dnz` container
is down, its SSH alias hangs. If that is the case, fall back to MagicDNS (`ssh october`)
or a direct `100.x.x.x` or `94.x.x.x` IP.

## Tailscale

The `dupunkto.org` tailnet is shared with three other people (Gijs, Mika, Sem). It has the MagicDNS suffix `tail843f1f.ts.net`.

We have also setup aliases on `*.dupunk.to` using an in-house tool called
`tailmirror`, which creates (public) A-records for devices in our tailnet. The
aliases resolve to the same `100.x` IP range as the `ts.net` hostnames.

For servers two variants exist: `november.dupunk.to` and `nov.dupunk.to`.

Inside the tailnet, split DNS shadows some of these records for `dnz` (see below).

There is also a second tailnet, `support.dupunkto.org`, which we use to remote into devices of friends and family.

### Own devices (`axcelott`)

| Name        | IP                | OS    | Notes                        |
|-------------|-------------------|-------|------------------------------|
| `november`  | `100.113.201.50`  | linux | Synology NAS                 |
| `october`   | `100.93.30.19`    | linux | Beelink (Arch Linux)         |
| `moo`       | `100.116.38.118`  | macOS | personal MacBook             |
| `beta`      | `100.68.104.72`   | macOS | work MacBook                 |
| `lambda`    | `100.81.147.31`   | iOS   | iPhone                       |
| `xi`        | `100.72.128.116`  | iOS   | iPad                         |
| `alpha`     | `100.96.70.16`    | linux | ThinkPad (Alpine Linux)      |
| `delta`     | `100.66.2.82`     | linux | Beelink (Arch Linux)         |
| `zeta`      | ??                | linux | Raspberry Pi (Raspbian)      |

The `delta` and `october` devices are a **single physical machine** with two tailscaled
instances, both in kernel mode (see below).

There are two tagged devices:

| Name        | IP                | Tag           | Notes                           |
|-------------|-------------------|---------------|---------------------------------|
| `omega`     | `100.111.219.21`  | `tag:vpn`     | `vpn` container on nov          |
| `chrono`    | `100.66.18.126`   | `tag:ingress` | TransIP VPS for public ingress  |

### Other members' devices

These belong to other people but are visible/reachable on the tailnet:

- `gijs6`: `december`, `helium`, `lithium`, `sodium`.
- `mika`: `february` `basil`, `chives`, `leeks`, `shallot`.
- `pot`: `june`, `antegria`, `arstotzka`, `kolechia`.

All three are full members.

## Servers, what's what

- **`november`** - my personal server. Reachable as `nov` (shell) or `du` (git).
- **`october`** - my second server. Reachable as `oct` (shell).
- **`december`** — server operated by `gijs6`. Reachable as `dec` (shell).
- **`february`** — server operated by `mika`. Reachable as `feb` (shell).

All four function as exit nodes.

October is on a metered 5G-connection. Prefer not to use it for heavy traffic.

## Lift

`lift` (`~/bin/lift`) is an in-house deployment tool for docker containers and
static files. The `dupunk.to` cluster has three nodes:

| Node  | Host            | Tailscale IP     | Container subnet | Roles            | Location         |
|-------|-----------------|------------------|------------------|------------------|------------------|
| `nov` | `nov.dupunk.to` | `100.113.201.50` | `10.42.1.0/24`   | runner           | Maassluis, NL    |
| `oct` | `oct.dupunk.to` | `100.93.30.19`   | `10.42.2.0/24`   | runner, builder  | Zeist, NL        |
| `dec` | `dec.dupunk.to` | `100.86.248.63`  | `10.42.3.0/24`   | runner, builder  | Schiedam, NL     |

The Clusterfile also lists `chrono` (`chrono.dupunkto.org`, `136.144.165.217`, `10.42.0.0/24`),
the public ingress.

Relevant repositories (remote `du:dupunkto/<name>`):

- `~/projects/personal/cluster`: cluster definition. `Clusterfile` (nodes,
  subnets, roles), `bootstrap.d` (per-node `docker run` definitions),
  `proxy.d` (caddy config), `resolver.d` (dnz config), `secrets.d`.

- `~/projects/personal/caddy`: the caddy image (`ducr.io/dupunkto/caddy`).
- `~/projects/personal/dnz`: the dnz resolver image (`ducr.io/dupunkto/dnz`).

`lift apply` writes the cluster definition to `/etc/lift/` on every node:
`cluster.yml`, `cluster.env` (`NODE`, `NODES`, `NET`), and the `*.d/` directories.

Each node has a docker bridge network `punctual` on its own subnet, and advertises
that subnet as a tailscale subnet route. Nodes accept each other's routes, so
containers talk L3 across nodes without SNAT.

Because peers reach container IPs directly, `punctual` is created with
`com.docker.network.bridge.gateway_mode_ipv4/ipv6=nat-unprotected`. Docker 28+ otherwise
drops forwarded traffic to unpublished container ports (`trusted_host_interfaces` and
`allow-direct-routing` only cover published ports). Outbound traffic is still masqueraded.

### Ingress

Chrono is the public ingress. It runs haproxy (`ingress.d/chrono`), which forwards TLS-encrypted traffic through to `router.<node>.dupunk.to`. It sends a PROXY v2 header.

Chrono is on the tailnet as `tag:ingress` with `--shields-up` and `--accept-routes`, so
the ACLs limit it to ingress traffic. Caddy accepts PROXY headers from chrono's tailnet IPs.

October also has a second ingress path via `hoptober`, frps running on Bunny Magic Containers.

### dnz

Every node runs `dnz` (dnsmasq on host networking, listening on the node's
tailscale IP, `127.0.0.1`, and the `punctual` gateway). It is authoritative for
its own zone `<node>.dupunk.to`, built from the containers on the `punctual` net
(`<container>.<node>.dupunk.to`). It automatically refreshes on docker events.

Containers use their node's `dnz` as resolver (`--dns $IP` in `bootstrap.d`).

`dnz` forwards requests to other nodes to their respective resolvers directly
(skipping Tailscale split-DNS), because not every node (looking at you Synology),
supports using Tailscale as DNS resolver.

It finds peer IPs by resolving `<node>.dupunk.to` (populated by `tailmirror`
in public DNS) through the system resolver. If the system resolver is Tailscale,
resolving the peer IP goes through split DNS to the respective `dnz` instance.

Therefore if an instance is down, the IP for that node cannot be resolved (even
though it is in public DNS). Hence, `dnz` skips peers that do not resolve, and
re-resolves every `REFRESH` seconds (default 60s).

### Split DNS

Configured in the tailscale admin console. Tailnet clients send the lift zones
to the matching node's dnz:

| Zone            | Server           |
|-----------------|------------------|
| `nov.dupunk.to` | `100.113.201.50` |
| `oct.dupunk.to` | `100.93.30.19`   |
| `dec.dupunk.to` | `100.86.248.63`  |

Furthermore `ilysm.fr` is set to `100.113.201.50` (nov) and `decem.be` to
`100.86.248.63` (dec). This is to force traffic to these respective domains through
tailscale, so we can filter on Tailscale client IP in Caddy.

## Dual tailscaled

One Beelink (Arch, hostname `delta`, LAN `192.168.1.91`, WiFi `wlp2s0`) runs
two kernel-mode tailscaled instances in the same network namespace:

| Node      | Unit                     | TUN          | Port  | State dir                 | Routing table |
|-----------|--------------------------|--------------|-------|---------------------------|---------------|
| `delta`   | `tailscaled.service`     | `tailscale0` | 41641 | `/var/lib/tailscale`      | 54            |
| `october` | `tailscaled-alt.service` | `tailscale1` | 41642 | `/var/lib/tailscale-alt`  | 53            |

Query october's instance with `tailscale --socket=/run/tailscale-alt/tailscaled.sock <cmd>`.

`delta` is the machine itself: it owns MagicDNS (`CorpDNS: true`) and all
host-originated tailnet traffic. `october` is the server: lift node, exit node,
advertises `10.42.2.0/24`, accepts routes, `CorpDNS: false`, runs containers.

Both need kernel mode: october for the subnet routing, the exit node and dnz binding
its IP, delta as the host's real tailnet identity.

Both tailscaled instances assume they are along in their netns, and fight over table 52.
This leads to replies leaving through unreachable nodes and dead DNS resolution.

Each instance has therefore gotten its own table, with policy rules ahead of table 52
to pick the TUN. Table 52 isn't used anymore at all.

| Pref | Rule                                                        | Table |
|------|-------------------------------------------------------------|-------|
| 5100 | `fwmark 0x1` (exit-node replies, connmarked on tailscale1)  | 53    |
| 5200 | `from` october's v4/v6, `from 10.42.2.0/24`                 | 53    |
| 5200 | `from` delta's v4/v6                                        | 54    |
| 5260 | `to 10.42.0.0/16` (throw `10.42.2.0/24` back to main)       | 53    |
| 5260 | `to 100.64.0.0/10`, `to fd7a:115c:a1e0::/48`                | 54    |

The `to` rules sit after tailscale's fwmark bypass (5210–5250) so tailscaled's
own wireguard packets still leave via `wlp2s0`.

Files:

- `/usr/local/bin/tailscale-routes <dev> <table> [prefix...]`: per-instance
  table and rules, idempotent. Runs as `ExecStartPost` of both units, so start
  order doesn't matter.

- `/usr/local/bin/tailscale-exit`: october's exit-node NAT/forward/MSS rules,
  `DOCKER-USER` accept, connmark, and the october-specific routing rules. Runs
  from `tailscaled-alt.service.d/exit-node.conf`.

Caveats:

- Host-originated connections to tailnet IPs leave as delta, including dnz's
  queries to its peers. Fine because we do not use ACLs in the tailnet.

## Known issues

- November does not forward subnet traffic in the kernel, so on november connections to containers arrive from the gateway (`10.42.1.1`). Therefore november also accepts proxy headers from `10.42.0.0/16`.