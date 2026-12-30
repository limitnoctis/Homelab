# Changelog

## 2026-12

**Local AI and automatic documentation (Projects 03 and 09)**
- Agents with OpenCode document Linux hosts, Proxmox and OPNsense from a single prompt, with read-only access and network restrictions enforced by the operating system
- Time for the same task reduced from about 12 hours to about 2: wrappers make the mechanical decisions, a plugin makes agents wait, and a cloud model does the research
- Cloud research (`ask-docs`): code decides what the cloud model may see, and the local model takes over when the cloud isn't available. The research has three stages: Codex, Claude, local
- Local models compared: Venus documents, the questionnaire becomes a run of its own
- The plan of a host is stored in a file, and several short sessions work through it
- Software is recognized by its traces instead of example names
- Proxmox and OPNsense are documented through their APIs, a program writes the values
- Run across the whole homelab in progress
- Hardening checks come from Wazuh instead of the AI
- Benchmark dashboard in Grafana
- The plan to replace the browser chats with a local model and a cloud pipe is dropped

**Automation (Project 07)**
- Playbooks from a new VM to a monitored host that updates itself, for AlmaLinux, Debian and Ubuntu
- `compose-up.service` replaces `podman-restart.service` for every service
- Container images pinned; container updates with Renovate are the planned Project 11

**Access and network (Projects 08 and 10)**
- NetBird moved from `ctadm` to a dedicated VM in the DMZ; only the peer endpoints remain public
- Private client CA with an offline root; Immich reachable from the internet, only with a client certificate
- One issuing CA per device, so a lost device can be locked out on its own
- Gitea moved from `ctsrv` to `ctadm` in the admin network
- Loki: log deletion API disabled, since every host with access to Loki could have deleted logs

**Documentation**
- Every security decision states what an attacker needs to get past it and what still stops them afterwards
- Project pages show the current state; decisions, mistakes and rejected ideas have their own pages
- Whole repository checked for contradictions and repetition

## 2026-11
- Ansible: playbooks for new AlmaLinux VMs and automatic OS updates with staggered reboots on all VMs
- Suricata on OPNsense for WAN and DMZ in detection mode, with alerts in Wazuh; Project 06 renamed to SIEM
- Reverse proxy switched from NPMplus to Traefik: one YAML file per virtual host, shared middlewares including the ACL, and the CrowdSec bouncer plugin
- Malware detection: FIM + YARA on all container hosts and nightly ClamAV on `ctsrv`, with findings in Wazuh
- Squid allowlist split by purpose and assigned per host
- Checkmk moved to AlmaLinux 10, with Podman monitoring on all container hosts
- `ctdmz` built: rootless NPMplus with CrowdSec agent, AppSec and Alloy; old Ubuntu VM deleted
- CrowdSec split: LAPI on `ctadm`, alerts sent directly to Loki
- Real client IPs in every service behind the reverse proxy

## 2026-10
- Services on `ctsrv` moved to one user per service
- `ctadm` built; Loki/Grafana, Vaultwarden and NetBird moved there
- Pi-hole replaced by Unbound blocklists on OPNsense, upstream switched to Quad9 over DNS over TLS
- Squid egress proxy introduced for all server networks; update rule disabled
- `ctsrv` built; services migrated from the Docker VM and the LXCs

## 2026-09
- NPM replaced by NPMplus, CrowdSec AppSec enabled
- CrowdSec switched to a central LAPI, firewall bouncer on OPNsense
- Wazuh agents on every host
- NetBird self-hosted, relay only
