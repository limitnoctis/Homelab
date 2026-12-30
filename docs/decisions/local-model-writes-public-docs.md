# Decision: a local model will write the public documentation

[← Project 09, From the hosts to this repository](../../projects/09-local-doc-agent.md#from-the-hosts-to-this-repository)

**Status:** planned.

## Problem

The pages you are reading are generated from summaries that I let the AI write about my work. [How that works today](../../projects/09-local-doc-agent.md#from-the-hosts-to-this-repository) is described in the project. Two things about it bother me:

- **It depends on my memory.** If I forget to ask for a summary, a change is missing here. And a summary only knows what was mentioned in the chat.
- **I'm the one who carries everything.** I copy the summary from one chat into another, apply every patch to my Git and report back what is wrong.

Claude and ChatGPT can't take this over. The source would be the private documentation of my hosts, with addresses and configuration values, and they shouldn't see that.

## Decision

Two local agents take over these steps. The review stays with me.

- **`change-lead`** documents the hosts like `project-lead`, compares the result with the existing documentation and writes down what has changed.
- **An agent of its own** builds these changes into this repository. It gets access to my Gitea, but not to GitHub.

Why a local model:

- **It's private.** The full documentation contains addresses and configuration values. A local model may read it, a cloud model may not.
- **It's predictable.** In my experience, a local model makes smaller mistakes, but the same kind of mistakes every time. I can write a check for those.

## Result

This is planned, not built. What I expect:

- I only read, correct and push. A change on a host can no longer be missing here because I forgot to mention it.
- Before anything goes to GitHub, a program scans it for secrets, in addition to my review.
- A small model writes and summarizes worse than a large one, as my test with [a local model that summarizes cloud models](browser-chats-instead-of-a-local-replacement.md) showed. It will need small tasks, fixed formats and checks in code, like the [agents that document my hosts](../../projects/03-local-ai-strata.md#agents-for-long-tasks).
- Until it works, Claude keeps generating these pages.
