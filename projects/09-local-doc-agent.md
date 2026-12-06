# Project 09 – Local Documentation Agent

**Status:** In progress. The agents are built and the first test runs are done. The evaluation of the runs is next.
**Period:** since December 2026

## Starting point

My docs are always behind the real homelab. Writing them by hand takes time, and I forget things. A cloud AI could help, but it would have to read my configs, and those contain IPs, firewall rules and secrets. So it has to be a local model.

The model comes from [Project 03](03-local-ai-strata.md): Qwen on my desktop GPU, offline, with 128K context.

## Goal

- One prompt, and the agents document a host on their own, for hours, without me watching. First one host, later the whole homelab.
- The agent only reads. It must not change anything on a host.
- Every statement has a source. What the agent doesn't know, it marks as unknown. It must not invent anything.
- Design decisions come from me, because the reasons are not on any host.

## Setup

![Doc agent workflow](../docs/doc-agent-workflow.svg)

Green is read access into the homelab, black is writing into the private repository, grey is the model. Dashed boxes are planned.

### Tool

OpenCode on my desktop, running as its own local user `docai`, in its own repository. It only talks to the local Qwen through Strata.

The permissions in OpenCode follow one rule: deny everything, then allow only what's needed.
- read and write only inside the repository, no files outside, no web,
- shell only for `ssh <host> …`, the two API wrappers and `git add/commit/log/status`,
- no questions to me during an unattended run.

### Reading the hosts

- **A user `docai` on every host,** rolled out with the Ansible playbook `docai-user.yaml`.
- **The SSH key only works from my desktop.** It is limited with `from=` and `restrict` in `authorized_keys`.
- **`sudo` only for read commands on a whitelist:** `cat`, `head`, `tail`, `ls`, `stat`, `grep`, `wc`, `ss`, `ip`, `nft list`, `firewall-cmd --list…`. Only a positive list. Exceptions with `!` in sudoers can be bypassed, so I don't use them.
- **Proxmox and OPNsense without SSH,** only through two small read-only API wrappers:
  - `pve-get`: an API token with privilege separation and the role `PVEAuditor`. Only GET, and the path is checked with a regex.
  - `opn-get`: an API key whose rights come from a group, not from "All pages", because the config backup download contains secrets. Backup paths are blocked in the wrapper too.
  - Both check the certificates against the self-signed CAs. No `--insecure`.

### Network locks on the operating system

The whitelist only limits what runs with `sudo`. Normal commands as `docai` are not limited by it. In one test run the agent ran `dnf` as `docai`, and it went out through the Squid proxy. So the network is locked by the OS, not by the tool:

- **On the hosts:** a systemd drop-in for the `user-<uid>.slice` of `docai` with `IPAddressDeny=any`. Only localhost and my desktop are allowed. The cgroup also covers processes started with `sudo`. Tested on `ctadm` and `ctsrv`: the proxy can't be reached, SSH from the desktop still works.
- **On the desktop:** an nftables table `inet docai_egress` that matches on `meta skuid docai`. Allowed are loopback (Strata), SSH into the homelab and the Proxmox and OPNsense APIs. Everything else is logged and dropped. A systemd unit loads it at boot.

### Rules for all agents

`AGENTS.md` holds the rules every agent gets:
- never read `/var/log`, logs, queues and databases of services, container payload data, shadow files or private keys,
- secrets only as `<REDACTED>`,
- every statement with its source, anything unknown marked as unknown.

### Agent hierarchy

A small model loses track when one session does everything. So every agent does only its own task, with its own system prompt and its own context, and may only start the agent directly below it.

| Agent | Task |
|---|---|
| `projekt-leiter` | starts the host leads one after another. Never more than one Qwen run at a time, because my PC holds only one model |
| `host-leiter` | gets an overview of all services on the host, in `/home` or installed natively: ports, enabled systemd units, timers, cron. Hands out one topic at a time to a collector and makes one commit per topic |
| `sammler` | documents exactly one topic in its own file |
| `uebersicht` | at the end, updates the overviews for network, services and egress |

