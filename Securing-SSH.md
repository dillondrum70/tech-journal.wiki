## Overview

I changed the SSH config properties to prevent an SSH user from logging in as the root.  After making those changes, any user with a user id under 1000 will not be allowed to connect via SSH.  This means that only accounts made by the admin will be able to connect via SSH since those account user id's start at 1000.  When looking at the logs, we see that a user that tries to SSH as the root does not meet the requirements to SSH.

## Process

1. Use `nano /etc/ssh/sshd_config` to access the ssh config file and change `PermitRootLogin yes` to `PermitRootLogin no`.

2. Add `AllowUsers <usernames>` to the config to allow specific users to ssh into the server.  Then save and exit.

3. Use `systemctl restart sshd` to restart the sshd service so the changes take effect.

## Commands

* `nano /etc/ssh/sshd_config` - Open the SSH configuration settings for editing
* `systemctl restart sshd` - Restart the sshd service
* `cat /etc/passwd` - Lists all users and information about them, including UIDs


## Reflection

Allowing an SSH user to be the root is a huge security risk because anyone would be able to access the highest authority account on the machine from anywhere.  It isn't too hard to see why this might be a problem.  If the SSH root login is disabled, then at least a person has to have access to the device to make changes with that kind of authority.