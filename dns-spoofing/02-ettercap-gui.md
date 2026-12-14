# DNS Spoofing — Ettercap GUI Method

Ettercap's GUI (`ettercap -G`) is the easiest way to visualize the ARP table and host list while learning, though it is rarely used in real engagements beyond demonstration.

## Steps

1. Launch with root privileges: `sudo ettercap -G`
2. Go to **Sniff → Unified sniffing**, select the interface facing the LAN (e.g. `eth0`), confirm.
3. Go to **Hosts → Scan for hosts**. Ettercap ARP-scans the subnet and builds a host list.
4. Open **Hosts → Host list**. Select the victim IP, click **Add to Target 1**. Select the gateway IP, click **Add to Target 2**. (This defines the two ends of the MITM — victim and gateway.)
5. Go to **Mitm → ARP poisoning**. Check **Sniff remote connections**, confirm. Ettercap now starts sending forged ARP replies to both targets.
6. Go to **Plugins → Manage plugins**, double-click **dns_spoof** to activate it. This plugin reads Ettercap's DNS spoofing rules file and answers matching queries.
7. Before activating the plugin, edit its rules file (as root, before launching, or reload after editing):

   `/etc/ettercap/etter.dns`

   Add entries such as:

   ```
   example.com      A   192.168.1.50
   *.example.com    A   192.168.1.50
   ```

   The wildcard line is important — without it, subdomains like `www.example.com` will resolve normally and bypass the spoof.
8. Start sniffing via **Start → Start sniffing**. Watch the bottom log pane for `dns_spoof: sent spoofed reply` messages confirming hits.
