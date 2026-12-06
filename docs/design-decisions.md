# Design Decisions

Architecture decisions and their trade-offs, measured against the [principles](principles.md). Each entry notes the project in which the decision was made.

---

## Pi-hole replaced by Unbound blocklists and DNS over TLS
*Between Project 01 and 02*

**Before:** Clients asked Unbound on OPNsense, Unbound forwarded to a Pi-hole for ad blocking, and Pi-hole asked public resolvers over plain DNS. My internet provider could read every query, and the chain had an extra host that could fail.

**Decision:** Pi-hole removed. Unbound on OPNsense blocks ads, trackers and malicious domains itself with blocklists, validates answers with DNSSEC and forwards to Quad9 over DNS over TLS.

- **DNS over TLS** encrypts the queries on their way out, so the provider no longer sees which domains are looked up.
- **DNSSEC** doesn't hide anything, but proves that an answer really comes from the domain's owner and wasn't altered on the way.
- **Quad9** additionally refuses to resolve known malicious domains.

**Trade-off:** The queries are now visible to Quad9 instead of my provider. Quad9 states that it doesn't store client IP addresses, but some trust in the upstream resolver remains.

**To get past this, an attacker needs:**
- to read my queries: to be Quad9, or to break the TLS connection to it.
- to fake an answer for a signed domain: to break DNSSEC too. For domains without DNSSEC, whoever controls the upstream can still lie.

**What still stops them after that:**
- the blocklists still filter known bad domains, and Quad9 refuses them too.
- servers don't browse. They only reach the domains on their own Squid allowlist, so a faked address for some other domain doesn't help.

---

## Egress through Squid instead of an update rule
*Project 02*

**Before:** For updates, I briefly enabled a rule for outbound TCP 80 and 443. While it was active, a server could reach any domain. Services with a permanent need, such as CrowdSec hub updates behind a CDN with changing IPs, couldn't be handled this way.

**Decision:** Squid with a domain allowlist in its own network. All server networks may only connect there.

**Rejected:** FQDN aliases in OPNsense (filter by IP only, never worked reliably for me), ASN aliases or all CDN ranges (too broad).

**Cost:** Every new dependency needs an allowlist entry. In return, all egress is visible and justified.

**To get past this, an attacker needs:**
- a domain on the host's own allowlist that they can write to, for example a code hosting site, to send data out or get commands in.
- or control of Squid itself.
- or a way around HTTP. DNS is the open one: servers may ask Unbound on the firewall, and data hidden in DNS queries would still get out. I haven't closed that.

**What still stops them after that:**
- each host only has its own lists ([Project 04](../projects/04-squid-per-host-allowlists.md)), so one host can't use a domain that only another host needs.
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

