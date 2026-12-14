# Detection & Defense

Shared mitigations relevant to both DNS spoofing and SSL stripping, since both attacks depend on the same underlying ARP-poisoning MITM position.

## Against ARP poisoning (the shared prerequisite)

- **Static ARP entries** for critical hosts (gateway, servers) — prevents the ARP cache from being overwritten, though not practical at scale.
- **`arpwatch`** or similar — monitors for unexpected ARP changes and alerts on MAC/IP pairing changes.
- **Dynamic ARP Inspection (DAI)** on managed switches — validates ARP packets against a trusted binding table (e.g. built from DHCP snooping).
- **Port security** on switches — limits which MAC addresses are allowed on a given port.

## Against DNS spoofing specifically

- **DNSSEC** — cryptographically signs DNS responses, but adoption is inconsistent and it does not protect the *local* LAN hop if the resolver itself is trusted but the local forging happens before validation is checked by the client's stub resolver in some configurations; still, properly validated DNSSEC prevents accepting a forged record.
- **DNS-over-HTTPS (DoH) / DNS-over-TLS (DoT)** — encrypts the query/response between client and a trusted resolver, which prevents an on-path LAN attacker from forging a visible, parseable response to tamper with (they cannot read or rewrite it without breaking the TLS/HTTPS session).

## Against SSL stripping specifically

- **HSTS (`Strict-Transport-Security`)**, especially with HSTS **preload** — browsers refuse to downgrade to HTTP for the domain at all, even on first visit, if the domain is on the hardcoded preload list.
- **Certificate pinning** (in apps, not general browsers) — the client refuses any certificate other than a specifically expected one, closing off attacker-in-the-middle certificate substitution even if DNS/ARP is compromised.
- **User awareness** — treating the *absence* of `https://` or a padlock icon, on a site the user expects to be secure, as a signal rather than something to dismiss.

## Honest limitations of these defenses

None of the above fully close the hole on their own: static ARP doesn't scale, DNSSEC adoption and validation gaps persist, and HSTS only helps once a domain is preloaded or has been visited before. Document this explicitly when writing these notes up — the value of the notes is in understanding exactly which precondition each defense breaks, not in claiming any single control is sufficient.
