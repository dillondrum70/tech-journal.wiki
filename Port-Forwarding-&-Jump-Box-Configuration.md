## Overview

This page provides an overview for port forwarding a jump box on LAN and configuring that Ubuntu box with Wazuh.

![image](https://github.com/dillondrum70/tech-journal/assets/70776550/8bb61c5a-ea4b-476c-9e3e-8059f17dcb6d)

## Process

Start with rw01-dillon

1. Use `ip route del <address/netmask>` to delete the ip route to the DMZ so we do not have a static route to web01.

2. On fw01, create a NAT destination rule that allows HTTP traffic to web01 with:
* `set nat destination rule 10 dest port 80`
* `set nat destination rule 10 description HTTP->WEB01`
* `set nat destination rule 10 inbound-interface eth0`
* `set nat destination rule 10 protocol tcp`
* `set nat destination rule 10 translation address <web01 address>`
* `set nat destination rule 10 translation port 80`

3. On jump01:
* Set hostname
* Add sudo user
* Configure network address using `nano /etc/netplan/00-installer-config.yaml` and the syntax from [[Segmentation]] using a unique address and the gateway and nameserver set to the gateway for the LAN network
* `sudo netplan apply` to reload netplan settings

4. On fw01, listen only on the LAN port:
* `set service ssh port <port>` - set ssh port to 22
* `set service ssh listen-address <LAN eth0 address>` - Listen for SSH only on LAN
* `del service ssh listen-address 0.0.0.0` - Remove default that allows all addresses to ssh

5. Setup the NAT destination rule 20 to allow SSH from LAN to JUMP:
* `set nat destination rule 20 destination port 22`
* `set nat destination rule 20 inbound-interface eth0`
* `set nat destination rule 20 protocol tcp`
* `set nat destination rule 20 translation address 172.16.50.4`
* `set nat destination rule 20 translation port 22`
* `set nat destination rule 20 description WAN->JUMP`

6. Setup firewall WAN-to-DMZ rule 20 to allow SSH from WAN to DMZ:
* `set firewall name WAN-to-DMZ rule 20 action accept`
* `set firewall name WAN-to-DMZ rule 20 description Allow ssh from WAN to DMZ`
* `set firewall name WAN-to-DMZ rule 20 destination address <jump address>`
* `set firewall name WAN-to-DMZ rule 20 destination port 22`
* `set firewall name WAN-to-DMZ rule 20 protocol tcp`

7. Setup firewall LAN-to-DMZ rule 20 to allow SSH form LAN to DMZ:
* `set firewall name LAN-to-DMZ rule 20 action accept`
* `set firewall name LAN-to-DMZ rule 20 description Allow ssh from LAN to DMZ`
* `set firewall name LAN-to-DMZ rule 20 destination port 22`
* `set firewall name LAN-to-DMZ rule 20 protocol tcp`
* `set firewall name LAN-to-DMZ rule 20 source address 172.16.150.0/24`

8. On rw01, create an SSH key pair for rw01 to jump with `ssh-keygen -t rsa -f ~/.ssh/id_rsa`

9. Check to make sure ssh directory exists with `ls ~/.ssh/` on both rw01 and SPECIFICALLY IN THE ACCOUNT THAT WILL BE PASSWORDLESS (dillon-jump).  Use `mkdir` if the folders do not exist.

10. On jump, `chmod -R 700 ~/.ssh` gives read, write, execute permissions to owner.

11. On fw01, create a rule 999 from DMZ-to-WAN with `action accept` and `source address <jump address>` to allow jump access to rw01.

12. `scp <rw01 username>@<rw01 address>:/home/<rw01 username>/.ssh/id_rsa.pub ~/.ssh/authorized_keys` - copies ssh key from rw01 to jump
* This will only work once.  Any other keys that may be added must be done with append instead of creating a new file.

13. `chmod -f 600 ~/.ssh/authorized_keys` to remove execute permissions from key file.

14. Use `passwd -d dillon-jump` to disable password and erases current password for dillon-jump

15. On jump-dillon with root, use `cat /etc/shadow | grep dillon-jump` to make sure it does not display a hash which means that dillon-jump is passwordless

16. `ssh -i .ssh/dillon-jump dillon-jump@<fw01 address>` - Should be able to have a passwordless login from rw01 to jump via tcp/22 directed to fw01’s eth0 IP address, first time will require passphrase for the rsa key

17. To install wazuh agent on the jump box, go to mgmt01 and deploy a new agent with the button underneath the agent tab.  Choose the following:
* Debian/Ubuntu
* X86_64
* 172.16.200.10 (wazuh address)
* Linux group

18. Take the command listed and enter it into the jump box (you can ssh into it from mgmt01 to paste the command in).

19. Execute the last commands:
* `sudo systemctl daemon-reload`
* `sudo systemctl enable wazuh-agent`
* `sudo systemctl start wazuh-agent`

20. Reload the wazuh tab on mgmt01 and you can see the new agent listed.

## Commands

This section does not detail or explain some commands that are listed in other areas of documentation (though they may be found in the steps above).

* `ip route del <address/netmask>` - delete the ip route to the DMZ so we do not have a static route

* `set nat destination rule <num> dest port <port>` - sets relevant target destination port
* `set nat destination rule <num> description "<description>"` - description for rule
* `set nat destination rule <num> inbound-interface <interface name (i.e. eth0)>` - interface traffic is coming in through
* `set nat destination rule <num> protocol tcp` - chooses tcp protocol for packet protocol type
* `set nat destination rule <num> translation address <address>` - Sets address translation uses
* `set nat destination rule <num> translation port <port>` - Sets port translation uses

* `ssh-keygen -t rsa -f ~/.ssh/id_rsa` - Creates a new key pair using rsa (`-t`) and places the generated file in `~/.ssh/id_rsa` using the `-f` flag

* `chmod -R <###> <file path>` - Sets permisions for a file

* `passwd -d <username>` - Disables password for an account

* `ssh -i .ssh/dillon-jump dillon-jump@<fw01 address>` - Uses passwordless user to ssh

### File Locations

* `/etc/netplan/00-installer-config.yaml` - netplan configuration file on Ubuntu
* `~/.ssh/id_rsa` - location of keys, may need to be added

## Reflection

The lab gave me a lot of issues.  One of the hardest things was determining which firewall zones needed special rules to allow or disallow SSH.  Additionally, creating an ssh key caused a lot of issues.  Mainly, trying to figure out the issues that showed up with SSH while trying to do the rsa keys at the same time slowed down progress.  I figured out that I needed to tweak the firewall temporarily to allow SSH traffic in order to copy the public key from rw01 to jump.  The research itself took a long time to figure out how to do everything.  There is good documentation out there, but piecing it together in a certain way to get it to do what you want to is difficult.