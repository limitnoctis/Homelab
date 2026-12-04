# Project 07 – Automation with Ansible

**Status:** In progress. Automatic OS updates run on all AlmaLinux VMs. Container images are pinned. Automatic image updates wait until my docs are up to date.
**Period:** since November 2026

## Goal

Updates and the setup of new VMs should no longer depend on me remembering them. Two parts:

- **Operating system:** install updates automatically, reboot only when needed, clean up afterwards.
- **Containers:** find new image versions, roll them out and restart the containers, without silently pulling in breaking changes.

At the same time, I'm learning Ansible. Every change is a readable playbook in a Git repository, not a one-off command.

## Setup

- **Control node:** Ansible on my workstation. There is no always-on Ansible server on purpose: an unattended server would need an SSH key without passphrase and `sudo` without password on every host, including the DMZ. It would be the most valuable target in the homelab.
- **Connections:** the inventory only contains host names. Address, user and key come from my SSH config, so they're defined in one place. The key keeps its passphrase and is loaded into the SSH agent for a session.
- **Secrets:** every host has its own `sudo` password. They are stored per host in Ansible Vault, encrypted, and the project asks for the vault password on every run.
- **To get past this, an attacker needs:** my workstation, the passphrase of my SSH key, and the vault password. With only one host's `sudo` password, they get only that host.
- **Idempotency:** every task describes a target state. Running a playbook twice changes nothing the second time, so the same playbook sets up a new VM and checks an existing one.

## Playbooks and process

### New VM

```
new-host.yml ──▶ alma-prepare.yml ──▶ dnf-automatic.yml ──▶ container setup playbook (started)
 (local only)      (once per VM)        (all VMs)
```

| Playbook | Runs on | What it does |
|---|---|---|
| `new-host.yml` | my workstation only | Adds the host to the inventory, creates its variables, generates a new random password for my admin user and writes it encrypted into the host's vault file |
| `alma-prepare.yml` | one new VM | Everything every AlmaLinux VM needs, whatever its purpose: package manager through the egress proxy, fixed repository URLs, CRB and EPEL, full update, base tools, guest agent, reboot if needed. As the last step, it replaces the installation password with the generated one |
| `dnf-automatic.yml` | all VMs | Automatic OS updates, see below |
| container setup playbook | container VMs | Started: puts the user unit `compose-up.service` in place for a service user, enables it and starts the stack. Still to come: Podman, podman-compose and the SELinux pieces from my old bootstrap script |

**Order of the password change.** The new password is generated and stored in the vault *before* it's set on the host. If the order were reversed and writing the vault failed, nobody would know the new `sudo` password, and the only way in would be the hypervisor console.

**Safety checks.** Every playbook first checks that the variables it needs exist for each host and stops with a clear message if one is missing. `alma-prepare.yml` refuses to run without a host limit, because it updates and reboots immediately.

### Automatic OS updates

`dnf-automatic.yml` brings every VM into the same state:

1. `dnf-automatic` installed, applying all updates, not only security updates
2. Reboot only when needed, for example after a kernel or systemd update
3. `autoremove` after every successful run
4. At most two kernels kept, so a broken kernel can still fall back to the previous one
5. A fixed start time per host, without random delay

The updates themselves run on each VM's own systemd timer. My workstation is only needed to change the configuration.

**Staggered reboots.** Each VM has its own window at night, in an order that respects dependencies: the services host first, the CrowdSec LAPI before the reverse proxy that depends on it. A missed run is not caught up at the next boot. Otherwise, after a hypervisor restart, all VMs would update and reboot at the same time, which had already broken CrowdSec once.

**Egress.** `dnf-automatic` reads the same configuration as a manual `dnf` run, so it uses the egress proxy without extra setup. A proxy set only as an environment variable would have been ignored, because systemd services don't read login shell profiles. I checked this before enabling the timer.

## What I learned

- **Small steps first, one playbook at the end.** I built the OS part as several small playbooks to check each step: the real format of the config file before changing it, the reverse proxy's behavior while the LAPI reboots before enabling the timer. Afterwards I merged them into one idempotent playbook.
- **Command line options rank low in Ansible.** A password given with `-K` is overridden by the one from the vault. For the first run with the installation password, it has to be passed as an extra variable, which wins over everything.
- **Handlers run at the end of a play by default.** When a timer is enabled in the same play that changes its unit files, systemd has to reload them first, otherwise the timer starts once with its old schedule.

## Next steps

**Container image updates (on hold):**

What I did for now:
- Every image is pinned to the version that is running right now.
- I copied the compose files to the hosts with Ansible ad-hoc commands from my workstation.
- The old pull deploy is gone from the hosts. I also deleted the compose repos per service: in Gitea, the copy on my desktop and the `.git` folders in the homes.

Why I changed the plan: before, every service user should pull its own repo on a timer with a deploy key. That means every host can reach Git. If one host gets hacked, that's a way to Gitea, and Gitea is now in the admin network. I want the other direction: changes get pushed out, and the hosts never connect to Git. See [Push instead of pull for deployments](../docs/design-decisions.md#push-instead-of-pull-for-deployments).

I also thought about a timer per user that runs `podman pull` with tags pinned to the major version. I dropped it because I don't want to split my stacks into separate update groups.

Still the plan, after the docs:
- Renovate on Gitea finds new image versions and opens a pull request for each one.
- Changes get pushed to all container hosts, `ctdmz` included. Only Gitea itself is not deployed from Git.
- A bad update is rolled back with `git revert`.

**Container host playbook:** Podman setup for new container VMs, so a new host goes from empty VM to ready for services with three playbooks.
