# Overview

This page covers the process for creating zones and firewall rules as well as debugging firewalls using VyOS.  Details on other VyOS information can be found under [[VYOS]].  The network topology has not changed at all.  This page is all about modifying the firewalls `fw01-dillon` and `fw-mgmt-dillon`.

On `fw01-dillon` we have three interfaces, DMZ, LAN, and WAN which each need rules for how they connect to each other (six firewalls).  Similarly, on `fw-mgmt-dillon`, we have two interfaces, LAN and MGMT, which each need rules for how they connect to the other (two firewalls)

### fw01-dillon Firewalls

* WAN to DMZ
* DMZ to WAN
* DMZ to LAN
* LAN to DMZ
* LAN to WAN
* WAN to LAN

### fw-mgmt-dillon Firewalls

* MGMT to LAN
* LAN to MGMT


![image](https://github.com/dillondrum70/tech-journal/assets/70776550/90b6f64e-55b5-4bbe-b4f3-c627e69a14e4)

# Process

Start on `fw01-dillon`

1. Initialize firewalls
* Use `set zone-policy zone WAN interface eth0` and repeat this command for DMZ/eth1 and LAN/eth2 to set up the policy zones.
* Use `set firewall name WAN-to-DMZ default-action drop` for each firewall (DMZ-to-WAN, LAN-to-WAN, etc.) to set their default action to drop packets which disables all network traffic until rules are added giving us fine-grain control.
* Use `set firewall name WAN-to-DMZ enable-default-log` for each firewall to set their default logging to enabled.
* and finally `set zone-policy zone WAN from DMZ firewall name DMZ-to-WAN` allows you to assign firewalls to their respective zones.

2. Using `tail -f /var/log/messages | grep WAN` after pinging `web01-dillon` from `rw01-dillon` shows us the log file entries on `fw01-dillon` with WAN in them.  We can use this message file to debug the firewall later as well.

3. Create a rule to allow inbound HTTP traffic from WAN to DMZ for `web01-dillon`:
* `set firewall name WAN-to-DMZ rule 10 description "Allow HTTP from WAN to DMZ"` - set the description of what the rule is
* `set firewall name WAN-to-DMZ rule 10 destination address <web01-dillon address>` - Only allow traffic going to `web01-dillon`
* `set firewall name WAN-to-DMZ rule 10 action accept` - sets the action for this rule to accept the packet if the data matches
* `set firewall name WAN-to-DMZ rule 10 destination port 80` - Only allow HTTP traffic
* `set firewall name WAN-to-DMZ rule 10 protocol tcp` - Packet must use TCP to be accepted

4. On the DMZ to WAN firewall:
* `set firewall name DMZ-to-WAN rule 1 action accept` - Set rule 1 to accept traffic
* `set firewall name DMZ-to-WAN rule 1 state established enable` - enable established connection traffic through

Rule 1 is typically used to accept all traffic or to only accept established connections.  It covers a broader range than the other rules which are typically more focused.  After rule 1 is set, we are able to access the internet from `web01-dillon` since our outbound traffic comes from the address for `web01-dillon` on port 80/tcp and our inbound traffic as accepted since `web01-dillon` already established a connection.

5. Use `show firewall name <name>` to view firewall rules for the named firewall and `show zone-policy zone <name>` to show conencted zone-policies and their firewalls.  This shows us the current state of our zones and firewalls.

6. Set the default-action to drop and enable logging for LAN-to-DMZ and DMZ-to-LAN then assign their firewall zones to each other.

7. To figure out how we might enable wazuh through the firewall, we know that it uses TCP ports 1514 and 1515 so we can grep through `/var/log/messages` to find any entries with the string "SPT=151".  Then we use the information from that log to inform how we might create a firewall rule.

8. In this case, we set a rule on DMZ-to-LAN with the accept action, tcp protocol, the destination address of the `wazuh-dillon`, and we can set multiple ports with `set firewall name DMZ-to-LAN rule 10 dest port 1514,1515`.

9. Set up the default action and enable logging for the WAN-to-LAN firewall and vice versa for LAN-to-WAN.  Then set rule 1 to accept and state established enable to allow established connections to talk.

# Summary


# Commands

* `set firewall name <name> rule <rule num> description "<description>"` - set the description of what the rule is
* `set firewall name <name> rule <rule num> <dest, source> address <address>` - set the destination or source address a packet must be coming from for this rule to apply.
* `set firewall name <name> rule <rule num> action accept` - sets the action for this rule to accept the packet if the data matches
* `set firewall name <name> rule <rule num> <dest, source> port <port num>` - set the destination or source port a packet must be coming from for this rule to apply
  * `set firewall name <name> rule <num> dest port <port num>,<port num>` - Add multiple ports
* `set firewall name <name> rule <rule num> protocol <tcp, udp, or tcp_udp>` - set protocol a packet must use for this rule to apply
* `set firewall name <name> rule <rule num> state established enable` - enables established connections to pass traffic back and forth, but not initiate so that initiation of connections can be handled by more precise rules

* `show firewall name <name>` - shows firewall rules for named firewall
* `show zone-policy zone <name` - shows the zone policy for the named zone


# Reflection

