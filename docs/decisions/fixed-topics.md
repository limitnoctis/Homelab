# Decision: fixed topics and complete file lists

[← Project 09, Who does what](../../projects/09-local-doc-agent.md#who-does-what)

**Status:** in use since December 2026.

## Problem

`host-lead` planned the topics of a host itself. Two things went wrong:

- **A topic had a name, but no content.** The prompt told it to document "system security", but not what belongs in it. In one run, the `sudo` rules were documented in four files. In the next, they were missing completely ([more](mistakes-made.md#topics-had-a-name-but-no-content)).
- **A rule for large topics was applied to every topic.** Each part of a split topic only gets its own files. The model did that with topics that weren't split at all, and on `wazuh`, 55 to 80 % fewer paths were documented ([more](mistakes-made.md#a-rule-for-large-topics-was-applied-to-every-topic)).

## Decision

- **Six topics are fixed for every Linux host:** system base, system services, system security, network, firewall and open ports. Their content is defined, not only their name. After them comes one topic per software ([how it is found](software-by-its-traces.md)), and a last one for everything that's left. For Proxmox and OPNsense, the allowed API paths are the topics.
- **Code provides the file list.** `inventory` lists every file of a topic with its package status, and `topic-build` checks that each of them appears in the finished page.
- **Every prompt change is measured** against the previous run by the number of documented paths.

## Result

`host-lead` starts every plan with the same six topics and a complete list of their files.

- Security-relevant files are covered in every run.
- A missing file is noticed by a program, not by me.
- Unchanged package files are only listed, not described. Hardening that is missing there is found by [Wazuh](hardening-checks-by-wazuh.md), as far as it has a check for it.
