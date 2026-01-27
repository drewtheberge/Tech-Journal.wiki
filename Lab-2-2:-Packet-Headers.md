# Lab 2-2: Packet Headers

## NET 215-01 Tech Journal

## Week 2 - [January 21 & 24, 2025]

### Topics Covered

* OSI Model layer headers and their structure
* Raw byte analysis in Wireshark
* Ethernet header format and fields
* IPv4 header structure
* ARP protocol packet structure
* Packet padding and footer bytes

### Key Concepts

* **Packet Header**: Data prepended to a packet that contains control information for that layer
* **Raw Bytes**: The hexadecimal representation of actual data transmitted on the network
* **Ethernet Header**: Layer 2 header containing destination MAC, source MAC, and EtherType fields
* **IPv4 Header**: Layer 3 header containing source/destination IP addresses and protocol information
* **ARP (Address Resolution Protocol)**: Protocol used to map IP addresses to MAC addresses on a LAN
* **Padding**: Extra bytes added to meet minimum frame size requirements (Ethernet minimum is 64 bytes)

### Commands & Syntax

```
Wireshark Filter: Display specific protocols
```

**What it does**: Allows filtering packets by protocol type (e.g., ARP, ICMP, HTTP) in Wireshark

---

## Lab Work

### Lab Name: Lab 2-2: Packet Headers

### What we did:

* Opened packet capture files in Wireshark (tcipg.pcapng and switch_ping.pcapng)
* Analyzed raw bytes in the bottom-most window of Wireshark
* Examined Ethernet header structure and identified header fields
* Analyzed IPv4 header and its byte structure
* Investigated ARP response packets and their footer/padding
* Answered questions about header sizes and byte positions

### Key steps:

* Opened tcipg.pcapng capture file in Wireshark
* Located and examined the raw bytes window (bottom panel)
* Clicked on 'Ethernet II' line to highlight Ethernet header bytes
* Counted bytes and identified destination and source MAC address locations
* Clicked on 'Internet Protocol Version 4' header to view IPv4 header bytes
* Opened switch_ping.pcapng capture file
* Located ARP response packet (second packet in capture)
* Analyzed Ethernet footer and padding bytes in ARP response

### Results/observations:

**Ethernet Header Analysis (from tcipg.pcapng):**
* **How many bytes are included in the Ethernet header?**: 14 bytes
* **Which bytes represent the destination MAC?**: First 6 bytes (bytes 0-5)
* **Which bytes represent the source MAC?**: Next 6 bytes (bytes 6-11)
* **Last 2 bytes (bytes 12-13)**: EtherType field (indicates next layer protocol)

**IPv4 Header Analysis:**
* **How many bytes are included in the IPv4 header?**: 20 bytes (standard header with no options)

**Why is the Ethernet header the first bytes we see?**
* Because packets are built from top to bottom in the OSI model during transmission
* Ethernet (Layer 2) is the outermost layer, so its header appears first in the raw bytes
* This demonstrates the concept of encapsulation - each layer wraps the layer above it

**ARP Response Packet Analysis (from switch_ping.pcapng):**
* **How many bytes in the Ethernet header?**: 14 bytes
* **How many bytes in the Ethernet footer/padding?**: 18 bytes
* **Why is there footer/padding?**: Ethernet requires a minimum frame size of 64 bytes. The ARP response is only 46 bytes (14 byte Ethernet header + 28 byte ARP message + 4 byte CRC), so 18 bytes of padding are added to meet the 64-byte minimum

---

## Notes & Questions

* The raw bytes view in Wireshark shows the actual data transmitted on the wire
* Headers are read from left to right, top to bottom in hexadecimal format
* Ethernet minimum frame size is 64 bytes (including 4-byte CRC)
* Padding bytes are typically zeros added to small packets
* Understanding byte-level structure is crucial for deep packet analysis and troubleshooting
* EtherType values: 0x0800 = IPv4, 0x0806 = ARP, 0x86DD = IPv6
* Being able to read raw packet data helps identify malformed packets or protocol issues