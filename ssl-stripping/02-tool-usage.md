# SSL Stripping — Tool Usage (sslstrip + Bettercap)

Same IP scheme as `01-theory-and-lab-setup.md`: attacker `192.168.1.50`, victim `192.168.1.10`, gateway `192.168.1.1`, lab web server `192.168.1.20`.

**Prerequisite for both tools below:** the attacker must already be ARP-poisoning the victim and gateway (see `dns-spoofing/02-tool-usage.md`, Part A or B) — sslstrip and Bettercap's stripping modules only rewrite traffic that is already being routed through the attacker's machine. Neither tool performs the ARP poisoning itself (Bettercap's does, via its own `arp.spoof` module running in the same session; classic sslstrip genuinely does not and must be paired with Ettercap/Bettercap running alongside it).

---

## Part A: Classic sslstrip (Moxie Marlinspike's original tool)

sslstrip only listens on a local port and rewrites whatever plaintext HTTP traffic is handed to it — it has no concept of ARP poisoning or interfaces, so you must manually redirect intercepted port-80 traffic to it using `iptables` first.

```bash
sudo sysctl -w net.ipv4.ip_forward=1
sudo iptables -t nat -A PREROUTING -p tcp --destination-port 80 -j REDIRECT --to-port 10000
sudo sslstrip -l 10000
```

| Command / flag | Meaning |
|---|---|
| `sysctl -w net.ipv4.ip_forward=1` | Enables IP forwarding on the attacker machine. Without this, the attacker's kernel drops traffic that isn't addressed to itself instead of relaying it — the single most common reason this whole setup silently fails to produce any effect on the victim. |
| `iptables -t nat -A PREROUTING -p tcp --destination-port 80 -j REDIRECT --to-port 10000` | Transparently redirects any incoming TCP port-80 packet (which, thanks to ARP poisoning, now includes the victim's traffic passing through this machine) to local port `10000` instead of letting it continue to its real destination unmodified. This is what actually feeds sslstrip the traffic it needs to rewrite. |
| `-l 10000` | Tells sslstrip which local port to listen on — must exactly match the `--to-port` value above. |

Run this alongside Ettercap or Bettercap's ARP-poisoning module (from `dns-spoofing/02-tool-usage.md`) in a separate terminal — sslstrip itself does nothing until packets are actually arriving at it.

Captured data (the full plaintext content of what the victim's browser sent and received, including any submitted form fields such as login credentials) is written by default to `sslstrip.log` in the directory sslstrip was launched from.

---

## Part B: Bettercap's `sslstrip` and `hstshijack` modules

Bettercap folds ARP poisoning, DNS spoofing, and HTTP/HTTPS stripping into one tool and one session, so there's no separate `iptables` step — its own transparent proxy modules (`http.proxy` / `https.proxy`) handle traffic redirection internally.

### B.1 — Basic stripping (non-HSTS targets)

```
set arp.spoof.targets 192.168.1.10
arp.spoof on
set net.sniff.local true
net.sniff on
set http.proxy.sslstrip true
http.proxy on
set https.proxy.sslstrip true
https.proxy on
```

| Command | Meaning |
|---|---|
| `set arp.spoof.targets 192.168.1.10` / `arp.spoof on` | Same ARP poisoning prerequisite as in `dns-spoofing/02-tool-usage.md` — gets the victim's traffic physically routed through the attacker. |
| `set net.sniff.local true` | Ensures traffic generated or terminated locally on the attacker's own interfaces is also inspected, relevant in some virtualized lab networking setups where traffic paths behave slightly differently than on physical hardware. |
| `net.sniff on` | Starts the general packet sniffer module (separate from the HTTP/HTTPS proxies below — this one is for passive capture/logging). |
| `set http.proxy.sslstrip true` | Tells Bettercap's transparent **HTTP** proxy to actively rewrite outgoing `https://` links and redirects it sees in server responses down to `http://`, per the mechanism in `01-theory-and-lab-setup.md` Section 3. |
| `http.proxy on` | Starts the transparent HTTP proxy — this is what actually performs the redirection/rewriting; it replaces the manual `iptables` + sslstrip combination from Part A entirely. |
| `set https.proxy.sslstrip true` / `https.proxy on` | The HTTPS-side counterpart, handling the attacker-to-real-server leg of the proxy (the fully valid, encrypted connection described in `01-theory-and-lab-setup.md` Section 3, step 1). |

### B.2 — Targeting HSTS-protected sites specifically

```
hstshijack on
```

What this does, concretely, beyond basic stripping: before forwarding a server's response to the victim, it strips out any `Strict-Transport-Security` header in that response (so the victim's browser never learns the HSTS policy and caches it), and in some versions additionally serves visually similar homograph/lookalike domain names as part of the rewriting to further mask the downgrade. This only works against the **first, not-yet-cached** visit case described in `01-theory-and-lab-setup.md` Section 4 — it has no effect at all against a domain the victim's browser already has HSTS cached for, and none against preloaded domains, since the browser enforces those before sending any request at all. Module behavior has changed across Bettercap versions; run `help hstshijack` inside the session and record the exact version used (`bettercap -version`) when writing up results, since this is exactly the kind of detail that should be documented honestly rather than assumed to behave identically everywhere.

### B.3 — Verifying it worked

On the victim machine, after visiting the lab site (`01-theory-and-lab-setup.md` Section 6):
- Check the browser's address bar — the connection should show `http://` with no padlock, even though the real lab server's `443` port is configured and reachable.
- Open dev tools / view source and confirm any links that should read `https://...` now read `http://...`.

On the attacker machine, Bettercap's own session log prints each rewritten request/response pair as it happens; `mitmweb`, run in parallel as described in `01-theory-and-lab-setup.md` Section 6 item 4, gives the clearest side-by-side view of exactly which header or link was altered, for screenshots in a write-up.

Re-run the same sequence against the HSTS-enabled version of the lab site (Section 6, item 3) and confirm the attack now visibly fails once the policy has been cached by the victim's browser once — this contrast is the single most useful result to document.
