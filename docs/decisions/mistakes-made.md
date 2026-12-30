# Mistakes made

[← Project 03, Background](../../projects/03-local-ai-strata.md#background) · [← Project 09, Background](../../projects/09-local-doc-agent.md#background)

What went wrong while working with local AI agents, what it caused, and what prevents it now.

## A missing comma sent data to a cloud model

- **The mistake:** this one is mine. Claude gave me a correct block for `opencode.json`, the configuration of OpenCode. When I added it to the file, I forgot the comma that has to separate it from the rest. The file contained both the model to use and the permissions of the agents, and I didn't know what OpenCode does when it can't read it.
- **What it caused:** OpenCode didn't stop and didn't show an error. It started with its defaults: a cloud model of the provider instead of my local one, and open permissions. An external service processed part of my homelab data before I noticed.
- **What prevents it now:** a firewall rule on my desktop blocks the agent user from everything except the homelab, the local model and the documentation proxy. Even with a broken configuration, OpenCode can't use a cloud model: the proxy only allows the providers of my research, and the agent user [has no credentials for them](../local-ai/agent-security.md#a-risk-i-accept-the-proxy-also-allows-the-research-providers). The file is also checked for valid JSON after every change. I replaced all affected credentials, deleted the local copies and requested deletion from the provider.
- **More:** [Security boundaries belong in the operating system](os-level-boundaries.md)

## The `sudo` list didn't limit everything

- **The mistake:** this one is mine, too. The agents got a `sudo` list with read commands only, and I assumed that this was all they could run on a host. The list only covers commands that are started with `sudo`.
- **What it caused:** an agent ran `dnf` as a normal user, and the request went out to the internet through my proxy.
- **What prevents it now:** on every host, the agent user can only connect to the host itself and to my desktop, no matter which command is used.
- **More:** [Security boundaries belong in the operating system](os-level-boundaries.md)

## A prompt told an agent to push agents that were only waiting

- **The mistake:** two rules in the prompts didn't fit together with waiting. `project-lead`, the agent that runs the whole process, had to answer every message that isn't a final report with "keep working until your final report". And no lead agent was allowed to answer with text only, it always had to run a command.
- **What it caused:** OpenCode also reports an agent as finished when it is only waiting for its sub-agent. `project-lead` answered each of these messages and woke the waiting agent up. That agent had to do something, so it started a second sub-agent in parallel or asked the running one for its status, and then reported back again. Every round of this loop cost 1 to 7 minutes.
- **What prevents it now:** both rules are gone. `project-lead` answers such a message only with "OK". Before a rule is added to a prompt, it is checked against all other prompts.

## The order of the agents was only a request in the prompt

- **The mistake:** `host-lead` hands one topic at a time to a `collector` and has to wait for its report. That was only written in the prompt. OpenCode doesn't enforce it: since version 2.3.0, the call that starts a sub-agent returns immediately.
- **What it caused:** on December 22, `host-lead` asked for progress more than 130 times and told running collectors to finish at once. Later, `research-lead` started the same research twice, which caused about 29 % of the cloud cost of that run.
- **What prevents it now:** a plugin keeps the call open until the sub-agent has sent its report, and refuses to start a second one for the same task.
- **More:** [A plugin that makes agents wait](wait-plugin.md)

## A rule for large topics was applied to every topic

- **The mistake:** some topics have too much configuration for one agent, so `host-lead` splits them. The rule for this said that each part only gets its own files and must not read the files of another part. It didn't say that this only applies to split topics.
- **What it caused:** the local model used the rule for every topic and handed out single files with long lists of exclusions. On `wazuh`, 55 to 80 % fewer paths were documented, and whole areas were missing. The collectors couldn't report the gaps, because they had never been told about these files.
- **What prevents it now:** after every change to a prompt, I compare the number of documented paths with the previous run.
- **More:** [Fixed topics and complete file lists](fixed-topics.md)

## Topics had a name, but no content

- **The mistake:** the prompt told `host-lead` to document a topic called "system security", but not what belongs in it.
- **What it caused:** the model decided that again in every run. In one run, the `sudo` rules were documented in four files. In the next, they were missing completely. `sudo` isn't a service, so it didn't appear in the overview the agent planned from.
- **What prevents it now:** the six basic topics have a fixed list of contents. A script provides the complete file list, and another one checks that every file on it appears in the finished page.
- **More:** [Fixed topics and complete file lists](fixed-topics.md)

## An agent for connections before the basic documentation was reliable

- **The mistake:** mine again. After the first automated run, I kept extending the process instead of finishing it. The last step was an `interpreter` agent that was meant to derive permissions, connections and processes from the documented values, for example which service talks to which.
- **What it caused:** the basics weren't stable yet, and every additional agent was one more step that could fail. I lost sight of the goal and stopped the run with the interpreter.
- **What prevents it now:** three tasks, nothing else: document what is configured, look up what it does, and ask me only about real decisions. The December 21 run is the result, the first one without errors.
- **More:** [How the runs developed](../local-ai/runs-and-benchmark.md#how-the-runs-developed)

## The cloud research was only tested in a terminal

- **The mistake:** the script for the cloud research switches to a second user with `sudo`. It was only tested by hand in a terminal, where it worked. In a real run, the agents start it without one.
- **What it caused:** `sudo` refused to work. The run finished without a single reported error, but the whole research phase had produced nothing.
- **What prevents it now:** tests run under the same conditions as the real run. After each run, I check the result, meaning how many files were described and how many weren't, not only whether there were errors.

## An update was delivered without testing the whole run

- **The mistake:** this one was Claude's. My instruction was to think every change through for the complete run before handing it over, not only for the part that changed. Claude delivered an update without doing that, and I installed it.
- **What it caused:** in the next run, a script crashed on every topic. The local agents thought the mistake was theirs and kept trying to fix their own work. The run continued for about two hours without producing a usable page, and the log showed no error.
- **What prevents it now:** if a script crashes, all agents stop and the reason is saved. Before every change, the complete process runs with a simulated model, simulated hosts and a simulated cloud. That test would have found the crash.

## The plan of a host was only in the context

- **The mistake:** a single lead agent kept the file lists, the assignments and all reports of a host in its conversation. I had only tested that with hosts that are small enough for it.
- **What it caused:** on the container hosts, the context regularly overflowed, and the runs took much longer. I only found out when the first attempt across the whole homelab crashed on `ctsrv`. The crash had a different cause: three calls of `inventory` used the same temporary file at the same time.
- **What prevents it now:** a program keeps the plan in a file, and several short sessions work through it. That was the main fix. For the crash, a lock lets only one call per host write at a time, and each call has its own temporary file. The current run shows whether both hold.
- **More:** [The plan lives outside the context](plan-outside-context.md)
