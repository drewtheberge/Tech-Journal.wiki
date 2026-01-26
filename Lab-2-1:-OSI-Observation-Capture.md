# Lab 2-1: OSI Observation Capture

## NET 215-01 Tech Journal

## Week 2 - [January 27 & 30, 2026]

### Topics Covered

* MAC addresses and their role in LAN communication
* ARP (Address Resolution Protocol) communication
* Wireshark packet capture and traffic analysis
* OSI model layer headers (Ethernet, IPv4, ICMP)
* Network troubleshooting with ping

### Key Concepts

* **MAC Address**: A unique hardware identifier assigned to network interface cards (NICs) for communication at Layer 2 (Data Link layer)
* **ARP (Address Resolution Protocol)**: Maps IP addresses to MAC addresses on a local network
* **Wireshark**: Network protocol analyzer used to capture and examine network traffic in real-time
* **OSI Model**: Seven-layer framework that describes network communication (focus on Layers 2-4 in this lab)
* **ICMP (Internet Control Message Protocol)**: Used by ping to test network connectivity

### Commands & Syntax

```
ipconfig /all
```

**What it does**: Displays detailed IP configuration information on Windows systems, including MAC addresses, IP addresses, and gateway information

```
ping [ip_address]
```

**What it does**: Sends ICMP Echo Request packets to test connectivity to a network host

```
arp -d
```

**What it does**: Clears the ARP cache on Windows systems

---

## Lab Work

### Lab Name: Lab 2-1: OSI Observation Capture

### What we did:

* Captured network traffic while pinging the default gateway (192.168.1.250)
* Cleared ARP cache and captured traffic pinging external IP addresses
* Analyzed ICMP packets and examined packet headers in Wireshark
* Identified MAC addresses for devices on the local network
* Mapped packet structure to OSI model layers

### Key steps:

* Opened command prompt and ran `ipconfig /all` to identify default gateway
* Launched Wireshark and started capture on Ethernet interface
* Executed ping commands to various destinations (gateway, external IP, neighbor PC)
* Stopped capture and analyzed packet details
* Examined Ethernet header, IPv4 header, and ICMP header fields
* Identified MAC addresses for source and destination devices
* Observed ARP protocol resolving IP addresses to MAC addresses

### Results/observations:

* Successfully captured ICMP Echo Request and Echo Reply packets
* Identified workstation NIC MAC address and default gateway MAC address
* Observed that when pinging external IPs, destination MAC is always the gateway's MAC
* Gateway router handles forwarding packets to external networks
* Captured neighbor's PC MAC address via ARP (even if ping failed due to firewall)
* Identified EtherType field in Ethernet header indicates next layer protocol
* Protocol field in IPv4 header specifies upper layer protocol (1=ICMP, 6=TCP, 17=UDP)
* First 6 bytes of packet contain destination MAC address (Layer 2 addressing)

---

## Notes & Questions

* Keep VM credentials handy for future labs
* MAC addresses only work within the same LAN segment
* ARP is only used for IP-to-MAC resolution on the local network
* When pinging external IPs, destination MAC is always the gateway's MAC
* Wireshark shows encapsulation: each layer adds its own header
* Understanding packet structure is fundamental for network troubleshooting and security analysis