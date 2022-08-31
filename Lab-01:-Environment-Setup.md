## Overview
This lab was, as the name suggests, about setting up the firewall and the windows machine.  We used PfSense to configure the router and set up the host name, domain name, and the DNS server address.  The rest of the firewall configuration was done through vSphere and the firewall's console.  The Windows machine was set up through the control panel.

## Process
1. Add Network Adapter to fw01 and set it to LAN

2. Power on firewall until this menu is displayed:
![image](https://user-images.githubusercontent.com/70776550/187573228-41bf4a81-60d0-4100-a884-92b2886924c1.png)

3. Assign interfaces:
&nbsp;* WAN as em0 with the gateway 10.0.17.2/24 and address 10.0.17.110/24
