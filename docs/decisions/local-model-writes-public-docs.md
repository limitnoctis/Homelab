# Decision: a local model will write the public documentation

[← Project 09, From the hosts to this repository](../../projects/09-local-doc-agent.md#from-the-hosts-to-this-repository)

**Status:** planned.

## Before

This is how the pages you are reading are made today:

1. I plan, build and test together with AI.
2. I regularly let the AI write down the latest state in a document.
3. From these documents, Claude generates the pages of this repository.
4. I read them in my own Gitea, have them corrected and push them to GitHub.

I don't write the pages by hand. What comes from me is the work they describe, the decisions, and the corrections.

## Decision

A local model takes over step 3. It writes the pages from the documentation that my agents generate. The review stays with me.

- **It's private.** The full documentation contains addresses and configuration values. A local model may read it, a cloud model may not.
- **It's predictable.** In my experience, a local model makes smaller mistakes, but the same kind of mistakes every time. I can write a check for those.

## Consequences

- A small model writes and summarizes worse than a large one, see [Cloud pipe on hold](cloud-pipe-on-hold.md). It will need small tasks, fixed formats and checks in code, like the [agents that document my hosts](../../projects/03-local-ai-strata.md#agents-for-long-tasks).
- Until it works, Claude keeps generating these pages.
