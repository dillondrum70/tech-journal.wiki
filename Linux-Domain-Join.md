## Overview

I joined my Linux web server to the Windows domain so I can have the benefit of Active Directory on that machine.

## Process

1. Install realmd and its dependencies with `sudo yum install -y realmd samba samba-common oddjob oddjob-mkhomedir sssd`

2. Join the server to the domain with `realm join --user=your-domain-admin-username@yourdomain.local yourdomain.local`

3. Ensure it was successful by 
* Using `realm list`
* Logging in as a domain user
* Checking that the server shows up under computers in Active Directory

## Commands

* `sudo yum install -y realmd samba samba-common oddjob oddjob-mkhomedir sssd` - Install realmd with all its dependencies
* `realm join --user=your-domain-admin-username@yourdomain.local yourdomain.local` - Join a Linux machine to a windows domain
* `realm list` - List the realms that a Linux machine is part of

## Reflection

I can definitely see how joining a Linux machine to a Windows domain could be useful.  Having local admin accounts for every single server does not scale well even for medium sized organizations.  If a person leaves the company and you do not have all the servers joined to the domain, you have to remove their admin password manually from every single machine.  It is the same if someone is added to the team as well.  Windows Active Directory would allow you to make a single account for them that can be added or removed at will.