## Overview

I set up a Linux machine and learned about using Linux.  The new server is connected to the LAN but it is not set up as a DHCP server as of yet.  Its hostname has been set to dhcp01-dillon but it is not functional yet.  Once the DNS records were created, the new server can now be pinged via its name rather than its address.

![Network (4)](https://user-images.githubusercontent.com/70776550/189976896-7632bf53-bd03-4045-bf5c-aecbcd86365c.png)

## Process

1. Connect the machine to LAN and log in as the root.

2. Open the config file in vim with `vim /etc/sysconfig/network-scripts/ifcfg-ens192`.  You start in command mode.  To switch modes, use the insert key to choose replace or insert mode.

3. Set the necessary settings.  When finished, press escape to enter command mode and enter `:wq` to save and exit.  `:w` saves and `:q` exits without saving.

![image](https://user-images.githubusercontent.com/70776550/189993007-2bba33f3-83e1-45d5-9222-87e40b1054d2.png)

4. Use `adduser <username>` to add a named user.  `passwrd <username>` allows you to change that user's password.  `usermod -aG wheel <username>` adds the user to the wheel (local admin) group.

5. Test connection by pinging inside and outside the network:  `ping -c1 <address or name>`.  `-c<#>` controls how many pings are sent.

6. Set up A and PTR records on the DNS server then test with `ping -n 1 dhcp01-dillon`.

7. Remote access from ad01-dillon with the command `ssh dillon.drummond-adm@dhcp01-dillon`.  Enter credentials to gain access.

## Summary

1. Connect the machine and log in as root.

2. Configure addresses.

3. Add a named user, set their password, and add them to the wheel group.

4. Test connection.

5. Add new DNS records and test them.

## Commands

### Linux
* `cd <file/directory path>` - navigate to that file or directory
   * `cd ..` - navigate to parent directory
   * `cd ~` - shortcut to navigate to home directory
* `pwd` - show path to current directory
* `ls` - list directories and files in this directory
   * `ls -l` - long listing of files and directories
   * `ls -la ~` - lists hidden files
* `vim <file path>` - open file in vim, a text editor
   * `Insert` - switch from command mode to insert or replace mode
   * `Escape` - switch to command mode
   * `:q` - while in command mode, exit without saving
   * `:w` - save
   * `:wq` - save and quit
* `systemctl restart network` - restarts system's network
* `hostnamectl set-hostname <name>` - set hostname of machine
* `ping <address/name>` - pings address until you ctrl^c
   * `ping -c<#> <address/name>` - pings address # times
* `adduser <username>` - adds user with username
* `passwrd <username>` - opens a menu to change the user's password
* `usermod -aG wheel <username>` - adds user to the wheel (local admin) group, can also be written as `-a -G`
* `man hier` - lists file system's hierarchy
* `mkdir <name>` - makes directory at location with specified name
* `sudo <command>` - executes command as root after supplying password
   * `sudo -i` - elevates user to root until they enter `exit`
* `groups` - lists groups that user is part of
* `whoami` - prints hostname
* `cat .bash_history` - lists bash command history if file exists in current directory
* `history | head -n 10` - lists first 10 commands at the head of the history
* `history -c` - clears history


### Windows
* `ssh <username>@<device record name>` - allows you to log into that device as that user after entering their password

## Research

* `cp <file name> <directory>` - copies file to directory
* `mv <file name> <directory>` - moves file to directory
* `rmdir <directory>` - removes empty directories
* `rm <directory>` - removes directory and its contents

In my computational math class, we're learning about regular expressions.  We learned about how GREP stands for Global Regular Expression Print because it uses regular expressions

## Reflection

I have used Kali Linux in the past and touched on CentOS briefly as well, but never went very in-depth with it in a class like this.  I have not had to make a named user before and while I think I may have connected to a machine with ssh, it has been a long time and I do not think I had to do this much in it.  I liked the parts where we had to figure out some of the simple commands on our own because it gave me a chance to practice finding answers to my questions instead of being spoon-fed from a tutorial.  This was a very informative introduction to the fundamentals of Linux.