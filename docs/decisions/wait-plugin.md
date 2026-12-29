# Decision: a plugin that makes agents wait

[← Project 03, Agents for long tasks](../../projects/03-local-ai-strata.md#agents-for-long-tasks)

**Status:** in use since December 23, 2026.

**Before:** a lead agent starts a sub-agent and should wait for its report. Since version 2.3.0, OpenCode always runs sub-agents in the background, and my lead agent didn't wait, although its prompt told it to.

**Decision:** a small plugin enforces the wait in code.

## The problem

`host-lead` hands one topic at a time to a `collector`, waits for its report and continues. For this, it has to wait. Since Dec 24, the plugin and `run-plan` commit every finished step, and the agents have no git rights.

Up to 2.2, OpenCode did that by default: the call that starts a sub-agent stayed open until the sub-agent was finished. [Version 2.3.0](https://opencode.ai/changelog/v2.3.0) (Nov 13, 2026) changed this in [PR #63382](https://github.com/anomalyco/opencode/pull/63382) and removed the option. The call now returns at once, and the report arrives later as a message.

For someone chatting with an agent, that is useful, because they can keep working. For my unattended chain, it is a problem: `host-lead` has nothing else to do, but gets its turn back immediately.

In the Dec 22 run, it asked for progress more than 130 times and told running collectors to finish at once. This hurts twice:
- **Speed:** every question is another request to a model with a single slot.
- **Quality:** a collector that is pushed to finish may stop before it has read everything.

## Why a rule in the prompt wasn't enough

The rule already existed twice. My prompt said to wait, and OpenCode itself tells the model: "DO NOT sleep, poll, proactively check on its progress, or duplicate this subagent's work" ([source](https://github.com/anomalyco/opencode/blob/v2.6.7/packages/core/src/tool/plugin/subagent.ts)). The model still did it.

Others have the same problem:
- [Issue #64073](https://github.com/anomalyco/opencode/issues/64073) asks for the waiting call back, because background sub-agents pollute the context of the parent agent and waste tokens.
- [Issue #66567](https://github.com/anomalyco/opencode/issues/66567) asks for a way to force agents to wait. It was closed as a duplicate of #64073.
- In [issue #63785](https://github.com/anomalyco/opencode/issues/63785), an agent with nothing else to do made up an answer instead of waiting. The project's bot replied: "Whether it waits depends on the model following the tool's instructions."

That last sentence is the reason for the plugin. Something the whole run depends on shouldn't depend on the model following an instruction.

## What the plugin does

The plugin hooks into the call with which `host-lead` starts a `collector`:

1. **Before the call:** it refuses a second collector while one is working, and any message to a collector that has already been started.
2. **After the call:** it keeps the call open until the collector has sent its final report. The report becomes the result of the call, as it was before 2.3.0.
3. **If a collector stops without a report:** it sends a reminder after 3 minutes, at most three times. After that, `host-lead` counts the topic as an error and continues.
4. **If the plugin itself fails, or after 90 minutes:** the call returns as OpenCode made it. The plugin can't block a run forever.

The collectors stay visible in OpenCode as normal sub-agents, because the plugin only holds back the answer to `host-lead`.

It started with this one pair of agents. When another lead started the same research twice, I extended it to every lead that starts sub-agents: the plugin refuses a duplicate start and makes the lead wait for the report. In addition, `project-lead` and `research-lead` ask a wrapper for every step, and `run-plan` and `research-plan` answer "wait" while an agent is still working.

The plugin is a single file without dependencies. It belongs to root, the agents can't change it, and the OpenCode policy allows it explicitly.

## Result

In the Dec 23 run, `host-lead` needed 94 responses instead of 184 on Dec 21. Every agent finished successfully, and the watchdog never had to step in. One response of `host-lead` lasted 18 minutes. That isn't a hang: it is the lead waiting for its collector.

## Alternatives I didn't use

| Alternative | Why not |
|---|---|
| A stricter prompt | the rule existed twice and didn't hold |
| Staying on OpenCode 2.2 | no more updates and fixes for a tool that has access to my hosts |
| The experimental flag `subagent_join` | in the source of 2.6.7, it only reduces how often a sub-agent reports back. The call still returns immediately |
| The `subagent_wait` plugin suggested in #66567 | it starts the child session without a parent, so the collector would no longer belong to its lead |

If OpenCode brings back a waiting call, the plugin can go.