**Decision:** AlmaLinux 10 with rootless Podman, SELinux enforcing.
- **AlmaLinux** for SELinux and for Wazuh: on Ubuntu 26.04, Wazuh's vulnerability detection produced many false positives, mostly for kernel CVEs. AlmaLinux is binary compatible with RHEL 10 and has its own vulnerability feed in Wazuh.
- **Podman** because it runs without a daemon and was designed rootless from the start, and because the Wazuh and Checkmk agents keep running on the host.
- `podman-compose` instead of Quadlet or plain `podman` commands: compose files are an open standard, so I work the same way on every host, and my existing files kept working with few changes.
- The full comparison with Ubuntu, and why my Wazuh server still runs on Ubuntu, is in [Project 02](../projects/02-migration-almalinux-podman.md#why-almalinux-and-podman).

**Rejected:**
- **Fedora CoreOS:** the Wazuh agent would have to be layered with `rpm-ostree`, every update needs a reboot, and vulnerability detection only sees an ostree system partially. Provisioning via Ignition only pays off with many identical hosts.
- **Flatcar:** no package manager; the Wazuh agent would only run as a container and wouldn't see the host's packages.
- **Debian with rootless Docker:** well supported by Wazuh, but no SELinux isolation for containers.

**Cost:** Wazuh's Docker module and Portainer no longer work. Container monitoring is handled by Checkmk's Podman monitoring. RHEL derivatives don't ship the latest Podman, so I set network isolation myself with `isolate`.

**To get past this, an attacker needs:**
- code execution in a container first. Root in there is only the unprivileged service user on the host.
- then a way out of the user namespace and past SELinux. In practice that's a kernel exploit, and only then they have root on the VM.

**What still stops them after that:**
- one VM per zone, so root on one VM is still only that zone.
- the firewall rules between the zones, and no SSH from the DMZ.
- the Wazuh agent on the host, with logs stored somewhere else. The whole path is in [Project 02](../projects/02-migration-almalinux-podman.md#what-if-someone-gets-in).

---

## One Linux user per service
*Project 02*

**Before:** After switching to Podman, all containers initially ran under my own account. A compromised container would have reached every other service's data.

**Decision:** Every service gets its own user with a home under `/home/<service>` and its own subuid range. Whoever escapes a container owns no file of any other service. My own account no longer runs containers.

**Rejected:** Homes outside `/home`. Possible, but every service would need its own SELinux rules, which apply automatically under `/home`.

**Cost:** More effort for migration and administration, secrets and images per user. Administration via `machinectl shell <service>@`.

**To get past this, an attacker needs:**
- root on the host to read another service's files. A service user owns nothing of the others, and the homes are mode 700.

**What still stops them after that:**
- the same as above: SELinux, one VM per zone, firewall, Wazuh.

---

## NetBird into the admin network
*Project 02. Replaced in [Project 10](../projects/10-access-by-trust.md): NetBird now runs on its own VM in the DMZ, see [below](#netbird-on-its-own-vm-in-the-dmz).*

**Before:** The NetBird server ran on the same VM as the reverse proxy, in the same Docker network. It manages peers, setup keys and the routes into the internal network. A compromised reverse proxy could have created its own peer with access to every network.

**Decision:** NetBird on `ctadm` under its own user. The reverse proxy only forwards traffic. The old data was deleted from the DMZ right away.

**Cost:** One DMZ → ADM rule for two ports, restricted to the reverse proxy.

**To get past this, an attacker needs:**
- an exploit in NetBird itself. NetBird is public through the proxy, so that exploit is reachable from the internet, but only through CrowdSec and AppSec.
- taking over the reverse proxy is not enough anymore. The NetBird data is not on that host now, and the proxy only reaches NetBird on its two ports.

**What still stops them after that:**
- they are the user `netbird` on `ctadm`. That user is the VPN control plane, so this is the real prize, and I can't make it smaller.
- but they still can't read Vaultwarden, the LAPI or Gitea: other users, SELinux.

---

## CrowdSec LAPI into the admin network
*Project 02*

**Before:** The LAPI, with the decision database, the allowlist and the credentials of every bouncer, ran on the reverse proxy in the DMZ. The argument for that location was connection direction: Grafana queried from the admin network into the DMZ.

**Decision:** CrowdSec split in two. The LAPI runs on `ctadm` under its own user; agent and AppSec stay in the DMZ. Firewall bouncer and agent connect into the admin network, alerts go directly to Loki.

**Trade-off:** The connection direction is reversed. According to the principles, that weighs less than keys in the DMZ. The connection is restricted to one port and the reverse proxy's IP.

**To get past this, an attacker needs:**
- to lift bans: control of the user `traefik` on `ctdmz`, because the agent runs under it and its credentials are there.
- to change the database itself or steal the bouncer keys: an exploit in the LAPI, reachable only on one port and only from the reverse proxy.

**What still stops them after that:**
- Suricata on the firewall and Wazuh keep watching on their own. Lifting bans doesn't hide the attack there.
- the firewall bouncer's keys are not in the DMZ.

**Residual risk:** The agent's machine credentials are still in the DMZ, and machine credentials can also delete decisions via the API. An attacker there could still lift bans. What's no longer in the DMZ: the database itself, the firewall's bouncer keys, allowlist management and the console enrollment.

---

## Checkmk on AlmaLinux
*Project 02*

**Before:** Checkmk ran on Ubuntu 26.04, with the same Wazuh false positives as the container hosts.

**Decision:** A dedicated AlmaLinux 10 VM in the admin network, not on `ctadm`, so monitoring stays independent of the hosts it monitors. Migrated with `omd backup` and `omd restore` on an identical version.

---

## Traefik instead of NPMplus
*After Project 02*

**Before:** NPMplus, a web interface on top of nginx. Proxy hosts and access lists were clicked together in the browser, and the admin interface with Node.js ran in the DMZ.

**Decision:** Traefik with the CrowdSec bouncer plugin and AppSec, rootless under its own user.

- **nginx vulnerabilities:** in 2026, nginx had several serious vulnerabilities, some of them allowing remote code execution. The reverse proxy is the only host that faces the internet, so it should run on a code base with a better track record.
- **Go instead of C:** Traefik is written in Go, a memory-safe language. Many bugs that C code like nginx can have, such as buffer overflows, mostly don't happen there.
- **Who maintains it:** NPMplus is a fork of Nginx Proxy Manager, run mostly by one person. I only used it because the official Nginx Proxy Manager has no CrowdSec support. Traefik is maintained by a company, Traefik Labs. The CrowdSec bouncer for Traefik is a community plugin, but it is actively maintained, supports AppSec, and CrowdSec points to it in its own docs.
- **Certificate-based zero trust access:** I plan to publish services with strong authentication instead of hiding everything behind a VPN. Traefik can require client certificates per router, which is the basis for that.
- **Configuration as files:** one YAML file per virtual host. The middlewares, such as the CrowdSec bouncer and the IP allowlist as ACL, are collected in one place, and each virtual host only references them. An access rule is changed once and applies everywhere.
- **No admin web interface** in the DMZ anymore.

**Rejected:**
- the official Nginx Proxy Manager: no CrowdSec.
- Caddy. Building it with the CrowdSec module needs `xcaddy`, which downloads Go modules from many hosts. That would have meant a broad egress rule in Squid.

**Cost:** No web interface for quick changes, every change is a file edit. The log labels in Loki were renamed to be independent of the proxy, so the dashboards had to be adjusted once.

**To get past this, an attacker needs:**
- a bug in Traefik, in the CrowdSec plugin, or in a service behind it that AppSec doesn't catch. There is no admin web interface to attack anymore.
- The plugin is community code that runs inside Traefik. It is pinned to a version, so a new release doesn't land by itself.

**What still stops them after that:**
- they are the user `traefik` on `ctdmz`. That user also runs the CrowdSec agent and Alloy, which is a known limit (see [Project 02](../projects/02-migration-almalinux-podman.md#what-if-someone-gets-in)).
- no keys of value on `ctdmz`, only specific ports on specific hosts from the DMZ, no SSH from there, no direct internet.

---

## Gitea into the admin network
*After Project 02*

**Before:** Gitea ran on `ctsrv` in the server network. At first it only stored my notes and compose files, so SRV was fine. But my plan changed: Git should become the place where changes come from. Ansible and later the container deployment push from there out to the hosts. Then Gitea has rights over other systems, and by my [zone rule](principles.md#1-zones-based-on-privilege) it belongs in ADM.

**Decision:** Gitea moved to `ctadm`, under its own rootless user `gitea` like every other service. The web interface goes through Traefik like the other internal services. Git over SSH does not go through Traefik, it goes straight to the host with its own DNS entry. The old instance on `ctsrv` and its user are deleted.

**Trade-off:** `ctadm` now runs one more app with a web interface. A bug in Gitea is now a bug in the admin network, on the same host as Vaultwarden, NetBird and the CrowdSec LAPI. I accept this because the other way round would be worse: a Git server in SRV that later pushes into ADM.

**To get past this, an attacker needs:**
- a way into LAN or VPN first. Gitea is internal only, the IP allowlist in Traefik blocks everything from the internet.
- a working exploit for Gitea, or my login.
- and then they are only the user `gitea`: rootless, under SELinux, with no access to the files of Vaultwarden, NetBird or the LAPI. For more, they need a kernel exploit for root on `ctadm`.

**What still stops them after that:**
- `ctadm` can't open SSH to other servers. The rules of the admin network only allow DNS, NTP and the egress proxy, plus Checkmk polling from the Checkmk VM.
- The `sudo` passwords for Ansible are in Ansible Vault, encrypted per host. The vault password is only typed in on my workstation, it is never stored on a server.
- No direct internet: only Squid with the allowlist of `ctadm`, so a reverse shell fails.
- The Wazuh agent on `ctadm` watches files and processes, and the logs are stored outside the host.

---

## compose-up.service instead of podman-restart.service
*Project 07*

**Before:** Every service user had `podman-restart.service` turned on. After a reboot it starts all existing containers that have `restart: always`. It doesn't look at the compose file at all.

**Decision:** `podman-restart.service` is off for all service users on `ctadm`, `ctsrv` and `ctdmz`. Each user gets its own systemd user unit `compose-up.service` that runs `podman-compose up -d`. The compose file is now the only thing that decides what runs.

**Status:** live for `gitea`. The other service users follow with the container setup playbook.

**Cost:** One more unit per user that I have to roll out. The playbook does that, so it's not much work.

---

## Push instead of pull for deployments
*Project 07*

**Before:** The plan was that every service user pulls its own compose repo from Gitea on a timer, with a read-only deploy key. Every image used a tag, and Renovate would update them.

**Decision:** No host connects to Git. All images are pinned to the version that runs now. For the moment I copy compose files out with Ansible ad-hoc commands from my workstation. Later, changes get pushed from the admin side to the hosts. The compose repos per service and the pull deploy on the hosts are deleted. Renovate waits until my docs are up to date.

**Why:** With pull, every host needs a key and a firewall rule to Gitea. A hacked host could use both to reach the admin network. With push, the hosts have nothing that points back to Git.

**To get past this, an attacker needs:**
- to change what runs on a host: my workstation, unlocked. The SSH key there has a passphrase and is only in the agent for a session, and the `sudo` passwords are in Ansible Vault.
- or a hacked host, but from there they can only change that one host. There is no deploy key and no rule to Gitea.
- or a poisoned image. A pinned tag is not pulled again by itself, so a new bad version upstream doesn't land on its own.

**What still stops them after that:**
- every service still runs rootless under its own user with SELinux.
- the egress allowlist and the logs outside the host, like everywhere else.

**Limits and open question:**
- A tag can still be moved by whoever controls the image in the registry. Pinning by digest would close that. I haven't done it.
- Push from the admin network needs new firewall rules from ADM to the hosts and a key that a server holds. That goes against my own rule of [no always-on control node](../projects/07-automation-ansible.md#setup). I have to solve that before I build it.

---

## Immich public with client certificates
*After Project 02*

**Before:** Immich was internal only. But one user needs to reach it from an iPhone, without a VPN app.

**Decision:** Immich is public, but Traefik asks for a client certificate first. The router uses `public-chain` (CrowdSec with AppSec, and secure headers) and the TLS option `mtls-client`. The certificates come from my own [client CA](../projects/08-client-ca.md). After that, the normal Immich login. I tested it from my phone on mobile data. Devices without a certificate are rejected, my admin PC too.

**Rejected:** Authelia in front of Immich. A second password on top of certificate and Immich login would be redundant.

**To get past this, an attacker needs:**
- a valid client certificate with its key. That means the key from an enrolled device, or the issuing CA key from my PC. The root key is offline.
- or a bug in Traefik's TLS handling that skips the certificate check.
- then the Immich password of that user.
- then, to go further than the photos, an exploit in Immich.

**What still stops them after that:**
- they land as the user `immich` on `ctsrv`: rootless, SELinux, no files of other services.
- SRV has no rights over other systems. From `ctsrv`, only DNS, NTP, the egress proxy and the agents are allowed.
- no direct internet, only Squid with the allowlist of `ctsrv`.
- new and changed files are scanned with YARA right away, ClamAV runs every night, findings go to Wazuh.

**Open points:**
- Right now Traefik accepts every certificate my CA has signed. I want Immich to accept only the certificates meant for it.
- The server certificate is still the wildcard certificate. Dedicated certificates for the public hosts are planned.

---

## NetBird on its own VM in the DMZ
*Project 10*

**Before:** NetBird ran on `ctadm` in the admin network. I had moved it there to get its keys out of the DMZ, away from the reverse proxy. But NetBird has endpoints that anyone on the internet can talk to without logging in. So the admin network held a service that answers without authentication.

**Decision:** Everything that answers without authentication lives in the DMZ. NetBird runs on a VM of its own there, not on the reverse proxy host. The peer endpoints stay public, the dashboard, the API and the login are internal only. Details in [Project 10](../projects/10-access-by-trust.md).

**Trade-off:** The VPN control plane is back in the DMZ. But it's alone on its VM, and the reverse proxy host still holds no keys of value. The other choice was to keep an internet-facing service next to Vaultwarden, the LAPI and Gitea.

**To get past this, an attacker needs:**
- a bug in the NetBird server, reached only through the peer endpoints and CrowdSec's IP bans.
- for the dashboard: access to my internal networks first.

**What still stops them after that:**
- they are the user `netbird` on a VM that runs nothing else, with firewalld only open to `ctdmz` and no direct internet.
- the admin network is not reachable from there.
