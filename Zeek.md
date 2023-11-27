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

7. Create a new config file at `/opt/zeek/etc/node.cfg` and enter the following as the configuration:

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

8. Under `/opt/zeek/etc/networks.cfg` enter the following:

![image](https://github.com/dillondrum70/tech-journal/assets/70776550/6e44995c-852b-4a96-8c8c-8d5eb820ea80)

9. Add `@load policy/tuning/json-logs.zeek` to the /opt/zeek/share/zeek/site/local.zeek file to make it print in json format instead of pipe delimited.

10. Set “LogRotationInterval” in /opt/zeek/etc/zeekctl.cfg to 86400.

11. At the /root folder, open the .profile file and add `export PATH=$PATH:/opt/zeek/bin` to the end.  If done correctly, these commands should yield this result:

![image](https://github.com/dillondrum70/tech-journal/assets/70776550/6c26fcb7-51d5-45e1-bae7-67c780d0aa52)

This adds zeek to the path variable so that it can run its commands as root since many of them need a high privilege

12. As root on zeek-dillon, run `zeekctl` then `deploy` and then `status`.  You should receive the following output:

![image](https://github.com/dillondrum70/tech-journal/assets/70776550/1ca1e70d-49fb-4f0d-a975-50a5a22557f8)

13. On wks01, navigate to minecraft.net on chrome and run `nslookup reddit.com` to generate some traffic

14. Run `cat /opt/zeek/logs/current/dns.log | grep 172.16.200.11 | grep reddit` and you will get this output:

![image](https://github.com/dillondrum70/tech-journal/assets/70776550/00cde39f-bfdd-4157-95b1-e02c47233db0)

15. Run `cat /opt/zeek/logs/current/dns.log | grep minecraft` and you will get this output:

![image](https://github.com/dillondrum70/tech-journal/assets/70776550/3776c798-a6cd-4bb2-88ed-d557a35010ad)

Any RDP, SSL, and other protocols will be located in their own log files in the same location.

## Commands

* `zeekctl` - Run Zeeks command line

### File Locations

* `/opt/zeek/etc/node.cfg` - Config file for Zeek nodes (devices)
* `/opt/zeek/etc/networks.cfg` - Zeek network config file
* `/opt/zeek/share/zeek/site/local.zeek` - Zeek config file for local settings
* `/opt/zeek/etc/zeekctl.cfg` - Config file for zeekctl
* `/opt/zeek/logs/current/` - Location of log files from Zeek

## Reflection

Zeek gives a lot of power to administrators because it sorts the different protocols and allows you to tell Zeek what you want it to look for.  It has the potential to narrow gigabits of traffic down to only a few megabits of logs with the important information.  Zeek isn't very hard to set up either.  The process is fairly smooth from installation to deployment as long as you set up the configurations correctly and there aren't other issues with your network configuration for example.  I ran into issues where I wasn't able to test the SSH functionality at first because of my firewall rules.