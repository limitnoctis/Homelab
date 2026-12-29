# Architecture

This page shows the current state. How it came about is described in the [projects](../README.md#projects).

![Architecture](architecture.svg)

## Networks

| Network | Purpose | Hosts |
|---|---|---|
| LAN | Clients, NAS, backups | Workstation, NAS, PBS, Proxmox host |
| ADM | Systems with privileges over other systems | `ctadm`, Wazuh, Checkmk |
| SRV | Applications without special privileges | `ctsrv` |
| DMZ | Everything reachable directly from the internet | `ctdmz`, `netbird` |
| PRX | Egress proxy | Squid |
| VPN | Remote access | WireGuard on OPNsense, NetBird |

Each network has its own Proxmox bridge and its own interface in OPNsense. OPNsense is the only gateway between the networks and to the internet.

## Container hosts

All container hosts share the same build:

- AlmaLinux 10, SELinux in enforcing mode
- rootless Podman with `podman-compose`
- one Linux user per service, each with its own subuid and subgid range. Containers that form one stack share a user
- ports bound to the host IP; firewalld admits only the reverse proxy, with a few [exceptions](network-segmentation.md#three-layers) for a single source each
- package repositories and image pulls through Squid
- Wazuh and Checkmk agents on the host

| Host | Network | Services |
|---|---|---|
| `ctdmz` | DMZ | Traefik, CrowdSec agent with AppSec and Alloy as one stack under one user |
| `netbird` | DMZ | NetBird server and dashboard, on a dedicated VM |
| `ctsrv` | SRV | SearXNG, CouchDB, Paperless-ngx, Immich |
| `ctadm` | ADM | CrowdSec LAPI, Loki + Grafana, Vaultwarden, Gitea |

## Security components

**Reverse proxy:** Traefik on `ctdmz`, rootless under its own user and in its own isolated Podman network.
- Configuration as files: one YAML file per virtual host, so each service can be read, changed and versioned independently.
- Shared middlewares are defined in one file: the CrowdSec bouncer and the IP allowlist that serves as the ACL. A virtual host only references them.
- Internal services are restricted to LAN and VPN by the allowlist middleware (`internal-chain`).
- Public services use `public-chain`: CrowdSec and secure headers. Immich is public, but its router additionally requires the TLS option `mtls-client`, so a device without a client certificate from my CA is rejected during the TLS handshake.
- Logs are labeled independently of the proxy software, so dashboards survive a future switch.

**CrowdSec:**
- the agent with AppSec on `ctdmz` reads the proxy logs and inspects requests as a WAF
- the LAPI on `ctadm` holds the decision database, profiles and allowlist
- the firewall bouncer on OPNsense enforces bans on all ports, not just HTTP
- WAF hits trigger short bans; repeated hits within a week and detected scans trigger permanent bans
- alerts are sent from the LAPI directly to Loki

**Monitoring and SIEM:**
- Wazuh with agents on every host, including OPNsense, Proxmox and PBS
- network intrusion detection: Suricata on OPNsense for WAN and DMZ, with alerts read by the Wazuh agent on the firewall
- malware detection: real-time file monitoring with YARA scans on `ctdmz`, `ctadm` and `ctsrv` (`netbird` will follow) and a nightly ClamAV scan on `ctsrv`, with findings reported to Wazuh
- Checkmk for availability and resources, with Podman monitoring through the Podman API of each service user
- a security dashboard in Grafana: Alloy ships the proxy logs, CrowdSec sends its alerts, and Grafana queries active bans directly from the LAPI
- a second, separate dashboard for the [runs of my AI agents](local-ai/runs-and-benchmark.md#benchmark-dashboard)
- hardening of Loki: it has no login of its own, and with retention enabled, its [deletion API](https://grafana.com/docs/loki/latest/operations/storage/logs-deletion/) is active by default. Any host that can reach Loki could have deleted logs, including the reverse proxy in the DMZ. The API is disabled (`deletion_mode: disabled`), so an attacker on that host can't remove their traces from the logs already shipped. They could still read logs and write new ones; the firewall limits access to the reverse proxy and my desktop

**Remote access:** WireGuard on OPNsense for direct connections; NetBird in relay-only mode for networks that block UDP, with OPNsense as routing peer.

**DNS and ad blocking:** Unbound on OPNsense resolves for every network. Blocklists filter ads, trackers and known malicious domains for all devices at once. Unbound validates responses with DNSSEC and forwards queries to Quad9 over DNS over TLS, so my internet provider can't read them. Local names are defined as host overrides.
