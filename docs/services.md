# Services

| Service | Purpose | Host / user | Network | Reachable from |
|---|---|---|---|---|
| OPNsense | Firewall, routing, DNS, NTP, DHCP, CrowdSec firewall bouncer, Suricata IDS | own VM | all | internal |
| Squid | Egress proxy with domain allowlist | own LXC | PRX | server networks |
| Traefik | Reverse proxy, certificates, ACL middleware | `ctdmz` / `traefik` | DMZ | public |
| CrowdSec agent + AppSec | Log analysis, WAF | `ctdmz` / `traefik` | DMZ | local only |
| Alloy | Ships proxy logs to Loki | `ctdmz` / `traefik` | DMZ | – |
| CrowdSec LAPI | Decision database, bans | `ctadm` / `crowdsec` | ADM | reverse proxy, OPNsense |
| Loki + Grafana | Security dashboard | `ctadm` / `secmon` | ADM | internal |
| Vaultwarden | Password vault | `ctadm` / `vaultwarden` | ADM | internal |
| NetBird | Mesh VPN, management + relay | `netbird` VM / `netbird` | DMZ | peer endpoints public via proxy; dashboard, API and login internal |
| Gitea | Git server | `ctadm` / `gitea` | ADM | internal; Git over SSH goes to the host directly |
| Wazuh | SIEM, agents on every host | own VM | ADM | internal |
| Checkmk | Availability, resources, Podman | own VM (AlmaLinux) | ADM | internal |
| SearXNG | Metasearch | `ctsrv` / `searxng` | SRV | internal |
| CouchDB | Obsidian sync | `ctsrv` / `couchdb` | SRV | internal |
| Paperless-ngx | Document management | `ctsrv` / `paperless` | SRV | internal |
| Immich | Photo management | `ctsrv` / `immich` | SRV | public, client certificate required |
| PBS | Backups | own host | LAN | internal |

"Internal" means reachable from LAN and VPN only, enforced by the IP allowlist middleware in the reverse proxy.

"Client certificate required" means that Traefik completes the TLS handshake only if the client presents a certificate issued by my own client CA. Without one, the request never reaches the service.
