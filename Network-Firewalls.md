# Overview

This page covers the process for creating zones and firewall rules as well as debugging firewalls using VyOS.  Details on other VyOS information can be found under [[VYOS]].  The network topology has not changed at all.  This page is all about modifying the firewalls `fw01-dillon` and `fw-mgmt-dillon`.

On `fw01-dillon` we have three interfaces, DMZ, LAN, and WAN which each need rules for how they connect to each other (six firewalls).  Similarly, on `fw-mgmt-dillon`, we have two interfaces, LAN and MGMT, which each need rules for how they connect to the other (two firewalls)

### fw01-dillon Firewalls

WAN to DMZ
DMZ to WAN
DMZ to LAN
LAN to DMZ
LAN to WAN
WAN to LAN

### fw-mgmt-dillon Firewalls

MGMT to LAN
LAN to MGMT


![image](https://github.com/dillondrum70/tech-journal/assets/70776550/90b6f64e-55b5-4bbe-b4f3-c627e69a14e4)

# Process

Start on `fw01-dillon`

1. Initialize firewalls
* Use `set zone-policy zone WAN interface eth0` and repeat this command for DMZ/eth1 and LAN/eth2 to set up the policy zones
* Use `set firewall name WAN-to-DMZ default-action drop` for each firewall (DMZ-to-WAN, LAN-to-WAN, etc.)

# Summary


# Commands


# Reflection

