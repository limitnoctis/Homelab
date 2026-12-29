# Project 10 – Splitting Access by Trust

**Status:** In progress. NetBird has moved to a dedicated VM in the DMZ. A separate reverse proxy for administrative access is next.
**Period:** since December 2026

## Starting point

I went through every service and asked one question: who can reach it, and does it verify who they are before granting access?

- **User-facing services on `ctsrv`:** reachable from the internet only with a client certificate, verified by Traefik (see [Project 08](08-client-ca.md)). Everything else on `ctsrv` is internal.
- **NetBird:** the peer endpoints are public by design, since clients must reach them from anywhere before they authenticate. However, the NetBird server ran on `ctadm` in the admin network, alongside Vaultwarden, the CrowdSec LAPI and Gitea, and its dashboard with the login page was also reachable from the internet.
- **Administrative web interfaces:** Wazuh, Checkmk, Grafana and Vaultwarden are accessed through the same Traefik instance on `ctdmz` that faces the internet. They are internal only, but they share the entry point with the public services.

In short, the admin network hosted a service that anyone on the internet could talk to, and the administrative interfaces had no dedicated entry point.

**Where my earlier reasoning fell short:** in [Project 02](02-migration-almalinux-podman.md), I moved NetBird into the admin network, because its keys must not sit on the same host as the public reverse proxy. That part was right. What I underestimated: NetBird is only reachable through Traefik, but it still answers strangers. Whoever breaks out of its container would land right next to my management systems. The better answer to the same principle is the DMZ, on a separate host.

## Goal

- **NetBird in the DMZ, but not next to the public reverse proxy.** That way, nothing in the admin network answers strangers from the internet, and taking over the proxy doesn't mean taking over the VPN.
- **Administrative access gets its own entry point:** a second Traefik instance inside the admin network, with certificates from my own CA. The public Traefik in the DMZ no longer routes to administrative interfaces.
- **Public endpoints only where they are genuinely needed.**

## Step 1: NetBird on a dedicated VM in the DMZ (done)

### Setup

A new VM, `netbird`, in the DMZ: AlmaLinux 10, rootless Podman and a dedicated service user. It was built entirely with Ansible: `new-alma-host` → `alma-prep` → `container-prep` → `container-setup`. The playbook for the monitoring agents came afterwards, because this VM was missing from both. The full order today is in [Project 07](07-automation-ansible.md#the-playbooks-in-order). The stack starts through `compose-up.service`, as on every other host.

### Migration instead of a fresh install

Without the data directory, all accounts, peers, policies and setup keys would have been lost, and every client would have had to log in again. I therefore migrated the existing instance:

- **Copied:** the compose file, `config.yaml`, `dashboard.env` and the named volume containing the NetBird databases.
- **Volume transfer** with `podman volume export` and `podman volume import`. Both run in the service user's namespace, so file ownership ends up in the correct subuid range on the new VM.
- **Not copied:** the entire home directory. The Podman storage under `~/.local/share/containers` belongs to the subuid range on `ctadm`, and its permissions would have been broken on the new VM.
- **Transfer path:** from `ctadm` via my desktop to the new VM, using Ansible ad-hoc commands (`fetch` and `copy`). The files arrive directly with the service user as owner and mode `0600`.
- **Rollback:** the old instance was only stopped, not removed, so I could revert if anything failed.

### Network

- The ports in the compose file are bound to the new VM's address.
- firewalld on the VM has only two rules: the dashboard port and the server port, both restricted to `ctdmz`.
- `ctdmz` and the NetBird VM are in the same network. Traefik reaches the VM without passing OPNsense, so firewalld is the filter here.

### What must be public, and what must not

NetBird's documentation distinguishes [client endpoints and admin endpoints](https://docs.netbird.io/selfhosted/maintenance/private-management-plane). I split the Traefik routers the same way:

| Router | Paths | Needed by | Middlewares |
|---|---|---|---|
| `netbird-grpc` | Signal and Management (gRPC) | peers | `public-chain-ip-only` |
| `netbird-relay` | `/relay` | peers; all my traffic uses the relay because my school blocks UDP | `public-chain-ip-only` |
| `netbird-api` | `/api`, `/oauth2`, `/ws-proxy/` | dashboard, login, browser SSH | `internal-chain` |
| `netbird-dashboard` | `/` | me | `internal-chain` |

- **New chain `public-chain-ip-only`:** CrowdSec IP bans and secure headers, without AppSec.
- **Why no AppSec on the peer routes:** AppSec inspects each request individually, which doesn't suit gRPC streams and WebSockets that stay open for hours. NetBird's own CrowdSec integration takes the same approach and protects only the dashboard, `/api` and `/oauth2`.
- **`/oauth2` is internal as well.** It is the login endpoint of the built-in identity provider. The trade-off: a new device can no longer log in via SSO from outside. It needs a setup key, or it must log in from the LAN or over NetBird.
- **`/ws-proxy/` is internal.** It is used only by the browser client behind the dashboard for SSH, RDP and VNC. NetBird clients never use it.

### Egress

At startup, the server downloads the GeoLite database from NetBird's package server or checks it for updates. If that fails, the server exits with a fatal error and restarts in a loop. On the new VM, Squid responded with `403`, because only `ctadm` had the NetBird domains on its allowlist. The fix was to assign the same allowlist to the new VM and add an OPNsense rule from the VM to Squid.

**Rejected:** disabling geolocation. It would have removed the download, but also the country-based posture checks.

### Result

Server, relay and STUN run on the new VM, and the peers connect through the relay. Tested from outside over a phone hotspot: it works.

### To get past this, an attacker needs

- **from the internet:** a vulnerability in the NetBird server, reachable only through the peer endpoints. Every request passes CrowdSec's IP bans first. The dashboard and its login are no longer reachable from the internet.
- **to reach the dashboard:** an address in my internal networks, meaning access to the LAN or a valid NetBird device. Behind that are CrowdSec with AppSec and the NetBird login.

### What still stops them after that

- After a NetBird exploit, they are an unprivileged service user on a VM that runs nothing else, with rootless containers, SELinux, and firewalld admitting only `ctdmz`.
- The NetBird VM is the VPN control plane, holding peers, setup keys and routes. It remains a valuable target, and I can't reduce that. It is, however, no longer in the admin network next to Vaultwarden, the LAPI and Gitea.
- There is no direct internet access, only Squid with the VM's own allowlist.

## Step 2: a reverse proxy for administrative access (planned)

- **A second Traefik instance in the admin network,** used only for administrative interfaces. The public Traefik in the DMZ stops routing to them.
- **Certificates from my own CA,** issued by the planned server intermediate of my [PKI](08-client-ca.md), instead of public Let's Encrypt certificates.
- **OPNsense:** its admin GUI is accessed through its address in the admin network.
- **Proxmox** gets its own address in the admin network, and its GUI moves behind the admin Traefik.

## Open points

- **Clean up `ctadm`:** remove the containers, images and volume of the old NetBird instance, disable linger, and delete the old service user with its home directory. Remove the old firewalld rules and the old Squid rule for NetBird on `ctadm`.
- **Proxmox backup** of the new VM.
