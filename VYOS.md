## Overview
This is an overview of how to set up a VYOS machine, a console-based network appliance.  In the diagram below, fw01-dillon is the VYOS device being configured.  In this case, I am configuring a firewall with three network adapters, one leading outside the network, another leading to the DMZ network, and a third linking to the LAN network.  Then I configured routing and NAT so that network traffic could be forwarded to and from the DMZ.

![SEC350_Architecture](https://github.com/dillondrum70/tech-journal/assets/70776550/90b6f64e-55b5-4bbe-b4f3-c627e69a14e4)

## Process

1. First things first we need to have enough ethernet adapters and hook them up properly to the correct networks in such a way that we know which adapters go with which networks.  In this case, eth0 goes with the WAN, eth1 goes with DMZ, and eth2 goes with LAN.

2. Once logged in to the default account, we can use `configure` to enter the configuration mode.  Here we can set the hostname with `set system host-name fw01-dillon`.  Then we `commit` and `save` our changes.

3. Change the password using `set system login user <username> authentication plaintext-password <password>`

4. We can use `show interfaces` to see what network interfaces we have at our fingertips.  Then we need to delete any DHCP addresses for specific interfaces with `delete interfaces ethernet eth0 address dhcp`.  Commit and save to reflect these changes.

5. Use `set interfaces ethernet eth0 description SEC350-WAN` to set the interfaces description to SEC350-WAN.  We can use the same command to set the descriptions for eth1 and eth2.  Commit and save.

6. `set interfaces ethernet eth0 address <ipaddress/mask>` allows us to set the address that we'll use as the default gateway for the machines in this network and the networks subnet prefix to define the available addresses.  We repeat this for each network (WAN, DMZ, and LAN).

7. `set protocols static route 0.0.0.0/0 next-hop <WAN gateway address>` sets the default gateway for the firewall to pass traffic through this gateway.  Then we can use `set system name-server <WAN gateway address>` to set the DNS server to the firewall.  Commit and save.  We can ping to check connectivity at this stage.

8. Once a device is set up on the DMZ we can start creating NAT rules and test them with this new device.  Enter config mode on the firewall and we can start configuring the NAT rule to translate addresses between networks.

9. 
* `set nat source rule 10 description "NAT FROM DMZ to WAN"` will set rule 10 description so we know what its purpose is.
* `set nat source rule 10 outbound-interface eth0` sets the outbound interface to the WAN network so outbound traffic goes to the WAN.
* `set nat source rule 10 source address <address/netmask prefix>` configures the source address for the source of outbound traffic to the DMZ so NAT knows where the traffic is coming from.
* `set nat source rule 10 translation address masquerade` tells NAT to use masquerade as the translation address instead of an IP address thus hiding the exact IP address used within the network.  Commit and save.

10.
* `set service dns forwarding listen-address <gateway address>` - Sets listening address to gateway address for the network
* `set service dns forwarding allow-from <network address/mask>` - Sets forwarding to allow anything from the given network address (.0)
* `set service dns forwarding system` - Complete dns forwarding

## Summary

1. Plug in and set up the box as normal.  Be sure to enter configure mode and to commit and save all changes.

2. Set hostname and create a sudo user.

3. Set password

4. Ensure all network adapters are seen by the device and remove DHCP addresses.

5. Set descriptions for networks for documentation purposes.

6. Set gateway addresses for each network.

7. Set next-hop and DNS server.

8. Get a test device on a connected network.

9. Configure NAT rules then test.

10. Configure DNS forwarding.

## Commands (VYOS)

* `configure` - enter configuration mode, turns symbol after hostname from : to #
* `set system host-name <hostname>` - set hostname
* `commit` - commit changes
* `save` - save changes
* `exit` - exit config mode
* `set system login user <username> authentication plaintext-password <password>` - set user password
* `show interfaces` - displays network interfaces
* `delete interfaces <type i.e. ethernet> <network name i.e eth0> address dhcp` - delete the dhcp address for a specific network
* `set interfaces ethernet eth0 description SEC350-WAN` - set description of eth0
* `set interfaces <network type (ethernet)> <network name (eth0)> address <ipaddress/mask>` - set network interface address and subnet mask
* `set protocols static route 0.0.0.0/0 next-hop <gateway ip>` - Sets default gateway
* `set system name-server <address>` - set dns server address
* `set nat source rule 10 description “<description text>”` - set rule 10 description
* `set nat source rule 10 outbound-interface <network adapter (eth0)>` - set outbound interface to eth0
* `set nat source rule 10 source address <address/mask>` - set the source IP address for NAT source rule 10
* `set nat source rule 10 translation address masquerade` - tells NAT to mask the translated address
* `show nat source rule 10` - shows data about nat source rule 10
* `set service dns forwarding listen-address <gateway address>` - Sets listening address to gateway address for the network
* `set service dns forwarding allow-from <network address/mask>` - Sets forwarding to allow anything from the given network address (.0)
* `set service dns forwarding system` - Complete dns forwarding

## Reflection

I was not prepared for the differences that came with VYOS.  It took me a second to get used to making sure I'm in config mode before making any changes.  Using commit and save wasn't too big of a change because I'm so used to using git at this point.  The commands were slightly different than what I'm used to, but most console-based applications work similarly so I wasn't too put off by the syntax.  I thought it was interesting how readable the commands were because I could easily tell what most of the commands could do before I even looked them up.  That made working with VYOS much easier than it could have been.
