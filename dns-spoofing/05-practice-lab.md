# DNS Spoofing — Practice Lab

Kali as the attacker, a second VM (Metasploitable2, a plain Ubuntu/Windows VM, or even a phone on the same virtual network) as the victim, both on the same virtual switch/NAT network in VirtualBox or VMware.

No external targets or internet-facing domains should ever be spoofed — only domains you control or a private test DNS record you add yourself (e.g. an entry in the victim VM's own `/etc/hosts` style test domain, or a domain you own on a lab-internal authoritative DNS server).

## Suggested topology

- **Attacker:** Kali VM, host-only/internal network adapter.
- **Victim:** second VM on the same internal network.
- **Gateway:** the virtual network's own gateway/router (VirtualBox/VMware internal DHCP, or a dedicated router VM if you want a more realistic setup).

Keep this network isolated from your real LAN and the internet — no bridged adapter.
