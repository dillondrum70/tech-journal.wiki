## Overview
This page covers how to log authpriv messages on linux, forward authentication events from a linux system, and forward authentication events from a VYOS system.  We are dealing with every device in the diagram below in this page.

![image](https://github.com/dillondrum70/tech-journal/assets/70776550/f01d67b2-8dee-462d-906b-66801bd3a725)

## Process

### Authpriv Events

1. On web01-dillon, Add a new file at `/etc/rsyslog.d/sec350-client.conf` and add the following two lines:

* `user.notice @<log01-address>` - see [[Initial Syslog Configuration]]
* `authpriv.* @172.16.50.5` - Forwards authpriv events to the log01-dillon server to be stored in logs

2. Restart rsyslog.

3. Go to rw01-dillon and ssh into web01-dillon from there, failing purposefully to authenticate a couple times for testing.

4. Go to mgmt01-dillon and ssh into log01-dillon.

5.  Check logs at `/etc/rsyslog.d/var/log/remote-syslog/web01-dillon/` and use `ls` to see all files.  There should be a new file with "sshd" in the title.

6. Cat the contents of the file with "sshd" in its title to make sure both successful AND failed login attempts are logged.

### Configure Authpriv for VYOS

1. Go to fw01-dillon and run `set system syslog host <log01 address> facility authpriv level info` to allow rsyslog to forward authpriv events from the firewall to log01.

2. Restart rsyslog.

3. `exit` fully until you are prompted to log in.

4. SSH into fw01-dillon from mgmt01-dillon and be sure to fail a couple times for testing.

5. Go to log01-dillon and `yum install tree` then cd into `/etc/rsyslog.d/var/log/remote-syslog/` and run `tree .` to check that the fw01-dillon folder has been added to the file structure and so too has the sshd.log file for fw01-dillon.

6. Cat `/var/log/remote-syslog/fw01-dillon/<year>.<month>.<day>.sshd.log | grep invalid` to cat anything invalid

7. Cat the file again without the grep and ensure you can see both successful and failed login attempts.

## Summary

### Authpriv Events

1. Add new rsyslog config file on web01-dillon with authpriv line

2. Restart rsyslog

3. SSH into web01-dillon from rw01-dillon and fail purposefully to generate events

4. SSH into log01-dillon from mgmt01-dillon

5. Check logs for new sshd file

6. Cat contents of file to check

### Configure Authpriv for VYOS

1. Run VYOS command to allow syslog to forward authpriv events

2. Restart syslog

3. Logout

4. SSH into fw01-dillon from mgmt01-dillon and fail a couple times for testing

5. Install tree and view folder file tree in `remote-syslog` folder

6. Cat contents of sshd file for fw01-dillon to find anything invalid and test functionality

## Commands

### Rocky

* `yum install tree` - Install the tree module
* `tree <filepath>` - Display the file structure at <filepath> in a tree

### VYOS

* `set system syslog host <log01 address> facility authpriv level info` - Allows authpriv events to be forwarded to log01-dillon

### File Locations

* /etc/rsyslog.d/sec350-client.conf - Location of sec350-client config file on web01-dillon
* `/etc/rsyslog.d/var/log/remote-syslog/` - Location of remote system logs on log01-dillon

## Reflection

One issue I ran into was certain logs not being created.  What I didn't realize was that I hadn't restarted rsyslog on web01-dillon or on fw01-dillon when I first tested their logging.  I was scanning the config files for errors when they were fine, the OS just didn't know they had changed yet.

The result of these steps is that now for web01-dillon and fw01-dillon, I can see when someone attempts to log in and whether or not they succeeded.  I can also see when they log out.  This can be used to check which accounts were on the network at the time of a specific event and to check if someone is trying to brute-force there way into figuring out a password.
