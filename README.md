# Homelab – Security-Focused Self-Hosting

A homelab that I plan, build and operate myself, with a focus on network segmentation, least privilege and early attack detection.

Each project documents what I built, why I made each decision, which trade-offs I accepted and what went wrong along the way.

> **Scope:** This is a personal learning lab running on my own hardware, not production infrastructure. Domains, IP addresses, credentials and other identifying details have been removed or replaced with placeholders.

> **How I work:** I work and learn with AI. It writes the code and the configuration changes, and it generates these pages from the documents in which I have it record my work. I decide how each part works, test every step on my own hosts and review what is published. See [Working method](docs/principles.md#working-method).

## Projects

| # | Project | What it shows | Status |
|---|---|---|---|
| 01 | [Segmented homelab with Ubuntu and Docker](projects/01-ubuntu-docker.md) | Privilege-based network segmentation with OPNsense, a reverse proxy with WAF, CrowdSec bans enforced at the firewall, Wazuh and Checkmk on every host, and a self-hosted VPN for networks that block UDP | Superseded by 02 |
| 02 | [Migration to AlmaLinux and rootless Podman](projects/02-migration-almalinux-podman.md) | Identifying and fixing weaknesses in my own setup: rootless containers with SELinux, one Linux user per service, egress through an allowlisting proxy, keys moved out of the DMZ, and data migration between UID ranges without reassigning permissions | Done |
| 03 | [Local AI](projects/03-local-ai-strata.md) | Getting reliable work out of a small model on my own GPU: agents contained by the operating system, programs that check them, and a cloud model that never sees private data. Measured and improved from about 12 hours per run to 3 | In progress |
| 04 | [Per-host egress allowlists](projects/04-squid-per-host-allowlists.md) | Least privilege for outbound traffic: each server can reach only the domains it actually needs, instead of all servers sharing one allowlist | Done |
| 05 | Notification server for bans | Self-hosted push notifications (ntfy) whenever CrowdSec bans an IP, so attacks are noticed immediately rather than later in a dashboard | Planned |
| 06 | [SIEM: malware and network intrusion detection](projects/06-siem-wazuh.md) | Wazuh as the central SIEM: Suricata on the firewall for WAN and DMZ, real-time YARA scans of new and changed files on every container host, and nightly ClamAV scans wherever external files are stored | In progress |
| 07 | [Automation with Ansible](projects/07-automation-ansible.md) | From a new VM to a monitored host that updates itself: one order of playbooks for AlmaLinux, Debian and Ubuntu, a separate encrypted password per host, and no permanent server that holds access to everything | In progress |
| 08 | [Private client CA](projects/08-client-ca.md) | My own CA with an offline root on an encrypted USB stick. Services can be exposed publicly while remaining accessible only to devices with my certificate. Immich is the first such service | In progress |
| 09 | [Automatic homelab documentation](projects/09-local-doc-agent.md) | The agents from Project 03 document my servers and ask me about the decisions behind them. The goal is that this repository is updated from it | In progress |
| 10 | [Splitting access by trust](projects/10-access-by-trust.md) | Every service that responds without authentication moves to the DMZ: NetBird on a dedicated VM, with only the peer endpoints exposed. Next: a separate reverse proxy for administrative access, using certificates from my own CA | In progress |
| 11 | Container updates with Renovate | New image versions arrive as pull requests that I review, and changes are pushed to the hosts, so no host needs access to Git. The [decision](docs/design-decisions.md#push-instead-of-pull-for-deployments) is made, the project starts once the documentation is up to date | Planned |

**Short on time?** Read [Project 02](projects/02-migration-almalinux-podman.md). It shows how I review a running setup, weigh the trade-offs and rebuild it step by step.

## Current state

![Architecture](docs/architecture.svg)

| Area | Used |
|---|---|
| Hypervisor | Proxmox VE, backups with PBS |
| Firewall & routing | OPNsense, networks on separate bridges |
| DNS | Unbound with ad and tracker blocklists, DNSSEC, DNS over TLS to Quad9 |
| Containers | AlmaLinux 10, rootless Podman, SELinux, one Linux user per service |
| Reverse proxy | Traefik with CrowdSec bouncer plugin and AppSec as WAF, one config file per service |
| Intrusion prevention | CrowdSec, central LAPI in the admin network, bans enforced at the firewall |
| Egress | Squid with a domain allowlist |
| Monitoring & SIEM | Wazuh, Suricata, Checkmk, Loki + Grafana + Alloy |
| Remote access | WireGuard, NetBird (self-hosted, relay only) |

## Documentation

| Document | Contents |
|---|---|
| [Principles](docs/principles.md) | The goals and principles behind every decision |
| [Architecture](docs/architecture.md) | Hosts, networks, components |
| [Network segmentation](docs/network-segmentation.md) | Zones, allowed connections, egress |
| [Firewall policy](docs/firewall-policy.md) | How rules are structured and changed |
| [Firewall rules](examples/firewall-rules.md) | All rules per interface as pseudocode |
| [Design decisions](docs/design-decisions.md) | Architecture decisions and trade-offs |
| [Local AI in detail](docs/local-ai/) | Security of the agents, runs and benchmark (Project 03) |
| [Working with AI agents](docs/working-with-ai-agents.md) | Rules for unattended agent runs, with evidence from my runs and from published sources |
| [Services](docs/services.md) | Which service runs where |
| [Runbooks](docs/runbooks/) | Recurring procedures, step by step |
| [Changelog](CHANGELOG.md) | Changes by date |
