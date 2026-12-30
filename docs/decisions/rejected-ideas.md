# Rejected ideas

[← Project 03, Background](../../projects/03-local-ai-strata.md#background) · [← Project 09, Background](../../projects/09-local-doc-agent.md#background)

Ideas for the local AI projects that I looked into and didn't follow.

| Idea | Why not |
|---|---|
| **Security and access** | |
| Unrestricted web access or a built-in web search for the agents | search terms would carry details of my configuration to third parties |
| Inspecting encrypted traffic in the proxy to filter by path | needs my own CA in between. The program that fetches the pages checks the path instead |
| Exclusions with `!` in the `sudo` list | they can be bypassed. The list only allows |
| A scanner on every host for hardening checks | more software and root rights on every host, while [Wazuh already checks this](hardening-checks-by-wazuh.md) |
| **Agents** | |
| An extra agent that interprets connections and processes | it added errors before the basics were stable |
| A coordinator that picks a model per task | all research tasks are the same kind, see [the choice of the cloud model](cloud-model-for-research.md) |
| **Local model** | |
| A local model as manager of cloud agents | Qwen needed about 3.5 minutes per question and invented details, gpt-oss-20b reversed statements, see [Browser chats instead of a local replacement](browser-chats-instead-of-a-local-replacement.md) |
| Inkling as a second local model for research | slower than Qwen on my PC, and my graphics card only has room for one model at a time |
| Anonymizing questions with a model | details got lost. A script replaces names faster and always the same way |
| **Measurement** | |
| Sending the documentation itself to the log database | details about my hosts would end up in a system without its own login. Only numbers are sent |
