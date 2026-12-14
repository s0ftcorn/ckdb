---
publish: true
title: DNS ohne Zensur
created: 2025-09-04T18:46:15.747+02:00
modified: 2026-12-14T20:17:03.684+01:00
---

# digitalcourage.de

https://digitalcourage.de/support/zensurfreier-dns-server

- dns3.digitalcourage.de
- IPv4: 5.9.164.112
- IPv6: 2a01:4f8:251:554::2

# dns.watch

https://dns.watch/

- resolver1.dns.watch

- IPv4: 84.200.69.80

- IPv6: 2001:1608:10:25::1c04:b12f (FQDN: resolver1v6.dns.watch)

- resolver2.dns.watch

- IPv4: 84.200.70.40

- IPv6: 2001:1608:10:25::9249:d69b (FQDN: resolver2v6.dns.watch)

# dns.digitale-gesellschaft.ch

https://www.digitale-gesellschaft.ch/dns/

- dns.digitale-gesellschaft.ch
- IPv4: 185.95.218.42, 185.95.218.43
- IPv6: 2a05:fc84::42, 2a05:fc84::43

# opennic

https://opennic.org/

# Local DNS Caches

Linux only.

## CoreDNS

Simpel, klein, schnell. Bisschen frickelig und nicht sooo gut dokumentiert.\
Da es eine einzelne binary ist, wirds extra frickelig wenn man non-default plugins möchte.

# unbound

Mächtig, gut dokumentiert. Ist mehr als klassischer DNS Resolver gedacht, dadurch etwas kompliziert, aber top geeignet fürs lokale Netz.

# Knot Resolver

TODO!
