## Overview
I set the DHCP server up on the DHCP01 Linux machine that I configured in the last lab.  This way, the IP addresses for the workstation are dynamically assigned.  I did this by remoting into the Linux machine through the AD01 server.  I elevated my permissions to execute the commands I needed to install DHCP, configure its settings, and added the service to the firewall.

![Network (4)](https://user-images.githubusercontent.com/70776550/189976896-7632bf53-bd03-4045-bf5c-aecbcd86365c.png)

## Process

1. Install PuTTY and remote into the DHCP server.  Set the host name as the same name as the DNS record and set the port to 22 for SSH.

2. Install DHCP with `sudo yum install dhcp`

3. Elevate permissions with `sudo -i`, configure DHCP settings with `nano /etc/dhcp/dhcpd.conf`, and restart the system with `systemctl start dhcpd`

![image](https://user-images.githubusercontent.com/70776550/191353052-069ddb99-1685-473e-a0e0-a63b59af043a.png)

4. Enable the service to start at boot with `systemctl enable dhcpd` so you do not have to manually start it every time you boot the server.

5. Configure the firewall to allow DHCP traffic
   * use `firewall-cmd --list-all` to check current firewall settings
   * use `firewall-cmd --add-service=dhcp --permanent` to permanently add dhcp to the firewall rules
   * use `firewall-cmd --reload` to reload the firewall so the settings will take effect
   * Check the current firewall settings again to ensure that, under services, dhcp is listed

6. In the workstation, go to adapter settings > ethernet properties > IPv4 properties and change the system to obtain IP addresses automatically and obtain DNS server address automatically.

## Summary

1. Install PuTTY and remote into the DHCP server

2. Install DHCP

3. Configure DHCP settings and restart DHCP

4. Enable service at boot

5. Add dhcp service to firewall and restart firewall

6. Set workstation to obtain all addresses automatically

## Commands

### Linux
* `sudo yum install dhcp` - Install DHCP
* `nano /etc/dhcp/dhcpd.conf` - when in root, navigate to dhcpd settings
   * `Ctrl + O` - Save
   * `Ctrl + X` - Exit
* `systemctl start dhcpd` - start dhcpd service
* `systemctl status dhcpd` - get status of dhcpd service
* `systemctl restart dhcpd` - restart dhcpd service if it is already running
* `systemctl enable dhcpd` - enable dhcpd service to run on boot
* `firewall-cmd --list-all` - list current firewall settings
* `firewall-cmd --add-service=dhcp --permanent` - permanently add dhcp to firewall rules
* `firewall-cmd --reload` - reload firewall rules if firewall is running
* `cat <file path>` - prints file contents to terminal
   * `... | grep <search text>` - prints lines with specified text
   * `sudo cat /var/log/messages | grep wks01-dillon` - searches log messages for wks01-dillon, when done on the dhcp server, it displays dhcp packet 
      information from the workstation
* `exit` - exits the current account, i.e. if the user sudos into the root, exit will de-elevate them to their last account
* `man <command name>` - displays the manual page on that command

### Windows

* `ipconfig /release` - releases IP address back to DHCP server
* `ipconfig /renew` - requests IP address from DHCP server, starts DORA process
* `ipconfig /all` - in the Ehternet adapter properties, if DHCP is used, one can find when the lease was obtained (Lease Obtained) and when it expires 
   (Lease Expires)

## Research



## Reflection

I have worked with DHCP before on the basic level, but it seems a little more involved when you actually put it into practice.  Especially since I am new to Linux, it was somewhat difficult to adjust.  Linux seems very interesting and useful though because of the amount of information it gives you.  Additionally, if there is something you do not understand, you can use the man command to find more about it.  The hardest time I had was trying to figure out how to install PuTTY on the ad01-dillon server because internet explorer is the only browser on there by default and you can't explicitly search for it.  You have to do Win + R and run `iexplore.exe` to run it, then you can pin it to the taskbar and add it to start.