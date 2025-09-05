## Record any useful information on the configuration of your VM

## Lab Overview
Lab 2-1 Intro to Packet Tracer and Deploying Pinging Devices

Overview (not instructions)
* A brief (one sentence) summary describing what you did in the lab.
* Any commands or instructions that you found useful and will need to use again in the future.
* Any problems you ran into during the lab, and what troubleshooting steps you took to fix them.
* Individual labs will also contain specific items to include or questions to answer within your tech journal. You'll find them at the very end of this document.

***

## Objective
* Register for Cisco Network Academy account
* Deploy network devices in Packet Tracer
* Cable network devices together in Packet Tracer

***

## Summary:
### Part one:
In the lab today, we set up and made an account for Cisco Packet Tracer. This Cisco Packet Tracer lab focused on learning the fundamentals of deploying and cabling network devices in a simulated environment. We practiced using Packet Tracer's interface to deploy two 2960 switches and six PCs, then connected them using appropriate cable types. The lab taught us to use copper straight-through cables to connect PCs to switches via FastEthernet ports, with three PCs connected to each switch. We then linked the two switches together using a copper cross-over cable through their Gigabit0/1 ports, creating a basic two-switch network topology. Throughout the lab, we observed how link lights initially appear amber before turning green as the connections establish, which helped us understand network connectivity status indicators. This hands-on exercise provided practical experience with device selection, proper cabling techniques, and recognizing the difference between cable types used for various network connections.



***
## Any commands or instructions that I found useful and will need to use again in the future:
### Part one
* Device Deployment: Use the Device-Type Selection Box to navigate between device categories (top row) and specific devices (bottom row), then drag and drop devices into the workspace. The CTRL key shortcut allows you to deploy multiple instances of the same device without reselecting it each time.

* Cabling Process: Select cable type from the Connections category (lightning bolt icon), click on the source device to open the interface menu, select the appropriate port (like FastEthernet0), then click the destination device and select its corresponding port. The CTRL key also works for multiple cable deployments.

* Cable Selection Rules: Use copper straight-through cables for connecting different device types (PC to switch), and copper cross-over cables for connecting similar devices (switch to switch). Always cancel the CTRL selection mode by clicking the cancel indicator when finished.

* Interface Naming: Remember that PC interfaces are typically FastEthernet0, switch access ports are FastEthernet0/1, 0/2, etc., and switch uplink ports are often Gigabit0/1. Link lights will show amber initially then turn green when connections are established, which takes about a minute for switch-to-switch connections.
 
* IP Configuration in Packet Tracer: Access device configuration by clicking on the device, then navigate to Config tab → FastEthernet0 to manually assign IP addresses and subnet masks. This is essential for establishing network communication between devices.

* Command Line Access: Use the Desktop tab → Command Prompt to access the terminal interface on PC devices. This gives you access to networking diagnostic tools within the simulated environment.

* Ping Command: Use "ping [IP address]" to test connectivity between devices. The command sends 4 ICMP packets by default and shows replies if the connection is successful, making it a fundamental troubleshooting tool for verifying network connectivity.

* IP Addressing Scheme: When configuring multiple devices on the same network, use the same subnet mask (255.255.255.0) and IP addresses within the same network range (like 192.168.3.100 and 192.168.3.200) to ensure they can communicate. The ping test confirms that devices are properly configured and can reach each other across the network topology you've created.

***
## Any problems I ran into during the lab, and what troubleshooting steps I took to fix them:
* I actually didn't run into any problems for this lab. The two guys sitting next to me were able to answer any questions I had and it helped a lot.
***
## Questions and Concerns:
* Ginter you're doing great don't worry about the assignment mix-up