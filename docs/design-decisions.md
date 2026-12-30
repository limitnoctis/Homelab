# Design Decisions

Architecture decisions and their trade-offs, measured against the [principles](principles.md). Each entry notes the project in which the decision was made.

---

## Pi-hole replaced by Unbound blocklists and DNS over TLS
*Between Project 01 and 02*

**Before:** clients queried Unbound on OPNsense, which forwarded to a Pi-hole for ad blocking, and Pi-hole queried public resolvers over plain DNS. My internet provider could read every query, and the chain contained an additional host that could fail.

**Decision:** Pi-hole was removed. Unbound on OPNsense now blocks ads, trackers and malicious domains itself using blocklists, validates responses with DNSSEC and forwards queries to Quad9 over DNS over TLS.

- **DNS over TLS** encrypts queries in transit, so the provider can no longer see which domains are resolved.
- **DNSSEC** doesn't hide anything, but proves that a response genuinely comes from the domain owner and wasn't altered in transit.
- **Quad9** additionally refuses to resolve known malicious domains.

**Trade-off:** queries are now visible to Quad9 instead of my provider. Quad9 states that it doesn't store client IP addresses, but a degree of trust in the upstream resolver remains.

**To get past this, an attacker needs:**
- to read my queries: to be Quad9, or to break the TLS connection to it.
- to forge a response for a signed domain: to break DNSSEC as well. For domains without DNSSEC, whoever controls the upstream resolver can still return false responses.

**What still stops them after that:**
- the blocklists still filter known malicious domains, and Quad9 refuses them as well.
- servers don't browse. They reach only the domains on their own Squid allowlist, so a forged address for any other domain is of no use.

---

## Egress through Squid instead of an update rule
*Project 02*

**Before:** for updates, I briefly enabled a rule for outbound TCP 80 and 443. While it was active, a server could reach any domain. Services with a permanent need, such as CrowdSec hub updates behind a CDN with changing IPs, couldn't be handled this way.

**Decision:** Squid with a domain allowlist in its own network. All server networks may connect only to Squid.

**Rejected:** FQDN aliases in OPNsense (they filter by IP only and never worked reliably for me), and ASN aliases or entire CDN ranges (too broad).

**Trade-off:** every new dependency requires an allowlist entry. In return, all egress is visible and justified.

**To get past this, an attacker needs:**
- a domain on the host's own allowlist that they can write to, such as a code hosting site, to exfiltrate data or receive commands.
- or control of Squid itself.
- or a channel that bypasses HTTP. DNS is the remaining gap: servers may query Unbound on the firewall, and data encoded in DNS queries would still get out. I haven't closed this gap yet.

**What still stops them after that:**
- each host has only its own lists ([Project 04](../projects/04-squid-per-host-allowlists.md)), so one host can't use a domain that only another host needs.
- direct connections from the server networks are blocked and logged by the firewall.

---

## AlmaLinux with rootless Podman
*Project 02*

**Before:** Ubuntu with rootful Docker. A container escape meant root on the VM, and there was no mandatory access control.

**Considered:**

| | Debian | RHEL derivative | Fedora CoreOS / Flatcar |
|---|---|---|---|
| rootless Docker | considered | considered | considered |
| rootless Podman | considered | **chosen** | considered |

