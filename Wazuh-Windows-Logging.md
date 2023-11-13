## Overview

This page provides an overview for setting up an active directory domain over vyos and connecting windows machines to a wazuh service as agents.  The active directory service will be set up on `mgmt02-dillon`, `wks01-dillon` will be joined to the domain, and both `mgmt02-dillon` and `wks01-dillon` will be added to the wazuh service.

![image](https://github.com/dillondrum70/tech-journal/assets/70776550/890ad1cb-4bed-41c5-ae32-317be81868ce)

## Process

1. Before starting on mgmt02, ensure the the following services are running and set to startup automatically then enable network discovery:
* DNS Client
* Function Discovery Resource Publication
* SSDP Discovery
* UPnP Device Host

2. Add active directory to the server, see [[Lab 02: ADDS]] from my SYS 255 documentation for a more in-depth detailing of the process.

3. Promote mgmt02 as the domain controller

4. Add a domain user and make sure to add it to the Domain Admins and Domain Users groups.

5. Switch to fw-mgmt because now we need to allow active directory ports through the firewall.  Since there will be several ports involved in multiple places, we'll set up a port group to make the process easier.  Use `set firewall group port-group ADDC-<protocol> description “...”` to create a new firewall group.

6. Use `set firewall group port-group ADDC-<protocol> port <port number>` to add a port to the group.  Add the following ports to ADDC-TCP

![image](https://github.com/dillondrum70/tech-journal/assets/70776550/2cd1cf21-2a3a-4128-b90e-788f308c8d28)

And add the following ports to ADDC-UDP:

![image](https://github.com/dillondrum70/tech-journal/assets/70776550/92410e2c-e08e-4002-b2c4-28abf6dc37e2)

7. Make a new firewall rule for MGMT-to-LAN with action accept, protocol tcp, then use `set firewall name <firewall name> rule <rule number> dest group port-group <port group name>` to add a port group, ADDC-TCP in this case.  Do the same for protocol udp and ADDC-UDP then repeat the process on the LAN-to-MGMT firewall.

Port groups do not have anything denoting the protocol of the port group.  That is why we use separate groups and separate firewalls for each port group because we must specify "protocol tcp" or "protocol udp" in the firewall rule.

8. Set wks01's DNS server to the address of mgmt02.  Theoretically, we should change this on the DHCP server, but since there are no plans to add any other domain computers to the network, this will work for now.

9. Join wks01 to the domain and make sure NOT to use the .local extension in the domain name when doing so.

10. Join wks01 to wazuh by making a new windows group, going to "Deploy New Agent," and following the steps making sure to choose windows as the OS.

11. Be sure not to miss the step `NET START WazuhSvc` when setting up the agent.

12. Repeat the process for mgmt02 and check that both machines are connected in the wazuh web client.

## Commands

### VYOS
* `set firewall group port-group ADDC-<protocol> description “...”` - set the description of a port group
* `set firewall group port-group ADDC-<protocol> port <port number>` - add a port number to a port group
* `set firewall name <firewall name> rule <rule number> dest group port-group <port group name>` - add a port group as the destination port of a firewall rule

## Reflection

  This was a fairly lightweight assignment, but it still required some debugging.  I ran into issues with joining wks01 because I accidentally included the .local extension when joining it to the domain.  After I found that issue, it was a simple matter of removing the extension though.  I also had an issue on mgmt02 where I attempted to start the WazuhSvc and it failed the first time.  I wasn't sure where to go from there since I copied and pasted the command for installing wazuh, but I thought maybe I typed the start command incorrectly,  I found that that was not the issue, but when I entered the `NET START WazuhSvc` command again, it worked just fine.  Computers are indeed interesting.  If it doesn't work, try doing it a second time and try turning it off and on again.