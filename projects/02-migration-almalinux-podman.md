# Project 02 – Migration to AlmaLinux and Rootless Podman

**Status:** Done
**Period:** October to November 2026

## Starting point

A review of [Project 01](01-ubuntu-docker.md#weaknesses-that-led-to-project-02) showed that network segmentation alone wasn't enough: rootful Docker, all services under one user, keys in the DMZ, no mandatory access control, egress controlled by a manual switch, and false positives in Wazuh that buried real findings. The unencrypted DNS was already fixed before this project.

## Why AlmaLinux and Podman

Before migrating anything, I compared Ubuntu with AlmaLinux and Docker with Podman. Ubuntu wasn't a bad choice: it has genuine strengths, and my Wazuh server still runs on it.

### Ubuntu vs. AlmaLinux

| | Ubuntu 26.04 LTS | AlmaLinux 10 |
|---|---|---|
| Free security updates | [until May 2031](https://ubuntu.com/security/esm), but only for `main` and `restricted`. Canonical's security team doesn't cover `universe` without Ubuntu Pro | [until May 2035](https://wiki.almalinux.org/release-notes/), for the entire base system |
| With a subscription | Ubuntu Pro: until May 2036, including `universe`. Free for personal use on up to five machines; with the paid Legacy add-on until May 2041 | not required |
| Container access control | AppArmor. Docker loads the same `docker-default` profile into every container | SELinux enforcing by default. Every container gets its own SELinux label |
| CVE fixes | five years for `main`; `universe` only with Pro | follows RHEL: Critical and Important issues are generally fixed, while Moderate and Low issues may be deferred or closed as "won't fix". AlmaLinux has shipped some fixes ahead of RHEL, for example for CVE-2024-1086 (kernel) and CVE-2024-6409 (OpenSSH) |
| Compatibility | many tools and guides target Ubuntu first | RHEL-compatible, with fewer guides and third-party packages |
| Wazuh | many reported kernel CVEs that weren't real findings | dedicated vulnerability feed with far less noise |

**The case for Ubuntu:** with Ubuntu Pro, support lasts even longer than on AlmaLinux, and compatibility is better. That is why I kept the Wazuh server on Ubuntu.

**Why AlmaLinux won for the container hosts:** SELinux. In a setup like mine, containers are the most likely initial entry point for an attacker, so the protection around them matters most. Under SELinux, every container process runs as `container_t`, and the container engine assigns each container its own pair of MCS categories. A process that breaks out can neither write regular host files nor read another container's data. Podman does this without any additional configuration. AppArmor with `docker-default` is a single, path-based profile shared by all containers, and Docker keeps its SELinux support disabled by default, even on systems with SELinux enabled.

**CVEs:** neither system fixes every CVE immediately. On RHEL, Moderate and Low issues may be deferred; on Ubuntu, `universe` receives security updates only with Pro. The deciding points for me were that AlmaLinux covers the entire base system with security updates until 2035 without a subscription, and that it is free to ship fixes ahead of RHEL.

### Docker vs. Podman

AlmaLinux was the first and the firmer decision. I therefore didn't compare the engines in general, but specifically on AlmaLinux: a decision already made carries weight in every decision that follows.

**Rootless Docker was a genuine option.** In rootless mode, both the Docker daemon and the containers run without root, so root privileges aren't what separates the two.

**What decided it:**
1. **SELinux.** The main reason for AlmaLinux was SELinux around the containers. Podman assigns every container its own SELinux label by default. Docker supports SELinux but keeps it disabled by default, so with Docker I would have to enable and maintain the very protection I chose the OS for.
2. **No daemon.** Rootless Docker still needs a permanently running daemon per user, with an API socket. Anyone who reaches that socket controls all of that user's containers. Podman doesn't need a permanent service to run containers. Its API socket is optional. I do enable it for each service user, because Checkmk reads the container status through it, so in my setup the advantage is the missing daemon, not a missing socket.
3. **Part of the distribution.** Podman comes from the AlmaLinux repositories and is updated with the system. Docker would require an additional repository.

Without SELinux, rootless Docker would have been nearly as good. Most of the arguments for Podman follow from the AlmaLinux decision.

### podman-compose instead of Quadlet

I want a single, standard way of working, regardless of the engine underneath. Compose files follow an open standard, the Compose Specification, and podman-compose implements it with Podman as the backend. Every service is therefore one compose file, readable by anyone who knows Docker Compose, and I could switch engines without rewriting everything.

The alternatives were Quadlet (Podman's systemd units) or plain `podman` commands. Both would tie my setup to Podman and introduce a second way of describing services.

**Trade-off:** podman-compose is a separate community project, so I depend on it, while Quadlet is part of Podman itself. After a reboot, `compose-up.service` starts the stacks, see [compose-up.service instead of podman-restart.service](../docs/design-decisions.md#compose-upservice-instead-of-podman-restartservice).

## Approach

Each step addresses a specific weakness. The reasoning behind each choice is documented in the [design decisions](../docs/design-decisions.md).

1. **Egress through Squid.** *Addresses: egress by manual switch.* Instead of a temporary opening to the entire internet, servers now have permanent access to exactly the domains they need, and nothing else.
2. **New container host `ctsrv`.** *Addresses: rootful Docker, no mandatory access control, Wazuh false positives.* AlmaLinux with rootless Podman and SELinux. A container escape no longer means root on the VM, and Wazuh findings are usable again.
3. **One Linux user per service.** *Addresses: all services under one user.* A compromised container can now reach only the files of its own service. Each stack also gets its own Podman network with `isolate: "true"`, so it can't talk to other Podman networks on the same host. Since each service user already has its own network namespace, the gain is small; I set it everywhere for a consistent setup.
4. **NetBird into the admin network.** *Addresses: keys in the DMZ.* The VPN control plane, with peers, keys and routes into every network, no longer sits next to the reverse proxy. Separating the two was right, the admin network wasn't the right place yet, see [Project 10](10-access-by-trust.md).
5. **CrowdSec split in two.** *Addresses: keys in the DMZ.* The decision database and the firewall bouncer's keys moved to the admin network. Only the agent remains in the DMZ, with an accepted residual risk.
6. **New reverse proxy host `ctdmz`.** *Addresses: rootful Docker in the DMZ.* NPMplus running rootless with AppSec. The cutover reused the old VM's IP address, so every firewall rule remained valid.
7. **Checkmk on AlmaLinux with Podman monitoring.** *Addresses: Wazuh false positives on the Checkmk VM, which still ran on Ubuntu, and the loss of Portainer.* Portainer doesn't work with rootless Podman, so container monitoring moved into Checkmk. Its Podman plugin queries the Podman API of every service user through that user's own socket. This way Checkmk sees the containers of all services on a host, while each service keeps running rootless under its own user. Container status appears alongside the host's own checks.
8. **Traefik replaces NPMplus.** *Addresses: an administrative web interface in the DMZ, and a reverse proxy built on nginx with its 2026 vulnerabilities and maintained largely by one person.* Traefik runs rootless under its own user on `ctdmz`, with the CrowdSec bouncer plugin and AppSec. Every virtual host is one YAML file, and shared middlewares such as the IP allowlist are defined in one place. I renamed the log labels in Loki so they no longer depend on the proxy, and adjusted the dashboards once. For the reasoning, see [Traefik instead of NPMplus](../docs/design-decisions.md#traefik-instead-of-npmplus).

I made one change at a time and tested each before moving on. Old VMs kept running until the tests passed and were deleted only afterwards.

**The difficult part:** each service user has its own UID range, so data can't simply be copied from one user to another. I archived and extracted it from the container's point of view (`podman unshare tar`, `podman volume export/import`), which kept ownership correct without reassigning permissions. Details are in the [runbooks](../docs/runbooks/).

## Result

| | Project 01 | Project 02 |
|---|---|---|
| Container host | Ubuntu + rootful Docker | AlmaLinux 10 + rootless Podman |
| Mandatory access control | none | SELinux, every volume labeled |
| Isolation between services | one user for all containers | one Linux user per service |
| Container networks | shared Docker networks, NetBird next to the reverse proxy | one Podman network per stack, with `isolate` |
| Host firewall | OPNsense only | plus firewalld, each port restricted to one source IP |
| Egress | update rule toggled manually | Squid with a domain allowlist |
| Reverse proxy | NPMplus, configured through a web interface | Traefik, configured as files |
| NetBird | in the DMZ | in the admin network (moved again in [Project 10](10-access-by-trust.md)) |
| CrowdSec LAPI | in the DMZ | in the admin network; the DMZ runs only the agent and AppSec |
| Container monitoring | Portainer | Podman monitoring in Checkmk |
| DNS | Unbound → Pi-hole → plain DNS upstream | Unbound with blocklists → DNS over TLS to Quad9 |

## What if someone gets in?

A walk-through of an attack, from the outside in. It describes the homelab as it is today, including changes from later projects. Each step lists what stops or slows the attacker, and where the limits are.

**1. Reaching the homelab**
- Only HTTPS to the reverse proxy and the WireGuard port are open to the internet.
- IPs on the CrowdSec blocklist, bogons and hosts flooding connections are dropped at the firewall before they reach anything.
- Almost every service behind the proxy is reachable only from LAN and VPN. Two are exposed to the internet: the peer endpoints of NetBird, and Immich, which only answers devices with a [client certificate](08-client-ca.md).

**2. Attacking the reverse proxy**
- CrowdSec AppSec inspects every request as a WAF. Scans and repeated WAF hits lead to bans that the firewall enforces on all ports.
- The proxy has no administrative web interface; its configuration lives in files on the host.
- *Limit:* an unknown vulnerability in Traefik or in a proxied service gets past the WAF.

**3. Code execution in a container**
- The container runs rootless. Root inside it maps to the unprivileged service user on the host.
- SELinux confines the container process and its labeled volumes.
- Its Podman network is isolated, and every service user has its own network namespace, so there is no shared container network to other services.
- *Limit:* on `ctdmz`, Traefik, the CrowdSec agent and Alloy run under the same user. Whoever controls Traefik also controls the agent and could use its credentials to lift bans.

**4. Escaping to the host**
- The attacker lands as an unprivileged user without sudo who owns no files of any other service.
- No valuable keys are stored on `ctdmz`: no CrowdSec database, no VPN keys, no password vault.
- The Wazuh agent on the host monitors files, processes and rootkits.
- The kernel is loaded at a random address on every boot (KASLR). An attacker coming in over the network works blind: a kernel memory bug only hits its target if they first find a second bug that leaks kernel addresses. A single bug is usually not enough.
- *Limit:* a kernel exploit that defeats both user namespaces and SELinux yields root on the VM. That still only means the DMZ.

**5. Lateral movement**
- From the DMZ, only specific ports on specific hosts are open, and firewalld on each container host checks a second time.
- There is no SSH from the DMZ to anywhere. SSH is allowed only from admin devices and trusted VPN peers.
- Every further service must be exploited separately, and each exploit again yields only one service user.
- Blocked attempts are logged by the DMZ's block rule.

**6. Exfiltration and command and control**
- No server has a direct route to the internet, so a reverse shell to the attacker's server fails.
- The only direct way out is Squid, which allows only the domains on the allowlist.
- *Limit:* data can still be hidden in DNS queries, because servers may query the DNS resolver on the firewall.

**7. Covering tracks**
- Logs leave the host immediately: Alloy ships proxy logs to Loki in the admin network, CrowdSec sends its alerts there directly, and Wazuh collects host events centrally.
- An attacker on one host can't delete what is already stored elsewhere.

**8. Recovery**
- The VMs are backed up with PBS, so a compromised host can be restored to a known state. The newest one, `netbird`, still has to be added.

## Open points

- **Pentest VM.** A pentest VM in the LAN still has an allow-any rule. It will be restricted to the networks and ports it actually needs.
- **CrowdSec agent credentials.** The agent's machine credentials in the DMZ can still delete bans through the API, see [CrowdSec LAPI into the admin network](../docs/design-decisions.md#crowdsec-lapi-into-the-admin-network).
