# Decision: security boundaries belong in the operating system

[← Project 03, Security](../../projects/03-local-ai-strata.md#security)

**Status:** in use since December 2026.

## Before

The limits of the agents were set in the configuration of OpenCode, the tool they run in. The agent user owned that configuration. On the hosts, a `sudo` list defined what the agent may read.

Two events showed that this isn't enough: a broken configuration file sent data to a cloud model, and an agent reached the internet from a host although its `sudo` list was limited. Both are described in [Mistakes made](mistakes-made.md).

## Decision

Every limit that matters is enforced by the operating system. The configuration of the tool is a second layer on top.

| Limit | Enforced by |
|---|---|
| Agents on my desktop can only reach the homelab, the local model and the documentation proxy | nftables, based on the user |
| Agents on a host can only reach the host itself and my desktop | systemd slice of the user, which also covers processes started with `sudo` |
| Agents can't change their own permissions or prompts | configuration in `/etc/opencode`, owned by root. It has the highest precedence, so a file in the repository can't override it |
| An invalid configuration doesn't go unnoticed | JSON check after every change |

## Consequences

- A broken configuration can no longer reach a cloud provider, because the network blocks it.
- An agent that follows an injected instruction can't extend its own permissions.
- Every change to a prompt or a permission needs root on my desktop. I accept that extra step.

The NVIDIA AI Red Team comes to the same conclusion in its [guidance on sandboxing agentic workflows](https://developer.nvidia.com/blog/practical-security-guidance-for-sandboxing-agentic-workflows-and-managing-execution-risk).

The current setup is described in [Security of the agents](../local-ai/agent-security.md).
