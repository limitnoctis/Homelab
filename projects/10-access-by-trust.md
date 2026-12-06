# Project 10 – Splitting Access by Trust

**Status:** In progress. NetBird has moved to its own VM in the DMZ. A separate reverse proxy for admin access is next.
**Period:** since December 2026

## Starting point

I went through every service and asked one question: who can reach it, and does it check who they are before they get in?

- **User-facing services on `ctsrv`:** reachable from the internet only with a client certificate, checked by Traefik (see [Project 08](08-client-ca.md)). Everything else on `ctsrv` is internal.
- **NetBird:** the peer endpoints are public by design. Clients have to reach them from anywhere before they are logged in. But the NetBird server ran on `ctadm`, in the admin network, next to Vaultwarden, the CrowdSec LAPI and Gitea. And the dashboard with its login page was reachable from the internet too.
- **Admin web interfaces:** Proxmox, Wazuh and Checkmk are reached through the same Traefik on `ctdmz` that faces the internet. They are internal only, but they share the entry point with the public services.

So the admin network held a service that anyone on the internet can talk to, and the admin interfaces had no entry of their own.

## Goal

- **Everything that answers without authentication lives in the DMZ.** Nothing in the admin network can be reached from the internet.
- **Admin access gets its own way in:** a second Traefik inside the admin network, with certificates from my own CA. The public Traefik in the DMZ doesn't route to admin interfaces anymore.
- **Public endpoints only where they are really needed.**

## Step 1: NetBird on its own VM in the DMZ (done)

### Setup

A new VM `netbird` in the DMZ: AlmaLinux 10, rootless Podman, its own service user `netbird`. It was built only with Ansible: `new-alma-host` → `alma-prep` → `container-prep` (new) → `container-setup`. The stack starts through `compose-up.service` like everywhere else.

### Migration, not a new install

Without the data folder, all accounts, peers, policies and setup keys would be gone, and every client would have to log in again. So I moved the existing instance:

- copied: the compose file, `config.yaml`, `dashboard.env` and the named volume with the NetBird databases.
- the volume with `podman volume export` and `podman volume import`. Both run in the service user's namespace, so the file owners land in the right subuid range on the new VM.
- **not** the whole home folder. The Podman storage under `~/.local/share/containers` belongs to the subuid range of `ctadm`. Its permissions would be broken on the new VM.
- the files went from `ctadm` to my desktop to the new VM with Ansible ad-hoc commands (`fetch` and `copy`). They land directly with owner `netbird` and mode `0600`.
- the old instance was only stopped, not removed, so I could go back if something failed.

### Network

- The ports in the compose file are bound to the new VM's address.
- firewalld on the VM has only two rules: the dashboard port and the server port, both only from `ctdmz`.
- `ctdmz` and the NetBird VM are in the same network. Traefik reaches the VM without going through OPNsense, so firewalld is the filter here.

### What has to be public, and what doesn't

NetBird's own docs split the endpoints into [client endpoints and admin endpoints](https://docs.netbird.io/selfhosted/maintenance/private-management-plane). I split the Traefik routers the same way:

| Router | Paths | Who needs it | Middlewares |
|---|---|---|---|
| `netbird-grpc` | Signal and Management (gRPC) | peers | `public-chain-ip-only` |
| `netbird-relay` | `/relay` | peers. All my traffic goes through the relay, because my school blocks UDP | `public-chain-ip-only` |
| `netbird-api` | `/api`, `/oauth2`, `/ws-proxy/` | dashboard, login, browser SSH | `internal-chain` |
| `netbird-dashboard` | `/` | me | `internal-chain` |

- **New chain `public-chain-ip-only`:** CrowdSec IP bans and secure headers, without AppSec.
- **Why no AppSec on the peer routes:** AppSec checks every request on its own. That doesn't fit gRPC streams and WebSockets that stay open for hours. NetBird's own CrowdSec setup does the same: it only protects the dashboard, `/api` and `/oauth2`.
- **`/oauth2` is internal too.** It's the login of the built-in identity provider. The cost: a new device can't log in with SSO from outside anymore. It needs a setup key, or it logs in from the LAN or over NetBird.
- **`/ws-proxy/` is internal.** It's only used by the browser client behind the dashboard for SSH, RDP and VNC. NetBird clients never use it.

### Egress

At startup the server downloads the GeoLite database from NetBird's package server, or checks it for updates. If that fails, the server stops with a fatal error and restarts in a loop. On the new VM, Squid answered with `403`, because only `ctadm` had the NetBird domains on its allowlist. The fix: the same allowlist for the new VM, plus an OPNsense rule from the VM to Squid.

**Rejected:** turning off geolocation. No more downloads, but also no country-based posture checks.

### Result

Server, relay and STUN run on the new VM, and the peers connect through the relay. Tested from outside over a phone hotspot: it works.

### To get past this, an attacker needs

- **from the internet:** a bug in the NetBird server, reached through the peer endpoints only. Every request goes through CrowdSec's IP bans first. The dashboard and its login are not reachable from the internet anymore.
- **to reach the dashboard:** an address in my internal networks, so access to the LAN or a valid NetBird device. Then CrowdSec with AppSec, and the NetBird login.
- **after a NetBird exploit:** they are the user `netbird` on a VM that runs nothing else. Rootless, SELinux, firewalld only lets `ctdmz` in.

### What still stops them after that

- the NetBird VM is the VPN control plane, with peers, setup keys and routes. That is still the real prize, and I can't make it smaller. But it is not in the admin network anymore, next to Vaultwarden, the LAPI and Gitea.
- no direct internet. Only Squid, with the VM's own allowlist.

## Step 2: a reverse proxy for admin access (planned)

- **A second Traefik in the admin network,** only for admin interfaces. The public Traefik in the DMZ stops routing to them.
- **Certificates from my own CA,** from the planned server intermediate of my [PKI](08-client-ca.md), instead of public Let's Encrypt certificates.
- **OPNsense:** its admin GUI is reached through its address in the admin network.
- **Proxmox** gets its own address in the admin network, and its GUI moves behind the admin Traefik.

## Open points

- **Clean up `ctadm`:** containers, images and the volume of the old NetBird, linger off, delete the user `netbird` with its home. Remove the old firewalld rules and the old Squid rule for NetBird on `ctadm`.
- **Delete the migration archives** on the NetBird VM. They contain secrets.
- **Proxmox backup** of the new VM.
- **NetBird update.** The version is pinned, an update is still open.
