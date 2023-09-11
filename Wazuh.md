# Overview

This page includes steps for installation and setup of Wazuh and a Wazuh agent.

![image](https://github.com/dillondrum70/tech-journal/assets/70776550/90b6f64e-55b5-4bbe-b4f3-c627e69a14e4)

# Process

1. On wazuh-dillon, run `curl -sO https://packages.wazuh.com/4.3/wazuh-install.sh && sudo bash ./wazuh-install.sh -a -i` to install wazuh.  Be sure to save the password at the end of installation.

2. RDP into mgmt01-dillon and visit `https://<wazuh address>` to get to the wazuh webpage.

3. Under Management > Groups, add a new group called linux.

4. Add a new agent with these settings:
* Redhat/CentOS
* CentOS 6 or higher
* x86_64
* wazuh address
* linux

5. Use the syntax supplied by the agent page and run the command on web01 to install the agent

6. Use the systemctl commands on the agent setup webpage to start the wazuh agent

7. Visit the Agents page and there should be an active agent.  Refresh the list of agents if it is still pending.

8. Attempt to ssh into web01 with an invalid user to test.  The alert should show up under Security Events.

# Summary

1. 

# Commands

`curl -sO https://packages.wazuh.com/4.3/wazuh-install.sh && sudo bash ./wazuh-install.sh -a -i` - install wazuh

# Reflection

