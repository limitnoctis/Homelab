# Project 08 – Private Client CA

**Status:** In progress. The CA is operational and Immich uses it. Deciding which device may use which service is next.
**Period:** since December 2026

## Starting point

Until now, almost every service was reachable only internally or through the VPN. That is secure, but some services are meant for people who shouldn't need a VPN app. In the [Traefik decision](../docs/design-decisions.md#traefik-instead-of-npmplus) I also stated that I want to publish services with strong authentication rather than hide everything. That requires client certificates, and client certificates require my own CA.

## Goal

- User-facing applications such as Immich or Paperless can be public, but only for devices with a certificate I issued.
- Administrative interfaces such as the NetBird dashboard or Vaultwarden also require a certificate, but remain reachable only through the VPN.
- The root key never resides on an online computer.

## Setup

**Two tiers, one issuing CA per device.** An offline root CA signs the issuing CAs, and each device gets an issuing CA of its own, which signs its certificate. More on why [below](#why-one-ca-per-device).

**The root key is stored on a USB stick.** I repurposed my old Ventoy stick; it now serves only as the CA stick and is encrypted with LUKS.

**The issuing CAs are on my PC,** each key encrypted with a passphrase. I first had the CA on my laptop, moved it (without the root key) and deleted the laptop copy, so the keys exist in only one place.

**Device certificates** are created with `openssl`: X.509 with elliptic-curve keys. The device keys have no passphrase.

**Traefik verifies the certificate.** A router with the TLS option `mtls-client` completes the TLS handshake only if the client presents a certificate from one of the issuing CAs listed there. The root itself isn't listed. See [Immich public with client certificates](../docs/design-decisions.md#immich-public-with-client-certificates).

## Why one CA per device

If a phone is lost, I have to lock out this one device. Traefik trusts exactly the CAs listed in its TLS options. With one CA for all devices, I could only remove all of them at once. With one CA per device, I delete that CA from the list, and only the lost device is out.

**Why the root must not be on the list:** a device can send its issuing CA along with its certificate. If Traefik trusted the root, the certificate of a removed CA would still be accepted through it.

**Trade-off:** a whole CA for a single certificate is more than the job needs, and it doesn't scale to many devices. It's a simple solution that works today, until Traefik checks the certificates themselves, see [Open points](#open-points).

## To get past this, an attacker needs

- **to issue their own certificate:** the key of an issuing CA and its passphrase, which means compromising my PC first.
- **to create a new issuing CA:** physical access to the USB stick, its LUKS passphrase and the passphrase of the root key.
- **to use an existing certificate:** the key from an enrolled device. The keys have no passphrase, so anyone who can copy the file can use it.
- **or to bypass the check:** a bug in Traefik's TLS handling.

## What still stops them after that

- The certificate only grants access to the application's own login. For Immich, the user's password is still required.
- Behind that are the same layers as for every service: rootless containers, one user per service, SELinux, firewalld, egress only through Squid, and logs shipped to Wazuh outside the host.

## Open points

- **Zero trust per device.** At the moment, a valid certificate only says "this is one of my devices". I want to check who it belongs to, for example by the name in the certificate (CN), and decide from that which service it may use.
- **Revoking single certificates.** Once the certificates themselves are checked, I also want to check whether one has been revoked. Then a single issuing CA for all devices is enough. I still have to find out how to do both with Traefik.
- **More services.** Other user-facing applications such as Paperless will follow. The NetBird dashboard and Vaultwarden will receive certificates but remain internal.
