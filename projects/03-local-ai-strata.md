# Project 03 – Local AI

A language model on my own GPU, and what it takes to get reliable work out of it: agents with small tasks, programs that check them, and limits the model can't talk its way around.

**Status:** In progress. Chat, agents and cloud research are in use.
**Period:** since October 2026

| | |
|---|---|
| **Result** | agents that work unattended for about three hours. The same job took about 12 hours in the first version |
| **Runs on** | a 35B model on an RTX 4060 Ti with 16 GB. A cloud model only gets file paths, versions and setting names, never values |
| **What it shows** | containing AI agents like any other untrusted software, a clear line between local and cloud data, and improving a system by measuring it |
| **My part** | I set the requirements, decide on the design and test every change on my own hosts. AI writes the code |

## Goal

Configurations, credentials and internal network details should never leave my network. At the same time, I want results I can rely on. Those goals conflict: the strongest models run in the cloud, and what fits on my GPU is weaker.

So this project is about one question: how do I get good work out of a small local model, and where may a cloud model help without seeing my configuration?

## Overview

![How the local AI and the automatic documentation belong together](../docs/local-ai-overview.svg)

- **Chat** for questions about my homelab, answered from a knowledge base.
- **Agents** for long tasks without supervision. Their first real task is [Project 09](09-local-doc-agent.md), the automatic documentation of my homelab.

The two projects feed each other: Project 09 uses the agents described here, and the documentation it produces is meant to become the knowledge base for the chat.

## The model

- **Qwen4-35B-A3B** on Strata, with a context of 128K tokens. I use a compact version sized for a 12 GB GPU. My card has 16 GB, so some of it stays free for the desktop. How it shares memory with the desktop is a [decision of its own](../docs/decisions/strata-memory.md).
- **Offline.** Strata runs as a hardened systemd service under its own user, listens only on the local machine and has no network access.
- **One model for everything.** A second one for research had no advantage ([design decision](../docs/decisions/one-local-model.md)).

## Chat with knowledge bases

Open WebUI connects the model to two knowledge bases:

- **Homelab:** my notes on networks, hosts, containers and firewall rules. The documentation from [Project 09](09-local-doc-agent.md) is meant to replace them.
- **OSINT:** a collection of tools and guides, so the model can help me check which information about me is public, without any of it leaving my PC.

## Agents for long tasks

A small model loses track when one session does everything. With OpenCode, I split the work:

- **Agents** are sessions of the model with one task, their own prompt and an empty context. They read, describe and judge.
- **Wrappers** are a kind of function that bundles other functions instead of doing the work itself. In the order in which they are called, they serve a common purpose. The agent makes one call instead of putting the commands together itself, and the result always looks the same. `inventory`, for example, runs the package check of the host (`dpkg --verify` or `rpm -Va`) over SSH and returns every configuration file with its status: changed, unchanged or not from a package.

Whatever has only one correct answer is left to the wrappers, for example which file was changed, what comes next or whether a page is complete. The model only does what needs judgment ([design decision](../docs/decisions/code-instead-of-model-decisions.md)).

Three more things keep a run going without me:

- **Waiting is enforced.** A plugin makes sure that a lead agent waits for its sub-agent ([design decision](../docs/decisions/wait-plugin.md)).
- **State is stored in files.** After every step, a program commits the result. An interrupted run continues where it stopped.
- **Errors don't stay hidden.** A watchdog reminds an agent that stops too early. If a program crashes, the whole run stops and records the reason.

The rules I follow for prompts, tests and measurements are in [Working efficiently with AI agents](../docs/working-with-ai-agents.md), with sources.

## Cloud research with the boundary in code (`ask-docs`)

Some work is faster and better with a cloud model, for example finding out in vendor documentation what a setting does. But that model must not see my configuration. It therefore only gets a general question: what does setting X of software Y in version Z do, and which value is recommended?

