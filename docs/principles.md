# Principles

These goals and principles have applied from the start. Every [design decision](design-decisions.md) is measured against them.

When I revise a decision, it's usually not because a principle changed, but because I now understand better what it means technically. [NetBird](design-decisions.md#netbird-on-its-own-vm-in-the-dmz) is the best example.

## Goals

- **Defense in depth:** every layer is built as if the layer in front of it had already failed.
- **Learn enterprise tooling:** not just installing SIEM, IPS, monitoring, firewall segmentation and container isolation, but understanding them and operating them day to day.
- **Self-hosting over outsourcing:** data and control stay with me. No third party has access to devices, keys or content.

## Guideline: security before effort

Least privilege and zero trust are the goals. I weigh every measure against the resources and time it costs, but when in doubt, security takes priority. Where a measure exists mainly for consistency and adds little security, I state that explicitly.

## 1. Zones based on privilege

A system is placed in the zone that matches its privileges over other systems, not the value of its data.

- **ADM:** systems that hold keys to other systems: monitoring, SIEM, password vault and the central CrowdSec database.
- **SRV:** applications without privileges over other systems.
- **DMZ:** whatever can be reached from outside.

**Reached through the proxy:** a service that is only reachable from outside through the reverse proxy may stay in its own network, but only if something checks the visitor first. Immich requires a client certificate at Traefik, Vaultwarden is only reachable through the VPN and asks for its password. That leaves two things that answer a stranger without any check: Traefik itself, and behind it the endpoints that NetBird devices need to connect. Both are in the DMZ, on separate hosts.

**Connection direction:** connections from a more trusted zone into a less trusted one are less critical than the reverse. Where keys are stored matters more than the direction, though. A narrowly scoped connection from the DMZ into the admin network is preferable to keeping keys in the DMZ.

## 2. One container VM per network

Containers from different zones never share a kernel, so a container escape stays within its zone.

## 3. Explicit allow only

Every connection between networks needs its own rule naming source IP, destination IP and port. On the container hosts, firewalld enforces the same restriction a second time.

## 4. No unrestricted egress

Servers reach the internet only through a proxy with a domain allowlist, and only the domains they actually need.

## Working method

I work and learn with AI assistants: for research, to discuss technical alternatives, and to write code and configuration. I'm not a programmer, so AI writes my scripts, wrappers and configuration changes. I decide how they work: I set the requirements, ask for general rules that prevent a whole category of errors instead of a fix for every single one, verify suggestions against the official documentation, test every step individually and reject anything that conflicts with these principles.

This documentation is made the same way. I regularly let the AI record the latest state of my work in a document, and these pages are generated from that. I review them before they are published. In [Project 09](../projects/09-local-doc-agent.md), I'm building a process that takes the information directly from my servers instead.
