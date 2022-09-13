## Overview

I set up a Linux machine and learned about using Linux.  The new server is connected to the LAN but it is not set up as a DHCP server as of yet.  Its hostname has been set to dhcp01-dillon but it is not functional yet.  Once the DNS records were created, the new server can now be pinged via its name rather than its address.

![Network (4)](https://user-images.githubusercontent.com/70776550/189976896-7632bf53-bd03-4045-bf5c-aecbcd86365c.png)

## Process

1. Connect the machine to LAN

2. Open the config file in vim with `vim /etc/sysconfig/network-scripts/ifcfg-ens192`.  You start in command mode.  To switch modes, use the insert key to choose replace or insert mode.

3. Set the necessary settings.  When finished, press escape to enter command mode and enter `:wq` to save and exit.  `:w` saves and `:q` exits without saving.

![image](https://user-images.githubusercontent.com/70776550/189993007-2bba33f3-83e1-45d5-9222-87e40b1054d2.png)

4. 

## Summary
## Commands
## Research
## Reflection

I have used Kali Linux in the past and touched on CentOS briefly as well, but never went very in-depth with it in a class like this.  I have not had to make a named user before and while I think I may have connected to a machine with ssh, it has been a long time and I do not think I had to do this much in it.  I liked the parts where we had to figure out some of the simple commands on our own because it gave me a chance to practice finding answers to my questions instead of being spoon-fed from a tutorial.  This was a very informative introduction to the fundamentals of Linux.