## Record any useful information on the configuration of your VM

## Lab Overview
Lab 4-1 Observing ARP in Packet Tracer

Overview (not instructions)
* In this lab, you will use Packet Tracer to simulate a small network consisting of 4 computers and a switch.  You will examine the address table of the switch and ARP tables of the computers. Then you will initiate some communication between the machines and watch the frames.  Analysis of the frame contents will help understand how ARP and Ethernet work

***

## Objective
* To become familiar with Cisco's network emulator tool - Packet Tracer
* To gain some more exposure to Address Resolution Protocol and Ethernet and develop a deeper understanding of the relationship between these two protocols

***

## Summary:
### Part one:
This Packet Tracer lab simulated a basic network with 4 PCs connected to a switch to understand ARP and Ethernet protocols. I built the topology, assigned IP addresses on the same network (10.10.10.x), then examined how devices learn MAC addresses through ARP tables and how the switch builds its MAC address table as communication occurs between the PCs.

***
## Any commands or instructions that I found useful and will need to use again in the future:
### Part one
* ARP Table Inspection: Use "arp -a" in PC command prompt to view ARP cache entries
* Switch CLI Access: Click switch → CLI tab, use "enable" to reach Switch# prompt, "exit" to return from config mode
* MAC Address Table: Use "show mac-address-table" command to see learned MAC addresses and their associated ports
* IP Configuration: Access Config tab → FastEthernet0 to assign IP addresses with 255.255.255.0 netmask
* Connectivity Testing: Use "ping [IP_address]" to test communication and trigger ARP learning
* Network Topology: Use straight-through Ethernet cables to connect PCs to switch FastEthernet ports (Fa0/10, Fa0/11, etc.)

***
## Any problems I ran into during the lab, and what troubleshooting steps I took to fix them:
* I only ran into one issue when I tried doing the table but when I tried getting my Mac address and ports to show, they didn't show up. This is because I tried skipping the part where I had to ping all my pc's to make sure the ip's and mac addresses worked. Turns out I needed to do that.
***
## Questions and Answers:
* I have no Questions