Design questions are only collected during the run, in `offene-fragen.md`. Findings go to `offene-punkte.md`.

**Question round (interactive, separate):** `fragen-leiter` asks me the collected questions one by one. `adr-schreiber` works each answer in as a decision record or a correction, every time with a fresh context.

## What the test runs showed

- **Time:** the first run on `ctadm` took about 2.5 hours for 12 topics, about 10 minutes per topic. By hand it's about 1 hour, but with my full attention the whole time.
- **The KV cache:** Strata has only one cache slot. OpenCode's hidden helper agents for titles and summaries kept pushing my prompt out of it, so the whole prompt was read again on every step. With both helpers turned off, the cache is reused.
- **APIs beat `grep`:** asking the Proxmox API is much faster and uses much less context than searching config files. The Proxmox docs were done at about 15 % context.
- **Typical mistakes of a small model,** and what I did about them:
  - pipes outside the quotes ran on my desktop instead of the host,
  - a `*` after `sudo` was expanded by `docai` before `sudo` ran,
  - upstream scripts and container storage were read again as "open" topics,
  - questions turned into research tasks.

  The fix: rules in `AGENTS.md` and in the agent prompts, and at most one extra look per topic.
- **File name matters:** OpenCode only loads a file named exactly `AGENTS.md`. My `Agents.md` was never loaded. Both are merged now.
- **Clean tests:** before a test run, I remove the old host docs, decision records and overviews from the test branch. A run that reads the old docs can't be judged fairly.

## Lessons learned: the app is not the security boundary

A small typo made the OpenCode config file invalid. OpenCode didn't stop. It fell back to its defaults without any warning, and those defaults are a cloud model and open permissions. Before I noticed, data from my homelab had reached an outside service.

What I did:
- the egress lock on the desktop for `docai`. Now the cloud provider can't be reached, even with a broken config,
- a JSON check after every change to the config (`python -m json.tool`),
- deleted the local copies, started rotating the affected credentials and sent a privacy request to the provider.

**What I learned:** a lock that only exists inside the app is not enough. It has to be enforced by the operating system: network and file permissions. The NVIDIA AI Red Team says the same in its [guidance for sandboxing agents](https://developer.nvidia.com/blog/practical-security-guidance-for-sandboxing-agentic-workflows-and-managing-execution-risk): controls only inside the application are not enough, network egress has to be blocked.

## To get past this, an attacker needs

- **the `docai` SSH key and my desktop.** The key only works from my desktop's address.
- with both, they can read what the whitelist allows on every host. They can't write, delete or start anything that is not on the list.
- **to get data out:** a way past two network locks. On the hosts, the slice only allows localhost and my desktop. On the desktop, `docai` only reaches loopback, SSH into the homelab and the two APIs.
- **to change Proxmox or OPNsense:** more than the wrappers give. The token and the key are read-only.

## What still stops them after that

- no write access anywhere, so no way to change a host with this setup.
- SSH is only allowed from admin devices and trusted VPN peers.
- the public docs only come out after a second step and my own review, see below.

## Open points

- **Read rules on the OS level.** The "never read" list in `AGENTS.md` is a rule for the model. Where `sudo` allows a read command for any path, the OS doesn't enforce that list.
- **The whitelist:** every command on it has to be checked so it can't be used to write or start a shell.
- **Slice network lock** still to test on `checkmk`, `ctdmz`, `wazuh` and the proxy (LXC).
- **Evaluation:** the test runs on `wazuh` and `checkmk` are done. Time, quality and a comparison with the old docs are still open. A comparison agent (old vs. new docs) has to be set up again.
- **OPNsense** gets documented in parts: interfaces and aliases, rules, NAT, services.
- **Secret removal before Gitea:** a second Qwen step that removes secrets and pulls out the decisions is still planned. Nothing goes to GitHub without gitleaks and my own review.
