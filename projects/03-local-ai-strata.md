# Project 03 – Local AI

**Status:** In progress. The local model with its knowledge bases and the cloud pipe are running; hardening and extensions are next.
**Period:** since October 2026

## Goal

Sensitive data, such as configurations, credentials or internal network details, should never leave my network. At the same time, I want answers that are researched and checked, not answered from a model's memory.

The [principles](../docs/principles.md) apply here too: self-hosted instead of outsourced, and the model should help me check things, not decide for me.

## Current setup

Two separate paths in Open WebUI, one for each kind of question. Nothing moves between them automatically. When a local answer needs a second opinion, I copy the relevant part into the pipe myself and act as the gate.

| | Local model | Cloud pipe ("Jarvis") |
|---|---|---|
| Purpose | Tasks a cloud AI must not see | Research and evaluation |
| Runs on | my desktop GPU | Claude and Codex in a sandbox VM |
| Internet | none | only through the pipe's research step |
| Knows my setup | from local knowledge bases | only what I send, after the outbound gate |

### Local model with knowledge bases

- **Engine and model:** Strata with Qwen3.8-Flash-Next in IQ3_S, the largest quantization that fits into 64 GB RAM. Strata unloads the model when idle, so the VRAM is free for other work.
- **Offline:** the model has no internet access. Everything it needs to know has to be in a knowledge base.
- **Knowledge base "Homelab":** my Obsidian notes on networks, hosts, containers and firewall rules, synced into Open WebUI with `oikb`.
- **Knowledge base "OSINT":** built from the OSINT Framework category tree, plus the documentation of selected tools and guides on how to read their findings and get data about myself removed. The model can guide a self-audit of my own accounts without any of it going to the cloud.
- **Hardening:** Strata and Open WebUI each run under their own user. Strata runs as a hardened systemd service, only listens on loopback and starts with `--offline`. Open WebUI is only used on the desktop itself.
- **Context:** 128K tokens, so the planned doc agent can read a lot in one go. KV cache in int8, and about 1.5 GB of VRAM stay free for the desktop.
- **Updates:** the service has no network, so I update Strata by hand as its user.

### Cloud pipe

A custom pipe in Open WebUI. It talks to a bridge in a sandbox VM, where Claude Code and Codex CLI run under separate Linux users.

1. **Outbound gate (local):** a script replaces IP addresses, secrets, paths and my own names with placeholders. The question itself is not rephrased. Before anything goes out, I see the cleaned message and approve it.
2. **Research (Claude):** Opus leads and keeps one session per chat, so follow-up questions keep their context. Sonnet does the research as a sub-agent. Web search is enforced in code, and the number of research tasks and web calls per question is capped.
3. **Review (Codex):** Codex checks facts and security, and searches the web itself instead of relying on Claude's sources.
4. **Transparency:** every answer ends with how many characters went to each vendor, how many web calls were made, and timestamps from the code for each phase.

**Sandbox VM:** the VM has its own network. It may only reach web ports on the internet, nothing internal. Running the agents on my desktop would have given them its network access.

### Why there is no local model in the pipe

The original idea was a local model inside the pipe that knows my homelab and works with the cloud models. Every role I tried for it either made the result worse or could be done better without a model:

| Role in the pipe | What happened |
|---|---|
| Project lead and dispatcher | Strata took minutes per question and invented details about my setup. gpt-oss was fast enough, but the role adds nothing I don't do myself in one sentence. |
| Rephrasing questions to anonymize them | Details went missing, and the cloud models answered a different question. |
| Summarizing the cloud answers | gpt-oss swapped sources and turned statements around. A smaller model condensing a larger model's answer only adds errors. |
| Detecting personal data (GLiNER) | My questions hardly contain personal data. What is sensitive in a homelab are hostnames, IPs and secrets, and for those I decide the rules myself anyway. A script applies them faster and more predictably. |
| Supplying homelab context | I know my setup better than the model and add the context myself. |

The local model therefore stays a separate tool for work that must not leave the PC, and the pipe only uses code on my side: the replacement script, the approval dialog and the measurements.

## How I got here

### Attempt 1: Strata as project lead

The local model was supposed to lead: it knew my homelab, anonymized each question and sent it to Claude and Codex.

**Why I dropped it as a lead:**
- **Too slow for a dispatcher:** around 3.5 minutes of local work per question, plus around 30 seconds to load the model.
- **Invented facts:** in the first test, the model made up details about my own environment, the opposite of what it was there for.
- **Memory:** without idle unloading, the model permanently occupies the VRAM and around 55 GB of RAM. With unloading, every question pays the load time again.

### Attempt 2: gpt-oss-20b with llama-server

