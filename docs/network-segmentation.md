# Network Segmentation

This page lists the networks and the connections allowed between them. How rules are structured is described in the [firewall policy](firewall-policy.md); the rules per interface are listed in [firewall rules](../examples/firewall-rules.md).

## Three layers

1. **OPNsense** between networks. Every rule names source, destination and port; everything else is blocked and logged.
2. **firewalld** on every container host. Web services accept connections only from the reverse proxy's IP. Three ports have one more permitted source each, because their traffic doesn't pass the proxy: the CrowdSec LAPI (OPNsense), Loki (my desktop) and Git over SSH (admin devices).
3. **Podman.** Ports are bound to the host IP instead of `0.0.0.0`, and networks use `isolate`. Since each service user already has its own network namespace, `isolate` adds little security; I set it everywhere for consistency.

## Allowed connections between networks

| From | To | Purpose |
|---|---|---|
| Internet | DMZ (`ctdmz`) | HTTPS to the reverse proxy |
| Internet | Firewall | WireGuard |
| DMZ (`ctdmz`) | SRV (`ctsrv`) | Reverse proxy to the services |
| DMZ (`ctdmz`) | DMZ (`netbird`) | Reverse proxy to NetBird. Both are in the same network, so the traffic doesn't pass OPNsense; firewalld on the VM admits only `ctdmz` |
| DMZ (`ctdmz`) | ADM (`ctadm`) | Reverse proxy to Vaultwarden, Grafana, Gitea; log shipping to Loki; agent to CrowdSec LAPI |
| DMZ (`ctdmz`) | ADM (Wazuh, Checkmk) | Reverse proxy to their web interfaces; agent traffic |
| DMZ (`ctdmz`) | LAN (Proxmox) | Not used at the moment: Proxmox isn't behind the reverse proxy, the rule still exists |
| ADM (Checkmk) | all servers | Agent polling |
| all servers | ADM (Wazuh, Checkmk) | Agent enrollment and events |
| Server networks, LAN servers | PRX (Squid) | Updates; the servers' only way to the internet |
| PRX (Squid) | Internet | Web ports on public addresses, filtered by the domain allowlist |
| LAN, VPN | DMZ (`ctdmz`) | Internal services through the reverse proxy |
| Admin devices, trusted VPN peers | Firewall, Proxmox, all servers | Web interfaces of firewall and hypervisor; SSH |

Because firewalld opens the web interfaces on the container hosts only to the reverse proxy, they are reachable exclusively through it.

## Egress

- All server networks reach the internet only through Squid with a domain allowlist.
- The allowlist is assigned per host: each server reaches only the domains it needs, see [Project 04](../projects/04-squid-per-host-allowlists.md).
- Squid checks the requested hostname, for HTTPS via the CONNECT request. A firewall rule with an FQDN alias would only allow the IP addresses behind a name, and behind a CDN those addresses are shared with many unrelated domains.
- Package repositories (dnf, EPEL) point to fixed servers, so a small number of domains is sufficient.
- Client devices browse directly, because an allowlist would make normal browsing impractical.