**Decision:** AlmaLinux 10 with rootless Podman and SELinux in enforcing mode.
- **AlmaLinux** for SELinux and for Wazuh: on Ubuntu 26.04, Wazuh's vulnerability detection produced many false positives, mostly for kernel CVEs. AlmaLinux is binary-compatible with RHEL 10 and has its own vulnerability feed in Wazuh.
- **Podman** because it runs without a daemon, was designed for rootless operation from the start, and lets the Wazuh and Checkmk agents keep running on the host.
- **`podman-compose`** instead of Quadlet or plain `podman` commands: compose files are an open standard, so I work the same way on every host, and my existing files continued to work with few changes.
- The full comparison with Ubuntu, and the reason my Wazuh server still runs on Ubuntu, is in [Project 02](../projects/02-migration-almalinux-podman.md#why-almalinux-and-podman).

**Rejected:**
- **Fedora CoreOS:** the Wazuh agent would have to be layered with `rpm-ostree`, every update requires a reboot, and vulnerability detection has only partial visibility into an ostree system. Provisioning via Ignition pays off only with many identical hosts.
- **Flatcar:** no package manager; the Wazuh agent could run only as a container and wouldn't see the host's packages.
- **Debian with rootless Docker:** well supported by Wazuh, but without SELinux isolation for containers.

**Trade-off:** Wazuh's Docker module and Portainer no longer work. Container monitoring is handled by Checkmk's Podman monitoring. RHEL derivatives don't ship the latest Podman release. Newer versions [isolate networks by default](https://docs.podman.io/en/stable/markdown/podman-network-create.1.html), here I configure it myself with `isolate`.

**To get past this, an attacker needs:**
- code execution in a container first. Root inside the container is only the unprivileged service user on the host.
- then a way out of the user namespace and past SELinux. In practice, that requires a kernel exploit, and only then do they have root on the VM.

**What still stops them after that:**
- one VM per zone, so root on one VM is still confined to that zone.
- the firewall rules between zones, and no SSH from the DMZ.
- the Wazuh agent on the host, with logs stored elsewhere. The full attack path is described in [Project 02](../projects/02-migration-almalinux-podman.md#what-if-someone-gets-in).

---

## One Linux user per service
*Project 02*

**Before:** after the switch to Podman, all containers initially ran under my own account. A compromised container could have accessed every other service's data.

**Decision:** every service gets its own user with a home directory under `/home/<service>` and its own subuid range. Whoever escapes a container owns no files of any other service. My own account no longer runs containers.

**Rejected:** home directories outside `/home`. This is possible, but every service would need custom SELinux rules, which apply automatically under `/home`.

**Trade-off:** more effort for migration and administration, with secrets and images maintained per user. Administration is done via `machinectl shell <service>@`.

**Limitation:** containers that form one stack share a user. On `ctdmz`, that means Traefik, the CrowdSec agent and Alloy: whoever takes over Traefik also controls the other two.

**To get past this, an attacker needs:**
- root on the host to read another service's files. A service user owns nothing belonging to other services, and the home directories have mode 700.

**What still stops them after that:**
- the same layers as above: SELinux, one VM per zone, the firewall and Wazuh.

---

## NetBird into the admin network
*Project 02. Corrected in [Project 10](../projects/10-access-by-trust.md): moving NetBird away from the reverse proxy was right, the admin network was the wrong place for it, see [below](#netbird-on-its-own-vm-in-the-dmz).*

**Before:** the NetBird server ran on the same VM as the reverse proxy, in the same Docker network. It manages peers, setup keys and the routes into the internal network. A compromised reverse proxy could have created its own peer with access to every network.

**Decision:** NetBird on `ctadm` under its own user. The reverse proxy only forwards traffic. The old data was removed from the DMZ immediately.

**Trade-off:** one DMZ → ADM rule for two ports, restricted to the reverse proxy.

**To get past this, an attacker needs:**
- an exploit in NetBird itself. NetBird is exposed through the proxy, so such an exploit is reachable from the internet, but only through CrowdSec and AppSec.
- taking over the reverse proxy is no longer sufficient. The NetBird data isn't on that host, and the proxy reaches NetBird only on its two ports.

**What still stops them after that:**
- they are an unprivileged service user on `ctadm`. NetBird is the VPN control plane, so this remains a valuable target that I can't reduce further.
- they still can't read Vaultwarden, the LAPI or Gitea, which run under other users and are confined by SELinux.

---

## CrowdSec LAPI into the admin network
*Project 02*

**Before:** the LAPI, holding the decision database, the allowlist and the credentials of every bouncer, ran on the reverse proxy in the DMZ. The argument for that location was connection direction: Grafana queried from the admin network into the DMZ.

**Decision:** CrowdSec is split in two. The LAPI runs on `ctadm` under its own user; the agent and AppSec remain in the DMZ. The firewall bouncer and the agent connect into the admin network, and alerts go directly to Loki.

**Trade-off:** the connection direction is reversed. According to the principles, that weighs less than keeping keys in the DMZ. The connection is restricted to one port and the reverse proxy's IP.

**To get past this, an attacker needs:**
- to lift bans: control of the service user on `ctdmz` that runs the CrowdSec agent.
- to modify the database itself or steal the bouncer keys: an exploit in the LAPI, reachable on only one port and only from the reverse proxy.

**What still stops them after that:**
- Suricata on the firewall and Wazuh continue monitoring independently. Lifting bans doesn't hide the attack from them.
- the firewall bouncer's keys aren't in the DMZ.

**Residual risk:** the agent's machine credentials remain in the DMZ, and machine credentials can also delete decisions via the API, so an attacker there could still lift bans. What is no longer in the DMZ: the database itself, the firewall bouncer's keys, allowlist management and the console enrollment.

---

## Checkmk on AlmaLinux
*Project 02*

**Before:** Checkmk ran on Ubuntu 26.04, with the same Wazuh false positives as the container hosts.

**Decision:** a dedicated AlmaLinux 10 VM in the admin network rather than on `ctadm`, so monitoring remains independent of the hosts it monitors. Migrated with `omd backup` and `omd restore` on an identical version.

---

## Traefik instead of NPMplus
*Project 02*

**Before:** NPMplus, a web interface on top of nginx. Proxy hosts and access lists were configured by clicking through the browser, and the administrative interface, running on Node.js, sat in the DMZ.

**Decision:** Traefik with the CrowdSec bouncer plugin and AppSec, running rootless under its own user.

- **nginx vulnerabilities:** in 2026, nginx had several serious vulnerabilities, some [allowing remote code execution](https://www.cisecurity.org/advisory/multiple-vulnerabilities-in-nginx-could-allow-for-remote-code-execution_2026-136). The reverse proxy is the only host facing the internet, so it should run on a code base with a better track record.
- **Go instead of C:** Traefik is written in Go, a memory-safe language. Many classes of bugs that affect C code such as nginx, buffer overflows for example, largely don't occur there.
- **Maintenance:** NPMplus is a fork of Nginx Proxy Manager, maintained largely by one person. I used it only because the official Nginx Proxy Manager has no CrowdSec support. Traefik is maintained by a company, Traefik Labs. The CrowdSec bouncer for Traefik is a community plugin, but it is actively maintained, supports AppSec and is referenced in CrowdSec's own documentation.
- **Certificate-based zero trust access:** I plan to publish services with strong authentication instead of hiding everything behind a VPN. Traefik can require client certificates per router, which provides the foundation for that.
- **Configuration as files:** one YAML file per virtual host. The middlewares, such as the CrowdSec bouncer and the IP allowlist serving as the ACL, are defined in one place and only referenced by each virtual host. An access rule is changed once and applies everywhere.
- **No administrative web interface** in the DMZ anymore.

**Rejected:**
- the official Nginx Proxy Manager: no CrowdSec support.
- Caddy: building it with the CrowdSec module requires `xcaddy`, which downloads Go modules from many hosts. That would have required a broad egress rule in Squid.

**Trade-off:** there is no web interface for quick changes; every change is a file edit. The log labels in Loki were renamed to be independent of the proxy, so the dashboards had to be adjusted once.

**To get past this, an attacker needs:**
- a vulnerability in Traefik, in the CrowdSec plugin, or in a service behind it that AppSec doesn't catch. There is no longer an administrative web interface to attack.
- The plugin is community code that runs inside Traefik. It is pinned to a specific version, so a new release is never deployed automatically.

**What still stops them after that:**
- they are an unprivileged service user on `ctdmz`. The same user also runs the CrowdSec agent and Alloy, which is a known limitation (see [Project 02](../projects/02-migration-almalinux-podman.md#what-if-someone-gets-in)).
- no valuable keys on `ctdmz`, only specific ports to specific hosts from the DMZ, no SSH from there and no direct internet access.

---

## Gitea into the admin network
*After Project 02*

**Before:** Gitea ran on `ctsrv` in the server network. Initially it stored only my notes and compose files, so SRV was appropriate. My plans then changed: Git is to become the source of all changes, from which Ansible and later the container deployment push out to the hosts. That gives Gitea privileges over other systems, and under my [zone rule](principles.md#1-zones-based-on-privilege) it belongs in ADM.

**Decision:** Gitea moved to `ctadm`, running under its own rootless user like every other service. The web interface is served through Traefik like the other internal services. Git over SSH bypasses Traefik and connects directly to the host via its own DNS entry. The old instance on `ctsrv` and its user have been deleted.

**Trade-off:** `ctadm` now runs one more application with a web interface. A vulnerability in Gitea is now a vulnerability in the admin network, on the same host as Vaultwarden and the CrowdSec LAPI. I accept this because the alternative would be worse: a Git server in SRV that later pushes into ADM.

**To get past this, an attacker needs:**
- access to LAN or VPN first. Gitea is internal only, and the IP allowlist in Traefik blocks all requests from the internet.
- a working exploit for Gitea, or my credentials.
- and even then, they are only an unprivileged service user: rootless, confined by SELinux, with no access to the files of Vaultwarden or the LAPI. Going further requires a kernel exploit for root on `ctadm`.

**What still stops them after that:**
- `ctadm` can't open SSH connections to other servers. The admin network's rules allow only DNS, NTP and the egress proxy, plus Checkmk polling from the Checkmk VM.
- the `sudo` passwords for Ansible are stored in Ansible Vault, encrypted per host. The vault password is entered only on my workstation and is never stored on a server.
- no direct internet access: only Squid with the allowlist of `ctadm`, so a reverse shell fails.
- the Wazuh agent on `ctadm` monitors files and processes, and the logs are stored outside the host.

---

## compose-up.service instead of podman-restart.service
*Project 07*

**Before:** every service user had `podman-restart.service` enabled. After a reboot, it starts all existing containers with `restart: always`, without consulting the compose file at all.

**Decision:** `podman-restart.service` is disabled for all service users on `ctadm`, `ctsrv` and `ctdmz`. Each user gets its own systemd user unit, `compose-up.service`, which runs `podman-compose up -d`. The compose file is now the single source of truth for what runs.

**Status:** in use for every service.

**Trade-off:** one additional unit per user. The playbook [`container-setup`](../projects/07-automation-ansible.md#the-playbooks-in-order) installs it, so the effort is small.

---

## Push instead of pull for deployments
*Project 11, planned*

**Before:** the plan was for every service user to pull its own compose repository from Gitea on a timer, using a read-only deploy key. Every image used a tag, and Renovate would update them.

**Decision:** no host connects to Git. All images are pinned to the currently running version. For now, I distribute compose files with Ansible ad-hoc commands from my workstation; later, changes will be pushed from the admin side to the hosts. The per-service compose repositories and the pull-based deployment on the hosts have been removed. Renovate is postponed until my documentation is up to date.

**Planned with Renovate:** it opens a pull request in Gitea for every new image version. Once I merge it, the change is pushed to the hosts, and a faulty update is rolled back with `git revert`. Only Gitea itself isn't deployed this way.

**Rationale:** with pull, every host needs a key and a firewall rule to Gitea, which a compromised host could use to reach the admin network. With push, the hosts hold nothing that points back to Git.

**To get past this, an attacker needs:**
- to change what runs on a host: my unlocked workstation. The SSH key there is protected by a passphrase and held in the agent only for the session, and the `sudo` passwords are stored in Ansible Vault.
- or a compromised host, from which they can change only that one host. There is no deploy key and no rule to Gitea.
- or a poisoned image. A pinned tag isn't pulled again automatically, so a new malicious version upstream isn't deployed on its own.

**What still stops them after that:**
- every service still runs rootless under its own user with SELinux.
- the egress allowlist and off-host logging, as everywhere else.

**Limitations and open question:**
- a tag can still be moved by whoever controls the image in the registry. Pinning by digest would close that gap; I haven't done so yet.
- pushing from the admin network requires new firewall rules from ADM to the hosts and a key held by a server. That conflicts with my own rule of [no always-on control node](../projects/07-automation-ansible.md#how-ansible-reaches-the-hosts), and I need to resolve this before building it.

---

## Immich public with client certificates
*After Project 02*

**Before:** Immich was internal only, but one user needs to access it from an iPhone without a VPN app.

**Decision:** Immich is public, but Traefik requires a client certificate first. The router uses `public-chain` (CrowdSec with AppSec, plus secure headers) and the TLS option `mtls-client`. The certificates come from my own [client CA](../projects/08-client-ca.md), followed by the regular Immich login. I tested it from my phone on mobile data. Devices without a certificate are rejected, including my admin PC.

**Rejected:** Authelia in front of Immich. A second password on top of the certificate and the Immich login would be redundant.

**To get past this, an attacker needs:**
- a valid client certificate with its key, meaning the key from an enrolled device, or the key of an issuing CA from my PC and its passphrase. The root key is offline.
- or a bug in Traefik's TLS handling that bypasses the certificate check.
- then that user's Immich password.
- then, to go beyond the photos, an exploit in Immich.

**What still stops them after that:**
- they land as an unprivileged service user on `ctsrv`: rootless, confined by SELinux, with no access to other services' files.
- SRV has no privileges over other systems. From `ctsrv`, only DNS, NTP, the egress proxy and the monitoring agents are allowed.
- no direct internet access, only Squid with the allowlist of `ctsrv`.
- new and changed files are scanned with YARA immediately, ClamAV runs nightly, and findings are reported to Wazuh.

**Open points:**
- Traefik can lock out a single device, but it doesn't yet decide which device may use which service, see [Project 08](../projects/08-client-ca.md#open-points).
- The server certificate is still the wildcard certificate. Dedicated certificates for the public hosts are planned.

---

## NetBird on its own VM in the DMZ
*Project 10*

**Before:** NetBird first ran next to the public reverse proxy, then on `ctadm` in the admin network.

**What I got right and what I didn't:** NetBird holds keys and routes into my networks, so it must not share a host with the public reverse proxy, where everyone from outside arrives. That was right. From it, I concluded that a VPN server belongs in the admin network. It seemed safe, because NetBird is only reachable through Traefik.

But my [principle](principles.md#1-zones-based-on-privilege) was always that whatever can be reached from outside belongs in the DMZ, and NetBird's peer endpoints answer everyone, even through the proxy. Whoever breaks out of the NetBird container on `ctadm` would be right next to my management systems.

**Decision:** NetBird runs in the DMZ, but on its own VM, separate from the public reverse proxy. The principle is the same as before, I understand better now what it means technically. The peer endpoints remain public; the dashboard, the API and the login are internal only. Details are in [Project 10](../projects/10-access-by-trust.md).

**Why Immich can stay in the server network** although it is public: Traefik rejects every device without a client certificate, so a stranger never reaches Immich itself.

**Trade-off:** the VPN control plane is back in the DMZ, but it is alone on its VM, and the reverse proxy host still holds no valuable keys.

**To get past this, an attacker needs:**
- a vulnerability in the NetBird server, reachable only through the peer endpoints and CrowdSec's IP bans.
- for the dashboard: access to my internal networks first.

**What still stops them after that:**
- they are an unprivileged service user on a VM that runs nothing else, with firewalld open only to `ctdmz` and no direct internet access.
- the admin network isn't reachable from there.

## Ansible
*Project 07*

- [One playbook for new and existing hosts](decisions/ansible-host-password.md)
- [Checkmk port only for the Checkmk server](decisions/checkmk-port.md)

## Local AI
*Project 03*

These decisions have a page each:

**The model**
- [How the local model uses memory](decisions/strata-memory.md)

**Agents for long tasks**
- [Code instead of model decisions](decisions/code-instead-of-model-decisions.md)
- [The plan lives outside the context](decisions/plan-outside-context.md)
- [A plugin that makes agents wait](decisions/wait-plugin.md)

**Cloud research**
- [Cloud research first, local as the fallback](decisions/cloud-first-research.md)
- [Research in three stages: Codex, Claude, local](decisions/cloud-model-for-research.md)

**Security**
- [Security boundaries belong in the operating system](decisions/os-level-boundaries.md)

**Chat**
- [Browser chats instead of a local replacement](decisions/browser-chats-instead-of-a-local-replacement.md)

## Automatic homelab documentation
*Project 09*

- [A program names the next step](decisions/run-plan-names-the-next-step.md)
- [Fixed topics and complete file lists](decisions/fixed-topics.md)
- [Software is recognized by its traces](decisions/software-by-its-traces.md)
- [Programs write the values, the model explains them](decisions/programs-write-the-values.md)
- [A program forms the research groups](decisions/research-groups-by-code.md)
- [Documentation with Venus, questions in a run of their own](decisions/separate-questionnaire.md)
- [When the agent asks me something](decisions/when-to-ask.md)
- [Wazuh checks the hardening, not the AI](decisions/hardening-checks-by-wazuh.md)
- [A local model will write the public documentation](decisions/local-model-writes-public-docs.md)

Collected for both projects: [Mistakes made](decisions/mistakes-made.md) and [Rejected ideas](decisions/rejected-ideas.md).
