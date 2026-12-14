# DNS Spoofing — Mechanism

DNS spoofing (precisely: DNS response forging on a local network, distinct from true DNS cache poisoning against a resolver) exploits the fact that DNS over UDP has no built-in authentication of the response. The attacker does not need to break DNS cryptographically — on a local network the attacker simply needs to see the victim's DNS query and answer it faster, or more reliably, than the real DNS server.

The attack has two layers that must both work.

## Layer 2: Traffic interception via ARP poisoning

On a switched LAN, the attacker is not naturally in the path between the victim and the gateway. ARP has no authentication either, so the attacker sends forged ARP replies telling the victim "I am the gateway" and telling the gateway "I am the victim." Both sides update their ARP cache and start sending traffic through the attacker. This is a classic Man-in-the-Middle (MITM) position — DNS spoofing is built on top of it, not a replacement for it.

## Layer 7: DNS response forging

Once the victim's traffic flows through the attacker, the attacker watches for outgoing DNS queries (UDP/53). When the victim asks "what is the IP of example.com?", the attacker crafts a fake DNS response containing the attacker's own IP (or any IP they choose) and sends it back to the victim before the real DNS server's answer arrives (or instead of forwarding it at all, since the attacker controls the path). The victim's resolver accepts the first valid-looking response matching the query ID and stops listening for others.

## Result

The victim's browser connects to whatever IP the attacker specified for that hostname, while the victim believes they reached the legitimate domain. This is commonly chained into credential harvesting (fake login page), traffic capture, or further exploitation.

## Why this matters on modern networks

DNS spoofing alone no longer compromises HTTPS sites, because the victim's browser will refuse the attacker's self-signed certificate or fail HSTS checks. This is exactly why DNS spoofing is almost always paired with SSL stripping (see `ssl-stripping/`) — DNS spoofing controls *where* the victim connects, SSL stripping controls *whether that connection stays encrypted*.
