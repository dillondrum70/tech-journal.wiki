## Overview

This page displays how to enable key-based authentication for ssh services between a client and server.  This allows you to sign in to a remote server without providing an account password.

## Steps

1. On the client (the device from which you will be ssh-ing) run `ssh-keygen`.  Set a passphrase for security.

![image](https://github.com/dillondrum70/tech-journal/assets/70776550/90456535-48cd-498c-ae71-e1b9ebfe708a)

2. Run `ssh-copy-id <username>@<remote address>` to copy the ssh id for the server.

![image](https://github.com/dillondrum70/tech-journal/assets/70776550/c38515b1-24e6-41bb-8cbf-9af682566120)

3. Run `ssh-add`, authenticate for the key, then the identity for ssh will be added for the client.

4. Last, test with `ssh <username>@<remote address>` to make sure the ssh and key-based authentication succeeds.

![image](https://github.com/dillondrum70/tech-journal/assets/70776550/677b1084-123e-4fa4-9e3a-85e6183f33c9)

## Summary

1. Create the key

2. Copy the ssh ID to the server

3. Add the ID for the client

4. SSH into the remote server

## Commands

* `ssh-keygen` - Generates a new SSH key
* `ssh-copy-id <username>@<remote address>` - Installs an SSH key on a server as an authorized key
* `ssh-add` - Copies SSH private key into the SSH authentication agent
* `ssh <username>@<remote address>` - ssh into a remote server as the specified user

## Reflection

Key-based authentication is very useful because a user first has to get the SSH keys in order to remote into a device and those keys are remotely encrypted.  An attacker can't use a password or brute force check for passwords if they can't even connect to the machine.