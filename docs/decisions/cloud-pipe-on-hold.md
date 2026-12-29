# Decision: cloud pipe on hold

[← Project 03, Background](../../projects/03-local-ai-strata.md#background)

**Status:** works, but on hold since December 2026.

## What it was

A pipeline in Open WebUI for questions that need research. Claude researched, Codex reviewed the result independently, and a script on my side replaced IP addresses, secrets and names before anything was sent. I approved every message. The cloud agents ran in a sandbox VM without access to my networks.

## The local model as manager

The first idea was a local model that knows my homelab, leads the cloud agents and anonymizes my questions. I tested two:

| Local model | Result |
|---|---|
| Qwen on Strata | about 3.5 minutes of local processing per question, and it invented details about my setup |
| gpt-oss-20b on llama.cpp | about 18 seconds, but it mixed up sources and reversed statements when summarizing. When it rephrased a question, details got lost |

A smaller model that summarizes a larger one only adds errors. I removed it from the pipe and replaced it with a script and an approval dialog.

## Why it's on hold

The pipe works, it just doesn't fit how I use AI. I treat an answer as a starting point, check the parts that matter and build the solution myself. For that I need fast answers, not a pipeline that takes minutes per question.

For autonomous work, coding in particular, I still think agents with clear roles and an independent review give the best results. Codex regularly found real errors in Claude's research. It costs time and tokens, though: Anthropic reports [about fifteen times as many tokens](https://www.anthropic.com/engineering/multi-agent-research-system) for multi-agent systems as for a chat.

## What I took from it

The principle moved to my [agents for long tasks](../../projects/03-local-ai-strata.md#agents-for-long-tasks), where the local model does the work it's suited for:

| Cloud pipe | Agents today |
|---|---|
| a lead that hands out research tasks | leads that only coordinate, one task per sub-agent |
| a second model reviews the first | code checks every result |
| limits enforced in code, not in the prompt | the same |
| a script decides what may leave my network | the same |
