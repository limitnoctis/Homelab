# Runbook: Set up a new AlmaLinux container host

> **Automated:** the playbooks `alma-prep` and `container-prep` now do these steps, see [Project 07](../../projects/07-automation-ansible.md#the-playbooks-in-order). This page describes the manual way, to understand what they do or to set up a host without Ansible.

Goal: an AlmaLinux 10 VM that receives packages and images exclusively through the egress proxy and provides rootless Podman.

## Prerequisites

- VM with a static IP in the target network
- OPNsense rule from the VM to the egress proxy
- On the proxy's allowlist: `repo.almalinux.org`, `dl.fedoraproject.org` and the container registries the services need

## 1. Route dnf through the proxy

Add a `proxy=` line with the egress proxy's address to `/etc/dnf/dnf.conf`.

## 2. Replace mirror lists with fixed sources

By default, AlmaLinux and EPEL use mirror lists that point to changing servers, which aren't on the allowlist.

In every file under `/etc/yum.repos.d/` that starts with `almalinux`:
- comment out the `mirrorlist=` line
- uncomment the `baseurl=` line below it

The debug and source repositories are disabled by default and can be left unchanged.

## 3. Add EPEL

```bash
sudo dnf install -y epel-release
```

In `/etc/yum.repos.d/epel.repo`, section `[epel]`:
- comment out the `metalink=` line
- uncomment the `baseurl=` line and replace the placeholder host with `dl.fedoraproject.org`

## 4. Install Podman

```bash
sudo dnf install -y podman podman-compose systemd-container
```

`podman-compose` comes from EPEL. `dnf` aborts the entire transaction if a single package can't be found, so EPEL must be configured first. `systemd-container` provides `machinectl`, which is required to work as a service user.

SELinux stays in enforcing mode.

Next: [Move a service to its own user](migrate-service-to-own-user.md) or [Expose a service](expose-service.md).
