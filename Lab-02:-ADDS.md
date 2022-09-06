## Overview
In this lab, I set up a server and domain to handle the DNS records.  We used A and PTR records so that names can be resolved into specific addresses.  I also created a domain with both an admin account and an account with standard clearance.  Now, I can ping devices on the network by name rather than by specific addresses and I should be able to log into any device in my domain using the accounts I created for the domain.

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

9. DNS server should now be set to 127.0.0.1

10. Go to DNS manager:

![image](https://user-images.githubusercontent.com/70776550/188715734-2d87c6f8-97fc-42c1-b830-0e86923bc81c.png)

11. Add New Host (A Record) under local domain in Forward Lookup Zones
   * Set Name
   * Set IP Address
   * Check "Update Associated Pointer Record" to automatically create the PTR record (which is required for this to work)

![image](https://user-images.githubusercontent.com/70776550/188715940-dbd080d9-baf3-4cc2-9910-5b1c6805e73d.png)
![image](https://user-images.githubusercontent.com/70776550/188716489-5e9466c2-9305-45a9-aac6-a46db5de4dec.png)

12. Error means that the PTR record was not found because the Reverse Lookup Zone does not exist

13. Right click Reverse Lookup Zone > New Zone

14. Click next until it asks for a network ID.  Given that the subnet is /24, the network ID is 10.0.5. so leave the last space blank

15. Go back to the A records, uncheck "Update Associated Pointer Record", apply, check the box again, then apply again to automatically create those records

![image](https://user-images.githubusercontent.com/70776550/188717651-3b200a69-38ec-4822-a53e-424a47659a33.png)

![image](https://user-images.githubusercontent.com/70776550/188718111-af612ea3-25df-4b1a-82eb-90d736befa7e.png)

16. Create a Named Domain user:
   * Go to Server Manager > AD DS > AD01-DILLON Option (only option most likely)
   * Right click and select Active Directory Users and Computers
   * Add new user, use adm to indicate admin account
   * Uncheck "User must change password at next logon"
   * Add new user to group
   * Add to "Domain Admins"

![image](https://user-images.githubusercontent.com/70776550/188718421-6071671f-8146-4ac7-beef-ab676009c62a.png)

![image](https://user-images.githubusercontent.com/70776550/188718773-4a033e78-8a16-4010-bc5e-deb59a11c729.png)

![image](https://user-images.githubusercontent.com/70776550/188718938-d70eab9b-8079-4c96-955f-5f2a5b4612f7.png)

![image](https://user-images.githubusercontent.com/70776550/188719189-4b803f5d-2e6c-4c32-9252-511defd48081.png)

![image](https://user-images.githubusercontent.com/70776550/188719189-4b803f5d-2e6c-4c32-9252-511defd48081.png)

![image](https://user-images.githubusercontent.com/70776550/188719189-4b803f5d-2e6c-4c32-9252-511defd48081.png)

17. Create new local user without adm and not part of Domain Admins group

18. Change workstation's DNS to the server address, since the server holds the records now

19.  Use nslookup and ping to check if DNS records work
   * `nslookup <address>` - returns both records
   * `nslookup fw01-dillon.dillon.local` - returns both records as well
   * `ping fw01-dillon.dillon.local` - should succeed

20. Change computer from random workgroup to member of domain:
   * Control Panel > System and Security > System
   * Click system settings, change domain or work group
   * Select domain and enter domain name (dillon) then log in
   * If successful, a message should welcome you to the domain

21. Restart the workstation

22. Now you can log into the workstation with dillon.drummond@dillon, the normal security level account, or into the admin account (-adm).  You should be able to do this from any device in the domain.

## Summary
1. Ensure connections are correct

2. Configure addresses

3. Use Server Manager to create an AD DS role and promote it to a domain controller

4. Log in as an administrator and open DNS Manager throught he Server Manager

5. Create A records (and PTR records) for the firewall and server, create a reverse lookup zone if necessary

6. Create a Named Domain User

7. Add the workstation to the domain and log in with one of the domain users

8. Use `nslookup` and `ping` in tandem with the server and firewall record names to ensure the DNS system and the domain are working

## Commands
* `nslookup <address>` - uses an address to return DNS records that map domain names and IP addresses
* `nslookup <name>` - uses a name to do the same thing as `nslookup <address>`
* `ping <name>` - pinging with domain names uses the DNS to accomplish the same task as pinging with addresses

## Research
* **Microsoft Active Directory** - Software developed by Microsoft to manage domains networks
* **Server Manager** - Software that helps Windows users manage servers by opening the correct windows in apps like Control Panel and keeping useful tools in a central location

## Reflection
This lab taught me a lot about domains.  Previously, I had known the basics of what a domain is, but this made it much clearer.  It also explains to me how domains work in practice and how the schools, like Champlain, handle multiple users working on multiple different computers in classrooms around campus.  Each one of us must be a domain user which allows us to log in all around campus, regardless of the computer we use.  I also learned some valuable tips like not having a global admin account.  Using one of those means that you never know which admin does what and you might never know if an unauthorized user gains access because each admin might assume that another admin was executing tasks with the account when it was actually an intruder.
