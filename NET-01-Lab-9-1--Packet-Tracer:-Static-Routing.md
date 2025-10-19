## Record any useful information on the configuration of your VM

## Lab Overview
Packet Tracer: Static Routing

Overview (not instructions)
* Understand the limitations of routers to identify networks that are not directly connected
* Configure simple static routes to allow packets to cross multiple routers to a remote network

***

## Objective
* Observe and reflect the implications of internetworking when connecting multiple routers

***

## Summary:
### Part one:
This lab explored static routing by configuring routes on three routers to enable communication between multiple network segments. You discovered that routers cannot reach networks beyond their directly connected interfaces without routing information, then manually configured static routes on each router to specify paths to remote networks and verified connectivity between all PCs across the entire topology.
***
## Any commands or instructions that I found useful and will need to use again in the future:
### Part one
* Basic Connectivity Testing: Used ping to test local gateway and remote network reachability before and after configuring routes
* Router CLI Navigation: Accessed CLI, used "enable" for privileged mode, then "config terminal" to enter configuration mode
* Static Route Configuration: Used "ip route [destination_network] [subnet_mask] [next_hop_IP]" command to manually create routing entries
* Route Verification: Used "show ip route" command to display the routing table and verify configured static routes
* Exit Config Mode: Used "exit" command to leave configuration mode and return to privileged EXEC mode
* Next-Hop Logic: Identified appropriate next-hop router IP addresses for each destination network based on topology
* Multi-Router Configuration: Applied static routes on all three routers (R1, R2, R3) to create full network connectivity
* Routing Table Analysis: Interpreted routing table output showing directly connected networks (C) and static routes (S)

***
## Any problems I ran into during the lab, and what troubleshooting steps I took to fix them:
* I didn't run into any problems. Closest thing that happened was when I pinged to make sure everything worked, it failed on the first try and I got freaked out, but I remembered sometimes you have to do it twice and it worked.
***
## Questions and Answers:
* No questions