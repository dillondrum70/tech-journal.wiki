## Overview
This page is about how to organize logs from rsyslog.  We are configuring mgmt01-dillon and dealing with web01-dillon in the diagram below.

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

5. Create a custom file in rsyslog and enter the following 

![image](https://github.com/dillondrum70/tech-journal/assets/70776550/bc4a700c-e9ea-42ba-8662-d0d0a75c91d7)

This can be obtained by doing `wget https://raw.githubusercontent.com/gmcyber/sec350-share/main/03-sec350.conf` 

6. Restart rsyslog on log01

7. On web01-dillon, the linux server, run `logger -t <name>><description>` to create a test log message with the given name and description

8. Back on log01-dillon, cd into `/etc/rsyslog.d/`, the directory for rsyslog, and run `ls -lR --color /var/log/remote-syslog/` to display all folders in the directory.  You should see web01-dillon.

9. Cat the file at `var/log/remote-syslog/web01-dillon/<year>.<month>.<day>.SEC350.log` to check that it is receiving correct logs.

## Summary

1. Configure mgmt01-dillon

2. Install Chrome RDP

3. SSH into mgmt01-dillon with Chrome RDP from any device logged in with the given chrome email

4. Comment out the specified lines for UDP and TCP syslog reception

5. Get custom file for organizing file structure of logs and put it in the rsyslog configuration folder

6. Restart rsyslog on log01-dillon

7. Log a test message on web01-dillon

8. Check for the folders and files in the new log folders on log01-dillon

9. Cat the test log file the check for logged events

## Commands

* `wget https://raw.githubusercontent.com/gmcyber/sec350-share/main/03-sec350.conf` - get the config file that will modify our log file structure (when placed in `/etc/rsyslog.d/`

### File Locations

* `/etc/rsyslog.d` - Rsyslog config directory
* `/etc/rsyslog.conf` - Rsyslog main config file
* `/var/log/remote-syslog/` - Location of directories for each device's remote syslogs, located within`/etc/rsyslog.d/
* `<year>.<month>.<day>.<log type>.log` - File naming convention for logs in new organization

## Reflection

The main hiccup in these steps is that I had my gateway address on fw01-dillon for the LAN network wrong.  I was missing a 0 and it took me a while to track it down because I though the issue was on mgmt01-dillon since I had only just configured it.  It turns out fw01-dillon was not configured correctly for LAN this whole time, but there was no device on the network to test with until now so I didn't know.

At the end of the day, these steps are very helpful.  With the new organization for logs, it is actually possible to see trends between files and activity organized by day as opposed to all that data being dumped into a single file.  With just the single file, the logs become incomprehensible and it is easy to miss things especially if the volume of messages increases with more users and devices.
