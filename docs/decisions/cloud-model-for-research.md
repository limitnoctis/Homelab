# Decision: research in three stages – Codex, Claude, local

[← Project 03, Cloud research](../../projects/03-local-ai-strata.md#cloud-research-with-the-boundary-in-code-ask-docs) · [← Project 09, Who does what](../../projects/09-local-doc-agent.md#who-does-what)

**Status:** in use since December 29, 2026.

## Problem

1. Claude Opus 5.5 did the cloud research. A run cost about $10 to $13 at list price and took a large share of the limit of my subscription.
2. On December 25, I switched to Claude Sonnet 5.6, which costs [half as much per token](https://platform.claude.com/docs/en/about-claude/pricing). The task suits a smaller model: read vendor documentation, fill in a fixed format, name the source.

One problem remained: I develop the agents with the same subscription. A long run used up the limit I needed for my own work, and after that, only the local model was left.

## Decision

| Stage | Model |
|---|---|
| 1 | Codex with GPT-6.2 Sol |
| 2 | Claude Sonnet 5.6 |
| 3 | the [local model](cloud-first-research.md) |

**The AI I don't develop with goes first.** At the moment I develop with Claude, so Codex starts. If I switch, the first two stages switch as well. That way, two separate limits come before the local model, and the research uses the one I need the least.

- **When the next stage takes over:** the limit is reached, the service is down, the answer takes too long or doesn't pass my checks. After a limit, Sol is tried again every 15 minutes.
- **Interchangeable:** both cloud models get the same filtered request without values, and the same code checks sources and format.
- **Contained:** a separate user, a read-only sandbox, shell and web search switched off. The only tool fetches vendor documentation from my allowlist.

## Result

The research starts with Codex, continues with Claude and ends with the local model.

The first run with all stages, measured on `wazuh` and `checkmk`:

| | Sol first | Sonnet only |
|---|---|---|
| Research time | 85 min | 40 min |
| Files described | 143 | 140 |

Sol answered 28 of the 73 groups of the whole run, then the Codex limit was reached. Sonnet took over the rest without an interruption. I checked 12 statements by Sol, and all of them were correct.

This shows that the stages work, not that Sol is better.

## Alternatives

| Alternative | Why not |
|---|---|
| Free providers | I found none that is free, reliable and excludes training on my data |
| LiteLLM to distribute requests | a [compromised release stole credentials](https://www.helpnetsecurity.com/2026/10/22/litellm-compromised-supply-chain-attack-pypi-docker/) in 2026, and it would add nothing here |
| A coordinator that picks a model per task | all groups are the same kind of task, a fixed order is enough |
