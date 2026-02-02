# Lab 3-2: MAC OUI and MAC Spoofing Lab

## NET 215-01 Tech Journal

## Week 3 - [February 3 & 6, 2026]

### Topics Covered

* MAC address structure and Organization Unit Identifier (OUI)
* MAC address vendor identification
* MAC address spoofing techniques
* Using macchanger tool in Kali Linux
* Security implications of MAC spoofing

### Key Concepts

* **MAC Address OUI (Organizationally Unique Identifier)**: The first 24 bits (3 bytes) of a MAC address that identify the manufacturer/vendor of the network device
* **MAC Address Spoofing**: Changing a device's MAC address to impersonate another device or hide identity
* **Burned-in Address**: The permanent MAC address assigned by the manufacturer and stored in ROM
* **macchanger**: Linux command-line tool used to view and modify MAC addresses
* **IEEE OUI Database**: Registry maintained by IEEE that maps OUI values to manufacturers

### Commands & Syntax

```
ip route show
```

**What it does**: Displays the routing table on Linux systems, showing default gateway and routes

```
macchanger --help
```

**What it does**: Shows help information and available options for the macchanger tool

```
macchanger -s eth0
```

**What it does**: Shows the current/permanent MAC address of the specified network interface (eth0)

```
sudo macchanger -m xx:xx:xx:de:fa:ce eth0
```

**What it does**: Changes the MAC address of eth0 to the specified address (requires sudo privileges)

---

## Lab Work

### Lab Name: Lab 3-2: MAC OUI and MAC Spoofing Lab

### What we did:

**Part 1: Organization Unit Identifier (OUI)**
* Looked up default gateway IP address using `ip route show`
* Started Wireshark capture on Kali VM
* Pinged default gateway to generate traffic
* Stopped capture and analyzed gateway's MAC address
* Used Wireshark OUI lookup tool (https://www.wireshark.org/tools/oui-lookup.html)
* Identified the vendor/manufacturer from the OUI

**Part 2: MAC Spoofing**
* Used macchanger tool to view current MAC address
* Selected an OUI from an older gaming console manufacturer
* Changed Kali VM's MAC address using macchanger
* Verified MAC address change
* Started Wireshark capture and pinged 8.8.8.8
* Captured screenshot showing spoofed MAC address in Ethernet header

### Key steps:

1. Opened terminal in Kali VM
2. Ran `ip route show` to identify default gateway
3. Started Wireshark capture on network interface
4. Pinged default gateway to generate ARP and ICMP traffic
5. Stopped capture and located gateway's MAC address in Ethernet header
6. Used Wireshark OUI lookup website to identify manufacturer
7. Ran `macchanger -s eth0` to view current MAC address
8. Researched OUI for older gaming console (Atari, Intellivision, Commodore, Sega, etc.)
9. Used `sudo macchanger -m xx:xx:xx:de:fa:ce eth0` to spoof MAC address
10. Started new Wireshark capture on eth0
11. Pinged 8.8.8.8 (with Ctrl-C to stop after several pings)
12. Stopped capture and located ping request packet
13. Verified spoofed MAC address appears in Ethernet header source field

### Results/observations:

**Part 1 - OUI Identification:**
* **Default Gateway IP Address**: [Your gateway IP from ip route]
* **Default Gateway MAC Address**: [MAC address from Wireshark capture]
* **OUI (First 3 bytes)**: [First 24 bits of MAC in hex, e.g., 00:1A:2B]
* **Vendor/Manufacturer**: [Vendor name from OUI lookup, e.g., Cisco, Netgear, TP-Link]

The OUI lookup confirmed that the first 24 bits of the MAC address uniquely identify the manufacturer. This is assigned by IEEE to ensure no two manufacturers use the same OUI.

**Part 2 - MAC Spoofing:**
* **Original MAC Address**: [Your Kali VM's original MAC from macchanger -s]
* **Chosen Gaming Console OUI**: [OUI you selected, e.g., Atari, Sega, etc.]
* **Spoofed MAC Address**: [xx:xx:xx:de:fa:ce with your chosen OUI]
* **Verification**: Screenshot of Wireshark showing spoofed MAC in Ethernet header source field

**Key Observations:**
* MAC spoofing successfully changed the source MAC address visible in packet captures
* The network accepted packets from the spoofed MAC address
* This demonstrates that MAC addresses are not secure authentication mechanisms
* Operating systems allow MAC address changes through software
* The permanent/burned-in MAC is stored in hardware but can be overridden by the OS

**Security Implications:**
* MAC filtering can be bypassed through spoofing
* Attackers can impersonate devices on a network
* MAC-based access control is not a strong security measure
* However, most enterprise networks use 802.1X or other authentication beyond MAC addresses

---

## Notes & Questions

* The first 24 bits (3 bytes) of a MAC address identify the manufacturer (OUI)
* The last 24 bits are the unique serial number assigned by the manufacturer
* IEEE maintains the official OUI registry at standards-ieee.org
* MAC spoofing is useful for penetration testing and privacy
* Some networks use MAC filtering for basic access control (easily bypassed)
* Virtual machines often have randomly generated MAC addresses
* MAC addresses operate at Layer 2 and don't cross routers
* Understanding MAC structure helps with network troubleshooting and forensics
* Tools like macchanger make MAC spoofing trivial on Linux systems
* Remember: Just because you can spoof a MAC doesn't mean you should (ethics and legality matter)