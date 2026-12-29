# Services

Every container service runs rootless under its own Linux user. On `ctdmz`, Traefik, the CrowdSec agent and Alloy form one stack and share a user, which is a [known limitation](design-decisions.md#one-linux-user-per-service).

| Service | Purpose | Host | Network | Reachable from |
|---|---|---|---|---|
| OPNsense | Firewall, routing, DNS, NTP, DHCP, CrowdSec firewall bouncer, Suricata IDS | own VM | all | internal |
| Squid | Egress proxy with domain allowlist | own LXC | PRX | server networks |
| Traefik | Reverse proxy, certificates, ACL middleware | `ctdmz` | DMZ | public |
| CrowdSec agent + AppSec | Log analysis, WAF | `ctdmz` | DMZ | local only |
| Alloy | Ships proxy logs to Loki | `ctdmz` | DMZ | – |
| Alloy (desktop) | Ships the metrics of the documentation runs to Loki | my desktop | LAN | – |
| CrowdSec LAPI | Decision database, bans | `ctadm` | ADM | reverse proxy, OPNsense |
| Loki + Grafana | Security dashboard, benchmark of the documentation agent | `ctadm` | ADM | internal |
| Vaultwarden | Password vault | `ctadm` | ADM | internal |
| NetBird | Mesh VPN, management + relay | own VM | DMZ | peer endpoints public via proxy; dashboard, API and login internal |
| Gitea | Git server | `ctadm` | ADM | internal; Git over SSH goes to the host directly |
| Wazuh | SIEM, agents on every host | own VM | ADM | internal |
| Checkmk | Availability, resources, Podman | own VM (AlmaLinux) | ADM | internal |
| SearXNG | Metasearch | `ctsrv` | SRV | internal |
| CouchDB | Obsidian sync | `ctsrv` | SRV | internal |
| Paperless-ngx | Document management | `ctsrv` | SRV | internal |
| Immich | Photo management | `ctsrv` | SRV | public, client certificate required |
| PBS | Backups | own host | LAN | internal |

"Internal" means reachable from LAN and VPN only, enforced by the IP allowlist middleware in the reverse proxy.

"Client certificate required" means that Traefik completes the TLS handshake only if the client presents a certificate issued by my own client CA. Without one, the request never reaches the service.
