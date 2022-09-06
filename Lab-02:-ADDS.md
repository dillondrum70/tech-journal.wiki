## Overview

![Network (3)](https://user-images.githubusercontent.com/70776550/188704096-93276f61-503a-46d0-9fb4-ecef77d7b543.png)

## Process

1. Make sure you are connected to the correct network on the network adapter and make sure the firewall is turned on

2. Set the admin password

3. Run Server Manager

4. Select link next to Ethernet0 or otherwise navigate to network settings
   * Set IPv4
   * Set Network Mask to /24
   * Set Gateway
   * Set DNS (Same address as gateway currently)

5. Make PC discoverable to other devices and set host name

![image](https://user-images.githubusercontent.com/70776550/188714312-a535fe32-e287-4bed-8d35-ace373947ced.png)

![image](https://user-images.githubusercontent.com/70776550/188714503-e03511e1-b89c-4349-bafb-7a0769c7b286.png)

6. Install an ADDS role: Server Manager > Manage > Add Roles and Features
   * In Select Services, check Active Directory Domain Services and hit Add Features
   * Check the restart destination server option

7. Click notifications (warning symbol) and click promote this server to a domain controller (make sure hostname is set first)
   * Click Add Forest
   * Name forest firstname.local
   * An error will be thrown about .local but it is alright

8. Log in as the **Domain Administrator**: DILLON\Administrator

9. 

## Summary
brief steps here
## Commands
## Research
## Reflection
