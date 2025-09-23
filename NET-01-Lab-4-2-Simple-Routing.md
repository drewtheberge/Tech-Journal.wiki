## Record any useful information on the configuration of your VM

## Lab Overview
Lab 4-2 Simple Routing 

Overview (not instructions)
* Observe the Layer 2 header changes as a packet crosses a router
* Recognize the role of the default gateway

***

## Objective
* Configure and observe a simple routed network

***

## Summary:
### Part one:
This lab configured a routed network with 3 PCs connected to a multilayer switch acting as their gateway. I assigned IP addresses from different subnets (192.168.1.x, 192.168.2.x, 192.168.3.x) to each PC, configured their default gateways, and set up the corresponding switch interfaces to enable inter-network communication.

### Part two: 
 Used Packet Tracer's simulation mode to observe how packets change at Layer 2 as they cross the router. I filtered for ICMP traffic, pinged between PCs on different networks, and analyzed how MAC addresses change as packets enter and leave the multilayer switch during routing.

***
## Any commands or instructions that I found useful and will need to use again in the future:
### Part one
* IP Configuration: Access Config tab → FastEthernet0 to assign IP addresses and subnet masks to PCs
* Gateway Setup: Use Config tab → Settings to configure default gateway addresses on each PC
* Switch Interface Configuration: Configure FastEthernet interfaces on multilayer switch with gateway IP addresses
* Cross-Network Testing: Use "ping [remote_IP]" to test connectivity between different subnets
### Part two
* Simulation Mode Activation: Click simulation button and use "Edit Filters" to select ICMP protocol only
* Packet Step-Through: Use ►| button to advance packets through the network one step at a time
* Layer 2 Analysis: Click on packets at the multilayer switch to examine MAC address changes
* Detail Inspection: Use Inbound/Outbound tabs to compare Layer 2 headers as packets traverse the router
***
## Any problems I ran into during the lab, and what troubleshooting steps I took to fix them:
* No problems at all
***
## Questions and Answers:
* No questions