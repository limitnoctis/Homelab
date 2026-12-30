# Decision: cloud research first, local research as the fallback

[← Project 03, Cloud research](../../projects/03-local-ai-strata.md#cloud-research-with-the-boundary-in-code-ask-docs) · [← Project 09, Who does what](../../projects/09-local-doc-agent.md#who-does-what)

**Date:** December 25, 2026. **Status:** in use, and the fallback has worked in a real run. Since Dec 29, the cloud consists of [two models](cloud-model-for-research.md).

## Problem

The research looks up in the vendor documentation what each configuration file does. Neither way of doing it was good enough alone:

- **Only local:** the best run needed 1.5 hours for the research on two hosts and left 11 files without a result.
- **Only in the cloud:** faster and with fewer gaps, but my subscription has a limit. When it is reached, an unattended run stops.

## Decision

I keep both. The cloud does the research as long as it answers. If the limit is reached or the cloud can't be reached, the local model takes over, one group of files at a time. Only the research can run in the cloud, everything that reads my hosts stays local.

## Result

The local model is the fallback for the cloud. In the Dec 25 run, the research took 0.5 hours and left 1 file without a result. On the same evening, the fallback was needed for the first time: the limit was reached, the local model took over 4 groups, and the run finished without an error.

The rest of this page shows what the decision is based on.

## The data

All runs document the same two hosts from empty documentation with the same local model. All finished without an agent error.

| | Dec 21, local | Dec 23, local | Dec 23, cloud | Dec 24, cloud | Dec 24b, cloud | Dec 25, cloud |
|---|---|---|---|---|---|---|
| **Research** | 2.4 h | 1.5 h | 0.2 h | 0.5 h | 0.6 h | 0.5 h |
| Files described | 145 | 132 | 123 | 130 | 137 | 140 |
| Files without a result | 12 | 11 | 18 | 2 | 4 | 1 |
| Local tokens for research | 541,000 | 316,000 | 3,400 | 2,000 | 2,600 | 2,600 |
| Cloud usage at list price | – | – | $2.38 | $11.11 | $13.05 | $11.88 |
| Total time | 5.4 h | 4.6 h | 2.0 h | 2.7 h | 3.0 h | 3.1 h |
| Questions for me | 47 | 41 | 34 | 43 | 60 | 101 |

I have three older local benchmarks as well. They used earlier versions of the agents, so I left them out.

**What the data shows**
- Compared with the better local run, the last three cloud runs needed about a third of the research time.
- They left 1 to 4 files without a result instead of 11.
- They took almost all research work off my graphics card.

**What it doesn't show**
- The total time isn't a fair comparison. I also improved the documentation and question phases between the runs. Only the research row compares the two ways.
- The first cloud run was the fastest and had the most gaps. More effort per file closed them and cost about 20 minutes.
- "Described" doesn't mean "correct". I only checked samples against their sources.
- Later cloud runs also look for recommended hardening values. Since the combined version, local research does too, for services.

## The options

| Option | For | Against |
|---|---|---|
| Local only | no provider, no limit, nothing leaves my network | about three times the research time, more gaps |
| Cloud only | fastest, fewest gaps | a used-up limit stops an unattended run |
| Local first, cloud for the gaps | least cloud usage | keeps the slow path as the normal case, and needs a reliable check for bad answers |
| **Cloud first, local as the fallback** | fast in the normal case, still finishes without the cloud | two paths to maintain |

## What others found

I looked for evidence for and against this decision. I found no study that measures my exact setup, so these sources support parts of it.

**For it**
- **Web research is hard for small models.** In one [comparison from 2026](https://arxiv.org/pdf/2603.15594v1), most open models with around 30 billion parameters scored 4 to 35 % on a web research benchmark, the best one 43 %. The strongest closed models reached 49 to 55 %. Some closed models scored lower than the good open ones, so "cloud" alone doesn't guarantee quality.
- **Limits are part of the plan.** My subscription has [a five-hour and a weekly limit](https://support.claude.com/en/articles/11647753-how-do-usage-and-length-limits-work), shared with everything else I use it for. [Automated calls count against it too](https://support.claude.com/en/articles/15036540-use-the-claude-agent-sdk-with-your-claude-plan). A run that takes hours has to expect an empty limit.
- **Local first only pays off with a good check.** A [study on combining models](https://arxiv.org/html/2410.10347v3) calls a robust quality check after each answer critical when a weaker model goes first. My code can check whether a source was really fetched, but not whether a description is good.

**Against it**
- **An Amazon engineer advises against fallbacks.** In the Amazon Builders' Library, he writes that a [fallback is rarely used, hard to test, and can fail when you need it](https://builder.aws.com/content/3EuS9Sakq7L3VLQIF3qzfMfke1Y/avoiding-fallback-in-distributed-systems). If you do need one, exercise it as often as possible.
- **Local models can save a lot.** One [simulation](https://arxiv.org/pdf/2511.07885) used a large model only where a small local one was unlikely to get it right, and cut costs by 59 % with a router that was right 80 % of the time. Those were chat and reasoning questions, not research across web pages. Working together can also be cheaper: in [another study](https://arxiv.org/abs/2502.15964), a local and a cloud model shared the work, reached 97.9 % of the cloud model's quality and cost 5.7 times less.

**My conclusion:** for this job, cloud first is the most efficient option in time and in work for my own hardware. It isn't the cheapest one at list price. I accept that because the research runs within my subscription.

## Rules for the fallback

1. **Code decides, not the model.** The program that calls the cloud also decides when the local model takes over.
2. **Only a missing cloud triggers it.** A reached limit or no answer does. A file without a result doesn't, because that would hide mistakes in my own requests. LLM gateway guides [separate these cases](https://langfuse.com/resources/engineering/llm-provider-fallback.md) as well.
3. **Finished groups stay.** Only the current group is repeated. After 15 minutes, the program asks the cloud again.
4. **Every group records who researched it.** The run log shows for each host how many groups the cloud and how many the local model researched. Otherwise, I'd compare runs that aren't comparable.
5. **The data boundary never moves.** The cloud gets file paths, software versions and setting names, but no values. At first, the fallback only went to the local model. Since Dec 29, a second cloud model comes before it, with the same filtered request.
6. **The fallback is tested before every new version,** with a simulated limit in a complete test run. That's my answer to Amazon's warning.

## What happens next

The two versions are now one: the local and the cloud branch became a single branch, and the switch between them is gone. Because that changes the setup, I start measuring from zero: earlier runs stay as the evidence for this decision, but new runs aren't compared with them. A run in which the local model had to take over doesn't count as a benchmark.

**First real use, on the evening of Dec 25:** the five-hour limit was reached during research. The local model took over 4 groups, then the cloud continued. The run finished without an error. 3 of the 4 files without a result were on the host where the local model stepped in. A connection is likely, but not proven.

**Known weakness:** if a cloud model is no longer available at all, the program treats that as an outage and continues with the next one. The run log shows it, but nothing warns me yet.

**I'll reconsider this decision if** the fallback takes over in most runs, the cloud usage no longer fits into my subscription, or a local model gets close to the cloud's results in the same setup.
