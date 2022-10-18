## Overview
I added a file server that uses Windows Server Core to my network that manages file sharing.  I created a Share called Sales and used group policies to determine which groups had access to the share.  I also create a GPO that causes any user in that group to automatically have the S: drive mapped to the sales folder using the UNC.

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

11. Under File and Storage Services > Shares:
   * Right click the empty table space
   * Add new share
   * Choose SMB Share - Quick
   * Choose the fs01 server
   * Name the new share and add description

12. Under File and Storage Services > Shares
   * Right click the created share
   * Open Share
   * Navigate to share tab
   * Add the group from earlier to the share with full control
   * Remove "Everyone access to the share"

## Summary

1. Plug in, turn on, and configure the Windows Server Core using `SConfig.cmd`

2. In ad02, add the File Services Tool and File Server Resource Manager Tools

3. Add fs01 to All Servers in Server Manager

4. Create your OUs, users, and groups

5. Add File and iSCSI Services and File Server Resource Manager roles to fs01

6. Open the firewall up to allow remote file server resource manager management on fs01

7. Check that fs01 is in the File and Storage Services > Server tab

8. Add a new SMB Quick Share to fs01

9. Add group to have full control access and remove Everyone access

## Commands

* `SConfig.cmd` - Opens the Server Configuration on Windows Server Core
* `netsh advfirewall set rule group="Remote File Server Resource Manager Management" new enable=yes` - Open the firewall for managing file services

## Research

**Map Network Drive for Group**
1. Add new GPO in Group Policy Management under SYS-255

2. Add the specific group to the policy

3. Right click and edit the policy

4. Under User Configuration > Preferences > Windows Settings > Drive Maps, right click and add mapped drive 

5. In the new window:
   * Select "Update" action
   * Set share path
   * Give the drive a label
   * Set the letter for the drive
   * Switch to the Common tab
   * Check "Run in logged-on..."
   * Check "Item-level Targeting"
   * Open Targeting...
   * Add Security Group
   * Set name of group
   * Apply and save changes

6. Use `gpupdate /force` and `gpresult /scope user /r` to update the GPO's while logged into the workstation as Alice.

## Reflection

This technique could be very useful to provide easy access to different files across a network and limit who has what privileges to each Share.  It would definitely make file sharing a lot faster among different departments.  I had some trouble with the final step of making a GPO for the Sales-Users group.  I tried looking through the settings on the GPO, restarting the server and the workstation, and several other steps before I realized that the GPO was in the Groups folder.  I increased it's scope and it worked on Alice, probably because, though the Sales-Users group object could see the GPO, the Alice user object could not.  I can see how easily a larger system of GPO's could get out of hand very quickly.
