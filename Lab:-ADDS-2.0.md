## Overview

In this lab, I messed with Group Policies by creating Organizational Units (OUs), adding users and devices, and adding policies to those OUs in Group Policy Management.  I created three new users in my domain, Alice, Bob, and Charlie.  Changes were made on ad01-dillon through Windows Server Manager.

## Process

1. Log into ad01 and navigate to Active Directory Users and Computers

2. Add a new Organizational Unit under your domain called SYS255
   * Add Sub OUs to SYS255 called Accounts, Computers, and Groups

3. Create 3 new accounts under the Accounts Sub OU called Alice, Bob, and Charlie
   * Typically, you should let users change their passwords on their next logon, but for the lab, it is not necessary

4. Move the WKS01-DILLON computer to the Computers Sub OU under SYS255

5. Create a new group under SYS255/Group called custom-desktop
   * Add Alice and Bob to the group by right-clicking the group and opening properties

6. Open the Group Policy Manager at Server Manager > Tools > Group Policy Management
   * Navigate to the SYS255 policies under Forest > Domains > dillon.local

8. Create a new group policy object (GPO) called sys255-desktop under SYS255
   * Right-click SYS255 and select the first option, "Create a GPO in this domain, and Link it here..."

9. Select the new GPO
   * Add custom-desktop group
   * Remove Authenticated Users
   * Add Domain Computers
   * Under Delegation > Advanced, select Domain Computers and deny "Apply Group Policy"

10. Right-click the sys255-desktop GPO and select Edit
   * Navigate to and select the folder User Configuration > Policies > Administrative Templates > Desktop
   * Locate "Remove Recycle Bin icon from desktop," open it, and enable

11. The recycling bin will now be gone from every account and computer under SYS255

12. Under the Computers OU, create a new GPO called DisableLastLogin
   * Navigate to Computer Configuration > Windows Settings > Security Settings > Local Policies > Security Options
   * Locate "Interactive logon: Don't display last signed-in" and enable it

13. On devices in the Computers OU (wks01-dillon), users will not be able to see who was last logged onto the device.  This increases security since attackers will be less likely to figure out a specific username to attempt to log into the device.

14. Check this using `gpupdate /force` and `gpresult /scope computer /r` in an administrator command prompt.  Then look for the DisableLastlogin under Applied Group Policy objects

## Summary

1. Add OUs and Sub OUs under Active Directory Users and Computers

2. Move or create accounts, devices, and groups into these OUs

3. Navigate to the Group Policy Editor

4. Create new Group Policy Objects (GPOs) underneath the OUs and change their settings so those will be applied to the members of those OUs.

## Commands

* `gpupdate /force` - updates group policy rules for device
* `gpresult /scope computer /r` - prints the group policies for the computer

## Assessment Plan

![NetworkDiagram drawio (1)](https://user-images.githubusercontent.com/70776550/192634987-6066d550-e7c4-4ae4-942c-b5da2ff4d34d.png)

## Reflection

After trying my hand at Group Policy Management, it really is not that hard.  I'm sure that, as the number of users, devices, and groups increases, managing all those rules and permissions gets very complicated, but that base functionality is not that hard to grasp or execute.  The hardest part was stopping to read the rule, then determining what enabling or disabling it would do.  For example, to disable the last login, the wording is "Don't display last signed-in," but to achieve that, you have to enable it.  I don't think it would be too difficult to mess up a small permission and disable or enable something that you did not mean to due to the wording of the policies.

For the assessment, I plan on practicing by resetting my VMs back to the snapshots before I did any work on them.  Then I'll rebuild them from the ground up just like we'll be doing in the assessment.  The Assessment Plan above is how I plan to connect everything and keep it all straight.