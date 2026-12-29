# Decision: Wazuh checks the hardening, not the AI

[← Project 09, Documenting a host](../../projects/09-local-doc-agent.md#step-1-in-detail-documenting-a-host)

**Status:** in use since December 25, 2026.

## Before

The cloud model received matching rules from the CIS benchmark and picked the relevant ones itself. In one run, important SSH settings were missing, and nothing reported it.

## Decision

Wazuh already runs on both hosts and checks them [against the CIS benchmarks](https://documentation.wazuh.com/current/user-manual/capabilities/sec-config-assessment/how-it-works.html). At the start of a run, a program fetches the results through the API and writes every failed check into the questionnaire, without a model.

- The API account can only read these results.
- The results never go to the cloud.
- If they are incomplete or too old, the run doesn't start.

## Alternatives

| Alternative | Why not |
|---|---|
| OpenSCAP | returned a result for every rule in test systems, but needs a scanner on every host or a copy for every scan, plus root rights |
| A manual scan before every run | the run should stay fully automatic |
| [SHIELDS](https://arxiv.org/html/2606.05476v1), a research project for automated hardening | its AI writes to the hosts, mine only reads |

## Consequences

- The result is the same in every run.
- Wazuh doesn't check everything. By my count, 33 of 312 CIS recommendations for Ubuntu 24.04 have no check, and 139 of 328 for RHEL 10, which I use for AlmaLinux 10. The questionnaire lists them as not checked.
- Services such as Checkmk aren't covered. Their hardening still comes from the research.
