## Overview

This page provides an overview for installing and configuring Zeek onto an Ubuntu server.  Zeek is an open source software used to monitor network traffic more efficiently than standard logs.

![image](https://github.com/dillondrum70/tech-journal/assets/70776550/f5fa3c5e-b979-479d-ad79-5e93ae5bfdc8)

## Process

1. On the zeek server, make sure there are two network adapters then connect one to the DMZ and the other to the MGMT network.

2. Power on the server and setup the hostname, and sudo user.  For the netplan configuration, follow this format:

![image](https://github.com/dillondrum70/tech-journal/assets/70776550/eb467a82-5ed2-49cf-81e3-47aa8f4c46ca)

3. On edge01, create a new firewall rule allowing zeek to reach the internet on DMZ-to-WAN and another rule with the DMZ network as destination address, port 123, and protocol udp to allow NTP to the DMZ.

4. Install ntp with `apt install ntp` and test it with `ntpq -p` to ensure it is working.

5. Use the following block to install zeek:

```
echo 'deb http://download.opensuse.org/repositories/security:/zeek/xUbuntu_22.04/ /' | sudo tee /etc/apt/sources.list.d/security:zeek.list
curl -fsSL https://download.opensuse.org/repositories/security:zeek/xUbuntu_22.04/Release.key | gpg --dearmor | sudo tee /etc/apt/trusted.gpg.d/security_zeek.gpg > /dev/null
sudo apt update
sudo apt install zeek-6.0
```

Make sure to use LocalOnly configuration on the Postfix screen and restart services when asked.

6. Rename the original config file with `mv /opt/zeek/etc/node.cfg /opt/zeek/etc/node.orig` to save it as a backup.

7. Create a new config file at `/opt/zeek/etc/node.cfg` and place the following as the configuration:

```
#SEC350
[logger]
type=logger
host=zeek-dillon
#
[manager]
type=manager
host=zeek-dillon
#
[proxy-1]
type=proxy
host=zeek-dillon
#
[worker-1]
type=worker
host=zeek-dillon
interface=ens160
#
[worker-2]
type=worker
host=zeek-dillon
interface=ens192
```
## Commands



## Reflection

