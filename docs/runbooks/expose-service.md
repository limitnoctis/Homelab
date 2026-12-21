# Runbook: Expose a service behind the reverse proxy

Goal: a service on a container host is reachable only through the reverse proxy. Each exposure is limited to one source and one port, enforced on three layers.

## 1. Podman: bind the port to the host IP

In the compose file, publish the port on the host's own IP address rather than on all interfaces. The reverse proxy, firewalld and OPNsense only ever see this host-side port; the port inside the container stays internal.

## 2. firewalld: allow only the reverse proxy

Add a permanent rich rule that accepts the port only from the reverse proxy's IP, then reload firewalld:

```bash
sudo firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="<proxy-ip>" port port="<port>" protocol="tcp" accept'
sudo firewall-cmd --reload
```

## 3. OPNsense: allow the connection between networks

On the reverse proxy's network interface, add a pass rule from the reverse proxy to the container host on that port, above the interface's block rule. Multiple ports of one service are grouped in a single port alias.

## 4. Reverse proxy: add the virtual host

Create a new YAML file for the service in Traefik's dynamic configuration directory. It contains one router with the service's hostname and one service that targets the host IP and port.

The router only references the shared middlewares and doesn't define its own. Internal services use the middleware chain with the IP allowlist for LAN and VPN. Traefik picks up the new file without a restart.

**Public service with client certificate:** use `public-chain` instead of `internal-chain` and set the router's TLS option to `mtls-client`. Then test once from a device without a certificate, for example a phone on mobile data. The request must be rejected.

## 5. Test from the inside out

Request the service from three places, in this order:

1. on the container host itself
2. from the reverse proxy
3. in the browser

The first place that fails shows where the problem lies:

| Fails on | Cause |
|---|---|
| the container host | the service itself; check its container and logs |
| the reverse proxy | firewalld or the OPNsense rule |
| only in the browser | the virtual host file or a middleware |
