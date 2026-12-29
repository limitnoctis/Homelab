# Decision: one playbook for new and existing hosts

[← Project 07, How Ansible reaches the hosts](../../projects/07-automation-ansible.md#how-ansible-reaches-the-hosts)

**Status:** in use since December 2026.

## Before

A new VM starts with a shared installation password. `alma-prep` replaces it with a password that belongs to this host only. The playbook always used the installation password, so it worked exactly once: on a finished host, `sudo` rejected it.

## Decision

`alma-prep` first tests on the host whether its own password already works. If it does, the playbook uses it, otherwise the installation password. The test never shows the password in the output.

The new password is stored before it is set on the host. The other way around, a failed write would leave a host whose password nobody knows.

## Rejected

A switch that I set when running the playbook on a finished host. It worked, but I would have had to know the state of every host myself.

## Trade-off

A new VM has one failed `sudo` attempt in its log.
