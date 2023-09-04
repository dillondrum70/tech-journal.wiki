## Overview
This page covers how to organize logs from rsyslog, log authpriv messages on linux, forward authentication events from a linux system, and forward authentication events from a VYOS system.  We are configuring mgmt01-dillon and dealing with every device in the diagram below in this page.

![image](https://github.com/dillondrum70/tech-journal/assets/70776550/f01d67b2-8dee-462d-906b-66801bd3a725)

## Process

### Organize Syslog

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

5. Create a custom file in rsyslog and enter the following 

![image](https://github.com/dillondrum70/tech-journal/assets/70776550/bc4a700c-e9ea-42ba-8662-d0d0a75c91d7)

This can be obtained by doing `wget https://raw.githubusercontent.com/gmcyber/sec350-share/main/03-sec350.conf` 

6. Restart rsyslog on log01

7. On `web01-dillon`, the linux server, run `logger -t <name>><description>` to create a test log message with the given name and description

8. Back on log01-dillon, cd into `/etc/rsyslog.d/`, the directory for rsyslog, and run `ls -lR --color /var/log/remote-syslog/` to display all folders in the directory.  You should see web01-dillon.

9. Cat the file at `var/log/remote-syslog/web01-dillon/<year>.<month>.<day>.SEC350.log` to check that it is receiving correct logs.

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

### Organize Syslog

1. Configure mgmt01-dillon

2. Install Chrome RDP

3. SSH into mgmt01-dillon with Chrome RDP from any device logged in with the given chrome email

4. Comment out the specified lines for UDP and TCP syslog reception

5. Get custom file for organizing file structure of logs and put it in the rsyslog configuration folder

6. Restart rsyslog on log01-dillon

7. Log a test message on web01-dillon

8. Check for the folders and files in the new log folders on log01-dillon

9. Cat the test log file the check for logged events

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

### VYOS

### File Locations

* 

## Reflection

There were several hiccups in trying to execute these steps.  For one, I had my gateway address on fw01-dillon for the LAN network wrong.  I was missing a 0 and it took me a while to track it down because I though the issue was on mgmt01-dillon since I had only just configured it.  It turns out fw01-dillon was not configured correctly for LAN this whole time, but there was no device on the network to test with until now so I didn't know.  
Another issue I ran into was certain logs not being created.  What I didn't realize was that I hadn't restarted rsyslog on web01-dillon or on fw01-dillon when I first tested their logging.  I was scanning the config files for errors when they were fine, the OS just didn't know they had changed yet.

At the end of the day, these steps are very helpful.  With the new organization for logs, it is actually possible to see trends between files and activity organized by day as opposed to all that data being dumped into a single file.  Additionally, now for web01-dillon and fw01-dillon, I can see when someone attempts to log in and whether or not they succeeded.  I can also see when they log out.  This can be used to check which accounts were on the network at the time of a specific event.
