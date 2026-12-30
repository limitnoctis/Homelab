# Decision: code instead of model decisions

[← Project 03, Agents for long tasks](../../projects/03-local-ai-strata.md#agents-for-long-tasks)

**Status:** in use since December 23, 2026.

## Problem

The agents decided everything themselves, even where there is only one correct answer: which file was changed, which topic it belongs to, which step comes next. Each of these decisions cost a request, came out differently from run to run, and could be wrong. Strata only works on one request at a time, so every one of them also made the run longer.

## Decision

Whatever has only one correct answer is left to wrappers: bundles of calls to existing tools, such as `ssh`, `rpm` or `git`, which serve a common purpose in the order in which they are called. Some of mine also check the result. The model reads, describes and asks.

## Result

The agents judge, and the wrappers do the rest. Each wrapper solves a problem of its own:

| Wrapper | What it took over from the model |
|---|---|
| `run-plan` | [naming the next step](run-plan-names-the-next-step.md) |
| `topic-plan` | [remembering the plan of a host](plan-outside-context.md) |
| `inventory` | [finding the files of a topic](fixed-topics.md). It also sorts files whose topic never depends on the host |
| `topic-build`, `questionnaire-build` | [copying values and questions](programs-write-the-values.md) |
| `research-plan` | [forming the research groups](research-groups-by-code.md) |

For both test hosts, the first run with wrappers took 4.6 hours instead of 5.4, with no measured loss of accuracy. The documentation got narrower: fewer files are described in detail.

## What it changed

| | Dec 21 run | Dec 23 run |
|---|---|---|
| **Total time, both hosts** | 5.36 h | **4.60 h** (−14 %) |
| Phase 1: documentation | 2.66 h | 2.69 h |
| **Phase 2: research** | 2.40 h | **1.48 h** (−38 %) |
| Phase 3: questions | 0.30 h | 0.44 h |
| Model responses in total | 1,850 | 1,230 |
| Research agents | 77 | 35 |
| Files researched | 157 | 143 |
| Research time per file | 55 s | 37 s |

**The larger groups are the most likely reason.** Each research agent starts with an empty context. It reads its instructions, finds the right vendor documentation and writes a report. With about four files per agent instead of two, this overhead occurs half as often. Files of the same software lie next to each other, so they often share the same documentation.

**It isn't just because there were fewer files.** The time per file also fell by about a third.

**Phases 1 and 3 did not get faster.** In phase 1, the wrappers bring consistency, not speed. In phase 3, `questionnaire` needed 3 responses instead of 7, but `ask-host` reasoned much longer, which cost more than that saved.

## Did the quality suffer?

I compared every documented value that names a single `file:line` with that line on the host, and every cited source with the pages the agents really fetched.

| Check | Dec 21 run | Dec 23 run |
|---|---|---|
| Value is exactly at the cited line | 83 % (883 of 1,067) | 84 % (642 of 761) |
| Value not found in the cited file | 41 (3.8 %) | 10 (1.3 %) |
| Cited source never fetched | 3 of 226 | 0 of 183 |
| Researched files without a result | 12 of 157 (7.6 %) | 11 of 143 (7.7 %) |
| Failed agents | 0 | 0 |

**Why larger groups didn't hurt:** the share of files without a result stayed the same. I had rejected larger groups earlier because of quality concerns. Measurements from two later runs showed that groups of five did no worse than single files, so I brought them back with a hard limit of five.

**What got narrower:** 132 files are described instead of 145. Unchanged package files are now only listed. That is intended, but some effective default settings are no longer written down.

**What the numbers don't prove:** this is one run. All changes went in together, and OpenCode moved from 2.5.0 to 2.6.7 in between. The total is measured, but I can't say how much each wrapper contributed. A second run with the same setup has to show whether the result is stable.
