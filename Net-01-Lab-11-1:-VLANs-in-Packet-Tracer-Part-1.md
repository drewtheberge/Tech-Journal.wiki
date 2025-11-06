## Record any useful information on the configuration of your VM

## Lab Overview
Lab 11-1: VLANs in Packet Tracer Part 1

Overview (not instructions)
* Demonstrate  need and impact of  VLANs on networks
* Recognize the distinction between logical and physical switching
* Determine the difference between Trunk and Access ports
* Configure a switch to support multiple VLANs
* Configure switch access ports
* Configure switch trunk ports

***

## Objective
* Demonstrate understanding of VLAN uses and limitations and simple configuration of routing between VLANs

***

## Summary:
### Part one:
This lab introduced VLANs (Virtual Local Area Networks) by configuring three switches across multiple floors to segment traffic into separate logical networks (Engineering, Marketing, Accounting). You created VLANs on each switch, assigned ports to specific VLANs as access ports, configured trunk ports to carry multiple VLANs between switches, then verified that devices within the same VLAN could communicate across switches while devices in different VLANs remained isolated even on the same physical switch.
***
## Any commands or instructions that I found useful and will need to use again in the future:
### Part one
* VLAN Creation: Used Config → VLAN Database to create VLANs with specific numbers (10, 20, 30) and names (ENG, MKT, ACT)
* Access Port Configuration: Assigned individual FastEthernet ports to specific VLANs under Config → interface settings
* Trunk Port Configuration: Configured GigabitEthernet ports as trunk mode to carry multiple VLAN tags between switches
* VLAN Assignment: Set FastEthernet 0/1 to VLAN 10, Fa0/2 to VLAN 20, Fa0/3 to VLAN 30
* Trunk VLAN Selection: Added VLANs 10, 20, and 30 to trunk ports for inter-switch communication
* IP Addressing by VLAN: Assigned 192.168.10.x/24 for ENG, 192.168.20.x/24 for MKT, 192.168.30.x/24 for ACT
* Switch Interconnection: Used crossover cables to connect switches via configured trunk ports
* VLAN Isolation Testing: Verified that same-VLAN devices communicate across switches but different-VLAN devices cannot communicate
* Multi-Switch Trunking: Configured multiple trunk ports on middle switch (GigE 0/1 and 0/2) to connect to both upper and lower switches
***
## Any problems I ran into during the lab, and what troubleshooting steps I took to fix them:
* No problems
***
## Questions and Answers:
* No questions