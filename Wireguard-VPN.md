## Overview

This page provides an overview for setting up wireguard on a linux server and setting up a windows peer.  Since the last entry, the network topology has changed so that web01 uses nginx, wks01 obtains addresses from the dhcp server, fw01 became edge01, the jump box was moved to the DMZ, and rw01 became traveler01.

![image](https://github.com/dillondrum70/tech-journal/assets/70776550/890ad1cb-4bed-41c5-ae32-317be81868ce)

## Process

On jump-dillon:

1. Install wireguard:
* `apt install wireguard`
* `umask 077`

2. Generate private keys for each machine and derrive their public keys
* `wg genkey > privatekey_server`
* `wg pubkey < privatekey_server > publickey_server`
Then do the same for the client (traveler).

3.Set ipv4 portforwarding by adding `net.ipv4.ip_forward=1` to the end of /etc/sysctl.conf`

4. Find the default network interface for your machine with `ip route list default`

5. Open `/etc/wireguard/wg0.conf` and create the following configuration with the server private key and the client public key:

![image](https://github.com/dillondrum70/tech-journal/assets/70776550/5f3f7c5b-764d-4e84-8927-f161d90cf208)

6. Use `wg-quick down wg0` and `wg-quick up wg0` to restart the wg0 interface and reload the wireguard config.

7. On the peer, traveler-dillon, install wireguard's windows app at https://www.wireguard.com/install/

8. Add a tunnel with the following configuration with the client's private key and the server's public key:

![image](https://github.com/dillondrum70/tech-journal/assets/70776550/6efe170d-addc-4cde-8788-6f350f218dd8)

9. When activating the tunnel, if it says Active, that doesn't necessarily mean that the process worked.  Check the logs for the following line:

![image](https://github.com/dillondrum70/tech-journal/assets/70776550/92a5a7c0-113e-43da-aca0-178385d1b1d7)

If it failed, the log will be continually retrying the handshake.

10. Set the firewall rule on edge01 for WAN-to-DMZ to allow for UDP traffic from WAN to the DMZ on the jump box's port 51820:

![image](https://github.com/dillondrum70/tech-journal/assets/70776550/0b27b33b-ab28-4cc7-b3c9-754b41fb5e72)

11. Set destination rule on NAT to forward port 51820 on the jump box:

![image](https://github.com/dillondrum70/tech-journal/assets/70776550/f4235520-91d7-40fc-b75e-1ba60ea1b300)

12. Back on traveler, instead of going through the firewall, now we ssh through the vpn to the jump box with `ssh -N -L 13389:<mgmt02 address>:3389 10.100.0.1 -l dillon-jump -i dillon-jump -v`

13. RDP with `1277.0.0.1:13389` to finish the process and rdp into mgmt02.

## Commands



### File Locations



## Reflection

