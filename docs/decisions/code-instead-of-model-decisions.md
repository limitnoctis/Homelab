# Decision: code instead of model decisions

[← Project 03, Agents for long tasks](../../projects/03-local-ai-strata.md#agents-for-long-tasks)

**Status:** in use since December 23, 2026.

**Before:** the agents decided everything themselves: which file was changed, which topic it belongs to, which step comes next. Each of these decisions has only one correct answer, but the result differed from run to run.

**Decision:** whatever has only one correct answer is left to wrappers: bundles of calls to existing tools, such as `ssh`, `rpm` or `git`, which serve a common purpose in the order in which they are called. Some of mine also check the result. The model reads, describes and asks.

**Result:** 4.6 hours instead of 5.4 for both test hosts, with no measured loss of accuracy. The documentation got narrower: fewer files are described in detail.

## The idea

**The model judges, code does everything mechanical.** A decision that has only one correct answer doesn't need a language model. Each one I leave to the model costs a request, can come out differently in the next run, and can be wrong.

Strata has a single slot, so only one agent can compute at a time. Every request I remove therefore shortens the run directly.

## What the wrappers do now

| Wrapper | Before | Now | Effect |
|---|---|---|---|
| `run-plan` (new) | `project-lead` worked out the next step itself. On Dec 22, two `host-lead` agents ran at the same time | names exactly one next step, checks the final reports, writes `run.md` and commits | no duplicate agents, and an interrupted run continues at the right step |
| `inventory --survey` (new option) | `host-lead` sorted every changed file into a topic and a tier. The result differed from run to run | lists every changed or self-created file. For files whose topic never depends on the host, topic and tier are fixed | the model only judges the files that need judgment |
| `inventory` + `topic-build` | `collector` copied live values into the documentation | code records kernel settings, addresses, routes, listening ports and loaded firewall rules, and writes them into the topic file | no copying errors, fewer tokens |
| `research-plan` | grouped files by service name, which `collector` words freely. The same host had 28 groups in one run and 38 in the next, 26 of them with a single file | groups by topic and path, in as few groups of at most 5 files as possible | about half as many research agents |
| `questionnaire-build` (new) | the model copied about 17,000 characters itself, twice, and dropped the finding of every merged question | the model only decides which questions belong together, code writes the file word for word | nothing is lost or reworded |

Tiers set the depth: A decides whether a service works or who has access, B holds other settings, C is only mentioned.

## Why the run is faster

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

**What got worse or narrower:**
- 132 files are described instead of 145. The security files I looked into, such as `sshd_config` and `sudoers` on `checkmk`, are unchanged package files, which are now only listed. That is intended, but some effective default settings are no longer written down.
- 221 values have no single `file:line` as their source, compared with 69. Most of those I could classify cite several places, `/proc`, `/sys` or a command. 10 only say "unknown".
- `checkmk` uses two spellings of the same path, `/omd/…` and `/opt/omd/…`.

**What the numbers don't prove:** this is one run. All changes went in together, and OpenCode moved from 2.5.0 to 2.6.7 in between. The total is measured, but I can't say how much each wrapper contributed. A second run with the same setup has to show whether the result is stable.
