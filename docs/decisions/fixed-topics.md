# Decision: fixed topics and complete file lists

[← Project 09, Documenting a host](../../projects/09-local-doc-agent.md#step-1-in-detail-documenting-a-host)

**Status:** in use since December 2026.

## Before

The agent planned the topics of a host itself. Two problems made the documentation unreliable:

- **Important files were missing by chance,** depending on what the model counted as part of a topic.
- **A rule for large topics was applied to every topic,** so far fewer files were documented.

Both are described in [Mistakes made](mistakes-made.md#topics-had-a-name-but-no-content).

## Decision

- **Six topics are fixed for every host:** system base, system services, system security, network, firewall and open ports. Their content is defined, not only their name. After them comes one topic per software, and a last one for everything that's left.
- **Code provides the file list.** `inventory` lists every file of a topic with its package status, and `topic-build` checks that each of them appears in the finished page.
- **Every prompt change is measured** against the previous run by the number of documented paths.

## Consequences

- Security-relevant files are covered in every run.
- A missing file is noticed by a program, not by me.
- Unchanged package files are only listed, not described. Hardening that is missing there is found by [Wazuh](hardening-checks-by-wazuh.md), as far as it has a check for it.
