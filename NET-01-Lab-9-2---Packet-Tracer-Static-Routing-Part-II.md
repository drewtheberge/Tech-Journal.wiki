## Record any useful information on the configuration of your VM

## Lab Overview
Packet Tracer Static Routing Part II

Overview (not instructions)
* Observe the need for routing tables when interconnecting multiple networks across multiple routers
* Understand the components that  must be included in a routing table entry
* Use static route entries to configure routing tables when connecting two or more routers

***

## Objective
* Configure two routers and multiple subnets using static routes.

***

## Summary:
### Part one:
This lab involved designing a complete VLSM subnetting scheme for a small business using the 154.103.16.0/21 address space, then building and configuring a two-site network in Packet Tracer. You calculated appropriate subnet sizes for four departments (SalesWest, FinanceWest, SalesEast, FinanceEast) plus a router-to-router link, built the topology with switches and routers connected via serial cable, then configured static routes to enable communication between the West and East sites.
***
## Any commands or instructions that I found useful and will need to use again in the future:
### Part one
* VLSM Calculation: Determined subnet sizes based on host requirements (300, 200, 100, 50 users) using 154.103.16.0/21 address space
* Subnet Table Creation: Documented network addresses, subnet masks, usable IP ranges, and default gateway addresses for each subnet
* Serial Connection Setup: Used Serial DTE cable to connect routers for WAN link (192.168.0.1/30 point-to-point network)
* Static Route Configuration: Applied "ip route" commands on both East and West routers to create paths to remote networks
* Ping Analysis: Explained the step-by-step process of how packets traverse routers when pinging across sites
* Cross-Site Testing: Verified connectivity between corresponding departments on different sites (SalesWest to SalesEast, FinanceWest to FinanceEast)
* Route Documentation: Recorded all static route commands entered on each router for configuration reference
* Multi-Network Topology: Built complete network with 4 departmental LANs plus 1 WAN link spanning two geographic locations

***
## Any problems I ran into during the lab, and what troubleshooting steps I took to fix them:
* I didn't run into any problems!
***
## Questions and Answers:
* I have no questions