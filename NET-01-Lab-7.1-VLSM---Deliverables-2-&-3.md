## Record any useful information on the configuration of your VM

## Lab Overview
Lab 7-1 VLSM Deliverables 2 & 3

Overview (not instructions)


***

## Objective
* Using your chart from Deliverable 1, build this network from scratch in Packet Tracer (first host is the subnet gateway).
* Screen Capture the below PDU Tests in one image.  
* Accounting First to Sales First
* Sales Last to Manufacturing Last
* HR First to Engineering First
* Engineering Last to Sales Last 
* HR Last to Accounting Last

***

## Summary:
### Part one:
This VLSM (Variable Length Subnet Masking) lab involved designing and building a multi-divisional corporate network for PPC using the 172.16.0.0/16 private address space. You created separate subnets for North American divisions (Sales, HR, Accounting) and Mumbai divisions (Manufacturing, Engineering) based on their specific host requirements, connected them through a central router in North America and Mumbai, then tested connectivity between all divisions using PDUs.

***
## Any commands or instructions that I found useful and will need to use again in the future:
### Part one
* VLSM Subnetting: Calculated appropriate subnet sizes based on host requirements (Sales=1200, Manufacturing=612, Engineering=31, Accounting=24, HR=10)
* Subnet Design: Allocated subnets efficiently starting with largest networks first to minimize address waste
* Router Configuration: Configured Gigabit and Serial interfaces on multiple routers (ER4331 routers) for inter-division connectivity
* Gateway Assignment: Set first usable host address in each subnet as the gateway for that division
* Multi-Router Topology: Connected routers using serial links (Se0/1/0) and configured routing between North American and Mumbai sites
* PDU Testing: Verified end-to-end connectivity across all divisions using Packet Tracer's PDU tool
* Network Documentation: Created subnetting chart showing network addresses, usable host ranges, and broadcast addresses for each division
* IP Assignment: Configured PCs with appropriate IP addresses within their respective subnets and correct gateway addresses

***
## Any problems I ran into during the lab, and what troubleshooting steps I took to fix them:
* No problems
***
## Questions and Answers:
* I don't have any questions