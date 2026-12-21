# Project 07 – Automation with Ansible

**Status:** In progress. Automatic OS updates run on all AlmaLinux VMs, and a new container host goes from an empty VM to a running stack using playbooks only. Container images are pinned; automatic image updates are postponed until my documentation is up to date.
**Period:** since November 2026

## Goal

Updates and the setup of new VMs should no longer depend on my memory. The project has two parts:

- **Operating system:** install updates automatically, reboot only when required, and clean up afterwards.
- **Containers:** detect new image versions, roll them out and restart the containers, without silently introducing breaking changes.

At the same time, I am learning Ansible. Every change is a readable playbook in a Git repository rather than a one-off command.

## Setup

- **Control node:** Ansible on my workstation. There is deliberately no always-on Ansible server: an unattended server would need an SSH key without a passphrase and passwordless `sudo` on every host, including the DMZ. It would be the most valuable target in the homelab.
- **Connections:** the inventory contains only host names. Address, user and key come from my SSH configuration, so they are defined in one place. The key keeps its passphrase and is loaded into the SSH agent for the session.
- **Secrets:** every host has its own `sudo` password, stored encrypted per host in Ansible Vault. The project prompts for the vault password on every run.
- **To get past this, an attacker needs:** my workstation, the passphrase of my SSH key and the vault password. A single host's `sudo` password gives access to that host only.
- **Idempotency:** every task describes a target state. Running a playbook a second time changes nothing, so the same playbook sets up a new VM and verifies an existing one.

## Playbooks and process

### New VM

```
every VM:         new-alma-host ──▶ alma-prep ──▶ host in Checkmk ──▶ monitoring-agents ──▶ dnf-automatic
                   (local only)     (once per VM)    (manual)           (all OS)             (all VMs)

container hosts:  container-prep ──▶ compose file ──▶ container-setup
                                      (manual)
```

**What goes where.** Everything OS-specific, such as package sources and package installation, stays in the prep playbook for that OS. Everything that is identical across distributions goes into a global playbook. Ansible could also handle several operating systems in one playbook using conditions per OS family. I chose not to, because the prep playbooks are already split by OS, which keeps the global playbook free of conditions. `container-prep` contains only what is specific to container hosts.

Preparing a container host and starting its containers are separate playbooks. The service names are defined in one place, `compose_services` in the host's variables, and both playbooks read the same list.

