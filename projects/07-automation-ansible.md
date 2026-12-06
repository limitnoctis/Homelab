# Project 07 – Automation with Ansible

**Status:** In progress. Automatic OS updates run on all AlmaLinux VMs. A new container host goes from empty VM to running stack with playbooks only. Container images are pinned. Automatic image updates wait until my docs are up to date.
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
every VM:         new-alma-host ──▶ alma-prep ──▶ dnf-automatic
                   (local only)     (once per VM)   (all VMs)

container hosts:  container-prep ──▶ compose file ──▶ container-setup
                                      (by hand)
```

Preparing a container host and starting its containers are two separate playbooks. The service names are kept in one place, `compose_services` in the host's variables, and both playbooks read the same list.

| Playbook | Runs on | What it does |
|---|---|---|
| `new-alma-host` | my workstation only | Adds the host to the inventory and the SSH config, creates its variables, generates a new random password for my admin user and writes it encrypted into the host's vault file |
| `alma-prep` | one new VM | Everything every AlmaLinux VM needs, whatever its purpose: package manager through the egress proxy, fixed repository URLs, CRB and EPEL, full update, base tools, guest agent, my SSH key, reboot if needed. As the last step, it replaces the installation password with the generated one |
| `dnf-automatic` | all VMs | Automatic OS updates, see below |
| `container-prep` | container hosts | Podman and podman-compose from EPEL, one user per service, checks that each user has subuid and subgid ranges (rootless Podman doesn't work without them), linger so the user's services start at boot, and the egress proxy for image pulls in the user's `containers.conf` |
| `container-setup` | container hosts | After I put the compose file into `/home/<service>`: puts the user unit `compose-up.service` in place, enables it and starts the stack |

**Order of the password change.** The new password is generated and stored in the vault *before* it's set on the host. If the order were reversed and writing the vault failed, nobody would know the new `sudo` password, and the only way in would be the hypervisor console.

**The first run uses the installation password.** `new-alma-host` already writes the new password into the host's vault as `sudo` password. Host variables rank above group variables, so on the first run Ansible tried the new password, while the VM still had the installation password. Now the installation password lives in the group vault under its own name, and `alma-prep` sets the `sudo` password to it as a play variable. Play variables rank above host variables. After the last task, every later playbook uses the host's vault automatically. *Limit:* if `alma-prep` stops after the password change, a second run fails at `sudo`.

**Safety checks.** Every playbook first checks that the variables it needs exist for each host and stops with a clear message if one is missing. `container-prep` stops if `compose_services` is missing. `alma-prep` refuses to run without a host limit, because it updates and reboots immediately.

### Automatic OS updates

`dnf-automatic` brings every VM into the same state:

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
- **Command line options rank low in Ansible.** A password given with `-K` is overridden by the one from the vault. Host variables beat group variables, play variables beat host variables, extra variables beat everything. I use that for the first run, see above.
- **One-off tasks are ad-hoc commands, not playbooks.** For example copying a file from one host to another through my workstation: `fetch` with `flat=true`, then `copy` with owner and mode. With `-b`, Ansible reads as root, and the file lands with the right owner on the target.

## Bugs I found

All of them came up while building the NetBird VM in [Project 10](10-access-by-trust.md).

- **Host vaults in plain text.** This one was a real security bug. The `vault` filter encrypted the password correctly. But the `copy` module decrypts vault content by default before it writes, so the file ended up in plain text. My check at the end didn't notice, because `include_vars` loads plain text without an error. Fix: `decrypt: false` on the `copy` task, and the affected file encrypted afterwards with `ansible-vault encrypt`. **Lesson:** a check has to test what matters, here "does the file start with `$ANSIBLE_VAULT`", not only "can the file be loaded".
- **Wrong paths.** The inventory and the host variables were written relative to `playbook_dir`, so into the playbook folder instead of the repository root. Ansible didn't find the new host afterwards. Fix: one variable for the repository root, and all paths built from it.
- **SSH config.** `blockinfile` with `insertbefore: BOF` put new host blocks at the top of the file. A global option below it then only applied to the new host. Fix: new hosts go to the end of the file.
- **The egress proxy was never set.** The proxy variable was in a group folder named `squid_clients`, but the group in the inventory is `squid_clients_alma`. Ansible matches group folders only by the exact group name, so the variable applied to no host, and the task "dnf through Squid" was always skipped. Fix: folder renamed to the group name.
- **No SSH key on the new VM.** None of the playbooks put my key on it. Now `alma-prep` does it before the password change. For the very first contact I still copy the key by hand, because Ansible can't connect without it.
- **Old host key.** The new VM got an address that an older machine had used before, and `known_hosts` still had the old key. I removed it and accepted the new key only after comparing its fingerprint with the one in the Proxmox console.
- **Proxy inside the containers.** The proxy is set for Podman itself, for image pulls. But Podman passes proxy variables from its own environment on to the containers by default (`http_proxy = true` in `containers.conf`). So the containers use Squid too. For NetBird that's even needed, because it downloads a database through Squid.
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

**Open points:**
- Check that no other host vault is in plain text.
- Give the SSH key to the VM when it's created (cloud-init or kickstart), so no manual copy is needed.
- Decide whether `container-prep` sets `http_proxy = false`, so only image pulls go through Squid and the containers get no proxy. Not possible for NetBird right now.
- Bring the Squid container (Debian), the Wazuh VM (Ubuntu) and the AI sandbox VM into the Ansible setup.
