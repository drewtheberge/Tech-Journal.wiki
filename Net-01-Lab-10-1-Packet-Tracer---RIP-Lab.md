## Record any useful information on the configuration of your VM

## Lab Overview
Lab 10-1 Packet Tracer - RIP Lab

Overview (not instructions)
* This Packet Tracer lab has been provided to help you gain a better understanding of how to configure and troubleshoot RIP version 2 in this lab we will configure a basic lab topology, enable RIPv2 on the routers and configure them to advertise their networks.

***

## Objective
* Review basic router and switch configuration.
* Enable RIPv2 on a router.
* Advertise networks using RIPv2.
* Observe and inspect RIPv2 Packets

***

## Summary:
### Part one:
This lab introduced RIP (Routing Information Protocol) version 2 as a dynamic routing protocol, replacing static routes from the previous lab. You configured RIPv2 on all three routers by enabling the protocol and advertising directly connected networks, allowing routers to automatically learn about remote networks through periodic routing updates. The lab concluded by using simulation mode to observe and analyze RIPv2 packets being exchanged between routers every 30 seconds.

***
## Any commands or instructions that I found useful and will need to use again in the future:
### Part one
* Enable RIP: Used "router rip" command in config mode to enter RIP configuration mode
* Specify RIP Version: Used "version 2" command to enable RIPv2 instead of the older RIPv1
* Network Advertisement: Used "network [network_address]" commands to advertise directly connected networks
* Routing Table Verification: Used "show ip route" to view dynamically learned routes (marked with R for RIP)
* Exit Config Mode: Used "exit" command to leave router configuration mode
* Simulation Mode Analysis: Switched to simulation mode and filtered for RIP protocol to observe routing updates
* RIP Packet Inspection: Examined RIPv2 packet details including advertised networks, metrics (hop counts), and next-hop information
* Event List Navigation: Used Capture/Forward button to step through RIP update broadcasts between routers
* PDU Detail Analysis: Clicked info boxes and viewed Inbound PDU Details to examine RIPv2 protocol section contents
***
## Any problems I ran into during the lab, and what troubleshooting steps I took to fix them:
* No problems
***
## Questions and Answers:
* No questions