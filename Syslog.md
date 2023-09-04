## Overview
This page is an overview about configuring and using syslog to log activity on a connected web server and how to configure said web server.  The machines being configured are log01-dillon, web01-dillon, and mgmt01-dillon in the diagram below.  This documentation also covers how to log authpriv messages on linux, forward authentication events from a linux system, and forward authentication events from a VYOS system.

![image](https://github.com/dillondrum70/tech-journal/assets/70776550/f01d67b2-8dee-462d-906b-66801bd3a725)

## Pages

* [[Initial Syslog Configuration]]
* [[Additional Authentication and Authpriv Events]]

## Process

### Process for Initial Syslog Configuration
Start with web01-dillon

1. Start with the web server, connect the network adapter to the DMZ and start setting hostname and sudo account.  Use `hostnamectl set-hostname web01-dillon` to set the hosname then create a new user with `adduser dillon`.  `passwd dillon` allows you to set the password and `usermod -aG wheel dillon` to add the new account to the sudo group.

2. Configure the network info using `nano /etc/sysconfig/network-scripts/ifcfg-ens192` and make sure the following data is set.
![image](https://github.com/dillondrum70/tech-journal/assets/70776550/9ece1cf9-518d-4c6f-bb0b-ac8220ec0e14)
* IPADDR - address of web01-dillon
* PREFIX - subnet mask of DMZ (29)
* GATEWAY - gateway address (address of eth1 on fw01-dillon)
* DNS1 - same as the gateway

3. Be sure to start/enable or restart NetworkManager using `systemctl <start|enable|restart> NetworkManager.service`

4. Make sure NAT rules are set on the firewall so network traffic is passed through the firewall.

5. Forward dns traffic so that domain names can be used on the web server
* `set service dns forwarding listen-address <address>` sets the address to listen to for the forwarded traffic from web01
* `set service dns forwarding allow-from <address/netmask prefix>` should use the network address of the DMZ to allow dns forwarding from the DMZ
* `set service dns forwarding system` completes the forwarding configuration

6. Go to log01-dillon. Configure hostname, add sudo user, and configure network info the same as web01-dillon.  Then restart or start/enable the NetworkManager.

7. Go to web01-dillon Run `dnf install httpd` to install the httpd service.  Then add the http and https ports to the firewall with `firewall-cmd --permanent --add-port=80/tcp` as well as 443/tcp.  Lastly, you must reload the firewall to update it with the changes using `firewall-cmd --reload`.  The web server connectivity can be checked on another device.

8. Go to log01-dillon Use `firewall-cmd --permanent --add-port=514/tcp` AND you must add 514/udp.  Use `firewall-cmd --list-all` to see all the added features.

9. Check if rsyslog is installed using `systemctl status rsyslog` and run `yum install rsyslog` if it is not.

10.  Uncomment the following lines in `/etc/rsyslog.conf` and restart rsyslog using `systemctl restart rsyslog`.
![image](https://github.com/dillondrum70/tech-journal/assets/70776550/be26de1a-cdde-46b5-8d42-70419dee5c56)

11. Check if it worked using `netstat -tupan | grep 514` which will print all lines using port 514 which will show whether or not it is functioning.
![image](https://github.com/dillondrum70/tech-journal/assets/70776550/8bf70af3-a0c6-49f5-9792-9eebaa040187)

12. Go back to web01-dillon and install rsyslog in the same manner.  Create a file at `/etc/rsyslog.d/sec350.conf` and add the line `user.notice @<log01-dillon ip address>` to give the settings for logging.  Restart rsyslog with `systemctl restart rsyslog`.

13.  On web01-dillon, run `logger -t test TESTFROMWEB01TOLOG01`  to create a test log message.  Go back to log01-dillon and you can run `tail -f /var/log/messages` to see the test message and ensure it works.

### Process for Additional Authentication and Authpriv Events

1. Start by configuring mgmt01-dillon:
* Set hostname
* Add new sudo user
* Set the IP address (ensure it is manual and activated)
* Restart the NetworkManager
* Forward DNS (see [Initial Syslog Configuration](#process-for-initial-syslog-configuration)) but use NAT source rule 20
* Set service DNS forwarding commands (see [Initial Syslog Configuration](#process-for-initial-syslog-configuration))

2. Install Chrome Remote Desktop on mgmt01-Dillon
* Log into chrome
* Create new RDP session at https://remotedesktop.google.com/access

3. From Chrome RDP, sign in and ssh into log01.

4. Comment out the following lines in `/etc/rsyslog.conf`

![image](https://github.com/dillondrum70/tech-journal/assets/70776550/29c4bb7f-abb4-47c9-afa1-a2e1871da5b6)

5. Restart rsyslog on log01

6. 

## Summary

### Summary for Initial Syslog Configuration

1. Start and configure web01-dillon with hostname and sudo user.

2. Configure network info.

3. Restart NetworkManager.service.

4. Set NAT rules described in [[VYOS]].

5. Forward dns traffic through firewall.

6. Go to log01-dillon and execute initial configuration.

7. Go to web01-dillon, install httpd, and add ports to firewall.

8. Go to log01-dillon and add rsyslog ports to the firewall.

9. Install rsyslog.

10. Uncomment specific lines in config file and restart rsyslog.

11. Check rsyslog and ports are running correctly.

12.  Go to web01-dillon, install rsyslog, and add config info.

13.  Check that logging is working correctly.

### Summary for Additional Authentication and Authpriv Events

## Commands

* `hostnamectl set-hostname <hostname> - set hostname
* `adduser <username>` - add new user
* `passwd <username>` - set user password
* `usermod -aG wheel <username>` - add user to sudo group
* `systemctl start NetworkManager.service`  - starts network once
* `systemctl enable NetworkManager.service` - enables network to start when the machine boots up
* `systemctl restart NetworkManager.service` - restart network after making changes
* `set service dns forwarding`:
** `listen-address <address (172.,16.50.2)>` - set the address to listen to for forwarding traffic from web01
** `allow-from <address/netmask prefix (172.16.50.0/29)>` - set to network address of DMZ to allow dns forwarding from DMZ
** `system` - complete forwarding configuration
* `dnf install httpd` - install httpd service
* `systemctl start httpd` - start httpd service
* `systemctl enable httpd` - enable httpd service
* `firewall-cmd - -permanent - -add-port=<#>/<tcp/udp>` - add tcp port
* `firewall-cmd - -reload` - reload firewall to update rules
* `systemctl status rsyslog` - check rsyslog status
* `netstat -tupan | grep 514` - check that port 514 appears network traffic
* `logger -t test <message>` - creates a test message
* `tail -f <filepath>` - displays the last 10 (by default) lines in the given file

### File Locations

* `/etc/rsyslog.d/sec350.conf` - Custom config file for rsyslog

## Reflection

As a feature, syslog provides a lot of monitoring ability to a network.  While it may not directly prevent any harm from coming to the network, it allows admins to see traffic, messages, and actions on a website.  This could be helpful to determine what type of attack is being executed or even to log and save metadata.  In terms of an attack, if a web server goes down, the logs can be checked to see if maybe a high influx of messages from the same IP address arrived in quick succession which could indicate a DDoS attack.
