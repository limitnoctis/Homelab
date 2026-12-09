# Changelog

## 2026-12
- Project 09: test plan explained: why `wazuh` and `checkmk`, three runs to compare, and how the 12-hour automated run is being made faster
- Project 09: Strata crashes with `--mmap-experts` explained and fixed (heap overflow in the stage buffer, now `STRATA_ARENA_MMAP=1`), control vector removed
- Project 09: one prompt runs documentation, research and a questionnaire, and can resume a stopped run; fixed standard topics per host, so important files like the sudoers whitelist are always read; questionnaire instead of a question round in the chat; Strata with mmap experts and a conversation cache; lessons about writing rules for a small model
- Ansible: new playbook `container-prep`, so preparing a container host and starting its stack are separate; bugs fixed, among them host vaults written in plain text by `copy`
- New Project 10: NetBird moved from `ctadm` to its own VM in the DMZ; only the peer endpoints stay public, dashboard, API, login and browser SSH are internal
- Gitea moved from `ctsrv` to `ctadm` in the admin network, old instance and its user deleted
- `podman-restart.service` turned off for all service users, replaced by the user unit `compose-up.service` (live for `gitea`, the other users follow)
- All container images pinned to their running version; compose repos per service and the pull deploy removed, deployment will be pushed instead
- Immich reachable from the internet, only with a client certificate from my own CA plus the Immich login
- Own client CA built: offline root on a LUKS-encrypted USB stick, issuing CA on my PC (Project 08)
- Local AI: Inkling tested and dropped, Qwen is the only local model, context raised to 128K for the planned doc agent
- Every security decision now says what an attacker needs to get past it and what still stops them afterwards
- Project 03 (local AI) done for now, reopened when a better model is worth a benchmark; the doc agent moved to Project 09
- New Project 09: local documentation agent with OpenCode, agent hierarchy, read-only access and network locks on the hosts and the desktop
- Project 09: managed config in `/etc/opencode` the agents can't change, research in vendor docs through a chain of locks (Squid allowlist, `doc-get` wrapper, three separate agents), question round rebuilt, all agent names in English

## 2026-11
- Ansible: playbooks for new AlmaLinux VMs, automatic OS updates with staggered reboots on all VMs
- Suricata on OPNsense for WAN and DMZ in detection mode, alerts in Wazuh; project 06 renamed to SIEM
- Reverse proxy switched from NPMplus to Traefik: one YAML file per virtual host, shared middlewares with the ACL, CrowdSec bouncer plugin
- Malware detection: FIM + YARA on all container hosts, nightly ClamAV on `ctsrv`, findings in Wazuh
- Squid allowlist split by purpose and assigned per host
- Checkmk moved to AlmaLinux 10, Podman monitoring on all container hosts
- `ctdmz` built: rootless NPMplus with CrowdSec agent, AppSec and Alloy; old Ubuntu VM deleted
- CrowdSec split: LAPI on `ctadm`, alerts sent directly to Loki
- Real client IPs in every service behind the reverse proxy

## 2026-10-28
- Services on `ctsrv` moved to one user each
- `ctadm` built; Loki/Grafana, Vaultwarden and NetBird moved there

## 2026-10
- Pi-hole replaced by Unbound blocklists on OPNsense, upstream switched to Quad9 over DNS over TLS
- Squid egress proxy for all server networks, update rule disabled
- `ctsrv` built, services moved from the Docker VM and the LXCs

## 2026-09
- NPM replaced by NPMplus, CrowdSec AppSec enabled
- CrowdSec switched to a central LAPI, firewall bouncer on OPNsense
- Wazuh agents on every host
- NetBird self-hosted, relay only
