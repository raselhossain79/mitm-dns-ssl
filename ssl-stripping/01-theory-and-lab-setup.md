# SSL/TLS Stripping — Theory and Lab Setup

## IP scheme (same as the rest of the repo)

| Role | IP |
|---|---|
| Attacker (Kali) | `192.168.1.50` |
| Victim | `192.168.1.10` |
| Gateway | `192.168.1.1` |
| Lab web server (the site being attacked) | you choose, e.g. a 3rd lab VM at `192.168.1.20` |

SSL stripping assumes the attacker is **already** in the MITM position described in `dns-spoofing/01-theory-and-lab-setup.md` (ARP poisoning victim `192.168.1.10` and gateway `192.168.1.1`). DNS spoofing is optional here — you can perform SSL stripping purely against the *real* site's real IP, as long as the victim's traffic is already routed through the attacker via ARP poisoning. The two attacks are often combined, but SSL stripping does not strictly require redirecting the domain to a fake IP; it strips encryption off the connection to whatever IP the victim actually ends up talking to.

## 1. What problem this attack solves for the attacker, and why DNS spoofing alone isn't enough

A spoofed DNS answer can send the victim's browser to the attacker's own IP, but the attacker's fake server cannot present a valid TLS certificate for `example.com` signed by a certificate authority the victim's browser trusts (the attacker doesn't hold the real private key). So if the victim typed `https://example.com` directly, or the fake server tried to serve HTTPS with a self-signed cert, the browser would show a hard certificate-error page — not a silent redirect. SSL stripping solves a *different* problem: it prevents the browser from ever reaching an `https://` URL bar state in the first place, by intercepting the moment the connection is still plain HTTP.

## 2. The exact moment this attack targets

Almost nobody types `https://example.com` by hand. The real flow is:

1. User types `example.com` (no scheme) or clicks an old `http://` link, or follows a link from a search result.
2. The browser's **first request is plain HTTP**, to port 80.
3. The real server replies with an HTTP redirect (`301 Moved Permanently` or `302 Found`) pointing to `https://example.com`.
4. The browser follows the redirect and opens a new, TLS-encrypted connection.

Once step 4 has happened and TLS is established, the connection is cryptographically protected — ARP poisoning alone cannot decrypt or modify it (that's the whole point of TLS). **SSL stripping only works on steps 1–3, before encryption exists.**

## 3. Mechanism — how the attacker intervenes in steps 1–3

Because the attacker already sits in the traffic path (ARP poisoning), the plaintext request in step 2 physically passes through the attacker's machine before reaching the real server. The attacker's tool (sslstrip or Bettercap's `sslstrip`/`hstshijack` modules — see `02-tool-usage.md`) does the following, transparently, for every request:

1. **Attacker → real server:** opens the real, properly encrypted HTTPS connection itself, exactly as a normal browser would. This leg is fully valid TLS — nothing is broken here.
2. **Real server → attacker:** receives the server's real response, including the `301`/`302` redirect to `https://...` and any in-page links that start with `https://`.
3. **Attacker rewrites the response:** every `https://` occurrence is rewritten to `http://` before being sent onward.
4. **Attacker → victim:** forwards this rewritten response over the plaintext connection the victim already opened in step 2 above. The victim's browser receives what looks like an ordinary HTTP page/redirect and never initiates a TLS handshake for this site at all.

From the victim's point of view, the entire site simply "was HTTP" — there is no broken certificate warning to notice, because the browser was never asked to attempt HTTPS in the first place. The attacker, meanwhile, sees everything in plaintext on the victim-facing leg (steps 3–4) while maintaining a completely valid, unmodified HTTPS session to the real server on the attacker-facing leg (steps 1–2) — a textbook MITM proxy, with encryption quietly present on one side and absent on the other.

## 4. Why this fails against most major sites today, and the one thing that gets around part of it

**HSTS** (the `Strict-Transport-Security` response header) is the server telling the browser: *"Remember, for the next N seconds, that this domain must only ever be reached over HTTPS — refuse any plain-HTTP version of it, even if something hands you one."* Once a browser has cached this policy for a domain, step 2 above never happens again for that browser — it upgrades to HTTPS internally before sending anything, with no network round-trip for the attacker to intercept.

Making it worse (for the attacker): browsers ship a **preload list** of major domains with HSTS baked in from the very first connection, meaning there was never even a first vulnerable HTTP request to exploit.

This leaves SSL stripping genuinely effective against:
- Sites with **no HSTS header at all** (common on internal/legacy apps, smaller sites, IoT device admin panels).
- A victim's **very first visit** to a domain that sets HSTS but is **not** on the preload list — the attacker can intercept and simply strip the `Strict-Transport-Security` header itself out of that first response before forwarding it, so the browser never learns the policy and remains vulnerable on every subsequent visit too.

Bettercap's `hstshijack` module specifically targets this second case (stripping the HSTS header before it's cached, plus some additional homograph-domain tricks) — see `02-tool-usage.md`. It does **not** defeat preloaded domains; nothing short of a browser/OS compromise does.

## 5. Full lab topology (building on the DNS spoofing lab)

```
┌────────────────────┐         ┌────────────────────┐         ┌───────────────────────┐
│ Victim VM           │         │ Attacker VM (Kali)  │         │ Lab web server VM     │
│ 192.168.1.10        │◄──ARP──►│ 192.168.1.50        │────────►│ 192.168.1.20           │
│                     │  poison │                     │  real,  │ serves plain HTTP on   │
│ requests http://...│────────►│ runs sslstrip or     │  valid  │ port 80, 301-redirects │
│                     │◄────────│ bettercap sslstrip/  │  HTTPS  │ to HTTPS on port 443   │
│ gets back rewritten │ plaintext│ hstshijack          │         │ with a self-signed or  │
│ http:// (not https)│ response │                     │         │ real lab cert          │
└────────────────────┘         └────────────────────┘         └───────────────────────┘
```

The victim and the lab web server never talk to each other directly in terms of what's cryptographically negotiated — the attacker is a full proxy in the middle, with a real TLS session on the right-hand leg and plaintext on the left-hand leg.

## 6. Setting up the vulnerable lab target

You cannot practice this meaningfully against real internet sites — almost everything of consequence is HSTS-preloaded now, so there is nothing to strip, and testing against domains you don't control without authorization is not permitted regardless. Build the vulnerable side yourself:

1. **Minimal redirect-only site** (fastest to set up) — nginx config on the lab web server VM (`192.168.1.20`):
   ```nginx
   server {
       listen 80;
       server_name lab-site.local;
       return 301 https://$host$request_uri;
   }
   server {
       listen 443 ssl;
       server_name lab-site.local;
       ssl_certificate     /etc/nginx/lab-selfsigned.crt;
       ssl_certificate_key /etc/nginx/lab-selfsigned.key;
       root /var/www/lab-site;
   }
   ```
   This reproduces exactly the HTTP→HTTPS redirect behavior described in Section 2, with nothing else in the way.

2. **DVWA or OWASP Juice Shop**, placed behind the same kind of redirect-only nginx config, if you want a login form to demonstrate "credentials submitted over the stripped plaintext connection."

3. **HSTS on/off comparison (the most instructive lab exercise here):** add `add_header Strict-Transport-Security "max-age=31536000" always;` to the `443` server block above, restart nginx, and re-run the exact same attack from `02-tool-usage.md` against this new version of the site. Document the difference: against the non-HSTS version, the victim's browser is fully stripped and stays on `http://` silently; against the HSTS version — *after* the policy has been cached once — the browser refuses the stripped version outright and forces HTTPS, visibly breaking the attack. This single comparison demonstrates the entire point of Section 4 far better than reading about it.

4. **mitmproxy as a secondary, read-only analysis tool** (not part of the attack itself) — run `mitmweb` on a span/mirror port or on the attacker machine itself in parallel, to visually confirm, packet by packet, exactly which header and which links got rewritten.

Keep the lab web server VM, the victim VM, and the attacker VM on the same isolated host-only/internal virtual network used for the DNS spoofing lab — no bridge to a real LAN or the internet.
