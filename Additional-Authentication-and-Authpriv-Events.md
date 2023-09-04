## Overview
This page covers how to log authpriv messages on linux, forward authentication events from a linux system, and forward authentication events from a VYOS system.  We are configuring mgmt01-dillon and dealing with every device in the diagram below in this page.

![image](https://github.com/dillondrum70/tech-journal/assets/70776550/f01d67b2-8dee-462d-906b-66801bd3a725)

## Process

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



## Commands



### File Locations

* 

## Reflection


