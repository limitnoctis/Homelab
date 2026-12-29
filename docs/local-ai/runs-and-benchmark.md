# Runs and Benchmark

[← Project 03, Measuring](../../projects/03-local-ai-strata.md#measuring) · [← Project 09, Results](../../projects/09-local-doc-agent.md#results)

How my agents developed, and how I compare their runs. The task is always the same: [documenting two hosts](../../projects/09-local-doc-agent.md#step-1-in-detail-documenting-a-host).

## How the runs developed

All runs document `wazuh` and `checkmk` from empty documentation.

| Run | Time | What was new |
|---|---|---|
| By hand | not measured | one prompt per part of a host, sized to fit into the context of 128K. The baseline for quality |
| Dec 7–8 | about 12 h | one prompt for everything, agents with one task each |
| Dec 21 | 5.4 h | wrappers decide what has only one correct answer |
| Dec 23 | 4.6 h | larger research groups and a plugin that makes agents wait |
| Dec 25 | 3.1 h | cloud research |

| | Dec 7–8 | Dec 21 | Dec 23 | Dec 25 |
|---|---|---|---|---|
| Documentation | 5.9 h | 2.7 h | 2.7 h | 1.6 h |
| Research | 5.2 h | 2.4 h | 1.5 h | 0.5 h |
| Questions | not measured | 0.3 h | 0.4 h | 0.9 h |
| Files described | not comparable | 145 | 132 | 140 |
| Files without a result | not comparable | 12 | 11 | 1 |

**The step that didn't work:** between Dec 8 and Dec 21, I added an agent that was meant to derive permissions and connections from the documented values, before those values were reliable. I stopped that run and went back to three tasks: document what is configured, look up what it does, and ask me only about real decisions. The Dec 21 run is the result, see [Mistakes made](../decisions/mistakes-made.md).

On the evening of Dec 25, the cloud limit was reached during a run. The local model took over four groups, then the cloud continued, and the run finished without an error. Because local and cloud research are now one setup, a new series of measurements starts from zero.

## Benchmark dashboard

A Grafana dashboard follows every run live and compares it with earlier ones: time per phase, documented files, questions, tokens and failed tool calls. It measures time and scope, not quality.

![How run data reaches the dashboard](../benchmark-dashboard.svg)

- **No change to the agents.** A script reads what already exists: the Git history and the database of OpenCode.
- **Only numbers leave my desktop.** The database contains configuration values, so the script writes only numbers and fixed names, and drops every line that contains anything else.
- **Separated:** the script has no network access. Alloy, which has it, can't read the database.
- **No second Loki:** the benchmark uses the existing one with its own stream and retention.

## How I compare runs

1. **Only complete runs count:** both hosts, all phases, starting from empty documentation. I release each one by hand with a git tag.
2. **No mixed results.** A run in which the local model had to take over from the cloud doesn't count.
3. **No run twice.** Every run on the dashboard contains an improvement, so I can see what better quality costs in time.
4. **Time spent standing still is subtracted,** for example when a run hung overnight.
5. **One question at a time.** The first was local against cloud research, and the answer was [both](../decisions/cloud-first-research.md). The next one is which small local model works best in the same setup.
