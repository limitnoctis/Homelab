# Project 04 – Per-Host Egress Allowlists

**Status:** Done
**Period:** November 2026

## Starting point

Since [Project 02](02-migration-almalinux-podman.md), no server has reached the internet directly. All outbound traffic goes through Squid with a domain allowlist.

That allowlist was shared. Every server could reach every domain that any server needed: the reverse proxy could download Gitea releases, and the photo server could reach the Wazuh package repository. Egress was controlled, but not per host. Why I use a proxy at all, and what an attacker could still do, is in [Egress through Squid instead of an update rule](../docs/design-decisions.md#egress-through-squid-instead-of-an-update-rule).

## Goal

Least privilege for outbound traffic: each server can reach only the domains it actually needs for its own role.

## Approach

**Allowlist split by purpose.** The single list was replaced by several small lists, one per purpose, for example:

- package repositories per operating system
- container registries
- certificate issuance
- CrowdSec hub and API
- Wazuh feed and packages
- individual applications such as NetBird or Gitea

**Lists assigned per host.** Each server is identified by its IP address and receives only the lists it needs. A new dependency on one host no longer opens that domain for every other host.

**Unused lists are kept.** A list that no host currently uses stays in place without being assigned. It costs nothing and is ready when a matching host is added.

## Decisions

**Squid stays in its unprivileged LXC.** Moving it to an AlmaLinux VM like the container hosts would have required a full rebuild for a service that runs no containers of its own. I hardened it in place instead.

**No TLS inspection.** Squid decides based on the hostname in the CONNECT request. I decided against additionally inspecting the TLS handshake (SNI).

**Monitored like every other host.** Squid runs both a Checkmk and a Wazuh agent.

## Result

| | Before | After |
|---|---|---|
| Allowlist | one list for all servers | one list per purpose |
| Scope | every server reaches every allowed domain | every server reaches only its own domains |
| New dependency | opens the domain for all servers | opens the domain for one server |