| Playbook | Runs on | What it does |
|---|---|---|
| `new-alma-host` | my workstation only | Adds the host to the inventory and the SSH configuration, creates its variables, generates a new random password for my admin user and writes it, encrypted, into the host's vault file |
| `alma-prep` | one new VM | Everything every AlmaLinux VM needs regardless of its role: package manager routed through the egress proxy, fixed repository URLs, CRB and EPEL, a full update, base tools, the guest agent, the Wazuh and Checkmk agents, my SSH key, and a reboot if required. As the final step, it replaces the installation password with the generated one |
| `monitoring-agents` | all VMs | Registers both agents and opens the Checkmk port only to the Checkmk server, see [Monitoring agents](#monitoring-agents). First verifies that both agents are installed and that firewalld is running |
| `dnf-automatic` | all VMs | Automatic OS updates, see below |
| `container-prep` | container hosts | Installs Podman and podman-compose from EPEL, creates one user per service, verifies that each user has subuid and subgid ranges (rootless Podman doesn't work without them), enables linger so the user's services start at boot, and configures the egress proxy for image pulls in the user's `containers.conf` |
| `container-setup` | container hosts | After I place the compose file in `/home/<service>`: installs the user unit `compose-up.service`, enables it and starts the stack |

**Order of the password change.** The new password is generated and stored in the vault *before* it is set on the host. If the order were reversed and writing the vault failed, nobody would know the new `sudo` password, and the only way in would be the hypervisor console.

**Detecting the correct `sudo` password.** `new-alma-host` already writes the new password into the host's vault as the `sudo` password. Host variables take precedence over group variables, so on the first run Ansible tried the new password while the VM still had the installation password. The installation password is therefore stored in the group vault under its own name. Initially, `alma-prep` set it as a play variable, which takes precedence over host variables, but then every subsequent run on a finished host failed at `sudo`.

Now a task without `become` first checks whether the host's own password already works on the VM (`sudo -S -k -v` with the password on stdin, under `no_log`). Depending on the result, `set_fact` selects either the host password or the installation password; `set_fact` takes precedence over play and host variables. As a result, `alma-prep` works on both new and finished hosts, without my having to know the host's state. The only side effect is a single failed `sudo` attempt in a new VM's log.

**Safety checks.** Every playbook first verifies that the variables it needs exist for each host and stops with a clear message if one is missing. `container-prep` stops if `compose_services` is missing. `alma-prep` refuses to run without a host limit, because it updates and reboots immediately.

### Monitoring agents

Every VM needs the Wazuh agent for security monitoring and the Checkmk agent for health checks. The new NetBird VM was missing from both, so this step is now automated.

**Versions in one place.** Both versions are defined once for all hosts. A Wazuh agent must not be newer than its manager.

**Wazuh:** the repository is added but remains disabled. The agent is installed at a fixed version, with the repository enabled only for that single call. Wazuh itself recommends disabling the repository after installation so that an upgrade can't move the agent past the manager's version. With the repository permanently disabled, `dnf-automatic` can't update the agent by accident either. `monitoring-agents` sets the registration password and the manager address. The agent restarts only when one of them has changed, and registers itself on startup.

**Checkmk:** my workstation downloads the agent package from the Checkmk server and the signing key from Checkmk, then copies both to the host. The package is installed with signature verification. The hosts therefore need neither access to the Checkmk web interface nor a proxy rule for the download. `monitoring-agents` registers the agent only if it isn't yet registered.

**Port 6556 restricted to the Checkmk server.** I considered opening the port to everyone, since OPNsense filters by source anyway and registration requires a password. I decided against it:
- The password only protects the registration from the host to the server. Port 6556 on the host never asks for a password.
- Immediately after installation, the agent runs in an unencrypted legacy mode and returns its full output (processes, packages, network, services) to anyone who connects. Only after registration does it respond exclusively to trusted servers over TLS. Checkmk itself recommends restricting the port with a firewall before installation.
- Hosts in the same network don't pass through OPNsense. Without a rule on the host itself, every host in that network can reach the port.
- It is a single task with one variable and no per-host effort.

*To get past this, an attacker needs:* a host in the same network, and even then the firewall rule on the target admits only the Checkmk server. For the NetBird VM, that neighbor is `ctdmz`, the public reverse proxy and the host most likely to be compromised. Without the rule, an attacker there could read the agent output, especially in the window between installation and registration.

*What still stops them after that:* reading the agent output yields information, not access. Registration requires the password, and after registration the agent responds only to the Checkmk server over TLS.

### Automatic OS updates

`dnf-automatic` brings every VM into the same state:

1. `dnf-automatic` installed and applying all updates, not only security updates
2. a reboot only when required, for example after a kernel or systemd update
3. `autoremove` after every successful run
4. at most two kernels retained, so a broken kernel can fall back to the previous one
5. a fixed start time per host, without random delay

The updates themselves run on each VM's own systemd timer. My workstation is needed only to change the configuration.

**Staggered reboots.** Each VM has its own maintenance window at night, ordered by dependency: the services host first, and the CrowdSec LAPI before the reverse proxy that depends on it. A missed run isn't caught up at the next boot; otherwise, after a hypervisor restart, all VMs would update and reboot at the same time, which had already broken CrowdSec once.

**Egress.** `dnf-automatic` reads the same configuration as a manual `dnf` run, so it uses the egress proxy without additional setup. A proxy set only as an environment variable would have been ignored, because systemd services don't read login shell profiles. I verified this before enabling the timer.

## What I learned

- **Small steps first, one playbook at the end.** I built the OS part as several small playbooks to verify each step: the actual format of the configuration file before changing it, and the reverse proxy's behavior while the LAPI reboots before enabling the timer. I then merged them into one idempotent playbook.
- **Command-line options have low precedence in Ansible.** A password given with `-K` is overridden by the one from the vault. Host variables override group variables, play variables override host variables, `set_fact` overrides play and host variables, and extra variables override everything. I rely on this for the first run, see above.
- **Extra variables are no longer rendered as templates.** I first tried to pass the host password with `-e "...={{ nox_password }}"`, and Ansible used the text literally. Since ansible-core 2.19, only strings from trusted sources, such as playbooks and variable files, are rendered as templates.
- **A manual switch isn't idempotent.** My second attempt was a switch, `-e prep_rerun=true`. It worked, but it required me to know the host's state. Checking the state on the host is the better approach.
- **One-off tasks are ad-hoc commands, not playbooks.** For example, copying a file from one host to another via my workstation: `fetch` with `flat=true`, then `copy` with owner and mode. With `-b`, Ansible reads as root, and the file arrives on the target with the correct owner.

## Bugs I found

All of these surfaced while building the NetBird VM in [Project 10](10-access-by-trust.md).

- **Host vaults in plain text.** This was a genuine security bug. The `vault` filter encrypted the password correctly, but the `copy` module decrypts vault content by default before writing, so the file ended up in plain text. My final check didn't catch it, because `include_vars` loads plain text without an error. Fix: `decrypt: false` on the `copy` task, and the affected file encrypted afterwards with `ansible-vault encrypt`. **Lesson:** a check must test what actually matters, here "does the file start with `$ANSIBLE_VAULT`", not merely "can the file be loaded".
- **Wrong paths.** The inventory and host variables were written relative to `playbook_dir`, and therefore into the playbook directory instead of the repository root, so Ansible didn't find the new host. Fix: one variable for the repository root, with all paths derived from it.
- **SSH configuration.** `blockinfile` with `insertbefore: BOF` placed new host blocks at the top of the file, so a global option below them applied only to the new host. Fix: new hosts are appended to the end of the file.
- **The egress proxy was never configured.** The proxy variable was in a group directory named `squid_clients`, but the inventory group is `squid_clients_alma`. Ansible matches group directories only by the exact group name, so the variable applied to no host, and the task "route dnf through Squid" was always skipped. Fix: the directory was renamed to match the group.
- **No SSH key on the new VM.** None of the playbooks deployed my key. `alma-prep` now does so before the password change. For the very first connection I still copy the key manually, because Ansible can't connect without it.
- **Stale host key.** The new VM received an address previously used by another machine, and `known_hosts` still held the old key. I removed it and accepted the new key only after comparing its fingerprint with the one shown in the Proxmox console.
- **Proxy inside the containers.** The proxy is configured for Podman itself, for image pulls. However, Podman passes proxy variables from its own environment to the containers by default (`http_proxy = true` in `containers.conf`), so the containers use Squid as well. NetBird actually requires this, because it downloads a database through Squid.
- **Checkmk download timed out.** I initially used the Checkmk server's IP address for the download, but my workstation can reach the web interface only by its domain name. Fix: a separate variable for the web address; the IP address remains in use for the firewall rule and the registration.
- **Package signature verification failed.** The agent packages are signed, but the key wasn't present on the host, so the installation failed. Fix: import the key. I didn't disable signature verification.
- **Handlers run at the end of a play by default.** When a timer is enabled in the same play that changes its unit files, systemd must reload them first; otherwise, the timer starts once with its old schedule.

## Next steps

**Container image updates (on hold):**

Current state:
- Every image is pinned to the currently running version.
- I copied the compose files to the hosts with Ansible ad-hoc commands from my workstation.
- The old pull-based deployment has been removed from the hosts. I also deleted the per-service compose repositories: in Gitea, the copy on my desktop and the `.git` directories in the home directories.

Why I changed the plan: originally, every service user was to pull its own repository on a timer, using a deploy key. That would mean every host can reach Git, so a single compromised host would have a path to Gitea, which now resides in the admin network. I want the opposite direction: changes are pushed out, and the hosts never connect to Git. See [Push instead of pull for deployments](../docs/design-decisions.md#push-instead-of-pull-for-deployments).

I also considered a per-user timer that runs `podman pull` with tags pinned to the major version. I dropped it because I don't want to split my stacks into separate update groups.

Still planned, once the documentation is complete:
- Renovate on Gitea detects new image versions and opens a pull request for each.
- Changes are pushed to all container hosts, including `ctdmz`. Only Gitea itself isn't deployed from Git.
- A faulty update is rolled back with `git revert`.

**Open points:**
- Verify that no other host vault is stored in plain text.
- Provide the SSH key when the VM is created (cloud-init or Kickstart), so no manual copy is needed. The new password check in `alma-prep` also connects over SSH.
- Decide whether `container-prep` should set `http_proxy = false`, so that only image pulls go through Squid and the containers get no proxy. This isn't currently possible for NetBird.
- Bring the Squid container (Debian), the Wazuh VM (Ubuntu) and the AI sandbox VM into the Ansible setup. For Debian and Ubuntu, this requires a prep playbook with the Wazuh apt source and the Checkmk `.deb` package, analogous to `alma-prep`.
- During registration, the Checkmk password is briefly visible in the host's process list. The registration user is limited to registering agents.
- Add the Checkmk Podman plugin and Wazuh file monitoring for the container home directories to `container-prep`.
