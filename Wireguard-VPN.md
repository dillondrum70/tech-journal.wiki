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

* PrivateKey - the private key of the server
* Address - address of the server on wg0
* ListenPort - port to listen for traffic, often above 50,000
* PostUp - after initialization, sets iptables
* PostDown - after termination, deletes iptables
* PublicKey - public key of the client
* AllowedIPs - IP of the client
* PersistentKeepalive - Wireguard is normally lightweight and doesn't have much traffic but this can cause firewalls to terminate the handshake.  The keepalives prevent this from happening by sending out a packet to keep the handshake alive.

If it failed, the log will be continually retrying the handshake.

10. Set the firewall rule on edge01 for WAN-to-DMZ to allow for UDP traffic from WAN to the DMZ on the jump box's port 51820:

![image](https://github.com/dillondrum70/tech-journal/assets/70776550/0b27b33b-ab28-4cc7-b3c9-754b41fb5e72)

11. Set destination rule on NAT to forward port 51820 on the jump box:

![image](https://github.com/dillondrum70/tech-journal/assets/70776550/f4235520-91d7-40fc-b75e-1ba60ea1b300)

12. Back on traveler, instead of going through the firewall, now we ssh through the vpn to the jump box with `ssh -N -L 13389:<mgmt02 address>:3389 10.100.0.1 -l dillon-jump -i dillon-jump -v`

13. RDP with `1277.0.0.1:13389` to finish the process and rdp into mgmt02.

## Commands

* `umask <###>` - Sets the permissions of a newly created file
* `wg genkey` - Generates a base64 encoded key for wireguard
* `wg pubkey` - derrives a public key from a passed key
* `ip route list default` - find network interface used by wireguard server, interface name follows the word “dev” in the output
* `wg-quick down wg0` - shut down connection
* `wg-quick up wg0` - brings up connection
* `ssh -N -L 13389:<mgmt02 address>:3389 10.100.0.1 -l dillon-jump -i dillon-jump -v` - Done from traveler in the folder that stores the file dillon-jump with the ssh key.  This starts and ssh session to the jump box with the key in the file on port 13389 and sends that traffic to mgmt02 on port 3389 all through the wireguard VPN.

### File Locations

* `/etc/sysctl.conf` - Location of system config file to enable ipv4 forwarding
* `/etc/wireguard/wg0.conf` - Wireguard config location

## Reflection

This was definitely one of the tougher assignments I've had to do.  There were so many small things to keep track of that would slip through the cracks.  Then tracking down the issue later was another task.  Something that would have made the job easier would have been to set up an SSH connection into the jump box from traveler to copy the keys.  Part of the problem was that I kept typing the keys wrong because '1' and 'l' look very similar in Ubuntu's font.  The same with '0' and 'O'.  Originally I had tried to use Teleport for my VPN solution because of the many tools it offers, but after several hours of work, each step forward required a lot of research and time that I did not have so I switched to Wireguard which is the underlying service that Teleport uses anyways.