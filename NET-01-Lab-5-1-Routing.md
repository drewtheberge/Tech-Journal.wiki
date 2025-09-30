## Record any useful information on the configuration of your VM

## Lab Overview
Lab 5-1 Routing

Overview (not instructions)
* Configure a network
* Observe the Layer 2 header changes as a packet crosses a router
* Recognize the role of the default gateway

***

## Objective
* Configure and observe a simple routed network

***

## Summary:
### Part one:
Built a three-network topology using a router with added Fast Ethernet modules to connect laptops across different subnets. I powered off the router to install PT-ROUTER-NM-1CFE modules, configured IP addresses on router interfaces for three separate networks, assigned IPs and default gateways to laptops, then tested connectivity between networks.

### Part two: 
Used Packet Tracer's sniffer tool to capture and analyze traffic between laptops on different networks. I placed the sniffer between the switch and router to observe packet details, then compared the results when replacing the switch with a hub to understand broadcast domain differences.

***
## Any commands or instructions that I found useful and will need to use again in the future:
### Part one
* Router Module Installation: Physical tab → power off router → drag PT-ROUTER-NM-1CFE modules to empty slots → power on
* Router Interface Configuration: Configure FastEthernet 0/0, 1/0, and 2/0 with IP addresses for three separate networks
* Laptop IP Setup: Assign IP addresses, subnet masks, and default gateways matching their respective network segments
* Cross-Network Testing: Use "ping [remote_IP]" to verify routing between different subnets
* Troubleshooting: Verify IP configurations, gateway settings, and router interface status if pings fail
### Part two
* Sniffer Deployment: Place sniffer device between switch and router to capture inter-network traffic
* Traffic Analysis: Ping bidirectionally and examine captured packet information in sniffer GUI
* Hub vs Switch Comparison: Replace switch with hub and observe differences in broadcast behavior and packet visibility
* Packet Inspection: Analyze MAC and IP address details in captured frames
***
## Any problems I ran into during the lab, and what troubleshooting steps I took to fix them:
* I didn't troubleshoot before asking for help. I should have tried different wires
***
## Questions and Answers:
* I don't have any questions