## Record any useful information on the configuration of your VM

## Lab Overview
Lab 3-2 Exploring Broadcast Domains

Overview (not instructions)
* Understand broadcast domains on a layer 2 LAN

## Goals:

* Observe and explain the importance of ARP and layer 2 broadcasts
* Understand the limitations of layer 2 LANs 
* Introduce the need for "routing" to connect LANs
* Observe the impact on layer 2 headers (MAC Addresses) as packets cross from one LAN to another

***

## Objective
* Analyze Traffic to a Remote Network (different LAN)
* Examine both sides of a ping
* Capture both sides of the ping request

***

## Summary:
### Part one:
Analyzed ICMP traffic to Google's DNS server (8.8.8.8) to examine MAC addresses in remote network communication. The source MAC was identified as a Juniper Networks device (likely my router/gateway) rather than Google's actual server.

### Part two: 
Attempted to ping a Ari's IP address and analyze the local network traffic, but Windows Firewall blocked the ICMP packets preventing successful analysis of the MAC address.

### Part three:
Tried to capture ping traffic from both sender and receiver perspectives simultaneously to compare how MAC addresses appear on each side, but firewall issues again prevented complete analysis.

***
## Any commands or instructions that I found useful and will need to use again in the future:
### Part one
* ping 8.8.8.8 (Example) to analyze internet-bound traffic
### Part two
* Get classmate's IP and use "ping [partner_IP]" for local network testing
### Part three
* Run Wireshark on both source and destination computers at the same time
* Examine Data Link Layer headers to identify source/destination hardware addresses
* Compare MAC addressing patterns between remote vs local network communication
*  Understand when Windows Firewall blocks ICMP between local systems
***
## Any problems I ran into during the lab, and what troubleshooting steps I took to fix them:
* The firewall was a big problem with this lab because it didn't allow us to do most the steps when it came to pinging our classmates systems
***
## Questions and Answers:
* I don't have any questions