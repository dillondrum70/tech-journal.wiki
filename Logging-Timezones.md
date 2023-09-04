## Overview

In this mini lab, I configured syslog on rw01-dillon, web01-dillon, and log01-dillon to allow for a more verbose timestamp format that includes more data.  This way, if there is a breach that spans timezones, the sequence of events is easier to determine.

## Process

1. On each machine, start by navigating to `/etc/rsyslog.conf` and comment out the following line to disable standard time formatting:

Ubuntu:

![image](https://github.com/dillondrum70/tech-journal/assets/70776550/9407a9ca-b3a7-4cef-b5bf-d78afdf90759)

Rocky:

![image](https://github.com/dillondrum70/tech-journal/assets/70776550/5b0ba966-c855-44a3-a017-8dd175534130)

2. To test, enter `logger -t test whattimeisit` with any description.

3. The file path to the logging file is:

* Ubuntu: `/var/log/syslog`
* Rocky: `var/log/messages`

Use `cat <path> | grep <log description>` to print out the log.

4. Restart rsyslog with `systemctl restart rsyslog`

5. Use `logger -t test <description>` to enter a new log for testing.

6. Cat the new log in a similar manner and inspect the timezone to ensure success.

## Summary

1. Comment out standard formatting in the rsyslog config file.

2. Make a test log and cat it to see the result.

3. Restart rsyslog.

4. Make a new test log, cat it, and inspect the new timestamp.

## Commands

### Ubuntu
`cat /var/log/**syslog** | grep <description>` - displays only logs on the same line as the string in <description>

### Rocky
`cat /var/log/**messages** | grep <description>` - displays only logs on the same line as the string in <description>

### Linux (Both)

`logger -t test <description>` - creates a test log with the description and automatically creates a timestamp for the log

`systemctl restart rsyslog` - restart the service to reflect changes

`nano /etc/rsyslog.conf` - open the config file for rsyslog

## Reflection

While standard timestamps make the logs much more readable, it is vital that logs include timestamps to correctly understand when things happen during an attack or other incident.  This process is fairly easy and can likely be scripted for future use.