`llama-server` from llama.cpp, built from source with CUDA and hardened like Strata: dedicated user, loopback only, read-only file system, API key, built-in web interface disabled. gpt-oss-20b fits entirely into VRAM.

**Why I dropped it:**
- **Fast where it was supposed to be fast:** around 18 seconds of local work instead of 3.5 minutes. Choosing the route and calling tools worked reliably.
- **Wrong where it mattered:** when summarizing the cloud models' answers, it swapped sources and turned statements around. No prompt fixed that. It's a limit of the model size.
- **Rewriting loses context:** when the model rephrased my question to anonymize it, details went missing and the cloud models answered a different question.

### Attempt 3: Inkling as a second model

The idea was two models: Inkling for research, with internet only through Squid, and Qwen for private data, with no web search at all. Inkling would never see private data.

I tested Inkling-2-Mini in two quantizations with the same prompt (temperature 0). SQ-15 added requirements I never asked for. SQ-20 invented nothing, so SQ-20 won that test.

**Why I dropped it:** in the end Qwen was faster on my PC, and I do research with paid AIs anyway. Inkling is deleted. Qwen is now my only local model.

**What I took from it:** a model that adds things nobody asked for is useless for docs. The doc agent must only describe what it really reads.

### Ideas I rejected for the GPU

Local alert triage for Wazuh and CrowdSec, local page extraction before the cloud step, and local screenshot OCR. None of them justified the effort for my use. Anonymization by an AI model was dropped as well: if I have to decide what counts as sensitive anyway, a plain script does it more reliably.

## What I learned

- **A local model on 16 GB VRAM doesn't improve answer quality.** Models that could keep up with the big cloud models don't fit into this hardware. Summarizing their answers locally makes them worse, not better.
- **The value of the GPU is privacy, not quality.** It's for tasks that may only happen locally, such as working with my real setup or my own exposure online.
- **Rules belong in code, not in the prompt.** A model asked to always search the web still decides on its own that it doesn't need to. Web search, limits and approval dialogs are enforced by the pipeline.
- **A second vendor as reviewer pays off.** Codex found real errors in Claude's answers in every test run, because it has different blind spots.
- **Placeholders pseudonymize, they don't anonymize.** The cloud still learns the structure of my homelab, just not the identifiers. More specific answers always mean more revealed structure.
- **Language models have no clock.** Timestamps written by a model are made up. Real times come from the tool code.

## Next steps

- **Small fast local model:** test Strata's small model for quick local tasks such as short code snippets and syntax checks, where the pipe would be overkill.
- **Coding assistant in VSCodium:** two connections, one to Claude Code for larger tasks and one to the local model for code that must not leave the PC.
- **Revision round:** when Codex asks for changes, Opus gets the findings and delivers a corrected version.
- **Inbound check:** check cloud answers locally for prompt injection before I read them.
- **Doc agent:** see below.
- **More local roles:** a second profile without internal access that drafts emails from templates, and selected sites such as privacy guides as additional knowledge sources.
- **Automatic sync:** start the knowledge base sync automatically instead of by hand.

### Doc agent (planned)

My docs are always behind the real homelab. The goal is a local agent that reads the hosts over SSH and tells me what changed. Fast, correct live docs matter more to me than local research.

How it should work:
- **Reading:** a dedicated user on every VM, created by Ansible. It may run read commands like `cat` freely, and `sudo` only for commands on a whitelist, so no `sudo rm`. It should be able to read everything worth documenting: container homes, `dnf` and proxy config, `/etc/squid`.
- **No asking per command.** I first wanted it to ask before every command. I changed that: the whitelist decides what it may run.
- **No internet** for the agent. It only talks to the hosts over SSH.
- **Two steps, two AIs:** the doc agent only writes into its own private knowledge base. A second Qwen instance takes that, removes secrets, and pulls out the decisions and thoughts into Markdown for Gitea. I push from Gitea to GitHub myself.
- **Design decisions:** the agent should ask me about them, because the reasons are not on any host.
- **Context:** each session only reads as much as fits into 128K, planned up front.

First step: OpenCode on my desktop, connected to the local model and given the agent's SSH key.

**To get past this, an attacker needs:**
- the agent's SSH key from my desktop. That key can read almost everything, so it's one of the most valuable things on my desktop.
- with it, they can read what the whitelist allows on every VM, secrets in config files included. They can't write, delete or start anything that's not on the whitelist.

**What still stops them after that:**
- no write access, so no way to change a host with this key.
- SSH is only allowed from admin devices and trusted VPN peers, so the key alone is useless from somewhere else.
- the public docs only come out of the second step, after the secrets are removed, and I check them before I push.

**Open point:** the whitelist itself. Every command on it has to be checked so that it can't be used to write or start a shell.
