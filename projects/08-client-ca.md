# Project 08 – Private Client CA

**Status:** In progress. The CA is operational and Immich uses it. Restricting certificates per service is next.
**Period:** since December 2026

## Starting point

Until now, every service was either internal only or behind the VPN. That is secure, but some services are meant for people who shouldn't need a VPN app. In the [Traefik decision](../docs/design-decisions.md#traefik-instead-of-npmplus) I also stated that I want to publish services with strong authentication rather than hide everything. That requires client certificates, and client certificates require my own CA.

## Goal

- User-facing applications such as Immich or Paperless can be public, but only for devices with a certificate I issued.
- Administrative services such as NetBird or Vaultwarden also require a certificate, but remain reachable only through the VPN.
- The root key never resides on an online computer.

## Setup

**Two tiers.** An offline root CA signs a single issuing CA, which signs the device certificates. If the issuing key is ever lost or stolen, the root can issue a new one.

**The root key is stored on a USB stick.** I repurposed my old Ventoy stick; it now serves only as the CA stick and is encrypted with LUKS.

**The issuing CA runs on my PC.** It was originally on my laptop. I moved it (without the root key) to my PC and deleted the laptop copy, so it exists in only one place.

**Device certificates** are created with `openssl`: X.509 with elliptic-curve keys. The keys have no passphrase.

**Traefik verifies the certificate.** A router with the TLS option `mtls-client` completes the TLS handshake only if the client presents a certificate from my CA. See [Immich public with client certificates](../docs/design-decisions.md#immich-public-with-client-certificates).

## To get past this, an attacker needs

- **to issue their own certificate:** the issuing CA key, which means compromising my PC first.
- **to create a new issuing CA:** the USB stick, its LUKS passphrase and physical access.
- **to use an existing certificate:** the key from an enrolled device. The keys have no passphrase, so anyone who can copy the file can use it.
- **or to bypass the check:** a bug in Traefik's TLS handling.

## What still stops them after that

- The certificate only grants access to the application's own login. For Immich, the user's password is still required.
- Behind that are the same layers as for every service: rootless containers, one user per service, SELinux, firewalld, egress only through Squid, and logs shipped to Wazuh outside the host.

## Open points

- **Certificates per service.** Traefik currently accepts every certificate my CA has signed. Each service should accept only the certificates intended for it.
- **More services.** Other user-facing applications such as Paperless will follow. NetBird and Vaultwarden will receive certificates but remain VPN-only.
