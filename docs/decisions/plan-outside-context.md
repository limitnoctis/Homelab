# Decision: the plan lives outside the context

[← Project 03, Agents for long tasks](../../projects/03-local-ai-strata.md#agents-for-long-tasks) · [← Project 09, Who does what](../../projects/09-local-doc-agent.md#who-does-what)

**Status:** built. The run across the whole homelab, which tests it on every host, is in progress. There are no results yet.

## Problem

One lead agent kept everything about a host in a single conversation: the file lists, the assignments and all reports. With the two test hosts, that worked. On the container hosts, the context regularly overflowed:

| Host | Largest context, of 131,000 tokens | Summarized by OpenCode |
|---|---|---|
| `ctdmz` | 114,000 | once |
| `ctsrv` | 118,000 | twice |

That cost a lot of time. It was also a risk: which file belongs to which topic was only written in the conversation, and a summary can lose exactly that.

I only noticed it because the first attempt across the whole homelab crashed on `ctsrv`. The [crash itself](mistakes-made.md#the-plan-of-a-host-was-only-in-the-context) had a small cause and a small fix. The context was the real problem, and changing how the agents handle it was the main improvement.

## Decision

A small program, `topic-plan`, keeps a work list for each host in a file, and several short sessions of `host-lead` work through it:

![Before: one long session per host. Now: several short sessions with the plan in a file](../host-plan-before-after.svg)

1. **Plan:** one session gives every file and every trace of software a topic. The program closes the plan only when nothing is open.
2. **Hand out:** fresh sessions give the open topics to a `collector`, one after the other. The progress is saved in the file.
3. **Overview:** a last session writes the page of the host from the saved reports.

`project-lead` starts each session when `run-plan` names it as the next step. A session that hands out topics ends after 10 topics or 70,000 tokens. The current process as a whole is in the [process diagram](../../projects/09-local-doc-agent.md#who-does-what).

## Result

`topic-plan` stores the plan in a file, and several short `host-lead` sessions work through it. What this is meant to change:

- The context no longer grows with the size of the host.
- The plan decides whether a host is finished, not the agent's word.
- An interrupted run continues at the open topic instead of starting the whole host again.
- A collector can correct a wrong assignment if it gives a reason.

## What others found

**For it**
- Anthropic builds long-running agents around [a progress file and a fixed list of tasks](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents), so that a new session knows where the last one stopped.
- Summaries of a conversation [lose details](https://arxiv.org/abs/2611.25673), even with the strongest models.
- A long context [hurts even when nothing overflows](https://arxiv.org/html/2510.05381v1). In that test, open models mostly suffered more than closed ones.
- In [one comparison](https://arxiv.org/html/2605.09894), the translation of COBOL to Python, fixed workflows in code were about as accurate as workflows controlled by a model, varied less and needed far fewer tokens. The ones controlled by a model produced a working program slightly more often.

**Against it**
- Handing work over to a fresh agent [costs knowledge](https://arxiv.org/html/2611.18642v1), above all when notes are written from notes. That's why the first change of session comes after the planning. From then on, everything a session needs is in the file, and nobody has to remember anything.

No source tests exactly this setup with my model. The limits of 10 topics and 70,000 tokens are my own choice.

## Automatic summaries stay on as a safety net

The planned handovers should make summaries unnecessary, but I didn't switch them off. In OpenCode 2.6.7, that also removes the rescue when a context is full. In my test, the agent then stopped in the middle of a host.

## Trade-off

One more program to maintain.
