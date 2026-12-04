# Project 08 – Private Client CA

**Status:** In progress. The CA works and Immich uses it. Limiting certificates per service is next.
**Period:** since December 2026

## Starting point

Up to now, every service was either internal only or behind the VPN. That's safe, but some services are for people who should not need a VPN app. And I said in the [Traefik decision](../docs/design-decisions.md#traefik-instead-of-npmplus) that I want to publish services with strong authentication instead of hiding everything. For that I need client certificates, and for client certificates I need my own CA.

## Goal

- User-facing apps like Immich or Paperless can be public, but only for devices with a certificate from me.
- Admin services like NetBird or Vaultwarden also need a certificate, but stay reachable only through the VPN.
- The root key is never on a computer that's online.

## Setup

**Two levels.** An offline root CA signs one issuing CA. The issuing CA signs the device certificates. If the issuing key is ever lost or stolen, the root can make a new one.

**The root key lives on a USB stick.** I used my old Ventoy stick for that. It is now only the CA stick, encrypted with LUKS.

**The issuing CA is on my PC.** At first the CA was on my laptop. I moved it (without the root key) to my PC and deleted the copy on the laptop, so it only exists in one place.

**Device certificates** are made with `openssl`: x509 with elliptic curve keys. The keys have no passphrase.

**Traefik checks the certificate.** A router with the TLS option `mtls-client` only finishes the TLS connection if the device shows a certificate from my CA. See [Immich public with client certificates](../docs/design-decisions.md#immich-public-with-client-certificates).

## To get past this, an attacker needs

- **To make their own certificate:** the issuing CA key from my PC. So first my PC.
- **To make a new issuing CA:** the USB stick, its LUKS passphrase and physical access.
- **To use an existing certificate:** the key from an enrolled device. The keys have no passphrase, so whoever can copy the file can use it.
- **Or to skip the check:** a bug in Traefik's TLS handling.

## What still stops them after that

- The certificate only opens the door to the app's own login. For Immich, they still need the user's password.
- Behind that, the same layers as for every service: rootless, one user per service, SELinux, firewalld, egress only through Squid, logs and Wazuh outside the host.

## Open points

- **Certificates per service.** Right now Traefik accepts every certificate my CA has signed. I want each service to accept only the certificates meant for it.
- **More services.** Other user-facing apps like Paperless should follow. NetBird and Vaultwarden get certificates but stay VPN only.
