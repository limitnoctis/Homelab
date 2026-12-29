# Firewall Policy

This page describes how rules are structured in OPNsense and on the hosts. The connections allowed between networks are listed in [network segmentation](network-segmentation.md); the rules per interface are listed in [firewall rules](../examples/firewall-rules.md).

## Basic rules

- **Default deny.** Every interface ends with a logging block rule. Only traffic with its own rule above it is allowed.
- **One rule per purpose.** Every rule names source, destination and port. Entire networks are used as source or destination only where every host is genuinely meant, such as DNS and NTP to the firewall.
- **Rules on the ingress interface.** A rule is placed on the interface of the network the connection originates from.
- **IPv6 blocked** on every interface, since none of the networks uses it.

## Administration

- **SSH** to the servers is allowed only from admin devices in the LAN and from trusted VPN peers.
- **Firewall and hypervisor web interfaces** are accessed directly, from the same devices only.
- **All other web interfaces** are accessed through the reverse proxy.

## Outbound to the internet

- Servers have no rule to the internet. Their only way out is the egress proxy in its own network.
- The egress proxy itself may reach only web ports on public addresses, never private networks. What a server can reach externally is controlled by the proxy's domain allowlist for that specific host.
- Client devices in LAN and VPN that need to browse are grouped and may reach the internet directly. An allowlist would make normal browsing impractical for them.
- Servers in the LAN, such as the NAS, use the egress proxy for updates.

## Inbound from the internet

- One port is forwarded to the reverse proxy in the DMZ; the WireGuard port is open on the firewall itself.
- The WAN interface drops traffic from:
  - IPs with an active CrowdSec ban, on all ports
  - bogon addresses
  - hosts locked out after too many login attempts
  - hosts opening too many connections at once
- The firewall itself and the WireGuard network reject outgoing connections to banned addresses.

## On the container hosts

In addition to OPNsense, firewalld filters on every container host:

- Every published port has a rich rule that names the permitted source. For web services, that is only the reverse proxy; the [exceptions](network-segmentation.md#three-layers) are listed separately.
- Containers bind their ports to the host IP, not to all interfaces.

If one of the two firewalls fails, the other still holds. See the runbook [Expose a service](runbooks/expose-service.md).

## Changes

- **Disable first, delete later.** After a rebuild, an old rule is first disabled and only deleted once it is clear that nothing depends on it.
- **No permanent temporary rules.** Rules that are needed only occasionally, such as a former update rule for clients, stay disabled until used. Anything needed permanently gets its own narrowly scoped rule.
- **Keep the IP address when replacing a host,** where possible, so existing rules remain valid without changes.
