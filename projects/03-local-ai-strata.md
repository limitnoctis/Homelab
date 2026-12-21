# Project 03 – Local AI

**Status:** In progress. The local model and its knowledge bases are in use. The cloud pipe works but is on hold, see [Why I don't use the cloud pipe](#why-i-dont-use-the-cloud-pipe). New: a cloud research step for the doc agent, built and unit-tested; the live comparison with local research is still open.
**Period:** October to December 2026

## Goal

Sensitive data, such as configurations, credentials or internal network details, should never leave my network. At the same time, I want answers that are researched and verified rather than produced from a model's memory.

The [principles](../docs/principles.md) apply here as well: self-hosting over outsourcing, and a model that helps me verify things rather than deciding for me.

## Current setup

Open WebUI offers two separate paths, one for each kind of question. Nothing moves between them automatically. When a local answer needs a second opinion, I copy the relevant part into the pipe myself and act as the gate.

| | Local model | Cloud pipe ("Jarvis") |
|---|---|---|
| Purpose | tasks a cloud AI must not see | research and evaluation |
| Runs on | my desktop GPU | Claude and Codex in a sandbox VM |
| Internet | none | only through the pipe's research step |
| Knowledge of my setup | from local knowledge bases | only what I send, after the outbound gate |

### Local model with knowledge bases

- **Engine and model:** Strata running Qwen4-35B-A3B in Strata's Compact pack, with thinking enabled. The pack is about 11.5 GB and sized for a 12 GB GPU; my card has 16 GB. The previous model was Qwen3.8-Flash-Next in IQ3_S, the largest quantization that fit into 64 GB of RAM. Strata unloads the model when idle, freeing the VRAM for other work.
- **Offline:** the model has no internet access. Everything it needs to know must be in a knowledge base.
- **Knowledge base "Homelab":** my Obsidian notes on networks, hosts, containers and firewall rules, synced into Open WebUI with `oikb`.
- **Knowledge base "OSINT":** built from the OSINT Framework category tree, plus the documentation of selected tools and guides on interpreting their findings and requesting removal of my data. The model can guide a self-audit of my own accounts without any of it leaving my machine.
- **Hardening:** Strata and Open WebUI each run under their own user. Strata runs as a hardened systemd service, listens only on loopback and starts with `--offline`. Open WebUI is used only on the desktop itself.
- **Context:** 128K tokens, so the [doc agent](09-local-doc-agent.md) can process large inputs in one pass. The KV cache uses int8, and about 1.5 GB of VRAM remain free for the desktop.
- **Updates:** the service has no network access, so I update Strata manually as its user.

### Cloud pipe

A custom pipe in Open WebUI. It talks to a bridge in a sandbox VM, where Claude Code and Codex CLI run under separate Linux users.

1. **Outbound gate (local):** a script replaces IP addresses, secrets, paths and my own names with placeholders. The question itself isn't rephrased. Before anything is sent, I review and approve the sanitized message.
2. **Research (Claude):** Opus leads and keeps one session per chat, so follow-up questions retain their context. Sonnet performs the research as a sub-agent. Web search is enforced in code, and the number of research tasks and web calls per question is capped.
3. **Review (Codex):** Codex checks facts and security and searches the web independently instead of relying on Claude's sources.
4. **Transparency:** every answer ends with the number of characters sent to each vendor, the number of web calls made, and timestamps for each phase taken from the code.

**Sandbox VM:** the VM has its own network and may reach only web ports on the internet, nothing internal. Running the agents on my desktop would have given them its network access.

### Why there is no local model in the pipe

The original idea was a local model inside the pipe that knows my homelab and works alongside the cloud models. Every role I tried for it either made the result worse or could be done better without a model:

| Role in the pipe | Outcome |
|---|---|
| Project lead and dispatcher | Strata took minutes per question and invented details about my setup. gpt-oss was fast enough, but the role added nothing I couldn't do myself in one sentence. |
| Rephrasing questions to anonymize them | Details were lost, and the cloud models answered a different question. |
| Summarizing the cloud answers | gpt-oss swapped sources and reversed statements. A smaller model condensing a larger model's answer only introduces errors. |
| Detecting personal data (GLiNER) | My questions rarely contain personal data. What is sensitive in a homelab are hostnames, IPs and secrets, and I define those rules myself anyway. A script applies them faster and more predictably. |
| Supplying homelab context | I know my setup better than the model and add the context myself. |

The local model therefore remains a separate tool for work that must not leave the PC, and the pipe relies only on code on my side: the replacement script, the approval dialog and the measurements.

### Why I don't use the cloud pipe

The pipe works, it just doesn't fit how I use AI. I don't hand off a task and take the result as done. I treat an answer as a starting point, check the parts that matter and build the solution myself. For that I need fast answers, and a browser chat plus my own research beats a pipeline that takes minutes per question.

That's not a verdict against the approach. For autonomous work, coding in particular, I still think agents with clear roles and an independent review give the best results. The review step does catch real issues: Codex regularly finds things to improve in Claude's research. It just costs time and tokens. Anthropic describes that trade-off for its [multi-agent research system](https://www.anthropic.com/engineering/multi-agent-research-system): agents use about four times as many tokens as a chat, multi-agent systems about fifteen times, so they only pay off when the task is worth it. For my day-to-day questions, a single Claude answer already gets me far enough.

Autonomous coding like that would have to run fully separated from my homelab, possibly with more models. I don't have that use case right now, so the pipe is on hold. It stays documented because it's where I worked out how agentic processes should be built, and that principle is what I took over to my local AI.

**From the pipe to the doc agent.** The [doc agent](09-local-doc-agent.md) takes the same principle (clear roles, independent checks, limits in code) and translates it to a local model:

| Cloud pipe | Doc agent |
|---|---|
| Opus leads, Sonnet researches as a sub-agent | leads only coordinate; each sub-agent handles one task in a fresh context |
| Codex reviews Claude's research | code validates agent output (`topic-build`, `research-save`) |
| web search enforced in code, research tasks and web calls capped | wrappers make every decision that code can make; `doc-get` restricts every request |
| each answer reports what was sent out, with timestamps per phase | `run.md` records every step; I measure before I optimize |

For my own use of cloud models, that much process is overkill. For a local model running unattended, it's what makes the run reliable.

**Why a cloud model now works alongside the local model.** In the cloud pipe, every role I gave the local model made the results worse, so I kept it out. The doc agent reverses the roles: the local model is the only one allowed to see my configuration, so it does the main work. The cloud model is a faster tool for one general question, behind a boundary enforced in code. The principle from the pipe still applies: no model decides what leaves my machine.

### Cloud research with the boundary in code (`ask-docs`)

The doc agent in [Project 09](09-local-doc-agent.md) looks up in vendor documentation what each changed setting does. The local model is slow at this. A cloud model would be faster, but it must never see my configuration. The local model therefore remains the only model that sees real values. Claude Code answers a single general question: what does setting X of software Y, version Z, do, and which hosts does it affect?

The rule is the same as in the pipe: **the boundary between trusted and untrusted data is enforced in code, never in a prompt.** OWASP lists insufficient validation of model output before it is passed on as [Improper Output Handling](https://genai.owasp.org/llm2026/llm102026-improper-output-handling/). Hybrid approaches such as [PAPILLON](https://arxiv.org/abs/2410.17127) and [Minions](https://arxiv.org/abs/2502.15964) also keep private data with a local model and delegate the heavy lifting to a cloud model. PAPILLON, however, relies on a prompted local model to protect privacy. I enforce that boundary in code.

```mermaid
flowchart LR
  KB[(topic file<br/>values, local)] --> CG[cloud-get<br/>runs as docai]
  CG -- "path, software, version, OS,<br/>setting names only" --> AD[ask-docs<br/>runs as docai-cloud]
  AD --> CC[Claude Code CLI<br/>no built-in tools]
  CC -- "only tool: doc_get" --> MCP[docs-mcp]
  MCP --> DG[doc-get<br/>allowlist + URL lock]
  DG --> SQ[Squid] --> WEB[vendor docs]
  AD -- "checked table" --> CG
  CG --> R[research-save]
```

The setup consists of three wrappers:

1. **`cloud-get`** runs as the pipeline user `docai` and builds the request deterministically from the topic file. For each file, the request contains the path, the service, the software version, the operating system and the setting names. It contains no values, no comments and no free text from an agent. An agent can choose which files are sent, but not what is said about them.
2. **`ask-docs`** runs as a separate user, `docai-cloud`, through a single narrow `sudo` rule.
   - It validates every request field against a strict pattern and against patterns for secrets and prompt injection.
   - It refuses to run unless the egress block for `docai-cloud` is active, verified by a test address that must be unreachable.
   - It starts `claude -p` without built-in tools (`--tools ""`), with only the MCP server from its own configuration (`--strict-mcp-config`), in permission mode `dontAsk`, without session persistence, with a turn limit and with a JSON schema for the answer.
   - It validates the answer in code before anyone sees it: exactly one row per requested file, and every source must be a URL that `doc_get` actually fetched during this run, below an allowed prefix. Sources the model merely claims are removed, and a row left without a verified source fails. No cell may match a secret or injection pattern.
   - It logs every call: the fields sent, the URLs fetched, cost, turns and outcome.
   - On any failure, it outputs no table and exits with an error. There is no fallback to another provider or to web search.
3. **`docs-mcp`** is a minimal MCP server with a single tool, `doc_get`. It calls the same `doc-get` wrapper as the local pipeline, so the same allowlist, URL lock and Squid route apply.

| | Private data | Untrusted web content | Way out |
|---|---|---|---|
| Claude (cloud) | no configuration values and no secrets; the details it sees about my setup (paths, versions, setting names) are selected by code | yes | `doc-get` and the provider's API |
| `cloud-get`, `ask-docs` | deterministic code, not an agent | | |
| local research | yes | only through the table validated by `ask-docs` | `doc-get` with the URL lock |

Claude can't leak configuration values it never receives, and everything that leaves my machine is selected by code, not by a model.

**Status:** built and unit-tested. The comparison with local research on the same run is the next step, see [Project 09](09-local-doc-agent.md#next-the-same-run-with-cloud-research).

## How I got here

### Attempt 1: Strata as project lead

The local model was meant to lead: it knew my homelab, anonymized each question and forwarded it to Claude and Codex.

**Why I dropped it as lead:**
- **Too slow for a dispatcher:** around 3.5 minutes of local processing per question, plus around 30 seconds to load the model.
- **Invented facts:** in the first test, the model fabricated details about my own environment, the opposite of its purpose.
- **Memory:** without idle unloading, the model permanently occupies the VRAM and around 55 GB of RAM. With unloading, every question incurs the load time again.

### Attempt 2: gpt-oss-20b with llama-server

`llama-server` from llama.cpp, built from source with CUDA and hardened like Strata: dedicated user, loopback only, read-only file system, API key and the built-in web interface disabled. gpt-oss-20b fits entirely into VRAM.

**Why I dropped it:**
- **Fast where speed mattered:** around 18 seconds of local processing instead of 3.5 minutes. Route selection and tool calls worked reliably.
- **Wrong where accuracy mattered:** when summarizing the cloud models' answers, it swapped sources and reversed statements. No prompt fixed this; it is a limitation of the model size.
- **Rephrasing loses context:** when the model rephrased my question to anonymize it, details were lost and the cloud models answered a different question.

### Attempt 3: Inkling as a second model

The idea was to use two models: Inkling for research, with internet access only through Squid, and Qwen for private data, with no web search at all. Inkling would never see private data.

I tested Inkling-2-Mini in two quantizations with the same prompt (temperature 0). SQ-15 added requirements I never asked for, while SQ-20 invented nothing, so SQ-20 won that test.

**Why I dropped it:** Qwen turned out to be faster on my PC, and I use paid AI services for research anyway. Inkling has been deleted; Qwen is now my only local model.

**What I took from it:** a model that adds unrequested content is useless for documentation. The [doc agent](09-local-doc-agent.md) must describe only what it actually reads.

### Ideas I rejected for the GPU

Local alert triage for Wazuh and CrowdSec, local page extraction before the cloud step, and local screenshot OCR. None of them justified the effort for my use. Anonymization by an AI model was dropped as well: if I have to define what counts as sensitive anyway, a plain script does it more reliably.

## What I learned

- **A local model on 16 GB of VRAM doesn't improve answer quality.** Models that can keep up with the large cloud models don't fit into this hardware, and summarizing their answers locally makes them worse, not better.
- **The value of the GPU is privacy, not quality.** It serves tasks that must stay local, such as working with my real setup or my own online exposure.
- **Rules belong in code, not in the prompt.** A model instructed to always search the web still decides on its own that it doesn't need to. Web search, limits and approval dialogs are enforced by the pipeline.
- **A second vendor as reviewer pays off.** Codex found real errors in Claude's answers in every test run, because it has different blind spots.
- **Placeholders pseudonymize; they don't anonymize.** The cloud still learns the structure of my homelab, just not the identifiers. More specific answers always reveal more of that structure.
- **Language models have no clock.** Timestamps written by a model are fabricated; real times come from the tool code.

## Ideas for later

The most important use of the local model has become a project of its own: the [local documentation agent](09-local-doc-agent.md). These ideas remain open:

- **Small, fast local model:** test Strata's small model for quick local tasks such as short code snippets and syntax checks, where the pipe would be excessive.
- **Coding assistant in VSCodium:** two connections, one to Claude Code for larger tasks and one to the local model for code that must not leave the PC.
- **Inbound check:** scan cloud answers locally for prompt injection before I read them.
- **More local roles:** a second profile without internal access that drafts emails from templates, and selected sites such as privacy guides as additional knowledge sources.
- **Automatic sync:** trigger the knowledge base sync automatically instead of manually.
