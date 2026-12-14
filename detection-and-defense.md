# Detection & Defense

Shared mitigations relevant to both DNS spoofing and SSL stripping, since both attacks depend on the same underlying ARP-poisoning MITM position described in `dns-spoofing/01-theory-and-lab-setup.md`.

## Against ARP poisoning (the shared prerequisite for both attacks)

- **Static ARP entries** for critical hosts (gateway, servers) — prevents the ARP cache from being overwritten by a forged reply, though not practical at scale across an entire network.
- **`arpwatch`** or similar — passively monitors for unexpected IP-to-MAC pairing changes and alerts when a known IP (e.g. the gateway, `192.168.1.1` in this repo's lab scheme) suddenly appears to move to a different MAC address.
- **Dynamic ARP Inspection (DAI)** on managed switches — validates incoming ARP packets against a trusted binding table, typically built automatically from DHCP snooping records, and drops anything that doesn't match.
- **Port security** on switches — limits how many/which MAC addresses are allowed to appear on a given physical port, making it harder for one compromised machine to impersonate many hosts.

## Against DNS spoofing specifically

- **DNSSEC** — cryptographically signs DNS zone data so a resolver can validate that a response actually came from the authoritative source and wasn't forged in transit. Adoption is inconsistent across domains and resolvers, but where fully validated end-to-end, it prevents a forged `A`/`AAAA` record (like the one injected in `dns-spoofing/02-tool-usage.md`) from being accepted.
- **DNS-over-HTTPS (DoH) / DNS-over-TLS (DoT)** — encrypts the query and response between the client and a trusted resolver. An on-path LAN attacker (even one who has already won the ARP-poisoning step) cannot read or rewrite an encrypted DNS exchange without breaking the TLS/HTTPS session itself, which the client would detect.

## Against SSL stripping specifically

- **HSTS (`Strict-Transport-Security`)**, especially with **HSTS preload** — as covered in detail in `ssl-stripping/01-theory-and-lab-setup.md` Section 4, this is the single most effective practical defense, since it removes the vulnerable "first plaintext request" window entirely for preloaded domains.
- **Certificate pinning** (mobile apps, not general-purpose browsers) — the client hard-codes which certificate(s) it will accept for a given service, so even a certificate obtained from a legitimate-but-different CA is rejected, closing off a different class of MITM attack beyond plain stripping.
- **User awareness** — treating the absence of `https://`/a padlock on a site expected to be secure as a signal worth stopping on, rather than something to dismiss.

## Honest limitations of these defenses

None of the above fully closes the hole on its own: static ARP entries don't scale across a real organization, DNSSEC validation gaps and partial adoption persist industry-wide, and HSTS only protects a domain once it has been preloaded or previously visited by that specific browser. Document this explicitly in any write-up — the value of understanding this attack chain is in knowing exactly which precondition each defense breaks, not in claiming any single control is sufficient on its own.
