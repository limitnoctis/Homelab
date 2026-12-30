# Homelab – Security-Focused Self-Hosting

I'm an apprentice IT specialist for system integration (*Fachinformatiker für Systemintegration*) in Germany. This is the homelab that I plan, build and operate myself, with a focus on network segmentation, least privilege, early attack detection and AI agents that do useful work without getting access to everything.

Each project documents what I built, why I made each decision, which trade-offs I accepted and what went wrong along the way.

> **Scope:** This is a personal learning lab running on my own hardware, not production infrastructure. Domains, IP addresses, credentials and other identifying details have been removed or replaced with placeholders.

> **How I work:** I plan, decide and test. AI writes most of the code and generates these pages from the documents in which I have it record my work, and I review them before they are published. See [Working method](docs/principles.md#working-method).

## Projects

| # | Project | What it shows | Status |
|---|---|---|---|
| 01 | [Segmented homelab with Ubuntu and Docker](projects/01-ubuntu-docker.md) | Privilege-based network segmentation with OPNsense, a reverse proxy with WAF, CrowdSec bans enforced at the firewall, Wazuh and Checkmk on every host, and a self-hosted VPN for networks that block UDP | Superseded by 02 |
| 02 | [Migration to AlmaLinux and rootless Podman](projects/02-migration-almalinux-podman.md) | Identifying and fixing weaknesses in my own setup: rootless containers with SELinux, one Linux user per service, egress through an allowlisting proxy, keys moved out of the DMZ, and data migration between UID ranges without reassigning permissions | Done |
| 03 | [Local AI](projects/03-local-ai-strata.md) | Getting reliable work out of a small model on my own GPU: agents contained by the operating system, programs that check them, and a cloud model that never sees configuration values. Documenting two servers went from about 12 hours to about 2 | In progress |
| 04 | [Per-host egress allowlists](projects/04-squid-per-host-allowlists.md) | Least privilege for outbound traffic: each server can reach only the domains it actually needs, instead of all servers sharing one allowlist | Done |
| 05 | Notification server for bans | Self-hosted push notifications (ntfy) whenever CrowdSec bans an IP, so attacks are noticed immediately rather than later in a dashboard | Planned |
| 06 | [SIEM: malware and network intrusion detection](projects/06-siem-wazuh.md) | Wazuh as the central SIEM: Suricata on the firewall for WAN and DMZ, real-time YARA scans of new and changed files on the container hosts, and nightly ClamAV scans wherever external files are stored | In progress |
| 07 | [Automation with Ansible](projects/07-automation-ansible.md) | From a new VM to a monitored host that updates itself: one order of playbooks for AlmaLinux, Debian and Ubuntu, a separate encrypted password per host, and no permanent server that holds access to everything | In progress |
| 08 | [Private client CA](projects/08-client-ca.md) | My own CA with an offline root on an encrypted USB stick. Services can be public and still only answer devices with my certificate, and a lost device can be locked out on its own. Immich is the first such service | In progress |
| 09 | [Automatic homelab documentation](projects/09-local-doc-agent.md) | The agents from Project 03 read my servers and document them, with sources that I check against the hosts. Tested on five systems, the run across all 11 is in progress. The goal is to update this repository from that documentation | In progress |
| 10 | [Splitting access by trust](projects/10-access-by-trust.md) | Who can reach a service, and does it check who they are first? NetBird moves to a dedicated VM in the DMZ, separate from the public reverse proxy, with only the peer endpoints exposed. Next: a separate reverse proxy for administrative access, using certificates from my own CA | In progress |
| 11 | Container updates with Renovate | New image versions arrive as pull requests that I review, and changes are pushed to the hosts, so no host needs access to Git. The [decision](docs/design-decisions.md#push-instead-of-pull-for-deployments) is made, the project starts once the documentation is up to date | Planned |

**Short on time?** Two places to start:

- **AI agents and automation:** [Project 03](projects/03-local-ai-strata.md) shows how I contain, check and measure AI agents, and [Project 09](projects/09-local-doc-agent.md) what they do for me. These are my largest projects.
- **Infrastructure and security:** [Project 02](projects/02-migration-almalinux-podman.md) shows how I review a running setup, weigh the trade-offs and rebuild it step by step.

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
| Automation | Ansible for setup, monitoring agents and system updates |
| AI | Qwen on my own GPU with OpenCode agents, a cloud model only for public documentation |

## Documentation

| Document | Contents |
|---|---|
| [Principles](docs/principles.md) | The goals and principles behind every decision |
| [Architecture](docs/architecture.md) | Hosts, networks, components |
| [Network segmentation](docs/network-segmentation.md) | Zones, allowed connections, egress |
| [Firewall policy](docs/firewall-policy.md) | How rules are structured and changed |
| [Firewall rules](examples/firewall-rules.md) | The rules per interface as pseudocode |
| [Design decisions](docs/design-decisions.md) | Architecture decisions and trade-offs |
| [Local AI in detail](docs/local-ai/) | Security of the agents (Project 03), runs and benchmark (Project 09) |
| [Working with AI agents](docs/working-with-ai-agents.md) | Rules for unattended agent runs, with evidence from my runs and from published sources |
| [Services](docs/services.md) | Which service runs where |
| [Runbooks](docs/runbooks/) | Recurring procedures, step by step |
| [Changelog](CHANGELOG.md) | Changes by date |