**No model decides what leaves my network. Code does.**

![Cloud research: code decides what the cloud model may see](../docs/ask-docs.svg)

1. **`cloud-research`** builds the request from my private documentation: file path, software, version, operating system and setting names. Values and comments are never included. Users, hosts and internal names in paths are replaced with placeholders.
2. **`ask-docs`** runs under a second Linux user without access to the documentation. It checks the request for secrets and starts Claude Code without built-in tools and without web search.
3. **`doc-get`** is the only tool Claude can use. It only opens pages of vendors on my allowlist, through Squid.
4. **The answer is checked in code** before it is used: one row per file, and only sources that were really fetched. A source the model only claims is dropped.

If one of these checks fails, there is no result. If the cloud isn't available, the local model takes over, never another provider. Both decisions have a page: [cloud first, local as the fallback](../docs/decisions/cloud-first-research.md) and [the choice of the cloud model](../docs/decisions/cloud-model-for-research.md).

OWASP lists unchecked model output as a risk of its own, [Improper Output Handling](https://genai.owasp.org/llm2026/llm102026-improper-output-handling/). Research projects such as [PAPILLON](https://arxiv.org/abs/2410.17127) and [Minions](https://arxiv.org/abs/2502.15964) also combine a local model for private data with a cloud model. PAPILLON relies on a prompted local model to protect privacy, I use code.

**To get past this, an attacker needs** control over the code that builds the request, which requires root on my desktop. A manipulated vendor page can influence the answer, but Claude has no values it could leak. How the whole setup is contained is described under [Security](#security).

## Security

An AI agent with access to every server is a valuable target. Its limits are enforced by the operating system and the network, not by the prompt ([design decision](../docs/decisions/os-level-boundaries.md)):

- **Hosts:** a separate user with a fixed list of read commands. Its key only works from my desktop.
- **Network:** the agents reach my hosts, the local model and the documentation proxy. Everything else is dropped.
- **Permissions:** prompts and permissions belong to root, so an agent can't extend its own rights.
- **Cloud:** runs under a second user that never has access to configuration values.

The full model, with what an attacker would need to get past each layer, is in [Security of the agents](../docs/local-ai/agent-security.md).

## Measuring

The documentation of the same two hosts is my benchmark. It shows whether a change makes the agents better or only different:

| | First automated run | Best local run | Best run with cloud research |
|---|---|---|---|
| **Total time** | about 12 h | 4.6 h | 3.1 h |
| Research | 5.2 h | 1.5 h | 0.5 h |
| Files without a result | not comparable | 11 | 1 |

How the runs developed and how the dashboard works is in [Runs and benchmark](../docs/local-ai/runs-and-benchmark.md).

## What I learned

- **The value of my GPU is privacy, not quality.** The local model is good at work that must stay local. Summarizing or checking the answers of a larger model only adds errors.
- **Rules belong in code, not in the prompt.** What a run depends on can't depend on the model following an instruction.
- **Less for the model means better results.** The model stayed the same. The runs got faster because it had less to do.
- **Placeholders hide names, not structure.** A cloud model that sees many of my requests still learns how my homelab is built. That's why it only gets what the question needs.

## Next steps

1. **A full run with the latest changes,** including the new cloud model.
2. **Compare small, fast local models** in this setup.
3. **Use the generated documentation as knowledge base** for the chat.

## Background

This page shows the current state. How it came about is documented separately:

- [Cloud pipe on hold](../docs/decisions/cloud-pipe-on-hold.md): my earlier setup in Open WebUI, in which cloud agents researched and reviewed each other, first with a local model as their manager
- [Mistakes made](../docs/decisions/mistakes-made.md): what went wrong and what I changed because of it
- [Rejected ideas](../docs/decisions/rejected-ideas.md): what I looked into and didn't follow
- [All design decisions](../docs/design-decisions.md#local-ai)
- [Rant](../docs/rant.md)
