# SSL/TLS Stripping — Mechanism

SSL stripping targets the moment a user *initiates* a connection, not an already-established HTTPS session — the latter is cryptographically protected and cannot be downgraded in transit. The attack exploits the fact that most users type `example.com` (no scheme) or click an `http://` link, and the browser's *first* request is plain HTTP. Normally the server then issues an `HTTP 301/302` redirect to `https://`, and the browser upgrades.

Since the attacker already sits in the MITM position (via ARP poisoning — see `dns-spoofing/01-mechanism.md`), they can intercept that first plaintext request and the server's redirect, and instead of forwarding the HTTPS redirect to the victim, the attacker:

1. Opens the real HTTPS connection to the server themselves (attacker-to-server, encrypted and valid).
2. Rewrites every `https://` link and redirect in the server's response to `http://` before forwarding it to the victim (attacker-to-victim, left in plaintext).
3. Relays victim traffic over this plaintext channel while maintaining the legitimate encrypted channel to the real server, reading and modifying everything that passes through in both directions — classic MITM proxying, with SSL quietly removed only on the victim-facing leg.

The victim's browser never sees an `https://` padlock for that session because it was never asked to negotiate TLS in the first place; from the browser's point of view, the whole site was always plain HTTP.

## Why this mostly fails today, and why it matters anyway

HSTS (`Strict-Transport-Security` header) tells browsers "always use HTTPS for this domain, even if a response says otherwise," and modern browsers ship HSTS preload lists for major sites — so the stripped version is simply refused for those domains.

SSL stripping is effective mainly against:

- Sites without HSTS configured.
- A victim's *first-ever* visit to an HSTS site, before the policy is cached (unless the domain is on the preload list).
- Captive-portal-style or legacy internal applications.

This is precisely why Bettercap includes an `hstshijack` module aimed specifically at bypassing HSTS (see `03-bettercap-sslstrip.md`) — plain `sslstrip` alone is largely obsolete against hardened sites.
