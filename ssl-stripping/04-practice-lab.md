# SSL Stripping — Practice Lab

Unlike DNS spoofing, you cannot practice this meaningfully against random internet sites (illegal without authorization, and mostly ineffective against modern HSTS-protected domains anyway). Build a controlled lab instead.

1. **Your own local HTTP→HTTPS web app.** Stand up a simple site on a lab VM (nginx or Apache) that serves plain `http://` on port 80 and issues a `301` redirect to `https://` on port 443, with a self-signed cert. This reproduces the exact redirect behavior sslstrip targets, entirely inside your own network.
2. **DVWA / Juice Shop on HTTP,** proxied so the login flow redirects to HTTPS — lets you capture a "credential submission over stripped HTTP" end to end.
3. **HSTS testing specifically:** add the `Strict-Transport-Security` header to your lab site's config and observe how Bettercap's `hstshijack` behaves differently against it versus a non-HSTS version of the same site — this comparison is the most valuable part to document, since it demonstrates *why* the attack succeeds or fails.
4. **mitmproxy as a secondary analysis tool** (not for the attack itself, but to inspect exactly what headers/redirects are being rewritten): run `mitmproxy` or `mitmweb` in parallel on a tap/mirror of the traffic to visually confirm which responses were modified.
5. Keep the whole setup on an isolated host-only/NAT virtual network (same as the DNS spoofing lab) — victim VM, attacker Kali VM, and the lab web server VM all on one virtual switch, no bridge to your real LAN or the internet.
