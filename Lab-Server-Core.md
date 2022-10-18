## Overview
I added a file server that uses Windows Server Core to my network that manages group policies.

![Network (5)](https://user-images.githubusercontent.com/70776550/196509416-5ce46d21-ed79-460a-8f5a-a9aea55a7d34.png)

## Process
1. Connect the machine to the LAN, turn it on, and set the administrator password to log in

2. Enter the command `SConfig.cmd` to open the Server Configuration and follow the prompts to set the:
   * Hostname
   * Network Settings (Setting network adapter and DNS)
   * Add Local Administrator
   * Then log out, log in as the local admin, and join the device to the domain

3. After the server restarts, sign in as the domain admin

4. Over on ad02, go to the Server Manager and:
   * Add Roles and Features
   * Skip to the features tab
   * Navigate to  Remote Server Administration Tools > Role Administration Tools
   * Check File Services Tool and under that, check File Server Resource Manager Tools

5. Add fs01 to All Servers by right clicking, add server, and search by it's hostname

6. Create an OU structure in Active Directory Users and Computers with a SYS-255 OU and the OUs Computers, Users, and Groups under it

7. Add a Sales-User group, two users Bob and Alice, and add Alice to the Sales-User group

8. Under All Servers in the Server Manager, right click fs01 and Add Roles and Features
   * Navigate to Server Roles
   * Under File and Storage Services, add File and iSCSI Services
   * Under that, add File Server Resource Manager

9. On fs01, use the command `netsh advfirewall set rule group="Remote File Server Resource Manager Management" new enable=yes` to open the firewall for managing file services

10. Go to ad02 and, under Server Manager > File and Storage Services (left sidebar) > Servers:
   * Right Click fs01
   * Open File Server Resource Manager

11. 

## Summary

1. Plug in, turn on, and configure the Windows Server Core using `SConfig.cmd`

2. In ad02, add the File Services Tool and File Server Resource Manager Tools

3. Add fs01 to All Servers in Server Manager

4. Create your OUs, users, and groups

5. Add File and iSCSI Services and File Server Resource Manager roles to fs01

6. Open the firewall up to allow remote file server resource manager management on fs01

7. Check that fs01 is in the File and Storage Services > Server tab

8. 

## Commands

* `SConfig.cmd` - Opens the Server Configuration on Windows Server Core
* `netsh advfirewall set rule group="Remote File Server Resource Manager Management" new enable=yes` - Open the firewall for managing file services

## Research
## Reflection
