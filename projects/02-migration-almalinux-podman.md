# Project 02 – Migration to AlmaLinux and Rootless Podman

**Status:** Done
**Period:** October to November 2026

## Starting point

A review of [Project 01](01-ubuntu-docker.md#weaknesses-that-led-to-project-02) showed that network segmentation alone wasn't enough: rootful Docker, all services under one user, keys in the DMZ, no mandatory access control, egress by switch, and false positives in Wazuh that buried real findings.

## Why AlmaLinux and Podman

Before I moved anything, I compared Ubuntu with AlmaLinux, and Docker with Podman. Ubuntu was not a bad choice. It has real strong points, and my Wazuh server still runs on it.

### Ubuntu vs. AlmaLinux

| | Ubuntu 26.04 LTS | AlmaLinux 10 |
|---|---|---|
| Free security updates | until May 2031, but only for `main` and `restricted`. Canonical's security team doesn't cover `universe` without Ubuntu Pro | until May 2035, for the whole base system |
| With a subscription | Ubuntu Pro: until May 2036, `universe` included. Free for personal use on up to 5 machines. With the paid Legacy add-on until May 2041 | not needed |
| Access control for containers | AppArmor. Docker loads the same `docker-default` profile into every container | SELinux enforcing by default. Every container gets its own SELinux label |
| CVE fixes | 5 years for `main`, `universe` only with Pro | follows RHEL: Critical and Important are fixed as a rule, Moderate and Low can wait or end as "will not fix". AlmaLinux has shipped some fixes before RHEL, for example for CVE-2024-1086 (kernel) and CVE-2024-6409 (OpenSSH) |
| Compatibility | a lot of tools and guides target Ubuntu first | RHEL compatible, fewer guides and third-party packages |
| Wazuh | many kernel CVEs reported that were not real findings | own vulnerability feed, much less noise |

**What speaks for Ubuntu:** With Ubuntu Pro, the support is even longer than AlmaLinux. And compatibility is better. That's why I kept the Wazuh server on Ubuntu.

**Why AlmaLinux won for the container hosts:** SELinux. In a setup like mine, containers are where an attacker gets in first, so the protection around them matters most. Under SELinux every container process runs as `container_t`, and the container engine gives each container its own pair of MCS categories. If a process breaks out, it can't write normal host files, and it can't read the data of another container. Podman does this with no extra config. AppArmor with `docker-default` is one shared, path-based profile for all containers, and Docker keeps its SELinux support off by default even on systems that have SELinux.

**CVEs:** Neither system fixes every CVE right away. On RHEL, Moderate and Low issues can wait. On Ubuntu, `universe` only gets security updates with Pro. For me the points were: AlmaLinux gives me the full base system with security updates until 2035 without a subscription, and it is allowed to ship fixes before RHEL does.

### Docker vs. Podman

AlmaLinux was the first and the more certain decision. So I didn't compare the engines in general, but on AlmaLinux. A decision that is already fixed counts in the ones that come after it.

**Rootless Docker was a real option.** In rootless mode, the Docker daemon and the containers both run without root. So root is not the difference between the two.

**What decided it:**
1. **SELinux.** The main reason for AlmaLinux was SELinux around the containers. Podman gives every container its own SELinux label by default. Docker supports SELinux, but keeps it off by default. With Docker I would have to turn on and keep up the exact protection I chose the OS for.
2. **No daemon.** Rootless Docker still needs one daemon per user that runs all the time, with an API socket. Whoever reaches that socket controls all containers of that user. Podman starts containers directly as its own child processes. No service, no socket.
3. **Part of the distribution.** Podman comes from the AlmaLinux repositories and gets its updates with the system. Docker would need an extra repository.

Without SELinux, rootless Docker would have been almost as good. Most of the points for Podman come from the AlmaLinux decision.

### podman-compose instead of Quadlet

I want to work in one standard way, no matter which engine runs below. Compose files follow an open standard, the Compose Specification, and podman-compose implements it with Podman as the backend. So every service is one compose file, readable by anyone who knows Docker Compose, and I could switch engines without rewriting everything.

The other options were Quadlet (Podman's systemd units) or plain `podman` commands. Both would tie my setup to Podman and give me a second way of describing services.

**Cost:** podman-compose is a separate community project, so I depend on it. Quadlet would be part of Podman itself. After a reboot, `compose-up.service` starts the stacks, see [compose-up.service instead of podman-restart.service](../docs/design-decisions.md#compose-upservice-instead-of-podman-restartservice).

## Result

| | Project 01 | Project 02 |
|---|---|---|
| Container host | Ubuntu + rootful Docker | AlmaLinux 10 + rootless Podman |
| Mandatory access control | none | SELinux, every volume labeled |
| Isolation between services | one user for all containers | one Linux user per service |
| Container networks | shared Docker networks, NetBird next to the reverse proxy | one Podman network per stack, with `isolate` |
| Host firewall | OPNsense only | plus firewalld, each port restricted to one source IP |
| Egress | update rule toggled by hand | Squid with domain allowlist |
| Reverse proxy | NPMplus, configured in a web interface | Traefik, configured as files |
| NetBird | in the DMZ | in the admin network (moved again in [Project 10](10-access-by-trust.md)) |
| CrowdSec LAPI | in the DMZ | in the admin network; DMZ runs agent + AppSec only |
| Container monitoring | Portainer | Podman monitoring in Checkmk |
| DNS | Unbound → Pi-hole → plain DNS upstream | Unbound with blocklists → DNS over TLS to Quad9 |

## Approach

Each step fixes a specific weakness. The reasoning behind each choice is in the [design decisions](../docs/design-decisions.md).

1. **Egress through Squid.** *Fixes: egress by switch.* Servers no longer get a temporary open door to the whole internet, but permanent access to exactly the domains they need, and nothing else.
2. **New container host `ctsrv`.** *Fixes: rootful Docker, no mandatory access control, Wazuh false positives.* AlmaLinux with rootless Podman and SELinux. A container escape no longer means root on the VM, and Wazuh findings are usable again.
3. **One Linux user per service.** *Fixes: all services under one user.* A compromised container now only reaches the files of its own service. Each stack also gets its own Podman network with `isolate: "true"`, so it can't talk to other Podman networks on the same host. Each service user has its own network namespace anyway, so the gain is small. I still set it everywhere for one consistent setup.
4. **NetBird into the admin network.** *Fixes: keys in the DMZ.* The VPN control plane, with peers, keys and routes into every network, no longer sits next to the reverse proxy.
5. **CrowdSec split in two.** *Fixes: keys in the DMZ.* The decision database and the firewall's bouncer keys moved to the admin network. Only the agent remains in the DMZ, with an accepted residual risk.
6. **New reverse proxy host `ctdmz`.** *Fixes: rootful Docker in the DMZ.* NPMplus rootless with AppSec. Cut over by taking the old VM's IP, so every firewall rule stayed valid.
7. **Checkmk on AlmaLinux with Podman monitoring.** *Fixes: Wazuh false positives on the last Ubuntu VM, and the loss of Portainer.* Portainer doesn't work with rootless Podman, so container monitoring moved into Checkmk. Its Podman plugin queries the Podman API of every service user through that user's own socket, so Checkmk sees the containers of all services on a host while each of them keeps running rootless under its own user. Container status shows up next to the host's own checks.
8. **Traefik replaces NPMplus.** *Fixes: an admin web interface in the DMZ, a reverse proxy built on nginx with its 2026 vulnerabilities, and run mostly by one person.* Traefik runs rootless under its own user on `ctdmz`, with the CrowdSec bouncer plugin and AppSec. Every virtual host is one YAML file, and the shared middlewares, like the IP allowlist, sit in one place. I renamed the log labels in Loki so they don't depend on the proxy, and adjusted the dashboards once. Why Traefik: [Traefik instead of NPMplus](../docs/design-decisions.md#traefik-instead-of-npmplus).

One step at a time, each tested before the next. Old VMs kept running until the test passed and were deleted only afterwards.

**The tricky part:** each service user has its own UID range, so data can't simply be copied from one user to another. I packed and unpacked it from the container's point of view (`podman unshare tar`, `podman volume export/import`), so ownership stayed correct without reassigning permissions. Details in the [runbooks](../docs/runbooks/).

## What if someone gets in?

A walk through an attack on the setup, from the outside in. At each step: what stops or slows the attacker, and where the limit is.

**1. Reaching the homelab**
- Only HTTPS to the reverse proxy and the WireGuard port are open from the internet.
- IPs on the CrowdSec blocklist, bogons and hosts flooding connections are dropped at the firewall before they reach anything.
- Almost every service behind the proxy is only reachable from LAN and VPN. From the internet, NetBird is the only service exposed.

**2. Attacking the reverse proxy**
- CrowdSec AppSec inspects every request as a WAF. Scans and repeated WAF hits lead to bans that the firewall enforces on all ports.
- The proxy has no admin web interface. Its configuration lives in files on the host.
- *Limit:* an unknown vulnerability in Traefik or a proxied service gets through the WAF.

**3. Code execution in a container**
- The container runs rootless. Root inside it is the unprivileged service user on the host.
- SELinux confines the container process and its labeled volumes.
- Its Podman network is isolated, and every service user has its own network namespace, so there is no shared container network to other services.
- *Limit:* on `ctdmz`, Traefik, the CrowdSec agent and Alloy run under the same user. Whoever controls Traefik also controls the agent and could use its credentials to lift bans.

**4. Escaping to the host**
- The attacker lands as an unprivileged user without sudo, owning no file of any other service.
- No keys of value lie on `ctdmz`: no CrowdSec database, no VPN keys, no password vault.
- The Wazuh agent on the host watches files, processes and rootkits.
- The kernel is loaded at a random address every boot (KASLR). An attacker who comes in over the network works blind: a memory bug in the kernel only hits its target if they first find a second bug that leaks kernel addresses. One bug alone is usually not enough.
- *Limit:* a kernel exploit that defeats both user namespaces and SELinux gives root on the VM. It's still only the DMZ.

**5. Moving sideways**
- From the DMZ, only specific ports on specific hosts are open, and firewalld on each container host checks a second time.
- No SSH from the DMZ to anywhere. SSH comes only from admin devices and trusted VPN peers.
- Every further service has to be exploited separately and again only gives one service user.
- Blocked attempts are logged by the DMZ's block rule.

**6. Getting data out or calling home**
- No server has a direct route to the internet. A reverse shell to the attacker's server fails.
- The only way out is Squid, and Squid only allows the domains on the allowlist.

**7. Covering tracks**
- Logs leave the host right away: Alloy ships proxy logs to Loki in the admin network, CrowdSec alerts go there directly, Wazuh collects host events centrally.
- An attacker on one host can't delete what's already stored elsewhere.

**8. Recovering**
- The VMs are backed up with PBS, so a compromised host can be restored to a known state.

## Open points

- **Pentest VM.** A pentest VM in the LAN still has an allow-any rule. It will be restricted to the networks and ports actually needed.
- **CrowdSec agent credentials.** The agent's machine credentials in the DMZ can still delete bans through the API, see [CrowdSec LAPI into the admin network](../docs/design-decisions.md#crowdsec-lapi-into-the-admin-network).
