# Overview
Welcome to the wiki! Here is where I will put all of my work for NET-150

This page will also serve as a study guide for my final exam
# OSI Model

## Layers 1-4
### Devices - OSI layer, function, configurations needed, etc.
- Hub
  - 1
  - send packets to every device connected
  - none
- Switch
  - 2
  - send packets to intended MAC address
  - for vlan
- Multilayer Switch
  - 2 and 3
  - send packets on layer 1 and 2
- Router
  - 3
  - send packets to intended IP address
### Addresses/configuration
#### What does a MAC address look like
- 6 pairs of hex
- first 3-manufacturerer
- second 3-individual
- 48 bits
#### What does an IPv4 address look like
- 4 sets dotted decimal
- 32 bits
- subnet mask-amount dedicated to network ID
- the rest-host ID
- private ranges
  - 192.168.0.0/16
  - 17.16.0.0/12
  - 10.0.0.0/8
<img src="https://github.com/user-attachments/assets/1cd63785-ddf3-463d-9cf2-106a24cbc1c1" />

## Switches and Routers
- Network topologies
  - star-connected centrally
  - mesh-connected to each other
  - bus-connected to same line
## MAC Address Tables
- used on switches
- keeps track of devices connected
## Routing tables
- used on routers
- keeps track of devices connected (sometimes multiple layers in)
## Default gateway
- facilitates traffic in and out of network
## Static vs dynamic routing
- Static
  - slow
  - okay for small networks
- Dynamic
  - quicker
  - protocols
  - better for larger networks
## Wireless routing
### Wireless networking terms
- SSID-network name
- Access Point-connect to wlan
- Channel-specific freq. connecting to
- WPA2-most common security prototcol for wifi
- DHCP-gives out IP to device that asks

# Commands

## Function and appearance of ipconfig and ipconfig /all
- ipconfig
  - simple
  - ip
  - subnet mask
  - gateway
- /all
  - more stuff
  - MAC
## Function and appearance of ping
- test connection with ICMP packets
- gives data about packet (latencency, size, etc.)
## Function and appearance of tracert
- consecutive pings with increasing ttl
- traces route of IP connection
## Function and appearance of nslookup
- looks up domain for ip in or ip for domain in
- queries dns server or cache

# Protocols
- ICMP-ping
- ARP-connects IP to MAC
- DHCP-gives IP to device on network
- HTTP-unsecured website protocol
- RIPv2-dynamic routing protocol that uses hops
- OSPF-dynamic routing protocol that uses shortest path
- IGP vs EGP
  - IGP-inside an organization's network
  - EGP-outside

# Security

## CIA foundations
- Confidentiality - making sure only people supposed to know know
## Firewall
- rules to block or allow content in/out of the network
## IDS vs IPS
- IDS - only tracks and reports
- IPS - stops threats

# Packet Tracer

## Connect PCs to switches
- give IP addresses to PCs
- connect PCs to switch with normal ethernet
## Connect switches to routers
- give IP addresses to PCs & router
- add default gateway to PCs
- connect with regular ethernet
## Connect routers to routers
- crossover or serial
- give each IP
- use static routing or dynamic
## Configure router interfaces (router port enabled, IP address, subnet mask)
- enable port (important)
- add IP address
- add subnet mask (make sure it is the correct one)
## Configure PCs/host devices (IP address, subnet mask, default gateway)
- make default gateway router interface IP
- set same subnet mask as router
- set unused IP
- repeat
## PDU vs ping
- PDU-container for data (packet/frame)
- ping-data (see above)
## Configure switch ports with VLANs (trunk vs access port, assign VLAN number)
- add vlan names and numbers to database
- set desired endpoint ports to vlan (access)
- set next device port as trunk and assign vlans over that port
## Configure wireless router and join to laptop
- week 8-11 or something
    Troubleshooting methodology and approaches
- use divide and conquer

