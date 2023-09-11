# Overview

This page includes steps for installation and setup of Wazuh and a Wazuh agent.

![image](https://github.com/dillondrum70/tech-journal/assets/70776550/90b6f64e-55b5-4bbe-b4f3-c627e69a14e4)

# Process

1. Set up wazuh-dillon with a hostname and sudo user.  The only thing different about ubuntu's command line setup from something like CentOS is that it uses netplan.

2. Populate the red fields below with the machine's address, default gateway, and DNS server address in that order.  The gateway and DNS address should be the same since we are forwarding the DNS.  Be sure to include a space between the start of the addresses and the last character in the line.

![image](https://github.com/dillondrum70/tech-journal/assets/70776550/b68d1fce-d775-4d50-b01b-68e6f9bd10ce)

3. `netplan apply` to apply changes.  Now the network should be working so we can use `curl <web address> | head -n 10` to print the first 10 lines of the web page from the DMZ to check connectivity.

4. Use `rm <filepath>` to remove the `sec350-client.conf` and `sec350.conf` files from `/etc/rsyslog.d` on web01 to get rid of the syslog configuration.

5. Use `delete system syslog host <log01 address> facility authpriv level info` to get rid of the syslog configuration on fw01-dillon.

6. On wazuh-dillon, run `curl -sO https://packages.wazuh.com/4.3/wazuh-install.sh && sudo bash ./wazuh-install.sh -a -i` to install wazuh.  Be sure to save the password at the end of installation.

7. RDP into mgmt01-dillon and visit `https://<wazuh address>` to get to the wazuh webpage.

8. Under Management > Groups, add a new group called linux.

9. Add a new agent with these settings:
* Redhat/CentOS
* CentOS 6 or higher
* x86_64
* wazuh address
* linux

10. Use the syntax supplied by the agent page and run the command on web01 to install the agent

11. Use the systemctl commands on the agent setup webpage to start the wazuh agent

12. Visit the Agents page and there should be an active agent.  Refresh the list of agents if it is still pending.

13. Attempt to ssh into web01 with an invalid user to test.  The alert should show up under Security Events.

# Summary

1. Run basic setup commands.

2. Make netplan changes with IP addresses and apply them.

3. Remove the old syslog config files from web01 and configuration from fw01.

4. Curl and install wazuh.

5. Visit the Wazuh webpage on web01.

6. Create a new linux group

7. Add a new agent for web01 and run all the commands on web01.

8. Visit the agents page to see the new agent.

9. Create a test security event.

# Commands

### Ubuntu

* `netplan apply` - Apply changes to the netplan config file
* `curl -sO https://packages.wazuh.com/4.3/wazuh-install.sh && sudo bash ./wazuh-install.sh -a -i` - install wazuh
* `sudo WAZUH_MANAGER='<wazuh address>' WAZUH_AGENT_GROUP='linux' yum install https://packages.wazuh.com/4.x/yum/wazuh-agent-4.3.11-1.x86_64.rpm` - Command to first run on web01

# Reflection

Wazuh is a very powerful tool. Not only is installation very easy, but it organizes your logs very effectively.  Any potentially dangerous security events are marked as such which makes logging much more effective.  Logs are all well and good, but if you have to scan through noise to find anything that is actually dangerous, you open yourself up to attack because your logs become functionally useless when you can't find the important data.  The Agent data is stored in the `/var/ossec/etc/ossec.conf` file in YAML format.