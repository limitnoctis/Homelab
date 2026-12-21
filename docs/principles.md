# Principles

These goals and principles have applied from the start. Every [design decision](design-decisions.md) is measured against them.

## Goals

- **Defense in depth:** every layer is built as if the layer in front of it had already failed.
- **Learn enterprise tooling:** not just installing SIEM, IPS, monitoring, firewall segmentation and container isolation, but understanding them and operating them day to day.
- **Self-hosting over outsourcing:** data and control stay with me. No third party has access to devices, keys or content.

## Guideline: security before effort

Least privilege and zero trust are the goals. I weigh every measure against the resources and time it costs, but when in doubt, security takes priority. Where a measure exists mainly for consistency and adds little security, I state that explicitly.

## 1. Zones based on privilege

A system is placed in the zone that matches its privileges over other systems, not the value of its data.

- **ADM:** systems that hold keys to other systems: monitoring, SIEM, password vault, VPN management and the central CrowdSec database.
- **SRV:** applications without privileges over other systems.
- **DMZ:** only systems that communicate with the internet directly. Publicly reachable services stay in their own network and are exposed through the reverse proxy.

**Connection direction:** connections from a more trusted zone into a less trusted one are less critical than the reverse. Where keys are stored matters more than the direction, though. A narrowly scoped connection from the DMZ into the admin network is preferable to keeping keys in the DMZ.

## 2. One container VM per network

Containers from different zones never share a kernel, so a container escape stays within its zone.

## 3. Explicit allow only

Every connection between networks needs its own rule naming source IP, destination IP and port. On the container hosts, firewalld enforces the same restriction a second time.

## 4. No unrestricted egress

Servers reach the internet only through a proxy with a domain allowlist, and only the domains they actually need.

## Working method

I use AI assistants for research and to discuss technical alternatives. Decisions, implementation and troubleshooting are my own: I verify suggestions against the official documentation, test every step individually and reject anything that conflicts with these principles.
