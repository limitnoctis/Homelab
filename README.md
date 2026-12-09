# Homelab – Security-Focused Self-Hosting

A documented homelab that I plan, build and run myself, with a focus on network segmentation, least privilege and detecting attacks early.

Each project shows what I built, why I made each decision, which trade-offs I accepted and what went wrong along the way.

> **Scope:** This is a personal learning lab running on my own hardware, not production infrastructure. Domains, IP addresses, credentials and other identifying details have been removed or replaced with placeholders.

> **How I work:** I use AI as a research tool and technical sounding board. Decisions, implementation and troubleshooting are my own. See [Working method](docs/principles.md#working-method).

## Projects

| # | Project | What it shows | Status |
|---|---|---|---|
| 01 | [Segmented homelab with Ubuntu and Docker](projects/01-ubuntu-docker.md) | Network segmentation with OPNsense based on privilege, reverse proxy with WAF, CrowdSec bans enforced at the firewall, Wazuh and Checkmk on every host, self-hosted VPN for networks that block UDP | Superseded by 02 |
| 02 | [Migration to AlmaLinux and rootless Podman](projects/02-migration-almalinux-podman.md) | Finding and fixing weaknesses in my own setup: rootless containers with SELinux, one Linux user per service, egress through a proxy with an allowlist, keys moved out of the DMZ, data migration between UID ranges without reassigning permissions | Done |
| 03 | [Local AI](projects/03-local-ai-strata.md) | An offline local model with knowledge bases for my homelab and OSINT self-audits, plus a cloud pipe: sensitive data replaced locally, research by Claude and review by Codex in a sandbox VM, web search enforced in code | Done for now |
| 04 | [Per-host egress allowlists](projects/04-squid-per-host-allowlists.md) | Least privilege for outbound traffic: each server may only reach the domains it actually needs, instead of all servers sharing one allowlist | Done |
| 05 | Notification server for bans | Self-hosted push notifications (ntfy) when CrowdSec bans an IP, so attacks are noticed right away instead of in the dashboard later | Planned |
| 06 | [SIEM: malware and network intrusion detection](projects/06-siem-wazuh.md) | Wazuh as central SIEM: Suricata on the firewall for WAN and DMZ, real-time YARA scans of new and changed files on every container host, nightly ClamAV scans where outside files are stored | In progress |
| 07 | [Automation with Ansible](projects/07-automation-ansible.md) | Playbooks for new VMs and automatic OS updates with staggered reboots, secrets per host in Ansible Vault, no always-on control node, container images pinned. Next: Renovate and push-based deployment, after the docs are up to date | In progress |
| 08 | [Private client CA](projects/08-client-ca.md) | My own CA with an offline root on an encrypted USB stick. Services can be public, but only for devices with my certificate. Immich is the first one | In progress |
| 09 | [Local documentation agent](projects/09-local-doc-agent.md) | Local AI agents that document my hosts from one prompt: read-only access and network locks enforced by the OS, facts looked up in vendor docs through a chain of locks, a questionnaire instead of chat questions, lessons from a config error that sent data to the cloud, tuning a 12-hour run, and an engine crash traced to its root cause with core dumps | In progress |
| 10 | [Splitting access by trust](projects/10-access-by-trust.md) | Everything that answers without a login moves to the DMZ: NetBird on its own VM, with only the peer endpoints public. Next: a separate reverse proxy for admin access with certificates from my own CA | In progress |

**Short on time?** Read [Project 02](projects/02-migration-almalinux-podman.md). It shows how I review a running setup, weigh trade-offs and rebuild it step by step.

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
| [Principles](docs/principles.md) | Goals and principles everything is built on |
| [Architecture](docs/architecture.md) | Hosts, networks, components |
| [Network segmentation](docs/network-segmentation.md) | Zones, allowed connections, egress |
| [Firewall policy](docs/firewall-policy.md) | How rules are structured and changed |
| [Firewall rules](examples/firewall-rules.md) | All rules per interface as pseudocode |
| [Design decisions](docs/design-decisions.md) | Architecture decisions and trade-offs |
| [Services](docs/services.md) | Which service runs where and under which user |
| [Runbooks](docs/runbooks/) | Recurring procedures, step by step |
| [Changelog](CHANGELOG.md) | Changes by date |
