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

1. Curl and install wazuh.

2. Visit the Wazuh webpage on web01.

3. Create a new linux group

4. Add a new agent for web01 and run all the commands on web01.

5. Visit the agents page to see the new agent.

6. Create a test security event.

# Commands

`curl -sO https://packages.wazuh.com/4.3/wazuh-install.sh && sudo bash ./wazuh-install.sh -a -i` - install wazuh
`sudo WAZUH_MANAGER='<wazuh address>' WAZUH_AGENT_GROUP='linux' yum install https://packages.wazuh.com/4.x/yum/wazuh-agent-4.3.11-1.x86_64.rpm` - Command to first run on web01

# Reflection

Wazuh is a very powerful tool. Not only is installation very easy, but it organizes your logs very effectively.  Any potentially dangerous security events are marked as such which makes logging much more effective.  Logs are all well and good, but if you have to scan through noise to find anything that is actually dangerous, you open yourself up to attack because your logs become functionally useless when you can't find the important data.