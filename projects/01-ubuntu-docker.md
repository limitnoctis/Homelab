# Project 01 – Segmented Homelab with Ubuntu and Docker

**Status:** Superseded by [Project 02](02-migration-almalinux-podman.md)
**Period:** until October 2026

## Goal

A homelab for learning and self-hosting, built on the [principles](../docs/principles.md): privilege-based zones, explicit allow rules only, and no permanent internet access for servers.

## Setup

![Architecture of Project 01](../docs/architecture-v1.svg)

- **Hypervisor and firewall:** Proxmox VE, OPNsense as the only gateway, each network on its own bridge.
- **Containers:** one Ubuntu VM with Docker per network.
- **DNS and ad blocking:** clients queried Unbound on OPNsense, which forwarded to a Pi-hole in the admin network for ad and tracker blocking. Pi-hole passed the queries on to public resolvers over plain, unencrypted DNS.
- **Reverse proxy:** NPMplus in the DMZ with a wildcard certificate via DNS-01; internal services were reachable from LAN and VPN only.
- **Intrusion prevention:** CrowdSec with a central LAPI on the reverse proxy. The firewall bouncer on OPNsense enforced bans on all ports, and AppSec acted as a WAF inside NPMplus.
- **Monitoring:** Wazuh with agents on every host, Checkmk, and a custom security dashboard built on Loki and Grafana.
- **Egress:** no permanent internet access for servers. For updates, I temporarily enabled a rule for outbound TCP 80 and 443 and disabled it again afterwards.
- **Remote access:** WireGuard on OPNsense. My vocational school's network blocks UDP, so I added NetBird in relay-only mode over port 443. It is self-hosted, so the device list, keys and access rules aren't held by a third party.

## What worked well

- segmentation with explicit allow rules, each specifying source IP and port
- no server had permanent internet access
- CrowdSec bans were enforced centrally at the firewall, not only at the proxy
- every host sent its logs to Wazuh

## Weaknesses that led to Project 02

A review revealed weaknesses that network segmentation alone couldn't address:

1. **Rootful Docker.** A container escape meant root on the VM.
2. **All services under one user.** A compromised container could have accessed the data of all other containers.
3. **Keys in the DMZ.** The NetBird server and the CrowdSec LAPI ran on the most exposed system, contrary to my own principles.
4. **No mandatory access control.** Containers had no SELinux isolation.
5. **Egress by manual switch.** While the update rule was active, every domain was reachable. Forgetting to disable it would have left egress open permanently.
6. **False positives in Wazuh.** On Ubuntu 26.04, real findings were buried among kernel CVE reports.
7. **Plain-text DNS.** Every query left the network unencrypted, so my internet provider could see which domains each device resolved. The DNS chain also had one more hop than necessary. I fixed this one first, before the migration, see [Pi-hole replaced by Unbound](../docs/design-decisions.md#pi-hole-replaced-by-unbound-blocklists-and-dns-over-tls).
