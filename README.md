# MITM Attack Series: DNS Spoofing & SSL Stripping

A study/reference library covering two chained local-network MITM attacks: **DNS spoofing** (controls where a victim connects) and **SSL/TLS stripping** (controls whether that connection stays encrypted). Each topic is broken into mechanism, tool walkthroughs (GUI + CLI), and a controlled practice lab.

## Structure

```
.
├── dns-spoofing/
│   ├── 01-mechanism.md              # ARP poisoning + DNS response forging theory
│   ├── 02-ettercap-gui.md           # Ettercap GUI walkthrough
│   ├── 03-ettercap-cli.md           # Ettercap CLI, full flag breakdown
│   ├── 04-bettercap.md              # Bettercap interactive + caplet usage
│   └── 05-practice-lab.md           # Lab topology and setup
│
├── ssl-stripping/
│   ├── 01-mechanism.md              # HTTP→HTTPS redirect interception theory
│   ├── 02-sslstrip-classic.md       # Classic sslstrip + iptables setup
│   ├── 03-bettercap-sslstrip.md     # Bettercap sslstrip & hstshijack modules
│   └── 04-practice-lab.md           # Lab setup, incl. HSTS on/off comparison
│
└── detection-and-defense.md         # ARP inspection, DNSSEC limits, HSTS, DoH/DoT, cert pinning
```

## Scope and honest limitations

Both attacks require the attacker to already hold a Man-in-the-Middle position on the local network (via ARP poisoning) — neither works remotely or across the internet. DNS spoofing alone does not compromise HTTPS sites; the browser will reject the attacker's certificate. SSL stripping is largely neutralized against domains with HSTS preloading, which covers most major sites today. These notes document the attacks as they apply to non-HSTS sites, first-time visits before HSTS is cached, and legacy/internal applications — not as a general-purpose bypass of modern browser security.

## Lab environment (shared across both topics)

All walkthroughs assume an isolated virtual lab: a Kali attacker VM, a victim VM, and (for SSL stripping) a lab web server VM, all on one host-only/NAT virtual network with no bridge to a real LAN or the internet. No domain or host outside this lab should ever be targeted.
