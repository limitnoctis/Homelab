# Decision: a program forms the research groups

[← Project 09, Who does what](../../projects/09-local-doc-agent.md#who-does-what)

**Status:** in use since December 23, 2026.

## Problem

Files are researched in groups, and each group gets its own agent. The groups were formed by the name of the service, and that name was worded freely by the model. The same host had 28 groups in one run and 38 in the next, 26 of them with a single file.

Every group costs time before the research even starts: the agent reads its instructions, searches for the right vendor documentation and writes a report.

## Decision

`research-plan` groups the files by topic and path, with at most five files per group. I had rejected larger groups before, because I was worried about the quality. Measurements from two later runs showed that groups of five did no worse than single files.

## Result

`research-lead` gets its groups from `research-plan`. The number of research agents fell from 77 to 35, and the research on both test hosts took 1.5 hours instead of 2.4. Other changes went in at the same time, but the larger groups are the most likely reason. The share of files without a result stayed the same. The comparison of both runs is in [Code instead of model decisions](code-instead-of-model-decisions.md#what-it-changed).
