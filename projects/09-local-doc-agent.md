# Project 09 – Automatic Homelab Documentation

AI agents read my servers, write down how they are configured, look up what the settings mean and ask me about the decisions behind them. The goal is that this repository, the one you are reading, is updated from that documentation.

**Status:** In progress
**Period:** since December 2026

## Why

I don't like writing documentation. I'd rather work with AI, so I want a local AI that documents my homelab on its own.

My documentation was always behind the real state of the homelab. Keeping it up to date takes time, and details get lost.

Today, this repository is written from summaries of my chats with AI. That works, but it depends on what was mentioned in a chat, not on what is really configured on my servers. So the source should be the servers themselves:

- **Private first:** the full documentation contains addresses and configuration values, so it stays in my network. The public version is derived from it.
- **Verifiable:** every value names where it was read, every explanation names its source. What the agents don't know, they mark as unknown.
- **Read-only:** documenting a host never changes it.
- **My decision:** nothing is published without my review.

## From the hosts to this repository

![How this repository is updated today, and how local agents are planned to do it](../docs/documentation-pipeline.svg)

**Today,** the pages you are reading are made like this:

1. I build something new in my homelab together with AI.
2. When I remember to, I let the AI summarize what is new in a Markdown file.
3. I copy it into a chat that only takes care of this repository. It turns the summary into patches.
4. I apply the patches in my own Gitea and read the result. Where the AI was inaccurate, or where I want something structured differently, I send it back until I'm satisfied.
5. I push it to GitHub. Claude and ChatGPT can't access my Gitea, so this is the first time they can read the finished result.

**Planned** is the same process, but it starts from my hosts, and local agents take over the steps in the middle ([design decision](../docs/decisions/local-model-writes-public-docs.md)):

1. **`change-lead`** does what [`project-lead`](#who-does-what) does today, but compares the result with the existing private documentation. What has changed goes into a Markdown file. It replaces the summary I have to ask for today.
2. **Another agent** gets access to my Git and builds these changes into this repository, without secrets and internal details. No more patches that I have to apply by hand.
3. **I read the result in Gitea,** as I do now, and only I push to GitHub.
4. **Claude and ChatGPT** can then look for mistakes in what is public.

The private documentation has a second use: it becomes the knowledge base for my [local AI](03-local-ai-strata.md#chat-with-knowledge-bases), so I can ask questions about my own homelab.

## Documenting the homelab

The agents can only notice a change if they know the current state. That's why the first step is to document the whole homelab once. A single prompt starts the documentation and the research. The questions are a run of their own:

![Overview: one prompt, documentation and research, a private repository and a separate questionnaire](../docs/doc-agent-overview.svg)

### Who does what

This is how the [agents and wrappers](03-local-ai-strata.md#agents-for-long-tasks) work together in a run. I set the requirements and decide on the design, AI writes the code.

![Agents and wrappers in the documentation run and the separate questionnaire](../docs/doc-agent-process.svg)

The local agents run on [Venus, which documented the most values with an exact source](../docs/decisions/separate-questionnaire.md).

1. **`project-lead` keeps the run going.** It gets my prompt and starts one agent after the other. Which one comes next [is decided by a program, `run-plan`](../docs/decisions/run-plan-names-the-next-step.md). [A plugin makes every lead wait](../docs/decisions/wait-plugin.md) until the agent it started has finished.
2. **A first `host-lead` plans the host.** It gives every file a topic. [Six basic topics are the same for every Linux host](../docs/decisions/fixed-topics.md), such as network, firewall and system security. All other software is found [by the traces it leaves](../docs/decisions/software-by-its-traces.md), such as open ports, services and timers.
3. **More `host-lead` sessions work through the plan.** [The plan is stored in a file by `topic-plan`](../docs/decisions/plan-outside-context.md), so each session can start with an empty context. After 10 topics or 70,000 tokens, the next one takes over.
4. **A `collector` documents one topic.** It gets [a complete list of its files](../docs/decisions/fixed-topics.md), reads them on the host and writes the page. Live values such as open ports, and everything from Proxmox and OPNsense, [are written by a program](../docs/decisions/programs-write-the-values.md). The model explains them.
5. **A last `host-lead` writes the overview** of the host from the saved reports. `sys-overview` then adds the host to the pages about the network, services and outbound connections.
6. **`research-lead` has the settings looked up:** what does a setting do, and which value is recommended? [A program forms groups of at most five files](../docs/decisions/research-groups-by-code.md). [Codex researches first, then Claude](../docs/decisions/cloud-model-for-research.md). If neither is available, [the local model takes over](../docs/decisions/cloud-first-research.md). The cloud models never see my configuration values.
7. **The questions for me are [a run of their own](../docs/decisions/separate-questionnaire.md).** The local model compares the recommendations with the real values. [The research decides which files are worth a question](../docs/decisions/when-to-ask.md). [Failed hardening checks come directly from Wazuh](../docs/decisions/hardening-checks-by-wazuh.md).

Each link leads to the problem behind that step, what I decided, and the result.

What the agents may access and how they are contained is described in [Project 03](03-local-ai-strata.md#security).

## Results

I test in three levels, from two hosts to the whole homelab. How the runs developed and all numbers are in [Runs and benchmark](../docs/local-ai/runs-and-benchmark.md).

| Level | Systems | Result |
|---|---|---|
| **Test hosts** | `wazuh` (Ubuntu), `checkmk` (AlmaLinux) | from about 12 hours in the first run to about 2 hours with Venus, including the questions |
| **Test wrappers** | Proxmox, OPNsense, one container host | all three ways of access work |
| **Homelab** | all 11 systems | in progress |

**Which model documents:** I compared local models in the same setup, three runs each.

| | Swift | Venus |
|---|---|---|
| Documentation and research | **1.27 h** | 1.84 h |
| Files described | 143 | **145** |
| Values with an exact source | 346 | **923** |
| Share of exact values | 87.8 % | **92.5 %** |

The documentation becomes a knowledge base, so a value with an exact source counts more than time. That's why Venus writes it.

**"Described" doesn't mean "correct".** In 3.7 % of the cases, Venus names a value that isn't in the file it cites. In an earlier test with Swift, 6 of 126 explanations of firewall rules named an address or port that isn't in the rule. I check important values before I change anything on a host.

## Next steps

1. **Finish the run across the whole homelab** and check the result, above all whether the plan in a file keeps the context small on every host. I deliberately left some outdated [firewall rules](../examples/firewall-rules.md) in place to see whether the process finds them.
2. **Create the questionnaire** from the finished documentation, with Swift as the candidate.
3. **Write my answers back** into the documentation, so it also explains why something is configured the way it is. Without this step, the process ends with the questionnaire.
4. **Build `change-lead`,** which finds out what has changed since the last run.
5. **Build the agent with access to my Git,** which brings these changes into this repository.

## Background

- [Project 03 – Local AI](03-local-ai-strata.md): the model, the agents and their security
- [Mistakes made](../docs/decisions/mistakes-made.md) and [Rejected ideas](../docs/decisions/rejected-ideas.md)
- [Working efficiently with AI agents](../docs/working-with-ai-agents.md): the rules I follow, with sources
- [All design decisions](../docs/design-decisions.md#automatic-homelab-documentation)
- [Rant](../docs/rant.md)
