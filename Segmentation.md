## Overview

This page covers the process of going from the previously unsegmented network to a more secure architecture with an internal firewall like the diagram below.  This page mostly covers setting up and reorganizing devices.

![image](https://github.com/dillondrum70/tech-journal/assets/70776550/90b6f64e-55b5-4bbe-b4f3-c627e69a14e4)

## Process

1. Set up wks01-dillon with addresses, hostname, and an admin user on the LAN network then check connectivity.

* For more notes on setting up windows devices, look [here](https://github.com/dillondrum70/tech-journal/wiki/Lab-01%3A-Environment-Setup) and skip to step 5.

2. Go to fw01-dillon and configure a new nat source rule, rule 30, and enable dns forwarding to listen and allow traffic from the MGMT network.  After this step, the workstation should be able to connect to the DMZ web page.

3. Set up fw-mgmt-dillon by connecting one network adapter to the LAN and the other to MGMT.  Be sure to do initial setup for dns forwarding for the MGMT network and set the next hop as fw01-dillon.

4. Set up mgmt02-dillon, and connect it to the MGMT network.

5. On fw01-dillon, use `set protocols rip interface eth2` and `set protocols rip network <DMZ network addres/netmask>` to enable RIP for the DMZ.

6. On fw-mgmt-dillon, use `set protocols rip interface eth0` and `set protocols rip network <MGMT network addres/netmask>` to enable RIP for the MGMT network.  At this point, all of the networks should be automatically sharing their routing tables.

7. Turn off log01 as it will soon be deprecated.

8. Set up wazuh-dillon.  The only thing different about ubuntu's command line setup from something like CentOS is that it uses netplan.

9. Populate the red fields below with the machine's address, default gateway, and DNS server address in that order.  The gateway and dns address should be the same since we are forwarding the DNS.  Be sure to include a space between the start of the addresses and the last character in the line.

![image](https://github.com/dillondrum70/tech-journal/assets/70776550/b68d1fce-d775-4d50-b01b-68e6f9bd10ce)

10. `netplan apply` to apply changes.  Now the network should be working so we can use `curl <web address> | head -n 10` to print the first 10 lines of the web page from the DMZ to check connectivity.

11. Use `rm <filepath>` to remove the `sec350-client.conf` and `sec350.conf` files from `/etc/rsyslog.d` on web01 to get rid of the syslog configuration.

12. Use `delete system syslog host <log01 address> facility authpriv level info` to get rid of the syslog configuration on fw01-dillon.

## Summary

1. Setup wks01-dillon on LAN.

2. Configure nat source rule 30 on fw01-dillon.

3. Set up fw-mgmt-dillon between LAN and MGMT.

4. Set up mgmt02-dillon on MGMT.

5. Enable rip on fw01-dillon and fw-mgmt-dillon.

6. Turn of log01-dillon.

7. Set up wazuh-dillon.

8. Make sure to apply netplan changes.

9. Remove syslog configurations on web01-dillon and fw01-dillon.

## Commands

### Linux

* `rm <filepath>` - Remove file
* `<command> > <filepath>` - outputs command output to a file
* `tracepath <address>` - Same as windows trace route, returns path packets take to get to address

### Ubuntu

* `netplan apply` - Apply changes to the netplan config file

### VYOS

* `set protocols rip interface <network adapter i.e. eth2>` - sets network adapter protocols to rip
* `set protocols rip network <network address/masn>` - sets address of network to share routes to/with
* `delete system syslog host <log01 address> facility authpriv level info` - Get rid of syslog authpriv configuration
* `show configuration commands | grep -v "syslog global\|ntp\|login\|console\|config\|hw-id\|loopback\|conntrack"` displays the firewall configuration commands

### File Locations

* `/etc/netplan/00-installer-config.yaml` - Location of network config for netplan

## Reflection

Network segmentation vastly improves the security of a network.  Attackers will have a harder time moving throughout the network if they have to get past more firewalls and, possibly the most important thing, their activity is logged on those firewalls.  Every defense should be designed around the assumption that an attacker will get in.  If they can get in without ever going through a firewall, IDS, or other network device, then their activity will not be logged.  Logs allow us to catch suspicious activity before its purpose can be fully realized.  By segmenting the network, it makes it more secure.  There are more controls that can be added to further increase security as well.