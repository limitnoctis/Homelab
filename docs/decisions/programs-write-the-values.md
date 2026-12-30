# Decision: programs write the values, the model explains them

[← Project 09, Who does what](../../projects/09-local-doc-agent.md#who-does-what)

**Status:** in use since December 23, 2026, for Proxmox and OPNsense since the end of December.

## Problem

The model copied text that only had to be transferred:

- **Live values:** the `collector` copied kernel settings, addresses, routes, open ports and loaded firewall rules into the documentation. Every value was a chance for a copying error.
- **The questionnaire:** the model copied about 17,000 characters, twice, and lost the finding of every question it merged.

## Decision

Whatever only has to be copied is written by a program. The model explains what the values mean.

## Result

Programs write everything that only has to be copied:

- **`topic-build` writes the live values** of a host into the page.
- **On Proxmox and OPNsense, a program writes every value.** Settings and firewall rules go directly from the API into the table. For every filter rule, the program also writes a sentence of its own, and the model only explains how the rules belong together. Only fixed, read-only addresses are queried, and secret fields are redacted before an agent sees them.
- **`questionnaire-build` copies every question word for word.** The model only decides which questions belong together.

**What this doesn't solve:** the explanations still come from the model. In a [test with Swift](../local-ai/runs-and-benchmark.md#test-wrappers), 6 of 126 explanations of firewall rules named an address or port that isn't in the rule.
