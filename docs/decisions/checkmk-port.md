# Decision: Checkmk port only for the Checkmk server

[← Project 07, Monitoring agents](../../projects/07-automation-ansible.md#monitoring-agents)

**Status:** in use since December 2026.

## The question

OPNsense already filters who may reach the port from another network, and registering an agent requires a password. Does each host need its own firewall rule as well?

## Decision

Yes. `monitoring-agents` opens port 6556 on every host only to the Checkmk server.

- The password protects the registration, not the port.
- Until it is registered, the agent answers anyone who connects, unencrypted, with processes, packages and services.
- Hosts in the same network reach each other without passing OPNsense.
- It is one task for all hosts, with no extra work per host.

**To get past this, an attacker needs:** a host in the same network, and even then the rule admits only the Checkmk server. For the NetBird VM, that neighbor is the public reverse proxy, the host most likely to be compromised.

**What still stops them after that:** the agent's output is information, not access. Once registered, the agent answers only the Checkmk server, over TLS.
