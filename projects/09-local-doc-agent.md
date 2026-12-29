# Project 09 – Automatic Homelab Documentation

My homelab documents itself: AI agents read my servers, look up what the settings mean and ask me about the decisions behind them. The goal is that this repository, the one you are reading, is updated from that documentation.

**Status:** In progress. The first step works for two hosts.
**Period:** since December 2026

## Why

My documentation was always behind the real state of the homelab. Keeping it up to date takes time, and details get lost.

Today, I let AI write down the latest state of my work in documents, and Claude generates the pages of this repository from them. That works, but it depends on what was mentioned in a chat, not on what is really configured on my servers. So the source should be the servers themselves:

- **Private first:** the full documentation contains addresses and configuration values, so it stays in my network. The public version is derived from it.
- **Verifiable:** every value names where it was read, every explanation names its source. What the agents don't know, they mark as unknown.
- **Read-only:** documenting a host never changes it.
- **My decision:** nothing is published without my review.

## From the hosts to this repository

![Five steps from the hosts to this repository](../docs/documentation-pipeline.svg)

1. **Document (works for two hosts).** Agents write the private documentation and a file with questions for me.
2. **Complete (planned).** My answers become part of the documentation, so it also explains why something is configured the way it is.
3. **Rewrite (planned).** A local model removes secrets and internal details and turns the content into pages for readers ([design decision](../docs/decisions/local-model-writes-public-docs.md)).
4. **Review (planned).** I check every change in my own Gitea, after an automatic scan for secrets.
5. **Publish (planned).** Only I push to GitHub.

The private documentation has a second use: it becomes the knowledge base for my [local AI](03-local-ai-strata.md#chat-with-knowledge-bases), so I can ask questions about my own homelab.

## Step 1 in detail: documenting a host

The agents, the programs around them and their limits are described in [Project 03](03-local-ai-strata.md#agents-for-long-tasks). This is what they do here, from a single prompt:

![Overview: one prompt, three phases, a private repository and a questionnaire](../docs/doc-agent-overview.svg)

1. **Document.** The local model reads one host after the other and writes one page per topic. The basic topics, such as network, firewall and system security, are the same for every host, so nothing important is left to chance ([design decision](../docs/decisions/fixed-topics.md)).
2. **Research.** For every changed configuration file, the vendor documentation shows what the settings do and which values are recommended. This part can run [in the cloud](03-local-ai-strata.md#cloud-research-with-the-boundary-in-code-ask-docs), because it doesn't need any of my configuration values.
3. **Ask.** The local model compares the recommendations with the real values. Whatever neither the host nor the documentation can explain becomes a question for me ([design decision](../docs/decisions/when-to-ask.md)).

Failed hardening checks of the operating system come directly from Wazuh, without a model ([design decision](../docs/decisions/hardening-checks-by-wazuh.md)).

### Who does what

Each phase has agents, which judge and write, and wrappers, which do everything that has only one correct answer:

![Agents and wrappers in the three phases](../docs/doc-agent-process.svg)

## Results

My two test hosts are `wazuh` and `checkmk`. They run my security and health monitoring and have the most extensive configurations, so mistakes show up there first.

| | Best run so far (Dec 25) |
|---|---|
| Time for both hosts | 3.1 hours, unattended |
| Changed files described | 140 of 141 |
| Questions for me | 101 |

"Described" doesn't mean "correct". I check that separately, with samples against the source. Many of the questions were still about files that don't matter. A new rule is meant to fix that, but it hasn't been proven in a full run yet. How the runs compare is in [Runs and benchmark](../docs/local-ai/runs-and-benchmark.md).

## Next steps

1. **Write my answers back** into the documentation. Without this step, the process ends with the questionnaire.
2. **More hosts:** the container hosts, then Proxmox and OPNsense. I deliberately left some outdated [firewall rules](../examples/firewall-rules.md) in place to see whether the process finds them.
3. **Build the way to this repository:** remove secrets, rewrite, review.

## Background

- [Project 03 – Local AI](03-local-ai-strata.md): the model, the agents and their security
- [Mistakes made](../docs/decisions/mistakes-made.md) and [Rejected ideas](../docs/decisions/rejected-ideas.md)
- [All design decisions](../docs/design-decisions.md#automatic-homelab-documentation)
- [Rant](../docs/rant.md)
