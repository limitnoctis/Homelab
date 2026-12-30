# Project 03 – Local AI

A language model on my own GPU, and what it takes to get reliable work out of it: agents with small tasks, programs that check them, and limits the model can't talk its way around.

**Status:** In progress
**Period:** since October 2026

## Goal

Configurations, credentials and internal network details should never leave my network. At the same time, I want results I can rely on. Those goals conflict: the strongest models run in the cloud, and what fits on my GPU is weaker.

So this project is about one question: how do I get good work out of a small local model, and where may a cloud model help without seeing my configuration?

I set the requirements, decide on the design and test every change on my own hosts. AI writes the code.

## Overview

![How the local AI and the automatic documentation belong together](../docs/local-ai-overview.svg)

- **Chat** for questions about my homelab, answered from a knowledge base.
- **Agents** for long tasks without supervision. Their first real task is [Project 09](09-local-doc-agent.md), the automatic documentation of my homelab.

The two projects feed each other: Project 09 uses the agents described here, and the documentation it produces is meant to become the knowledge base for the chat.

## The model

- **Qwen4-35B-A3B** on Strata, with a context of 128K tokens. My card has 16 GB, which the model shares with the desktop. How it uses the memory is a [decision of its own](../docs/decisions/strata-memory.md).
- **Offline.** Strata runs as a hardened systemd service under its own user, listens only on the local machine and has no network access.
- **The right model for the job.** My graphics card only has room for one model at a time, so I choose the one that is best at the current task. For documenting my hosts, I [compared several](../docs/local-ai/runs-and-benchmark.md#which-local-model-documents-best) and chose Agent-Venus, a variant of Qwen4-35B-A3B.

## Chat with knowledge bases

Open WebUI connects the model to two knowledge bases. For everything else, [I use the browser chats with Claude and ChatGPT](../docs/decisions/browser-chats-instead-of-a-local-replacement.md).

- **Homelab:** my notes on networks, hosts, containers and firewall rules. The documentation from [Project 09](09-local-doc-agent.md) is meant to replace them.
- **OSINT:** a collection of tools and guides, so the model can help me check which information about me is public, without any of it leaving my PC.

## Agents for long tasks

A small model loses track when one session does everything. With OpenCode, I split the work:

- **Agents** are sessions of the model with one task, their own prompt and an empty context. They read, describe and judge.
- **Wrappers** are a kind of function that bundles other functions instead of doing the work itself. In the order in which they are called, they serve a common purpose. The agent makes one call instead of putting the commands together itself, and the result always looks the same. `inventory`, for example, runs the package check of the host (`dpkg --verify` or `rpm -Va`) over SSH and returns every configuration file with its status: changed, unchanged or not from a package.

Whatever has only one correct answer is left to the wrappers, for example which file was changed, what comes next or whether a page is complete. The model only does what needs judgment ([design decision](../docs/decisions/code-instead-of-model-decisions.md)). How agents and wrappers work together in a real run is shown in [Project 09](09-local-doc-agent.md#who-does-what).

Three more things keep a run going without me:

- **[The plan is stored in a file, not in the context](../docs/decisions/plan-outside-context.md).** One session plans, a program checks that nothing was forgotten, and fresh sessions work through the plan. After every step, a program commits the result. An interrupted run continues at the open topic.
- **[Waiting is enforced](../docs/decisions/wait-plugin.md).** A plugin makes a lead agent wait until its sub-agent has finished.
- **Errors don't stay hidden.** A watchdog reminds an agent that stops too early. If a program crashes, the whole run stops and records the reason.

The rules I follow for prompts, tests and measurements are in [Working efficiently with AI agents](../docs/working-with-ai-agents.md), with sources.

## Cloud research with the boundary in code (`ask-docs`)

Some work is faster and better with a cloud model, for example finding out in vendor documentation what a setting does. But that model must not see my configuration. It therefore only gets a general question: what does setting X of software Y in version Z do, and which value is recommended?

**No model decides what leaves my network. Code does.**

![Cloud research: code decides what the cloud model may see](../docs/ask-docs.svg)

1. **`cloud-research`** builds the request from my private documentation: file path, software, version, operating system and setting names. Values and comments are never included. Users, hosts and internal names in paths are replaced with placeholders.
2. **`ask-docs`** runs under a second Linux user without access to the documentation. It checks the request for secrets and starts the cloud model in a read-only sandbox, without shell and web search.
3. **`doc-get`** is its only tool. It only opens pages of vendors on my allowlist, through Squid.
4. **The answer is checked in code** before it is used: one row per file, and only sources that were really fetched. A source the model only claims is dropped.

**The research has three stages.** [Codex goes first, then Claude](../docs/decisions/cloud-model-for-research.md). If neither is available, [the local model takes over](../docs/decisions/cloud-first-research.md). Both cloud models get the same filtered request, and the same code checks their answers.

OWASP lists unchecked model output as a risk of its own, [Improper Output Handling](https://genai.owasp.org/llm2026/llm102026-improper-output-handling/). Research projects such as [PAPILLON](https://arxiv.org/abs/2410.17127) and [Minions](https://arxiv.org/abs/2502.15964) also combine a local model for private data with a cloud model. PAPILLON relies on a prompted local model to protect privacy, I use code.

**To get past this, an attacker needs** control over the code that builds the request, which requires root on my desktop. A manipulated vendor page can influence the answer, but the cloud model has no values it could leak. How the whole setup is contained is described under [Security](#security).

## Security

An AI agent with access to every server is a valuable target. Its limits are enforced by the operating system and the network, not by the prompt or the configuration of the tool ([design decision](../docs/decisions/os-level-boundaries.md)):

- **Hosts:** a separate user with a fixed list of read commands. Its key only works from my desktop.
- **Network:** the agents reach my hosts, the local model and the proxy with its allowlist. Everything else is dropped.
- **Permissions:** prompts and permissions belong to root, so an agent can't extend its own rights.
- **Cloud:** runs under a second user that never has access to configuration values.

The full model, with what an attacker would need to get past each layer, is in [Security of the agents](../docs/local-ai/agent-security.md).

## Measuring

The documentation from [Project 09](09-local-doc-agent.md#results) is my benchmark. The same two hosts, documented again and again, show whether a change makes the agents better or only different:

| | First automated run | Best local run | Best run with cloud research |
|---|---|---|---|
| **Total time** | about 12 h | 4.6 h | 3.1 h |
| Research | 5.2 h | 1.5 h | 0.5 h |
| Files without a result | not comparable | 11 | 1 |

In the comparison of local models afterwards, the same job took 2.0 hours with Venus and 1.4 hours with Swift. How the runs developed, which model documents best and how the dashboard works is in [Runs and benchmark](../docs/local-ai/runs-and-benchmark.md).

## What I learned

- **The value of my GPU is privacy, not quality.** The local model is good at work that must stay local. Summarizing or checking the answers of a larger model only adds errors.
- **Rules belong in code, not in the prompt.** What a run depends on can't depend on the model following an instruction.
- **Less for the model means better results.** In the first series of runs, the local model stayed almost the same. The runs got faster because it had less to do.
- **Placeholders hide names, not structure.** A cloud model that sees many of my requests still learns how my homelab is built. That's why it only gets what the question needs.

## Next steps

1. **Finish the run across the whole homelab,** the first test of the new work plan on every host.
2. **Test Swift for the questionnaire,** on documentation written by Venus.
3. **Use the generated documentation as knowledge base** for the chat.

## Background

This page shows the current state. How it came about is documented separately:

- [Browser chats instead of a local replacement](../docs/decisions/browser-chats-instead-of-a-local-replacement.md): how I tried to replace Claude and ChatGPT in the browser, and why I went back
- [Mistakes made](../docs/decisions/mistakes-made.md): what went wrong and what I changed because of it
- [Rejected ideas](../docs/decisions/rejected-ideas.md): what I looked into and didn't follow
- [All design decisions](../docs/design-decisions.md#local-ai)
- [Rant](../docs/rant.md)
