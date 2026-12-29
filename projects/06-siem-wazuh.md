# Project 06 – SIEM: Malware and Network Intrusion Detection with Wazuh

**Status:** In progress. Malware detection runs on the servers, and Suricata runs on WAN and DMZ in detection mode. Tuning and client coverage are next.
**Period:** since November 2026

## Goal

Wazuh already monitored every host for vulnerabilities, configuration issues and rootkits. Two capabilities were missing:

- **Malicious files:** a web shell dropped after a break-in, a miner, or an infected document uploaded by someone else.
- **Network attacks:** known exploits, command-and-control traffic and connections to malicious hosts, visible before anything is written to disk.

The aim wasn't one tool everywhere, but the right tool in the right place, with every finding collected centrally in Wazuh.

## Overview

| Layer | Tool | Where | Detects |
|---|---|---|---|
| Network | Suricata | OPNsense, WAN and DMZ interfaces | Exploits, C2 traffic, known malicious IPs and TLS fingerprints |
| Files, real time | Wazuh FIM + YARA | `ctdmz`, `ctadm`, `ctsrv` | Web shells, Linux malware, attacker tools |
| Files, nightly | ClamAV | `ctsrv` | Common malware in uploaded files |
| Central | Wazuh | admin network | Collects and correlates all of the above |

## Malware detection: two tools, two jobs

| | YARA | ClamAV |
|---|---|---|
| Strength | Targeted: web shells, Linux malware, attacker tools | Broad: common malware, infected documents and PDFs, archives |
| When it scans | In real time, as soon as a file changes | Once a night |
| Cost | Scans only changed files, negligible load | Signature database in memory, but only during the scan |

Neither tool is "the safer one". They detect different things and cover each other's gaps.

## Where each tool runs

| Host | FIM + YARA | ClamAV | Why |
|---|---|---|---|
| `ctdmz` | ✓ | – | Most exposed host. Forwards traffic but stores no external files |
| `ctadm` | ✓ | – | No uploads, but a target after a break-in |
| `ctsrv` | ✓ | ✓ | Stores external files: photo uploads, scanned documents, synced notes |
| `netbird` | planned | – | Newest VM. Reachable from the internet through the peer endpoints, stores no external files |

The rule for ClamAV: it only makes sense where external files are stored. Incoming network traffic alone isn't a reason.

## How it works

**Real time with FIM and YARA**

1. Wazuh's file integrity monitoring watches the relevant directories in real time.
2. When a file is created or changed, a custom rule on the Wazuh manager fires.
3. The manager instructs that agent to run a YARA scan on exactly this file (active response).
4. A YARA match is reported back to the manager as a separate alert.

For now, YARA only scans and reports. Automatic deletion or quarantine will follow once the false positive rate has proven acceptable.

**Nightly ClamAV scan on `ctsrv`**

1. A systemd timer starts `clamscan` once a night. There is no permanent daemon, so memory is used only during the scan.
2. It runs as root, because each service's data belongs to a different user.
3. Findings are written to the system log, which the Wazuh agent reads. Wazuh's built-in ClamAV rules turn them into alerts.

## Malware detection: decisions

**What is monitored.** On `ctsrv`, the directories where external files arrive are monitored, such as photo uploads and the document inbox. Data that changes constantly or is regenerated anyway is excluded: database files, thumbnails and container image layers. On `ctadm`, the service volumes aren't monitored, since nothing is uploaded there.

**Rules without widening the allowlist.** The YARA rules come from a maintained public collection. I download them on my workstation and copy them to the servers, so no server needs access to GitHub. ClamAV's signature updates require only one additional domain on the egress proxy, and only for `ctsrv`.

**No extra rootkit scanner.** Wazuh's built-in rootcheck already covers what tools like rkhunter would add, without the extra maintenance after every package update.

## Network intrusion detection with Suricata

**Why Suricata.** CrowdSec bans based on behavior in the proxy logs, and the DNS blocklists stop known malicious domains. What was missing was signature-based detection of attacks in the traffic itself. The free edition of Zenarmor largely duplicates CrowdSec and the DNS blocklists. Suricata adds signatures and writes its alerts in the EVE JSON format that Wazuh already parses.

**Where it runs.**

| Interface | Suricata | Why |
|---|---|---|
| WAN | ✓ | Everything that reaches the homelab from the internet |
| DMZ | ✓ | After NAT, alerts show which host is actually targeted. A compromised reverse proxy would show up here with C2 traffic or lateral movement towards the internal networks |
| LAN | next | Clients reach the internet directly, so an infection is most likely there. Detection only, since a false positive in blocking mode would cut off the workstation |
| Egress proxy network | – | Servers can reach only allowlisted domains, and Squid's traffic is TLS-tunneled. Suricata would see little that Squid and its denied-request alerts don't already cover |

Suricata can't read TLS-encrypted traffic from the internet. Requests to the reverse proxy are inspected after TLS termination by CrowdSec AppSec.

**Rules.** Only maintained rule sets with a low false positive rate:
- all abuse.ch sets: Feodo Tracker, SSL fingerprint blacklist, ThreatFox, URLhaus
- selected ET Open categories: botnet C2, known compromised and attacking hosts, exploits and exploit kits, malware, coin miners, phishing, attack responses and web server attacks

Noisy categories such as scans, policy and info are excluded. The rules are updated automatically every night.

**How it reaches Wazuh.**
1. Suricata runs on OPNsense in detection mode with Vectorscan as the pattern matcher, which keeps the VM's CPU load low.
2. The Wazuh agent on OPNsense reads Suricata's EVE log directly, without a detour through syslog.
3. Wazuh's built-in Suricata decoder turns each entry into an alert.

I tested the chain end to end with traffic that triggers a known signature: the alert appeared both in OPNsense and in the Wazuh dashboard.

**Detection first, blocking later.** In blocking mode, a poorly tuned rule can cut off legitimate traffic, so Suricata runs in detection mode until the rules are tuned. Since OPNsense is a VM with virtio network interfaces, blocking mode will use divert instead of netmap.

## Limits

- Suricata only sees unencrypted content and what metadata reveals: IPs, ports, TLS fingerprints and server names.
- Wazuh assigns Suricata alerts a low level by default. They appear in the dashboard but don't trigger notifications yet.
- A file that is created and deleted within seconds may be gone before YARA scans it. The nightly ClamAV scan covers stored data on `ctsrv`, not short-lived files elsewhere.
- YARA is only as good as its rules. Unknown malware without a matching rule goes undetected.
- Large photo imports trigger one YARA scan per file and cause brief CPU spikes.

## Next steps

- Suricata tuning: disable false positives, then add custom Wazuh rules that raise abuse.ch and malware hits to a higher level
- Suricata on the LAN interface, detection only
- Blocking mode on WAN and DMZ once the rules are tuned
- `netbird`: FIM + YARA, installed by the playbook for container hosts ([Project 07](07-automation-ansible.md#open-points))
- Workstation and laptop: FIM + YARA, and ClamAV on the download directory
- Automatic quarantine once detection has proven reliable
- Notifications for findings, together with [Project 05](../README.md#projects)
