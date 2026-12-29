# Project 07 – Automation with Ansible

**Status:** In progress. New and existing hosts are prepared, monitored and kept up to date by playbooks. What is still missing is listed under [Open points](#open-points).
**Period:** since November 2026

## Goal

A new host should be set up, monitored and kept up to date without depending on my memory. I want to find out which parts of running my homelab can be automated, and learn Ansible along the way.

Container updates are not part of this project. They become a project of their own with Renovate, see [Push instead of pull for deployments](../docs/design-decisions.md#push-instead-of-pull-for-deployments).

## The playbooks in order

![Order of the playbooks](../docs/ansible-playbooks.svg)

| Step | Playbook | Runs on | What it does |
|---|---|---|---|
| 1 | `new-alma-host` | my workstation | Adds the host to the inventory and the SSH configuration, generates its password and stores it encrypted |
| 2 | `alma-prep` | AlmaLinux | Routes the package manager through the egress proxy, updates the system, installs base tools and both monitoring agents, adds my SSH key and replaces the installation password with the generated one |
| 2 | `debian-prep` | Debian, Ubuntu | The counterpart to `alma-prep`. So far it has only run on existing hosts, not on a new one |
| 3 | `monitoring-agents` | all hosts | Registers the Wazuh and Checkmk agents and opens the Checkmk port only to the Checkmk server |
| 4 | `dnf-automatic` | AlmaLinux | Sets up automatic system updates |
| 4 | `apt-automatic` | Debian, Ubuntu | The counterpart to `dnf-automatic` |
| 5 | `container-prep` | container hosts | Installs Podman, creates one user per service and configures the egress proxy for image pulls |
| 6 | `container-setup` | container hosts | Starts the containers and makes them start at boot |

**One playbook for all, where possible.** Installing packages differs between AlmaLinux and Debian, so each has its own prep and update playbook. Registering the agents is the same everywhere, so every host uses the same `monitoring-agents`.

**Repeatable.** A playbook describes the state a host should have. The same playbook sets up a new host and checks an existing one.

**Still done by hand:**
- before step 1: create the VM and install the operating system
- before step 2: copy my SSH key to the new host
- before step 3: create the host in Checkmk
- before step 6: put the compose file in place

## How Ansible reaches the hosts

**No permanent Ansible server.** I run Ansible from my workstation. A server that works unattended would need an SSH key without a passphrase and `sudo` rights on every host, including the DMZ. It would be the most valuable target in my homelab.

**SSH connection.** Ansible connects over SSH, exactly as I do in the terminal:

1. `new-alma-host` writes a block for the new host into the SSH configuration on my workstation, with its name, address, user and key.
2. The Ansible inventory contains only the host's name. When a playbook runs, SSH looks up the rest in its configuration. An address is therefore stored in one place, and `ssh <host>` works in the terminal as well.
3. My SSH key has a passphrase. I unlock it once per session, and the SSH agent keeps it in memory for Ansible.
4. On the host, Ansible logs in as my normal user and uses `sudo` for everything that needs root.

**Passwords.** Every host has its own `sudo` password, encrypted with Ansible Vault. I enter the vault password on every run.

- *To get past this, an attacker needs:* my workstation, the passphrase of my SSH key and the vault password.
- *What still stops them after that:* the `sudo` password of a single host is valid on that host only.

**First run and later runs.** A new host still has its installation password, a finished one has its own. `alma-prep` tests which one works and uses it, so I don't need to know the state of the host. More: [One playbook for new and existing hosts](../docs/decisions/ansible-host-password.md)

## Monitoring agents

Every host needs two agents: Wazuh for security and Checkmk for health. I automated this after a new VM was missing from both.

`alma-prep` and `debian-prep` install them, `monitoring-agents` registers them. The versions of both are defined in one place for all hosts. To update the agents, I change them there and run the prep playbooks again.

**Wazuh.** `monitoring-agents` sets the address of the Wazuh server and the registration password, and the agent then registers itself. An agent must not be newer than its server. On AlmaLinux, the Wazuh repository therefore stays disabled and is used only for the installation, so the automatic system updates can't update the agent.

**Checkmk.** My workstation downloads the agent and copies it to the AlmaLinux hosts, so they don't need access to the Checkmk web interface. `monitoring-agents` registers the agent and opens its port only to the Checkmk server. Without this rule, every host in the same network could read what runs on its neighbors. More: [Checkmk port only for the Checkmk server](../docs/decisions/checkmk-port.md)

## Automatic system updates

Each AlmaLinux host updates itself at night on its own timer. My workstation is only needed to change the configuration.

- **All updates**, not only security updates.
- **Reboot only if required**, for example after a new kernel.
- **Clean up afterwards.** The previous kernel stays installed in case the new one doesn't boot.
- **One host after the other.** Each has its own time slot. The central CrowdSec server is updated before the reverse proxy that depends on it.
- **A missed update isn't caught up at boot.** Otherwise, all hosts would update and reboot at the same time after a restart of the hypervisor. That had already broken CrowdSec once.

## Where I stand with Ansible

AI generates most of my playbooks. I decide what a playbook should do, where it belongs in the order and how passwords and access are handled, and I run and test it on my own hosts.

That gave me a working setup quickly, but it doesn't replace knowing Ansible. I still need to work through the playbooks and Ansible itself more closely.

## Open points

1. Check that every host's password file is really encrypted. `new-alma-host` once wrote them in plain text; the playbook is fixed.
2. Extend `container-prep` with what only container hosts need: Wazuh file monitoring with YARA for the service directories, and the Checkmk plugin for Podman.
3. Optional: a playbook that updates the Wazuh server, started by hand and with a snapshot first.

## Next idea: create the VMs automatically

The playbooks start once a VM exists. I still create the VM itself in Proxmox and install the operating system by hand. I want to automate this step as well, so that a new VM already comes with its address and my SSH key and `alma-prep` can start right away.

First, I will research whether Terraform is the right tool for this on Proxmox, or whether Ansible is enough. Nothing is decided yet.
