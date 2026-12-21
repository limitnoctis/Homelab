# Changelog

## 2026-12
- Project 03: cloud pipe on hold because it's too slow for my workflow, even though agents with roles still give the best results for autonomous work; how the principle carried over to the doc agent, and why a cloud model now works alongside the local model
- Project 03: cloud research for the doc agent (`ask-docs`): Claude Code receives only setting names, versions and paths selected by code, browses only through `doc-get`, and its answers are validated in code; Project 09: the comparison with cloud research is the next step
- Project 09: `doc-get` restricted to start pages, `llms.txt` and links already contained in vendor pages; the research step documented accurately, holding all three elements of the lethal trifecta, each of them restricted
- Project 09: Dec 21 run completed both test hosts in about 5 hours instead of 12, without errors
- Project 09: wrappers in code now make every syntactic decision (package status, file lists, generated files, research groups), while the agents only read, describe and ask; a watchdog and a retrying proxy catch random model errors
- Project 09: new process diagram, updated agent tables and run comparison, and new lessons learned, including feature creep
- Local AI: model changed to Qwen4-35B-A3B in Strata's Compact pack
- Ansible: Wazuh and Checkmk agents are installed by `alma-prep` and registered by the new global playbook `monitoring-agents`; the Checkmk port is open only to the Checkmk server; `alma-prep` can now be rerun on a finished host
- Project 09: test plan documented: why `wazuh` and `checkmk`, which runs are compared, and how the 12-hour automated run is being accelerated
- Project 09: Strata crashes with `--mmap-experts` analyzed and fixed (heap overflow in the stage buffer, replaced by `STRATA_ARENA_MMAP=1`); control vector removed
- Project 09: a single prompt now runs documentation, research and the questionnaire, and can resume an interrupted run; fixed standard topics per host ensure that important files such as the sudoers whitelist are always read; a questionnaire replaces the chat-based question round; Strata uses a conversation cache; lessons on writing rules for a small model
- Ansible: new playbook `container-prep` separates preparing a container host from starting its stack; several bugs fixed, including host vaults written in plain text by `copy`
- New Project 10: NetBird moved from `ctadm` to a dedicated VM in the DMZ; only the peer endpoints remain public, while dashboard, API, login and browser SSH are internal
- Gitea moved from `ctsrv` to `ctadm` in the admin network; old instance and its user deleted
- `podman-restart.service` disabled for all service users and replaced by the user unit `compose-up.service` (live for `gitea`; the other users will follow)
- All container images pinned to their running version; per-service compose repositories and the pull-based deployment removed; deployment will be pushed instead
- Immich reachable from the internet, only with a client certificate from my own CA plus the Immich login
- Private client CA built: offline root on a LUKS-encrypted USB stick, issuing CA on my PC (Project 08)
- Local AI: Inkling tested and dropped; Qwen is the only local model; context increased to 128K for the planned doc agent
- Every security decision now states what an attacker needs to get past it and what still stops them afterwards
- Project 03 (local AI) paused, reopened when a better model is worth a benchmark; the doc agent moved to Project 09
- Project 09: managed configuration in `/etc/opencode` that the agents can't change, vendor documentation research behind a chain of controls (Squid allowlist, `doc-get` wrapper, three separate agents), question round redesigned, all agent names in English
- New Project 09: local documentation agent with OpenCode, an agent hierarchy, read-only access and network restrictions on the hosts and the desktop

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

## 2026-10-28
- Services on `ctsrv` moved to one user per service
- `ctadm` built; Loki/Grafana, Vaultwarden and NetBird moved there

## 2026-10
- Pi-hole replaced by Unbound blocklists on OPNsense, upstream switched to Quad9 over DNS over TLS
- Squid egress proxy introduced for all server networks; update rule disabled
- `ctsrv` built; services migrated from the Docker VM and the LXCs

## 2026-09
- NPM replaced by NPMplus, CrowdSec AppSec enabled
- CrowdSec switched to a central LAPI, firewall bouncer on OPNsense
- Wazuh agents on every host
- NetBird self-hosted, relay only
