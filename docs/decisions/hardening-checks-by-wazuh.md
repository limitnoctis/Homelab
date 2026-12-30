# Decision: Wazuh checks the hardening, not the AI

[← Project 09, Who does what](../../projects/09-local-doc-agent.md#who-does-what)

**Status:** in use since December 25, 2026.

## Problem

The cloud model received matching rules from the CIS benchmark and picked the relevant ones itself. In one run, important SSH settings were missing, and nothing reported it.

## Decision

Wazuh already runs on my hosts and checks them [against the CIS benchmarks](https://documentation.wazuh.com/current/user-manual/capabilities/sec-config-assessment/how-it-works.html). At the start of the questionnaire, a program fetches the results through the API and writes every failed check into the questionnaire, without a model.

- The API account can only read these results.
- The results never go to the cloud.
- If they are incomplete or too old, the questionnaire doesn't start.
- Proxmox and OPNsense are read through their APIs and aren't part of this check.

## Alternatives

| Alternative | Why not |
|---|---|
| OpenSCAP | returned a result for every rule in test systems, but needs a scanner on every host or a copy for every scan, plus root rights |
| A manual scan before every run | the run should stay fully automatic |
| [SHIELDS](https://arxiv.org/html/2606.05476v1), a research project for automated hardening | its AI writes to the hosts, mine only reads |

## Result

Failed hardening checks come directly from Wazuh into the questionnaire.

- The same scan always leads to the same list.
- Wazuh doesn't check everything. By my count, 33 of 312 CIS recommendations for Ubuntu 24.04 have no check, and 139 of 328 for RHEL 10, which I use for AlmaLinux 10. The questionnaire lists them as not checked.
- Services such as Checkmk aren't covered. Their hardening still comes from the research.
