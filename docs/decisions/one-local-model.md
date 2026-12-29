# Decision: one local model instead of two

[← Project 03, The model](../../projects/03-local-ai-strata.md#the-model)

**Status:** in use since December 2026.

**Before:** I planned two local models: Inkling for research with internet access through Squid, and Qwen for private data without any internet access. Inkling would never have seen private data.

**Test:** Inkling-2-Mini in two quantizations with the same prompt. One of them added requirements I had never asked for, the other invented nothing.

**Decision:** Qwen is the only local model. It was faster on my PC, and I use cloud services for research anyway.

**Consequences:** the separation between private data and web content no longer comes from two models. For the documentation agent, code separates them instead, see [Cloud research](../../projects/03-local-ai-strata.md#cloud-research-with-the-boundary-in-code-ask-docs).
