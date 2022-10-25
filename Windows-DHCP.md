## Overview
My DHCP server was taken away, but I patched the hole by giving the workstation a temporary static IP and then setting up a DHCP server on the File Server through the Domain Controller.

![Network (9)](https://user-images.githubusercontent.com/70776550/197849772-864a934a-c90c-41b1-82c4-45083ad24958.png)

## Summary

1. Add the DHCP server role to fs01-dillon and ad01-dillon so that the DHCP option will appear on ad01-dillon and fs01-dillon can be configured from ad01-dillon

2. Add the Remote Access Management Tools feature under Remote Server Administration Tools > Role Administration Tools

3. Create a new scope and give it
* Address Pool
* Lease Time
* DNS Server
* Default Gateway
* and any other information it prompts for

4. Have the workstation automatically acquire addresses

## Reflection

This assignment was very interesting because there weren't any instructions.  We were given a "sticky note" with a couple notes that were not very descriptive and we had to go from there.  Figuring our which servers needed which roles took me a while.  Once I got the DHCP window open, it did not take me long to figure set up the service.