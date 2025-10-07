## Record any useful information on the configuration of your VM

## Lab Overview
Lab 6-2 Classful Subnetting

Overview (not instructions)
* 

***

## Objective
* Show the successful transmission of a PDU from Joyce1 to Skiff1 and SkiffLast to JoyceLast.  Make sure to Capture the PDU List showing these successes in a screenshot that captures your entire PT window to include the PDU list (make sure to label your diagram with your name)
* Show the successful transmission of a PDU from Foster1 to Skiff1 and Foster Last to SkiffLast in a screenshot that captures your entire PT window to include the PDU list (make sure to label your diagram with your name)
* Technical Journal.  Make sure to reflect on this lab, your difficulties with it and those new items covered to include configuration specifics of classful subnetting, RIP, Serial Connections and any IOS commands you experimented with. 

***

## Summary:
### Part one:
This lab involved building a three-network topology from scratch using classful /27 subnetting to create separate networks for Joyce, Foster, and Skiff locations. I configured three ISR routers with serial connections between them, implemented RIP routing protocol to enable route communication, and tested connectivity by sending PDUs between PCs across all three networks.
***
## Any commands or instructions that I found useful and will need to use again in the future:
### Part one
* Classful Subnetting: Used /27 subnet mask (255.255.255.224) to create separate network segments (192.168.1.0/27, 192.168.1.32/27, 192.168.1.64/27)
* Router Module Installation: Added network modules to ISR routers for additional interface support
* Serial Link Configuration: Connected routers using serial cables and configured serial interfaces for WAN connections
* RIP Configuration: Implemented RIP (Routing Information Protocol) on routers to automatically share routing tables between networks
* PDU Testing: Used Packet Tracer's PDU tool to test end-to-end connectivity between PCs on different networks
* Router Interface Setup: Configured both FastEthernet interfaces for LAN connections and serial interfaces for router-to-router links
* IOS Commands: Experimented with router CLI commands for interface configuration and routing protocol setup
* Full Topology Testing: Verified complete network connectivity across all three networks through multiple PDU transmissions

***
## Any problems I ran into during the lab, and what troubleshooting steps I took to fix them:
* When I was connecting the Serial DCE wire, It was not working at first and I had to change the serial 0/1/0 to fix it. Was not a hard fix. 
***
## Questions and Answers:
* I don't have any questions.