## Record any useful information on the configuration of your VM

## Lab Overview
Lab 2-2 Observing LAN Activity

Overview (not instructions)
* A brief (one sentence) summary describing what you did in the lab.
* Any commands or instructions that you found useful and will need to use again in the future.
* Any problems you ran into during the lab, and what troubleshooting steps you took to fix them.
* Individual labs will also contain specific items to include or questions to answer within your tech journal. You'll find them at the very end of this document

***

## Objective
* Observe a simple capture - Ping the Default Gateway 
* Observe a simple capture - Ping outside LAN IP addresses

***

## Summary:
### Part one:
This lab used Wireshark to capture and analyze ping traffic to the default gateway. I identified the gateway IP using system commands, then captured the ping packets with Wireshark while pinging that address. The analysis focused on examining the ICMP request and response packets to record the MAC addresses and understand how your workstation communicates with the router at the hardware level.

### Part two: 
This lab involved capturing ping traffic to a remote host (outside your local network) using Wireshark. I pinged a remote IP address while capturing packets, then analyzed the ICMP traffic to compare MAC addresses with the previous default gateway ping, demonstrating how remote communication still goes through your local router.


***
## Any commands or instructions that I found useful and will need to use again in the future:
### Part one
* Network Discovery: Use "ipconfig /all" (Windows) or "ip route show" (Linux) to find your default gateway IP address.

* Wireshark Workflow: Start capture on Ethernet interface, run your ping command, then stop capture immediately after ping completes.

* Packet Filtering: Use "ICMP" in the Wireshark display filter to isolate ping traffic from other network activity.

Analysis: Click on individual ICMP Request and Response packets to examine source/destination MAC addresses and understand Layer 2 vs Layer 3 addressing.
### Part two
* Remote Ping: Use "ping [remote_IP_address]" to test connectivity to hosts outside your network
* Wireshark ICMP Filtering: Continue using "ICMP" display filter to isolate ping packets
* MAC Address Comparison: Examine source/destination MAC addresses in both request and response packets to see routing behavior
* Remote vs Local Analysis: Compare MAC addressing patterns between local gateway pings and remote host pings to understand how traffic flows through your default gateway
***
## Any problems I ran into during the lab, and what troubleshooting steps I took to fix them:
I struggled to find out where to find the mac address on wireshark but thankfully I figured it out eventually with the help of the people sitting next to me.
***
## Questions and Answers:
* I do not have any questions. Thank you!