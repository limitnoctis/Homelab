# Decision: Sonnet instead of Opus for the cloud research

[← Project 03, Cloud research](../../projects/03-local-ai-strata.md#cloud-research-with-the-boundary-in-code-ask-docs)

**Status:** in use since December 25, 2026, not yet proven in a full run.

**Before:** Claude Opus 5.5 did the cloud research. The last runs cost about $10 to $13 each at list price and took a large share of the limit of my subscription, which I share with everything else I use it for.

**Decision:** Claude Sonnet 5.6. It costs [half as much per token](https://platform.claude.com/docs/en/about-claude/pricing). The task suits a smaller model: read vendor documentation, fill in a fixed format, name the source. Code checks sources and values afterwards.

| Alternative | Why not |
|---|---|
| Free providers | I found none that is free, reliable and excludes training on my data |
| LiteLLM to distribute requests | a [compromised release stole credentials](https://www.helpnetsecurity.com/2026/10/22/litellm-compromised-supply-chain-attack-pypi-docker/) in 2026, and it would add nothing here |
| A coordinator that picks a model per task | all groups are the same kind of task, a fixed order is enough |

**Consequences:** half the price per token doesn't automatically mean half the usage. The next full run shows whether the quality stays the same.
