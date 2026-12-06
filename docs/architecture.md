# Architecture

State as of [Project 02](../projects/02-migration-almalinux-podman.md).

![Architecture](architecture.svg)

## Networks

| Network | Purpose | Hosts |
|---|---|---|
| LAN | Clients, NAS, backups | Workstation, NAS, PBS, Proxmox host |
| ADM | Systems with rights over other systems | `ctadm`, Wazuh, Checkmk |
| SRV | Applications without special privileges | `ctsrv` |
| DMZ | Everything reachable directly from the internet | `ctdmz`, `netbird` |
| PRX | Egress proxy | Squid |
| VPN | Remote access | WireGuard on OPNsense, NetBird |

Each network is its own Proxmox bridge with its own interface in OPNsense. OPNsense is the only gateway between the networks and to the internet.

## Container hosts

All container hosts are built the same way:

- AlmaLinux 10, SELinux in enforcing mode
- rootless Podman with `podman-compose`
- one Linux user per service, each with its own subuid and subgid range
- ports bound to the host IP, firewalld only admits the reverse proxy
- package repositories and image pulls through Squid
- Wazuh and Checkmk agents on the host

| Host | Network | Services (one user each) |
|---|---|---|
| `ctdmz` | DMZ | Traefik with CrowdSec agent and AppSec, Alloy |
| `netbird` | DMZ | NetBird server and dashboard, on a VM of its own |
| `ctsrv` | SRV | SearXNG, CouchDB, Paperless-ngx, Immich |
| `ctadm` | ADM | CrowdSec LAPI, Loki + Grafana, Vaultwarden, Gitea |

## Security components

**Reverse proxy:** Traefik on `ctdmz`, rootless under its own user and in its own isolated Podman network.
- Configuration as files: one YAML file per virtual host, so each service can be read, changed and versioned on its own.
- Shared middlewares are collected in one file: the CrowdSec bouncer and the IP allowlist that acts as the ACL. A virtual host only references them.
- Internal services are limited to LAN and VPN by the allowlist middleware (`internal-chain`).
- Public services use `public-chain`: CrowdSec and secure headers. Immich is public, but its router also needs the TLS option `mtls-client`, so a device without a client certificate from my CA is rejected during the TLS handshake.
- Logs are labeled independently of the proxy software, so dashboards survive a future switch.

**CrowdSec:**
- Agent with AppSec on `ctdmz` reads the proxy logs and inspects requests as a WAF
- LAPI on `ctadm` holds the decision database, profiles and allowlist
- Firewall bouncer on OPNsense enforces bans on all ports, not just HTTP
- WAF hits lead to short bans; repeated hits within a week and detected scans lead to permanent ones
- Alerts are sent from the LAPI directly to Loki

**Monitoring and SIEM:**
- Wazuh with agents on every host, including OPNsense, Proxmox and PBS
- Network intrusion detection: Suricata on OPNsense for WAN and DMZ, alerts read by the Wazuh agent on the firewall
- Malware detection: real-time file monitoring with YARA scans on all container hosts, a nightly ClamAV scan on `ctsrv`, findings reported to Wazuh
- Checkmk for availability and resources, with Podman monitoring through the Podman API of each service user
- Security dashboard in Grafana: Alloy ships the proxy logs, CrowdSec the alerts, and Grafana queries active bans directly from the LAPI

**Remote access:** WireGuard on OPNsense for direct connections. NetBird in relay-only mode for networks that block UDP, with OPNsense as routing peer.

**DNS and ad blocking:** Unbound on OPNsense resolves for every network. Blocklists filter ads, trackers and known malicious domains for all devices at once. Unbound validates answers with DNSSEC and sends queries upstream to Quad9 over DNS over TLS, so my internet provider can't read them. Local names are host overrides.
