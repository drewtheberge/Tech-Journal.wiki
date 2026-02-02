# Lab 3-1: ARP Observation Lab

## NET 215-01 Tech Journal

## Week 3 - [February 3 & 6, 2026]

### Topics Covered

* Address Resolution Protocol (ARP) operations
* Layer 2 (MAC) and Layer 3 (IP) address interoperability
* ARP request and reply packet structure
* Broadcast vs unicast communication
* ARP cache management

### Key Concepts

* **ARP (Address Resolution Protocol)**: Protocol used to map IP addresses (Layer 3) to MAC addresses (Layer 2) on a local network
* **ARP Request**: Broadcast message asking "Who has this IP address?"
* **ARP Reply**: Unicast message responding "I have that IP, and here's my MAC address"
* **Broadcast MAC Address**: ff:ff:ff:ff:ff:ff - sent to all devices on the local network
* **ARP Cache**: Temporary storage of IP-to-MAC address mappings to reduce network traffic
* **Unicast**: Communication sent to a specific single destination

### Commands & Syntax

```
ip route
```

**What it does**: Displays the routing table on Linux systems, showing default gateway and network routes

```
ip neigh flush all
```

**What it does**: Clears the ARP cache on Linux systems (may require sudo privileges)

```
arp -a
```

**What it does**: Displays the current ARP cache entries on Windows/Linux systems

```
ping [ip_address]
```

**What it does**: Sends ICMP Echo Request packets to test connectivity and trigger ARP resolution

---

## Lab Work

### Lab Name: Lab 3-1: ARP Observation Lab

### What we did:

* Opened terminal on Kali Linux VM
* Identified default gateway using `ip route` command
* Flushed ARP cache to start with clean slate
* Captured ARP traffic in Wireshark while pinging instructor's workstation
* Analyzed ARP request (broadcast) and ARP reply (unicast) packets
* Examined source and destination MAC addresses in both packets
* Pinged Google's DNS server (8.8.8.8) and observed ARP behavior
* Compared ARP operations for local vs external destinations

### Key steps:

* Ran `ip route` to identify default gateway IP address
* Used `ip neigh flush all` (with sudo) to clear ARP cache
* Started Wireshark packet capture on network interface
* Pinged instructor's workstation (192.168.1.100) from Kali VM terminal
* Stopped capture and filtered for ARP packets
* Analyzed ARP broadcast request and unicast reply packets
* Recorded source and destination MAC addresses from both packets
* Identified messages in ARP request and reply fields
* Flushed ARP cache again and pinged 8.8.8.8
* Observed ARP behavior when communicating with external networks

### Results/observations:

**Part I - ARP Request Analysis:**
* **ARP Broadcast to find Instructor's MAC address:**
  * Source MAC address: [Your Kali VM's MAC address - found in Ethernet header]
  * Destination MAC address: ff:ff:ff:ff:ff:ff (broadcast address)
  * This is a broadcast because the requesting device doesn't know the target's MAC yet

**ARP Reply from Instructor's workstation:**
* **ARP Reply back to your computer:**
  * Source MAC address: [Instructor's workstation MAC - 192.168.1.100's MAC]
  * Destination MAC address: [Your Kali VM's MAC address]
  * This is a unicast because the instructor's workstation knows exactly who asked

**Messages in ARP packets:**
* **ARP Request message**: "Who has [192.168.1.100]? Tell [your IP address]"
* **ARP Reply message**: "[192.168.1.100] is at [Instructor's MAC address]"

**Part II - Pinging Google DNS (8.8.8.8):**
* **What do you see in the ARP request and reply?**
  * ARP request is sent to find the default gateway's MAC address (not Google's)
  * ARP reply comes from the default gateway
  * No ARP request is sent for 8.8.8.8 directly because it's not on the local network
  
* **Explanation**: When pinging an external IP address like 8.8.8.8, your computer knows it's not on the local subnet. Instead of trying to ARP for Google's MAC address (which would fail), it ARPs for the default gateway's MAC address. The gateway/router will then forward the packet to the internet. This demonstrates that ARP only works within a local network segment - routers separate broadcast domains.

---

## Notes & Questions

* ARP only works on the local network (same subnet) - it doesn't cross routers
* ARP requests are always broadcasts (ff:ff:ff:ff:ff:ff) because the sender doesn't know the target's MAC
* ARP replies are always unicasts because the replier knows who asked
* Devices cache ARP results to minimize broadcast traffic on the network
* ARP cache entries typically expire after a few minutes of inactivity
* For external destinations, devices ARP for the gateway's MAC, not the final destination's MAC
* Understanding ARP is crucial for network troubleshooting and security (ARP spoofing/poisoning attacks)
* The broadcast domain is limited by routers - ARP cannot cross Layer 3 boundaries