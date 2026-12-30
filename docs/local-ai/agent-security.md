# Security of the Agents

[← Project 03, Security](../../projects/03-local-ai-strata.md#security)

This page describes how the agents are contained and what an attacker would need to get past each layer. Why the limits sit in the operating system is explained in [this decision](../decisions/os-level-boundaries.md).

![Security boundaries](../agent-security.svg)

## Access to the homelab

- **Every Linux host has a separate user for the agents,** set up with Ansible. Its SSH key only works from my desktop (`from=` and `restrict` in `authorized_keys`).
- **`sudo` only for listed read commands,** such as `cat`, `ls`, `grep`, `ss` or `nft list`. The list only allows, it never excludes: exclusions with `!` can be bypassed.
- **Proxmox and OPNsense through two wrappers** that can only send GET requests, with a read-only role. Configuration backups are blocked, because they contain secrets.
- **Never read:** logs, databases and payload data of services, shadow files, private keys and shell histories.
- **Secrets** appear in the documentation only as `<REDACTED>`. For Proxmox and OPNsense, a program redacts secret fields before an agent sees them.

## Network

| Where | Allowed | Enforced by |
|---|---|---|
| Agents on my desktop | the local model, SSH into the homelab, read-only APIs, Squid | nftables, based on the user |
| Agents on a host | the host itself and my desktop | systemd slice of the user |
| Cloud research on my desktop | DNS, Squid and the APIs of the two providers | nftables. If the rule isn't active, the program doesn't start |

## Permissions of the agents

The configuration of OpenCode is in `/etc/opencode` and belongs to root. It can't be overridden from the repository. It allows only the local model as provider, no web search, no MCP servers, no access outside the repository and no shell commands except the wrappers and `ssh`. The agents have no git rights: programs commit their work.

## Vendor documentation

The research needs the web, which makes it the most sensitive part. Every request passes two controls:

1. **Squid** only allows documentation domains and the two research providers for my desktop.
2. **`doc-get`,** the only way to these pages, only fetches start pages and links that already appeared on a vendor page. An address the model made up is refused. Query strings are blocked, so no data can leave through the URL. Search terms are applied locally.

Before I enabled the link restriction, I replayed every request of the Dec 21 run against it. No research result would have changed.

The cloud model itself runs under a separate user in a read-only sandbox, without shell and web search. `doc-get` is its only tool.

## Private projects stay out

Some things must never get into the documentation or the cloud. That used to be only a rule. Now code enforces it twice: the file list leaves them out, and directly before every cloud request, the finished text is checked again. One of the two may fail without anything getting out.

## The lethal trifecta

Simon Willison describes the [lethal trifecta](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/): an agent with private data, untrusted content and a way to send data out can be tricked into leaking that data.

| | Private data | Untrusted content | Way out |
|---|---|---|---|
| Cloud research (normal case) | no values, only names selected by code | yes | vendor pages and the APIs of the providers |
| Local research (fallback) | documented values, secrets redacted | yes | only links that already exist on vendor pages |
| All other agents | yes | only text checked by code | none |

The local research has all three parts, each of them restricted. To exploit it, an attacker would have to compromise a vendor page, get access to that vendor's access logs, and encode data into the choice of existing links. I see no realistic way to do that against a homelab, but it's the weakest point of the design and stays on my list below.

## To get past this, an attacker needs

- **to read the hosts:** the SSH key and access to my desktop. Even then, they can only read what the list allows.
- **to give an agent more permissions:** root on my desktop.
- **to send data out:** a way past nftables and the Squid allowlist.
- **to put false content into the documentation:** a compromised vendor page, and a result that still passes the format and source checks.
- **to change Proxmox or OPNsense:** other credentials. The ones used here are read-only.
- **to read the hardening results:** the API account of the run. It can only read these results.

## What still stops them after that

- There is no write access anywhere, so this setup can't be used to change a host.
- SSH is only allowed from admin devices and trusted VPN peers.
- Nothing is published automatically. I review every change in my own Gitea before I push it to GitHub.

## A risk I accept: the proxy also allows the research providers

Codex needs OpenAI on the egress list of the proxy. The proxy doesn't distinguish between the users on my desktop, so the agent user, which reads my hosts, could reach the provider as well.

I don't consider that critical. In normal operation, the agent has no reason and no way to go there: its programs only fetch pages from their own list, which is checked in code, and it has no credentials for the provider. It would have to be compromised first, and by then the other layers have already failed.

**What an attacker could do then:** with an account of their own at the provider, they could use this connection to send data out.

## What isn't solved yet

- **The local research can read more than it needs.** It should only receive the lines of its own files.
- **The list of files that must never be read** is a rule for the model. Where `sudo` allows a read command on any path, the operating system doesn't enforce it.
- **The network restriction on `wazuh` and `checkmk`** is installed, but not tested yet.
