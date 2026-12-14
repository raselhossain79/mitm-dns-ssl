# DNS Spoofing — Theory and Lab Setup

## IP scheme used in this file (same as the main README)

| Role | IP |
|---|---|
| Attacker (Kali) | `192.168.1.50` |
| Victim | `192.168.1.10` |
| Gateway | `192.168.1.1` |
| Spoofed domain | `example.com` |

Keep this table open while reading the rest of this file — every IP mentioned below maps back to one of these four roles, and the single most common beginner mistake in this attack is putting the wrong IP in the wrong place.

## 1. What problem this attack solves for the attacker

DNS has no built-in authentication of responses. A DNS query over UDP/53 is a request-ID-matched conversation with no signature, no certificate, nothing proving the reply actually came from the real DNS server. If the attacker can (a) see the victim's query and (b) answer it before or instead of the real server, the victim's machine has no way to tell the difference. The attack therefore has exactly two layers, and **both must be working at the same time** or it fails silently.

## 2. Layer 1 — Getting into the traffic path (ARP poisoning)

On a normal switched LAN, the victim (`192.168.1.10`) talks directly to the gateway (`192.168.1.1`), and the attacker (`192.168.1.50`) sees none of it — switches only forward frames to the port that owns the destination MAC address.

ARP poisoning breaks this by lying to both sides at once:

- The attacker sends a forged ARP reply to the **victim** saying: *"The gateway's IP `192.168.1.1` is now at my MAC address."*
- The attacker sends a forged ARP reply to the **gateway** saying: *"The victim's IP `192.168.1.10` is now at my MAC address."*

Both machines update their local ARP cache and, from this point on, send traffic for the other party to the attacker instead. The attacker's machine then forwards the traffic onward (IP forwarding must be enabled — see the troubleshooting section below) so the victim's internet access keeps working and nothing looks broken — this is what makes it a silent **Man-in-the-Middle (MITM)** position. DNS spoofing is built entirely on top of this; without it, the attacker never sees the victim's DNS queries at all.

## 3. Layer 2 — Forging the DNS answer

Once the victim's traffic physically flows through the attacker's machine, the attacker's tool (Ettercap or Bettercap — see `02-tool-usage.md`) watches for outgoing UDP/53 packets. When the victim's resolver sends `"What is the A record (IPv4 address) for example.com?"`, the real query and the real answer from the actual DNS server (e.g. the ISP's resolver, reachable via the gateway) are both still travelling through the attacker's machine. The attacker's tool intercepts this and injects its **own** forged answer, matching the same DNS transaction ID, claiming `example.com` resolves to a chosen IP — before the real answer gets back, or by dropping the real answer entirely. The victim's stub resolver accepts whichever valid-looking answer arrives, and stops waiting once it has one.

## 4. The IP you put in the spoofing rule — exactly whose IP is it, and why

This is the part that is usually unclear, so to be completely explicit:

> **The IP you write as the "answer" in a DNS spoofing rule is the attacker's own IP (`192.168.1.50` in this repo's scheme) — never the victim's IP, and not an arbitrary IP, unless you have a specific reason to point somewhere else.**

Why: the entire purpose of the attack is to make the victim's browser open a connection to a machine the attacker controls, so the attacker can either (a) capture whatever the victim sends (e.g. by cloning the login page of `example.com` and serving it from the attacker's own machine), or (b) simply observe/log the connection attempt for demonstration purposes. If you pointed the spoofed answer at some unrelated third IP, the victim's browser would just try to connect to that unrelated machine, which has nothing to do with the attacker — there would be no MITM benefit and nothing to capture. The only other realistic choice is to point a resolved name at an IP *inside your own lab* that is **not** the attacker's machine but a separate "decoy server" VM you also control, purely so you can demonstrate "redirect to any IP of my choosing" as a capability — but for the standard credential-capture style demonstration, it is the attacker's own machine.

So, concretely: `192.168.1.50` below is the attacker's Kali box, and it must be running a web server (Section 6) for the redirect to actually produce something observable.

## 5. Full lab topology

```
                 ┌───────────────────────────┐
                 │   Gateway (router)        │
                 │   192.168.1.1             │
                 └─────────────┬─────────────┘
                               │
         (real traffic, before ARP poisoning, flows straight here)
                               │
   ┌───────────────────────────┴───────────────────────────┐
   │                 Isolated lab virtual switch             │
   │              (host-only / internal network)             │
   └───────┬───────────────────────────────────┬─────────────┘
           │                                   │
 ┌─────────┴─────────┐               ┌─────────┴─────────┐
 │ Victim VM          │               │ Attacker VM (Kali) │
 │ 192.168.1.10       │◄──ARP lie────►│ 192.168.1.50       │
 │                    │   (both ways) │                    │
 │ "example.com = ?"  │──DNS query───►│ runs Ettercap /     │
 │                    │◄─forged reply─│ Bettercap +         │
 │                    │   = .50       │ a web server on .50 │
 └────────────────────┘               └────────────────────┘
```

After ARP poisoning succeeds, **all** of the victim's traffic — not just DNS — physically passes through `192.168.1.50` before continuing on to `192.168.1.1`. The DNS spoofing module only acts on the DNS packets; everything else is simply forwarded through unchanged (unless you also layer on SSL stripping, covered in the `ssl-stripping/` folder).

## 6. Setting up the thing the victim actually lands on

A spoofed DNS answer with nothing listening on the target IP just produces a "connection refused" / blank page for the victim — technically correct, but not useful for showing attack impact. Stand up a minimal web server on the attacker machine, on the same IP you put in the spoofing rule:

```bash
# Quick, zero-dependency option — serves whatever is in the current directory on port 80
sudo python3 -m http.server 80
```

or, for a more realistic demonstration (cloned login page):

```bash
# Mirror your own lab site's login page only — never a real third-party site without authorization
wget --mirror --convert-links --page-requisites --no-parent http://your-lab-site.local/login
cd your-lab-site.local
sudo python3 -m http.server 80
```

This is the piece that turns "DNS redirected the victim" into "the victim's browser rendered *something*, and if it's a credential form, submitted data goes to a machine you control."

## 7. Troubleshooting checklist

| Symptom | Likely cause |
|---|---|
| Victim loses all internet access after ARP poisoning starts | IP forwarding not enabled on the attacker machine — run `sudo sysctl -w net.ipv4.ip_forward=1`. Without this, the attacker machine silently drops forwarded traffic instead of relaying it. |
| Spoof doesn't trigger at all | Wrong interface passed to `-i` / `iface`, or the victim's resolver is using a DNS server reachable by a path that doesn't cross the attacker (e.g. victim has a static `/etc/hosts` entry, or a VPN active). |
| Spoof works for `example.com` but not `www.example.com` | Missing the wildcard line (`*.example.com`) in the rules — subdomains are matched separately. |
| Victim's browser shows a certificate warning instead of silently loading the fake page | Expected and correct behavior if the real site is HTTPS — plain DNS spoofing cannot forge a valid TLS certificate. This is exactly the gap that SSL stripping (see `ssl-stripping/`) is used to close, and even then only works against non-HSTS targets. |
