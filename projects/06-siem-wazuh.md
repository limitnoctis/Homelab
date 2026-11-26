# Project 06 – SIEM: Malware and Network Intrusion Detection with Wazuh

**Status:** In progress. Malware detection runs on the servers, Suricata runs on WAN and DMZ in detection mode. Tuning and clients are next.
**Period:** November 2026

## Goal

Wazuh already watched every host for vulnerabilities, configuration issues and rootkits. Two things were missing:

- **Malicious files:** a web shell dropped after a break-in, a miner, or an infected document uploaded by someone else.
- **Attacks on the network:** known exploits, command-and-control traffic and connections to malicious hosts, visible before anything lands on a disk.

The aim was not one tool everywhere, but the right tool in the right place, with every finding ending up centrally in Wazuh.

## Overview

| Layer | Tool | Where | Detects |
|---|---|---|---|
| Network | Suricata | OPNsense, WAN and DMZ interfaces | Exploits, C2 traffic, known malicious IPs and TLS fingerprints |
| Files, real time | Wazuh FIM + YARA | all container hosts | Web shells, Linux malware, attacker tools |
| Files, nightly | ClamAV | `ctsrv` | Common malware in uploaded files |
| Central | Wazuh | admin network | Collects and correlates all of the above |

## Malware detection: two tools, two jobs

| | YARA | ClamAV |
|---|---|---|
| Strength | Targeted: web shells, Linux malware, attacker tools | Broad: common malware, infected documents and PDFs, archives |
| When it scans | In real time, as soon as a file changes | Once a night |
| Cost | Only scans changed files, almost no load | Signature database in memory, but only during the scan |

Neither is "the safer one". They detect different things and cover each other's gaps.

## Where each tool runs

| Host | FIM + YARA | ClamAV | Why |
|---|---|---|---|
| `ctdmz` | ✓ | – | Most exposed host. Passes traffic through but stores no outside files |
| `ctadm` | ✓ | – | No uploads, but a target after a break-in |
| `ctsrv` | ✓ | ✓ | Stores outside files: photo uploads, scanned documents, synced notes |

The rule for ClamAV: it only makes sense where files from outside are stored. Incoming network traffic alone isn't a reason.

## How it works

**Real time with FIM and YARA**

1. Wazuh's file integrity monitoring watches the relevant directories in real time.
2. When a file is created or changed, a custom rule on the Wazuh manager fires.
3. The manager tells that agent to run a YARA scan on exactly this file (active response).
4. A YARA match is sent back to the manager as its own alert.

For now, YARA only scans and reports. Deleting or quarantining files automatically comes once I trust the false positive rate.

**Nightly ClamAV scan on `ctsrv`**

1. A systemd timer starts `clamscan` once a night. No permanent daemon, so the memory is only used during the scan.
2. It runs as root, because the data of each service belongs to a different user.
3. Findings are written to the system log, which the Wazuh agent reads. Wazuh's built-in ClamAV rules turn them into alerts.

## Malware detection: decisions

**What gets watched.** On `ctsrv`, the folders where outside files arrive are watched, such as photo uploads and the document inbox. Data that changes constantly or is regenerated anyway is excluded: database files, thumbnails, container image layers. On `ctadm`, the service volumes aren't watched, since nothing is uploaded there.

**Rules without opening the allowlist.** The YARA rules come from a maintained public collection. I download them on my workstation and copy them to the servers, so no server needs access to GitHub. ClamAV's signature updates only need a single additional domain on the egress proxy, and only for `ctsrv`.

**No extra rootkit scanner.** Wazuh's built-in rootcheck already covers what tools like rkhunter would add, without the extra maintenance after every package update.

## Network intrusion detection with Suricata

**Why Suricata.** CrowdSec bans based on behavior in the proxy logs, and the DNS blocklists stop known bad domains. What was missing was signature-based detection of attacks in the traffic itself. The free edition of Zenarmor mostly duplicates CrowdSec and the DNS blocklists, while Suricata adds signatures and writes its alerts in the EVE JSON format that Wazuh already understands.

**Where it runs.**

| Interface | Suricata | Why |
|---|---|---|
| WAN | ✓ | Everything that reaches the homelab from the internet |
| DMZ | ✓ | After NAT, alerts show which host is actually targeted. A compromised reverse proxy would show up here with C2 traffic or lateral movement towards the internal networks |
| LAN | next | Clients reach the internet directly, so an infection there is most likely. Detection only, a false positive in blocking mode would cut off the workstation |
| Egress proxy network | – | Servers can only reach allowlisted domains, and Squid's traffic is TLS-tunneled. Suricata would see little that Squid and its denied-request alerts don't already cover |

Suricata can't read the TLS traffic from the internet. Requests to the reverse proxy are inspected after TLS termination by CrowdSec AppSec.

**Rules.** Only maintained sets with a low false positive rate:
- all abuse.ch sets: Feodo Tracker, SSL fingerprint blacklist, ThreatFox, URLhaus
- selected ET Open categories: botnet C2, known compromised and attacking hosts, exploits and exploit kits, malware, coin miners, phishing, attack responses and web server attacks

Noisy categories such as scans, policy and info are left out. The rules update automatically every night.

**How it reaches Wazuh.**
1. Suricata runs on OPNsense in detection mode with Vectorscan as pattern matcher, which keeps the CPU load of the VM low.
2. The Wazuh agent on OPNsense reads Suricata's EVE log directly, no detour through syslog.
3. Wazuh's built-in Suricata decoder turns each entry into an alert.

I tested the chain end to end with traffic that triggers a known signature: the alert showed up in OPNsense and in the Wazuh dashboard.

**Detection first, blocking later.** In blocking mode, a badly tuned rule can cut off legitimate traffic. Suricata runs in detection mode for one to two weeks first. Since OPNsense is a VM with virtio network cards, blocking mode will use divert instead of netmap.

## Limits

- Suricata only sees what isn't encrypted or what its metadata gives away: IPs, ports, TLS fingerprints, server names.
- Wazuh rates Suricata alerts at a low level by default. They show up in the dashboard but don't trigger notifications yet.
- A file that is created and deleted within seconds may be gone before YARA scans it. The nightly ClamAV scan covers the stored data on `ctsrv`, not short-lived files elsewhere.
- YARA is only as good as its rules. Unknown malware without a matching rule goes unnoticed.
- Large photo imports trigger one YARA scan per file and cause short CPU spikes.

## Next steps

- Suricata tuning: disable false positives, then custom Wazuh rules that raise abuse.ch and malware hits to a higher level
- Suricata on the LAN interface, detection only
- Blocking mode on WAN and DMZ once the rules are tuned
- Workstation and laptop: FIM + YARA, and ClamAV on the download folder
- Automatic quarantine once the detection has proven itself
- Notifications for findings, together with [Project 05](../README.md#projects)
