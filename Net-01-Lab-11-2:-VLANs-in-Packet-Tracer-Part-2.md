## Record any useful information on the configuration of your VM

## Lab Overview
Lab 11-2: VLANs in Packet Tracer Part 2

Overview (not instructions)
* Configure inter-vlan routing on a multi-layer switch
* Research what is router on a stick
* How to implement router on a stick in Packet Tracer

***

## Objective
* Demonstrate understanding of VLAN uses and limitations and simple configuration of routing between VLANs

***

## Summary:
### Part one:
This lab implemented Router-on-a-Stick configuration to enable inter-VLAN routing using a single router interface with sub-interfaces. Building on the previous VLAN lab, you configured the 3rd Floor Switch's GigabitEthernet port as a trunk, connected it to the router's FastEthernet interface, then created virtual sub-interfaces on the router for each VLAN (10, 20, 30) with appropriate IP addresses and encapsulation, allowing devices on different VLANs to communicate through the router.
***
## Any commands or instructions that I found useful and will need to use again in the future:
### Part one
* Trunk Port on Switch: Changed GigabitEthernet0/1 on 3rd Floor Switch to trunk mode in Config tab
* Router Connection: Connected router FastEthernet0/0 to switch GigabitEthernet0/1 using straight-through cable
* CLI Navigation: Used CLI mode, typed "enable" for privileged mode, navigated using "exit" to reach proper prompt level (Router# vs Router>)
* Sub-Interface Creation: Used "interface FastEthernet0/0.10" command to create virtual sub-interfaces for each VLAN
* 802.1Q Encapsulation: Applied "encapsulation dot1Q [VLAN_number]" without native flag to configure VLAN tagging
* Remove Native Setting: Used "no encapsulation dot1Q 10 native" to fix encapsulation configuration errors
* Sub-Interface IP Assignment: Configured "ip address 192.168.10.1 255.255.255.0" on each sub-interface matching VLAN gateway addresses
* Configuration Mode: Used "config t" to enter configuration mode for sub-interface setup
* Inter-VLAN Testing: Verified cross-VLAN communication by pinging between devices on different VLANs (ENG-PC1 to ACT-PC3)
***
## Any problems I ran into during the lab, and what troubleshooting steps I took to fix them:
* Lots of problems. My lab just wouldn't work, so I gave up and moved to the next assignment. Part one was more important.
***
## Questions and Answers:
* No questions