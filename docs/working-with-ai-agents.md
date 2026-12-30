# Working efficiently with AI agents

[← Project 03, Agents for long tasks](../projects/03-local-ai-strata.md#agents-for-long-tasks)

These are the rules I follow when AI agents work unattended for hours. They come from my work with [local AI](../projects/03-local-ai-strata.md) and its first large task, the [automatic documentation](../projects/09-local-doc-agent.md) of my homelab.

My method: when a run goes wrong, I look for the cause, search for studies and vendor guidance on it, change the agents or the code, and measure the next run.

**In short**
- A full run took 5.4 hours on December 21 and 2.7 hours on December 24. The number of local model responses fell from 1,850 to 445.
- The local model is the same in both runs. The time was saved by giving it less to do: code makes the mechanical decisions, and a cloud model researches the public documentation.
- 14 rules are backed by published sources. The [rules at the end](#what-i-learned-without-finding-a-source) come only from my own runs.

I build the agents and wrappers with an AI assistant. I set the requirements, decide what goes in, run every test on my own hosts and decide whether a run counts.

**How to read the evidence:** each rule names what happened in my runs and what others found. The studies used other models and tasks, so they support a rule but don't prove it for my setup. Papers on arXiv are often not peer-reviewed. Vendor guidance is experience, not a controlled study.

## Giving agents work

### 1. One task per agent, with a fresh context

A single session that does everything loses track. Each of my agents has one job and starts with an empty context. It hands back a short report in a fixed format, not everything it has read. Even an agent with one task can read too much: my question agent once read all topics of a host and ran out of context twice. Now code splits the topics into batches, and each batch gets a new agent with an empty context.

**Evidence:** Chroma tested 18 models and found that they become [less reliable as the input grows](https://www.trychroma.com/research/context-rot). Related but irrelevant text made it worse. Anthropic recommends the [smallest set of useful tokens](https://anthropic.com/engineering/effective-context-engineering-for-ai-agents) and sub-agents that return only a summary.

### 2. Write a task like a form

Every agent prompt has the same parts, each in its own tag: role, input, steps and final report. The prompt says which message is the task, what the result looks like and when the agent is done. A task between two agents is a fixed form with nothing added.

**Evidence:** Anthropic found that every sub-agent needs [an objective, an output format, guidance on tools and clear boundaries](https://www.anthropic.com/engineering/multi-agent-research-system), otherwise agents duplicate work or leave gaps. It also recommends [tags](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/use-xml-tags) to separate the parts of a prompt. In a study of 1,642 multi-agent runs, [repeated steps and not knowing when to stop](https://arxiv.org/html/2503.13657v3) were among the frequent failures.

### 3. Fewer rules, and say what to do

My lead agents once kept waking each other. The cause was two rules in their own prompts, and the fix was to remove rules, not to add one. I now write instructions as "do this". Only security limits are written as prohibitions, and those are also enforced outside the prompt.

Rules that contradict each other cost time too. Two question rules applied to the same file and asked for opposite things, and the model started over about 390 times in one batch. Now the rules have a fixed order, and the first one that matches applies. Adding "don't start over" to the prompt didn't help, because it was already there. What helped was taking the decision away from the model, see rule 7.

**Evidence:** with 500 instructions at once, even the best of 20 models [followed only 68 %](https://arxiv.org/abs/2507.11538), and at high numbers, models mostly just left instructions out. With a small local model, [adding general rules to the prompt](https://arxiv.org/abs/2601.22025) cut correct answers in one test from 26 to 9 out of 30. An older study found that [negated prompts](https://arxiv.org/abs/2209.12711v1) get harder as models grow, for every type of model it tested. Anthropic also advises [saying what to do instead of what not to do](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/use-xml-tags).

### 4. "Unknown" is a valid answer, "missing" needs proof

My agents write "unknown" when they have no source. They may only claim that something is missing if the documentation shows where it would have to be. The question agent also writes one line for every file, "question" or "no question" with a reason, so a skipped file is visible.

**Evidence:** OpenAI explains that common training and tests [reward guessing over admitting uncertainty](https://openai.com/index/why-language-models-hallucinate/). In AbsenceBench, a strong model reached only [69.6 % F1](https://arxiv.org/abs/2506.11440v1) at noticing what had been removed from a text, although it could compare both versions.

### 5. Small pieces, and the state in files

Long results are written in parts of at most 150 lines, and code joins them. Research runs in groups of at most five related files. Plans and progress live in files, not in the context. A program keeps the work list of each host, and several short sessions work through it, see [The plan lives outside the context](decisions/plan-outside-context.md).

**Evidence:** models that can read 100,000 tokens still [struggled to write more than about 2,000 words](https://arxiv.org/abs/2408.07055) in one go, and splitting the task got them past that limit. Several similar items in one prompt cost [only about 3 points of accuracy and saved 31 to 82 % of the cost](https://arxiv.org/html/2406.10786v3), while mixed tasks did worse. That fits my result: related files in groups of five did no worse than single files. For long work, Anthropic uses [a progress file and the git history](https://anthropic.com/engineering/effective-harnesses-for-long-running-agents). A benchmark found that [summaries of a conversation lose details](https://arxiv.org/abs/2611.25673), even with the strongest models.

### 6. A correct rule can still be the wrong rule

Some questions recommended a hardening value that is correct, but not meant for my case. I could have deleted those questions, and the next run would have produced similar ones. Instead, every recommended value now has to say what it applies to and why it exists. The question agent compares that with the host before it asks.

It works the other way round too: I don't call an answer wrong before I've looked it up. Some questions that looked wrong at first turned out to be useful.

**Evidence:** a study on [rules applied outside their scope](https://arxiv.org/html/2609.35155v2) shows the same failure with documents that were all true. Stating the scope of the rule more precisely cut the targeted wrong answer in its test from 70.8 % to 22.6 %.

## What belongs in code

### 7. If there is only one correct answer, use code

A language model is for judgment: what does this setting do, and is it worth a question? Which file comes next, whether a file was changed and how files are grouped isn't judgment. Every such decision I leave to a model costs a request, can come out differently next time, and can be wrong.

The same goes for completeness: the model judges, code checks whether something is missing. For that, the prompt must not contain the answer. One of mine had "examples" of services to look for, and the list named every service I had. A complete result could simply come from the list, and a new service might never have been found. Now the prompt describes what software leaves on a host and names no products, see [Software is recognized by its traces](decisions/software-by-its-traces.md).

**Evidence:** Anthropic recommends [the simplest solution that works](https://anthropic.com/engineering/building-effective-agents) and separates fixed workflows in code from agents that decide for themselves.

### 8. If the run depends on it, enforce it

A prompt is a request, not a guarantee. My lead agent was told to wait for its sub-agent, but asked for progress more than 130 times. Another lead started the same research twice, which caused about 29 % of that run's cloud cost. Both are now blocked in code, for every agent that starts other agents.

**Evidence:** OWASP says that critical controls [must not be delegated to the LLM](https://genai.owasp.org/llmrisk/llm072025-system-prompt-leakage/), because they have to be deterministic and auditable. OWASP means security controls. I apply the same idea to the workflow.

### 9. Give each model the work it's suited for, and only the data it needs

The local model reads my configuration, because those values must not leave my network. The cloud model researches public vendor documentation, which it does faster. It gets file paths, software versions and setting names, but no values. Code draws that line, see [Project 03](../projects/03-local-ai-strata.md#cloud-research-with-the-boundary-in-code-ask-docs).

**Evidence:** Anthropic describes [sending tasks to different models](https://anthropic.com/engineering/building-effective-agents) depending on what they need. [PAPILLON](https://arxiv.org/abs/2410.17127) also combines a local model for private data with a stronger cloud model.

### 10. Check what the model really received

Some recommendations didn't fit my systems. The model wasn't the problem: for most files, my request didn't say which version was installed. Once code looked it up in the package database, 76 of 132 files carried a version instead of 19.

Another time, each hardening rule was capped at 900 characters. One rule had 913, so its recommended value lost its ending. The result looked plausible, had a valid source and was wrong. A limit has to fit the longest real input, or the cut has to be visible.

**Evidence:** a study of agent harnesses found that [34 % of tool results were cut](https://arxiv.org/pdf/2610.36114) before the model saw them, although the largest prompt used less than 6 % of the context window. Its repaired harness cuts by whole records instead, and offers the rest on request as a safety net.

### 11. Check claims in code, not with a second opinion from the same model

"Cite your source" isn't enough. A wrapper compares each cited page with the pages that were really fetched, and each recommended value with the text of its source. Whatever doesn't match is dropped.

**Evidence:** in a study of AI search engines, only [51.5 % of sentences were fully supported](https://arxiv.org/abs/2304.09848) by their citations. Another study found that models [struggle to correct themselves without external feedback](https://arxiv.org/abs/2310.01798), and sometimes get worse.

## Testing and measuring

### 12. "No errors" doesn't mean it worked

One run finished without a single agent error, but its research phase had produced nothing: `sudo` refused to work without a terminal, and it had only been tested with one. I now test under the conditions of the real run and check the result: how many files were described, and how many were not? It happened again later: after an update, a program crashed on every topic, and the agents kept looking for the error in their own work for about two hours. The run log showed no error, but no usable page came out. Now a crash stops the run and records the reason in a commit.

**Evidence:** Anthropic separates [what an agent says from what really changed](https://anthropic.com/engineering/demystifying-evals-for-ai-agents). An agent can report a booked flight without a booking in the database.

### 13. Try small, start clean, pin everything

Before a full run, I send a few groups through the real chain without saving anything. That takes minutes and found the shortened rule from rule 10. Then the old documentation is removed and all file lists are rebuilt. Lists left over from an earlier run once cost 17 minutes of repair work. Model, reasoning effort and tool version are fixed. Before every change, the whole run goes through a test with the real OpenCode and simulated model, hosts and cloud, once with and once without a cloud outage. That test would have found the crash from rule 12.

**Evidence:** Anthropic advises [starting with small samples](https://www.anthropic.com/engineering/multi-agent-research-system) and [starting every trial from a clean environment](https://anthropic.com/engineering/demystifying-evals-for-ai-agents). A full model ID [stays the same model](https://platform.claude.com/docs/en/about-claude/models/model-ids-and-versions), while a short alias can point to a newer one later.

### 14. The setup around the model counts as much as the model

That's why I finished the setup first and [compared models](local-ai/runs-and-benchmark.md#which-local-model-documents-best) afterwards, all in the same setup.

**Evidence:** a [position paper](https://arxiv.org/html/2605.23950) held one side fixed at a time on 100 coding tasks. Changing the setup moved the results by 8.5 to 13 points, changing the model by only 2.5 to 5. It is a preprint, and its tasks were very different from mine.

## What I learned without finding a source

For the first three, I searched on December 24 and found no study or vendor guidance that describes them. That doesn't mean nobody has. For the other four, I haven't looked for sources. All of them come from my own runs only.

**A field in a report becomes a task for the next agent.** My collector lists what it didn't read under "Open:". The lead agent took that as a to-do list and had unchanged files documented, which used 20 of 33 minutes of that topic. The field now has a clear condition, and code removes files that need no work. *My rule: for every field in a report, define what the reader should do with it, including "nothing".*

**Code must not depend on words a model chose.** Research groups were formed by service name, and the agent words that name freely. The same host had 28 groups in one run and 38 in another. Grouping by topic and path fixed it. *My rule: a model may write text for people, but keys, names and groups come from code.*

**A rule for a special case is read as a general rule.** My prompts contained a rule for splitting very large topics. The model applied it to every topic, and 55 to 80 % fewer paths were documented on one host. *My rule: put the condition first, and compare the amount of output with the previous run after every prompt change.*

**Choose the model by the task.** The best model for the documentation isn't automatically the best one for questions. In my comparison, Venus won the first and Swift, narrowly, the second.

**Run each model several times and calculate in percent.** Single runs of the same model vary too much. The useful question is how much more quality I get for how much more time.

**More text isn't more knowledge.** I count values with a source, not pages.

**A second AI checks the first one.** Every finding is reproduced before I accept it, because the second one makes mistakes too.

## Measuring the effect

Whether a rule helps is decided by the next run, not by how convincing it sounds. How I compare runs and what came out is in [Runs and benchmark](local-ai/runs-and-benchmark.md).
