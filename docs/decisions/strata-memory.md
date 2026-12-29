# Decision: how the local model uses memory

[← Project 03, The model](../../projects/03-local-ai-strata.md#the-model)

**Status:** solved in December 2026. The workaround was needed for an earlier, larger model. The current model no longer uses it.

## Before

Strata, the engine for the local model, can only work on one conversation at a time. Whenever a lead agent and its sub-agent took turns, both had to be processed again from the start. A cache for parked conversations solves this, but the model held almost all of my RAM. I switched to `--mmap-experts`, which lets the system reclaim that memory.

After that, the engine crashed. After three crashes within ten minutes, Strata stopped restarting it, and the run failed.

![Strata crash with mmap-experts](../strata-mmap-crash.svg)

## Cause

A buffer is set to 0 bytes at the end of the startup, without checking whether it is still needed. When a part of the model is later loaded from the file, it is copied into that buffer: a heap overflow. The bug is described in [PolyStrata issue #431](https://github.com/simplexai-labs/PolyStrata/issues/431).

Strata's own error message pointed to a failing disk. I ruled that out with a SMART self-test and a full read of both model files. The core dumps then showed the same functions in every crash, which led me to the issue.

## Decision

`STRATA_ARENA_MMAP=1` instead of `--mmap-experts`. It also lets the system reclaim the memory, but uses a different code path without that buffer.

## Consequences

- Enough memory for the conversation cache, and no more crashes from this bug.
- There is no way back to `--mmap-experts` once the new model file exists ([Strata issue #4044](https://github.com/Niko1221/Strata/issues/4044)).
