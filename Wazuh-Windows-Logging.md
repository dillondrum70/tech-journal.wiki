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

5. 

## Commands

* 

## Reflection

