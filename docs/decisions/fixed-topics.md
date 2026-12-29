# Decision: fixed topics and complete file lists

[← Project 09, Documenting a host](../../projects/09-local-doc-agent.md#step-1-in-detail-documenting-a-host)

**Status:** in use since December 2026.

## Before

The agent planned the topics of a host itself. Two problems made the documentation unreliable:

- **Important files were missing by chance.** The `sudo` configuration appeared in four files in one run and in none in the next. `sudo` isn't a service, so it didn't show up where the model was looking.
- **A rule for one case was applied to all.** When a large topic is split, each part should only get its own files. The rule didn't say that this only applies to split topics, so the model handed out single files everywhere. On `wazuh`, 55 to 80 % fewer paths were documented.

## Decision

- **Six topics are fixed for every host:** system base, system services, system security, network, firewall and open ports. Their content is defined, not only their name. After them comes one topic per software, and a last one for everything that's left.
- **Code provides the file list.** `inventory` lists every file of a topic with its package status, and `topic-build` checks that each of them appears in the finished page.
- **Every prompt change is measured** against the previous run by the number of documented paths.

## Consequences

- Security-relevant files are covered in every run.
- A missing file is noticed by a program, not by me.
- Unchanged package files are only listed, not described. Hardening that is missing there is found by [Wazuh](hardening-checks-by-wazuh.md), as far as it has a check for it.
