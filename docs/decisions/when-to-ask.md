# Decision: when the agent asks me something

[← Project 09, Who does what](../../projects/09-local-doc-agent.md#who-does-what)

**Status:** in use since December 25, 2026, and proven in full runs. The questions are now [a run of their own](separate-questionnaire.md).

## Problem

1. **Questions in the chat.** An agent asked me one question after the other. That took 10 to 15 minutes per question, and I had to be there the whole time.
2. **One questionnaire, but too many candidates.** Every changed file could lead to a question. The local model kept weighing files like the time zone: one batch took 27 minutes instead of 5, and only 8 of 58 questions were based on a recommendation.

## Decision

All questions go into one file that I answer when I have time. The research decides whether a file is worth a question: for up to three settings per file, it names the state that would be bad, or says that no state can do harm. The comparison with the real value happens only locally.

A question is only asked if

- a recommended value isn't met and Wazuh doesn't already check it,
- a setting is in the bad state,
- an enabled feature needs a file that doesn't exist, or
- software is installed for no visible reason.

When in doubt, there is no question. Code splits the topics into batches, and each batch gets a new agent, because one agent for a whole host ran out of context.

## Result

The research decides whether a file is worth a question, and all questions are in one file.

- Every question names the file and the setting it is based on.
- If the research wrongly rates a file as harmless, the question is missing. That's why the verdict is written into the documentation for every file.
