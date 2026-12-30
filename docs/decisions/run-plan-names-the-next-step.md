# Decision: a program names the next step

[← Project 09, Who does what](../../projects/09-local-doc-agent.md#who-does-what)

**Status:** in use since December 23, 2026.

## Problem

`project-lead` worked out itself what comes next. On December 22, two `host-lead` agents ran at the same time, although the local model can only work on one request at a time.

A better prompt wouldn't have solved this. There is only one correct next step, but a model decides on it again every time, and every time it can be wrong.

## Decision

A program, `run-plan`, decides on the order. `project-lead` only asks it and starts the agent it names. While an agent is still working, the answer is "wait".

## Result

`run-plan` names exactly one next step, checks the final report of every agent, saves the state of the run and commits it. No agent is started twice, and an interrupted run continues at the right step.
