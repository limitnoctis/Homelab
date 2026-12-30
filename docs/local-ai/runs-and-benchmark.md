# Runs and Benchmark

[← Project 09, Results](../../projects/09-local-doc-agent.md#results) · [← Project 03, Measuring](../../projects/03-local-ai-strata.md#measuring)

How I test the automatic documentation: which hosts, which models, and what came out. Every run starts from empty documentation.

## Three levels of tests

| Level | Systems | What it shows |
|---|---|---|
| **Test hosts** | `wazuh` (Ubuntu), `checkmk` (AlmaLinux) | the differences between Debian/Ubuntu and the Red Hat family, and which local model does better |
| **Test wrappers** | Proxmox, OPNsense, one container host | the different ways of access: two APIs, and containers over SSH |
| **Homelab** | all 11 systems | the actual purpose, not a benchmark. **In progress** |

The idea is one example per category instead of all systems. That saves tokens, and mistakes are mostly in the differences. Test hosts and test wrappers run together in one run, but the dashboard counts them separately.

## How the runs developed

The first series: the same two test hosts, with improvements to agents and wrappers from run to run. The questions were still part of the run.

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

## Which local model documents best

The setup is frozen, only the local model changes. Same two hosts, no errors in any run, everything on one graphics card with 16 GB. The numbers are the average of three runs each:

| | Swift | IQ3_XXS | Venus |
|---|---|---|---|
| Total time with questionnaire | **1.42 h** | 1.73 h | 2.02 h |
| Documentation and research only | **1.27 h** | 1.51 h | 1.84 h |
| Size of the documentation | 378 KB | 392 KB | **506 KB** |
| Files described | 143 | 131 | **145** |
| Values with an exact source | 346 | 495 | **923** |
| Share of exact values | 87.8 % | **96.4 %** | 92.5 % |
| Value isn't in the file it names | 2.3 % | **1.2 %** | 3.7 % |
| Important questions asked, of 5 | **4.0** | 3.3 | 3.7 |

"Exact" means that the value is at the place in the file that the documentation names.

| Single runs | Swift | Venus |
|---|---|---|
| Hours | 1.48 / 1.44 / 1.34 | 1.99 / 2.05 / 2.03 |
| Values with an exact source | 322 / 341 / 376 | 1003 / 810 / 955 |
| Share of exact values | 85.0 / 94.7 / 83.6 % | 90.9 / 94.7 / 91.8 % |
| Important questions, of 5 | 3 / 5 / 4 | 4 / 4 / 3 |

**The result:** Venus takes 42 % longer than Swift, but writes 34 % more and delivers 167 % more values with an exact source. That's why [Venus documents my homelab](../decisions/separate-questionnaire.md), and Swift is for quick tests.

**What to keep in mind**
- Venus most often names a value that isn't in the file it cites. I check important values before I change anything on a host.
- Part of what Venus writes in addition is default content.
- Two of the three IQ3_XXS runs used an older version of Strata, and I left out the weakest of its four runs. Neither affects the comparison of Swift and Venus.

## Test wrappers

The first run with test hosts and test wrappers together, with Swift: 205 minutes without an error, 278 files described, 4 without a result. All three ways of access work.

A run without errors can still contain mistakes, so I compared the explanations of OPNsense with the real entries. All 126 filter rules have an explanation, but in six of them, the check found an address or port that isn't in the rule. Of the 76 aliases, 62 have an explanation. That's why I check the result and don't rely on the run log.

## The whole homelab

The first attempt on December 29 crashed on `ctsrv`. While looking for the cause, I found the bigger problem: on the container hosts, the context of the lead agent overflowed, which cost a lot of time and could lose assignments. Since then, the plan of a host is stored in a file, and several short sessions work through it ([design decision](../decisions/plan-outside-context.md)).

The run with this new process is in progress. There are no results yet.

## Benchmark dashboard

A Grafana dashboard follows every run live and compares it with earlier ones: time per phase, documented files, tokens and failed tool calls. I can switch between the tests and between the local models. It measures time and scope, not quality.

![How run data reaches the dashboard](../benchmark-dashboard.svg)

- **No change to the agents.** A script reads what already exists: the Git history and the database of OpenCode.
- **Only numbers leave my desktop.** The database contains configuration values, so the script writes only numbers and fixed names, and drops every line that contains anything else.
- **Separated:** the script has no network access. Alloy, which has it, can't read the database.
- **No second Loki:** the benchmark uses the existing one with its own stream and retention.

## How I compare runs

1. **Only complete runs count:** all hosts and phases of the test, starting from empty documentation. I release each one by hand with a git tag.
2. **Only the same level is compared.** Test hosts are never compared with test wrappers or the whole homelab.
3. **Only documentation and research.** The questionnaire is no longer part of a run, so new runs are compared without it.
4. **Several runs per model.** The results of the same model vary, so one run isn't enough.
5. **No mixed results.** A run in which the local model had to take over from the cloud doesn't count.
6. **Time spent standing still is subtracted,** for example when a run hung overnight.
7. **One question at a time.** The first was local against cloud research, and the answer was [both](../decisions/cloud-first-research.md). The second was which local model documents best.
