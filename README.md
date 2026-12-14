# MITM Attack Series: DNS Spoofing & SSL Stripping

A study/reference library covering two chained local-network MITM attacks: **DNS spoofing** (controls where a victim connects) and **SSL/TLS stripping** (controls whether that connection stays encrypted). Each topic covers theory, full lab topology, and deep tool walkthroughs (GUI + CLI).

## Structure

```
.
├── dns-spoofing/
│   ├── 01-theory-and-lab-setup.md   # mechanism + fixed IP scheme + topology
│   └── 02-tool-usage.md             # Ettercap (GUI + CLI) and Bettercap, in full depth
│
├── ssl-stripping/
│   ├── 01-theory-and-lab-setup.md   # mechanism + lab topology (incl. HSTS on/off)
│   └── 02-tool-usage.md             # sslstrip (classic) and Bettercap sslstrip/hstshijack
│
└── detection-and-defense.md         # ARP inspection, DNSSEC limits, HSTS, DoH/DoT, cert pinning
```

## Fixed IP addressing scheme used throughout this repo

Every command example in every file below uses the exact same four roles, so a command can be copy-pasted between files without re-reading what each IP means. **This is the single most important table in the repo — read it before anything else.**

| Role | IP used in examples | What it is |
|---|---|---|
| **Attacker (you, Kali)** | `192.168.1.50` | Your own machine. Runs Ettercap/Bettercap, and — for DNS spoofing — also runs the fake web server the victim actually ends up talking to. |
| **Victim** | `192.168.1.10` | The machine whose traffic you are intercepting. |
| **Gateway / router** | `192.168.1.1` | The real default gateway for the LAN. Also one of the two ARP-poisoning targets. |
| **Spoofed domain** | `example.com` | The hostname you are pretending to control the DNS answer for. Replace with whatever domain you set up for your own lab server. |

Whenever you see the IP `192.168.1.50` appear as a *destination* inside a spoofing rule (e.g. in `etter.dns` or `dns.spoof.address`), that is **not** the victim's IP and **not** a random address — it is always the attacker's own IP, because the whole point of DNS spoofing is to redirect the victim's traffic to a machine the attacker controls. This is explained in detail in `dns-spoofing/01-theory-and-lab-setup.md`.

## Scope and honest limitations

Both attacks require the attacker to already hold a Man-in-the-Middle position on the local network (via ARP poisoning) — neither works remotely or across the internet. DNS spoofing alone does not compromise HTTPS sites; the browser will reject the attacker's certificate. SSL stripping is largely neutralized against domains with HSTS preloading, which covers most major sites today. These notes document the attacks as they apply to non-HSTS sites, first-time visits before HSTS is cached, and legacy/internal applications — not as a general-purpose bypass of modern browser security.

## Lab environment (shared across both topics)

All walkthroughs assume an isolated virtual lab: a Kali attacker VM (`192.168.1.50`), a victim VM (`192.168.1.10`), and (for SSL stripping) a lab web server VM, all on one host-only/NAT virtual network with no bridge to a real LAN or the internet. No domain or host outside this lab should ever be targeted.
