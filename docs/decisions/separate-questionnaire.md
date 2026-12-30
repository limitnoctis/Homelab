# Decision: documentation with Venus, questions in a run of their own

[← Project 09, Who does what](../../projects/09-local-doc-agent.md#who-does-what)

**Status:** the separation is built. The questionnaire follows when the documentation of the whole homelab is finished.

## Problem

One run did everything with the same local model: document the hosts, research the settings and write the questions for me. My comparison showed that no model is the best at both: Venus documents far more values, Swift asks slightly better questions.

## Decision

**Venus writes the documentation.** It becomes the knowledge base for my local AI, so what counts is that a setting is in there at all, and with the place where I can find it. The run doesn't need me, so time comes second. In my [comparison](../local-ai/runs-and-benchmark.md#which-local-model-documents-best), Venus took 42 % longer than Swift and delivered 167 % more values with an exact source.

**The questionnaire runs separately, and Swift is the candidate for it.** Of the 15 important questions in three runs, Swift asked 12 and Venus 11. In every run, Venus also asked at least three questions that were wrong or unnecessary.

Swift also stays my model for quick tests: it is the fastest and describes almost as many files.

## Result

Venus documents my hosts, and the questions are a run of their own.

- The questions only need the finished documentation. I can change their rules or the model without collecting everything again.
- My graphics card only has room for one model at a time, so I have to switch between the two runs.
- **Not tested yet:** Swift asking questions about documentation written by Venus. The lead of one question is also small.
- **A weakness of Venus:** it most often names a value that isn't in the file it cites (3.7 %). I check important values before I change anything on a host.

## Models I didn't choose

| Model | Why not |
|---|---|
| IQ3_XXS | the most reliable per value, but documents far less than Venus |
| Compact | about as exact as IQ3_XXS, but 2.90 instead of 1.88 hours in the first comparison |
| Mistral 5 Nano | one run: 3.17 hours, and only 2 of 5 important questions |
