# Decision: software is recognized by its traces

[← Project 09, Who does what](../../projects/09-local-doc-agent.md#who-does-what)

**Status:** in use since the end of December 2026.

## Problem

The prompt of `host-lead` contained examples of the services to look for. Claude had written that list, and it wasn't a list of examples: it named every service that was running.

That made the test worthless. If the agents documented every service, it could mean that they find software on their own. It could just as well mean that they went through the list one by one. And as long as nobody added a newly installed service to the prompt, it might never have been documented. Noticing changes on its own is exactly what the pipeline is for.

## Decision

The prompt names no products. What counts is what software leaves behind on a host: an open port, a service, a timer, a cron entry, a folder or a configuration file. Every trace needs a topic or a reason why it has none. The model judges, a program checks that nothing is missing.

## Result

`host-lead` finds the software on a host by its traces. I tested this with made-up software whose names appear neither in the prompt nor in the code. If it is found, it can't come from a list.
