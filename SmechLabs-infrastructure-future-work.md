# Future work: Smech Labs network and build infrastructure

Status: **plan only** (2026-12-30). Nothing here is bought, contracted or built. It waits for project funding and a legal
entity that can sign for it.

## Decisions

- **IPv6-only.** Smech Labs infrastructure is designed for IPv6.
- **Own address space.** Become a RIPE LIR and request provider-aggregatable space, including one small IPv4 `/24` whose
  only job is NAT64.
- **Cloudflare** for DNS and, once there is an entity, its enterprise products: Cloudflare WAN (Magic WAN) and Magic
  Transit, paired, with the whole stack kept there for convenience.
- **Sites** have the Cloudflare One Appliance on a 2U rack shelf with its power brick, connected to the switches and
  servers.
- **Clouds and Hetzner:** a private network plus one gateway VM with a foot in both, connected to Cloudflare over IPsec.
- **NAT64 and DNS64 are internal services.**
- **Koji (SproutHaven):** builders are internal only, as `kojid-<number>.smechlabs.internal`.
- **Three services have a foot on each side:** SproutHaven (`sprouthaven.smechlabs.org`), Dist-Git and SLLCS. Each has a
  public side and a connection to the internal network.
- **Signing is internal only.**

## Layout

```
                 +-- SproutHaven (hub) --+
Internet -- MT --+-- Dist-Git -----------+-- Cloudflare WAN -- kojid builders (smechlabs.internal)
                 +-- SLLCS --------------+
                                                    |
                                                    +-- signing host (internal only)
                                                    +-- NAT64 / DNS64 --> IPv4 Internet (/24)
```

## Suggested rules (proposed, not yet decided)

### Public services

- Deny by default. Expose only the service port (443, plus SSH for Dist-Git pushes) and authenticate every write.
- No IP forwarding between the public and internal interfaces.
- Builders open connections to the services; the services do not open connections into builders.
- Hub: admin calls are not reachable from the Internet; PostgreSQL and `/mnt/koji` stay internal. Keep the public name
  DNS-only, so client-certificate logins still work.
- SLLCS: authenticated uploads on the public side, read-only internally; store files by SHA-512, verify on upload and
  never overwrite.

### Names and certificates

- `.internal` is reserved for private use, so public certificate authorities will not issue for it: use the FreeIPA CA
  internally and public certificates on the public names.
- With Kerberos, the hub needs a service principal for each of its two names.
- FreeIPA can serve the `smechlabs.internal` zone. Gateway resolver policies with Internal DNS are the Cloudflare
  alternative; check its pricing.

### Addresses

- Builders use addresses from our own space or a ULA range and accept nothing inbound from the Internet.
- NAT64: `64:ff9b::/96`, for example with Jool or TAYGA; DNS64 with Unbound or BIND. Keep session logs.
- The `/24` has to be announced even though the service is internal, so replies can return. Decide who announces it.
- Reverse DNS: delegate the `ip6.arpa` and `in-addr.arpa` zones from the RIPE database.

## Constraints to plan around

- IPv4 from RIPE is a waiting list for new LIRs; until then, use a provider address for NAT64.
- IPv4-only visitors: the Cloudflare proxy covers websites. SSH, mail and raw mirrors need another route (Spectrum or a
  small IPv4 front).
- Outbound mail over IPv6 only fails with many recipients; use a relay with IPv4.
- Announcements need at least a `/48` (IPv6) or a `/24` (IPv4).
- One gateway per site is a single point of failure.
- Lower the TCP MSS on the tunnels.

## Staying able to leave

Own addresses, standard protocols (IPsec, GRE, BGP, plain DNS), configuration in git, and signing keys, identity and
packages only on our own hardware.
