## Record any useful information on the configuration of your VM

## Lab Overview
Lab 3-1 ARP Observation

Overview (not instructions)
* Observe Address Resolution Protocol operations and draw conclusions on how Layer 2 (MAC) and Layer 3 (IP) addresses interoperate.

## Goals:

* Understand how ARP is used between hosts on a LAN
* Recognize the basic flow of ARP
* Identify the role of broadcasts with ARP

***

## Objective
* Capture and Analyze an ARP Request

***

## Summary:
### Part one:
This lab focused on capturing and analyzing ARP (Address Resolution Protocol) traffic using Wireshark. I cleared the ARP cache, then captured the ARP request/reply process when pinging both local and remote systems to understand how devices discover MAC addresses on the network.


***
## Any commands or instructions that I found useful and will need to use again in the future:
### Part one
* Clear ARP Cache: "arp -d" or "netsh interface ip delete arpcache" to force new ARP requests
* View ARP Table: "arp -a" to see cached MAC address mappings
* ARP Filtering: addr == <IP_ADDRESS>
* Local vs Remote Comparison: Compare ARP behavior when pinging local LAN systems versus remote internet hosts (like 8.8.8.8)
* Packet Message Analysis: Identify "Who has [IP]? Tell [my_IP]" in requests and "IP is at [MAC_address]" in replies

***
## Any problems I ran into during the lab, and what troubleshooting steps I took to fix them:
* Obviously the only trouble I ran into was the work we couldn't do but other than that lab went well and questions were all answered
***
## Questions and Answers:
* I don't have any questions