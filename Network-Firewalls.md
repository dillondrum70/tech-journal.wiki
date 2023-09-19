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
* On LAN-to-WAN, accept all connections with rule 1 by using `action accept`
* On WAN-to-LAN, accept established conenctions with `action accept` and `set established enabled` so traffic can come through WAN but only if LAN initiated the connection

10. Create a rule for the destination address of `web01-dillon` using `dest address <address>`, port 80 with `dest port 80`, using tcp with `protocol tcp`, and `action accept` to allow http traffic from `web01-dillon` to LAN.

11. Enable SSH from `mgmt01-dillon` on port 22/tcp using the corresponding set firewall commands for protocol and destination port.  On this same rule, we set the source address to that of `mgmt01-dillon` and `action accept`.  This allows `mgmt01-dillon` to pass SSH traffic from the LAN to the DMZ only on port 22 and only from that address.  This limits who has SSH access across the network.

12. If we purposefully fail an SSH with an invalid username from `mgmt01-dillon` to `web01-dillon` then we can see the security event on wazuh.
* MAKE SURE that you have the correct time frame selected in the security events window and if the agent is disconnected, try restarting the `wazuh-agent` service on `web01-dillon`.

13. The last step is to handle traffic between MGMT and LAN.  Here we only have two interfaces so we have two firewalls. On LAN-to-MGMT:
* Set rule 1 to accept all established connections as per usual
* Create a rule with the destination address to wazuh and destination ports with 1514,1515 (tcp) to allow wazuh traffic
* Create a rule with destination address to wazuh and port 443/tcp to allow traffic from `mgmt01-dillon` on the LAN to wazuh
* Create a port with destination address to wazuh and destination port 22 to allow SSH traffic from LAN to wazuh

14. On MGMT-to-LAN:
* Set rule 1 to accept all established connections
* Create a rule that allows MGMT to initiate a connection to LAN with `set firewall name MGMT-to-LAN rule <num> dest address <address/netmask>` making sure the address is that of the network
* Create a similar rule as above but using the DMZ network address and netmask instead to allow MGMT to initiate connections to the DMZ.

Setting a source rule with the destination address of the network and nothing else allows any device on the current network (MGMT) to initiate a connection with any device on the destination network (DMZ) so this should be used somewhat carefully.

15. By the end of steps 13 and 14, you should be able to `wget http://172.16.50.3` to access `web01-dillon`, you should be able to ping `mgmt01-dillon`, but you should not be able to ping outside of the network through WAN because of the firewall rules.

# Summary

1. Initialize firewalls

2. Check for firewall logs with a test ping.

3. Create a rule for inbound HTTP traffic from WAN to DMZ for `web01-dillon`.

4. Accept established connections from DMZ to WAN.

5. Show information on the firewall rules and zones to check your work.

6. Set default actions on LAN to DMZ firewall and vice versa.

7. Determine how to enable wazuh through the firewall using message logs.

8. Enable traffic from DMZ to wazuh on port 1514,1515.

9. Accept all connections from LAN to WAN and established connections from WAN to LAN.

10. Allow HTTP traffic from `web01-dillon` to LAN.

11. Enable SSH from `mgmt01-dillon` on port 22/tcp to the DMZ.

12. Check firewall rules by failing an SSH login from `mgmt01-dillon` to `web01-dillon` and see the event on wazuh.

13. Set up MGMT to LAN with allow all established conenctions, wazuh destination for LAN, `mgmt01-dillon`, and allow SSH from LAN to wazuh.

14. Set up LAN to MGMT to allow all established conenctions, allow MGMT to initiate connection to LAN, and allow MGMT to initiate connections to DMZ.

15. Check you can wget the web server http address, ping `mgmt01-dillon`, and can't ping outside of WAN all from MGMT network.

# Commands

* `set firewall name <name> rule <rule num> description "<description>"` - set the description of what the rule is
* `set firewall name <name> rule <rule num> <dest, source> address <address>` - set the destination or source address a packet must be coming from for this rule to apply.
  *  * `set firewall name <name> rule <num> <dest, source> address <network address/netmask>` - references an entire network instead of a specific machine
* `set firewall name <name> rule <rule num> action accept` - sets the action for this rule to accept the packet if the data matches
* `set firewall name <name> rule <rule num> <dest, source> port <port num>` - set the destination or source port a packet must be coming from for this rule to apply
  * `set firewall name <name> rule <num> dest port <port num>,<port num>` - Add multiple ports
* `set firewall name <name> rule <rule num> protocol <tcp, udp, or tcp_udp>` - set protocol a packet must use for this rule to apply
* `set firewall name <name> rule <rule num> state established enable` - enables established connections to pass traffic back and forth, but not initiate so that initiation of connections can be handled by more precise rules

* `show firewall name <name>` - shows firewall rules for named firewall
* `show zone-policy zone <name` - shows the zone policy for the named zone


# Reflection

These firewall rules supply a network security admin with a lot of tight control over the network.  It is a sort of puzzle to find least privileges in a way that doesn't sacrifice security entirely but also doesn't hamper employees ability to do their jobs.  Having the LAN able to initiate any traffic with WAN is a huge security risk because employees could visit any site and compromise their computer.  

Once an attacker is on the LAN, they can try to get access to the DMZ, `mgmt01-dillon` for SSH privileges into the MGMT network, and more.  The firewalls have the huge benefit of logging all of these actions though.  Whenever an attacker moves across the network and gains more access, more security events are logged on wazuh which increases the likelihood that the breach will be spotted before the attacker reaches their goal and extracts data.

This was actually kind of fun because the firewall rules made so much sense working with VyOS and they add so much security.  Obviously, we can add more security controls on top of this to prevent a breach through something like the LAN.