## Overview
This lab was, as the name suggests, about setting up the firewall and the windows machine.  We used PfSense to configure the router and set up the host name, domain name, and the DNS server address.  The rest of the firewall configuration was done through vSphere and the firewall's console.  The Windows machine was set up through the control panel.

![Network (2)](https://user-images.githubusercontent.com/70776550/188700355-31fdaaf1-8424-4c36-aedf-d9ff071cb009.png)

## Process
1. Add network adapter to fw01 and set it to LAN so there are two ports (one to WAN, one to LAN)

2. Power on fw01 until this menu is displayed:
![image](https://user-images.githubusercontent.com/70776550/187573228-41bf4a81-60d0-4100-a884-92b2886924c1.png)

3. Assign interfaces:
   * WAN as em0 
   * LAN as em1 

4. Set interface IP addresses:
   * WAN with the gateway as `10.0.17.2/24` and address `10.0.17.110/24`
   * LAN with no gateway and the address `10.0.5.2/24`
   * Ignore or enter no to all other options (aside from subnet mask)

5. Set hostname of computer to wks01-dillon:
   * File Explorer > This PC > Properties > Change Settings > Change (next to "To rename...")
   * Enter new name

6. Add local admin account:
   * Run `lusermgr.msc`
   * Adding a new user
   * Add them to the <Location Name/Host Name>\Administrators group under "Enter the object names..."
   * dillon.drummond-loc

7. Navigate to Control Panel > Network and Internet > Network and Sharing Center > Change Adapter Settings, open properties on specific adapter, select IPv4 and configure:
   * IP Address: `10.0.5.110`
   * Subnet Mask: `255.255.255.0`
   * Default Gateway: `10.0.5.2`
   * Preferred DNS Server: `10.0.5.2`

8. Enter fw01 LAN address (10.0.5.2) into browser search bar and log into PfSense

9. Use System Wizard to update:
   * General
      * Hostname: `fw1-dillon`
      * Domain: `dillon.local`
      * Primary DNS: `8.8.8.8`
   * Configure WAN
      * RFC1918: Uncheck "Block private networks from entering via WAN" so traffic can come across the WAN
   * Set Password

10. In the firewall console, select Shell with 8 and `ping -c 1 champlain.edu` with the `-c <#>` parameter to specify number of pings.  This checks the connection.
![image](https://user-images.githubusercontent.com/70776550/187827067-a09a3dbf-bf26-47c0-8fa4-42035cf1339e.png)


11. In the Windows machine, open Powershell and enter:
   * `whoami` - check current user profile name
   * `hostname` - check the hostname
   * `ping -n 1 google.com` - use `-n <#>` parameter to specify number of pings, checks connection from machine
   * `ipconfig /all` - make sure addresses match expected values
![image](https://user-images.githubusercontent.com/70776550/187827135-0b18b5ff-f5bb-40ca-8155-4e30788821d0.png)

12. (Not required for setup) Run `tracert /h 1 champlain.edu` with the `/h <#>` parameter to specify maximum hops.
![image](https://user-images.githubusercontent.com/70776550/187827171-1625c4c7-a459-4085-b881-20082327188c.png)

## Summary

1. Add network adapters and hook up the machines

2. Configure addresses and ports on the firewall for LAN and WAN

3. Set the hostname of the device

4. Setup an admin account

5. Configure device addresses for IPv4, Default Gateway, and DNS

6. Configure firewall settings on PfSense

7. Test connection, check addresses, and ensure the hostnames match expected values

## Commands
* `whoami` - print current user profile name
* `hostname` - print the hostname
* `ping <address>` - checks connection from machine by sending a certain number of ICMP packets (4 on Windows) and seeing how many are recieved in response to draw conclusions on the connection
   * `-n <#>` - use `-n <#>` parameter to specify number of pings, in the firewall console, the parameter is actually `-c <#>`
* `ipconfig /all` - shows IPv4 address, Default Gateway, Subnet Mask, and DNS Address among other information
* `tracert <address>` - Sends multiple packets to get back the address and other information of machines on the path to the target address
   * `/h <#>` - allows you to specify maximum hops of the trace route.  Syntax: `tracert /h <#> <address>`

## Research
* **PfSense** - A software distribution meant for computers and firewalls
* **vSphere** - VMware software, a virtualization platform using cloud computing
* **RFC1918** - An IP address assigned by an organization to an internal device.  In this case, Champlain is the organization which is why we had to allow traffic through RFC1918 since other addresses on the network will probably have RFC1918 addresses.
* **lusrmgr.msc** - Local User and Group Management, allows you to change properties of different users, add them to groups, and tweak the properties of those groups to apply them to all the included users.


## Reflection
This week was interesting.  We reviewed a lot of the basic concepts and a lot of the work was sort of obvious when you took a second to think about it.  For example, here's my LAN address on this port and my WAN address on this port.  What should I connect the machine to?  After I stepped back and looked at the steps, I thought to myself "I should have thought to do that already."  The review was very helpful in that way.  I did make a mistake at one point when I got confused and put the gateway address in the LAN port as its own address.  I caught it pretty quickly when I realized it did not show my .110 address.  I'm excited to learn about how you run a server and exploring what sort of things you can do with them since I've never worked on servers before.