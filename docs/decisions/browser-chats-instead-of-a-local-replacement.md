# Decision: browser chats instead of a local replacement

[← Project 03, Background](../../projects/03-local-ai-strata.md#background)

**Status:** decided in December 2026. The setup described here worked, but I dropped it.

## The plan

I wanted to replace the browser chats with Claude and ChatGPT completely. The local model in Open WebUI was meant to take over. Because it is weaker, a pipe connected Claude and Codex to it. They ran in a sandbox VM without access to my networks: Claude researched, Codex reviewed the result, and I approved every message before it was sent.

## What I tried

**1. The local model thinks and leads the cloud models.** It was the bottleneck, so I tried to find a faster one:

| Local model | Result |
|---|---|
| Qwen | about 3.5 minutes of local processing per question, and too weak as the thinker: it invented details about my setup |
| Inkling | I had heard that it is faster. On my PC, it was slower than Qwen |
| gpt-oss-20b | about 18 seconds, but it mixed up sources and reversed statements when summarizing. When it rephrased a question, details got lost |

**2. Only the pipe, without the local model.** A script replaced IP addresses, secrets and names, and the question went directly to Claude and Codex. That removed the bottleneck, but an answer still took longer than switching between ChatGPT and Claude in the browser myself.

## Decision

I keep using the browser chats. For my work, a local model can't replace the cloud models yet, and even the pipe without a local model was slower and gave me worse results than the browser.

In the browser, I am the review. Both Claude and ChatGPT make mistakes, and many of them are so obvious that I see them while reading. I then ask again or check with the other one, which is faster than waiting for a pipeline to do it.

The local model does the work that has to stay in my network: [questions about my homelab](../../projects/03-local-ai-strata.md#chat-with-knowledge-bases) and [long tasks without supervision](../../projects/03-local-ai-strata.md#agents-for-long-tasks).

## What I took from it

For autonomous work, coding in particular, I still think agents with clear roles and an independent review give the best results. Codex regularly found real errors in Claude's research. It costs time and tokens, though: Anthropic reports [about fifteen times as many tokens](https://www.anthropic.com/engineering/multi-agent-research-system) for multi-agent systems as for a chat.

These parts moved to my agents:

| Pipe | Agents today |
|---|---|
| a lead that hands out research tasks | leads that only coordinate, one task per sub-agent |
| a second model reviews the first | code checks every result |
| limits enforced in code, not in the prompt | the same |
| a script decides what may leave my network | the same |
