# Lab 4-2: Packet Tracer - Single Router Lab

## NET 215-01 Tech Journal

## Week 4 - [February 10 & 13, 2026]

### Topics Covered

* Router configuration and role in networking
* Switching and routing technology
* Creating multiple networks with a router
* Packet Tracer simulation software
* IP addressing and gateway configuration
* Routing tables and directly connected networks

### Key Concepts

* **Router**: Layer 3 device that connects multiple networks and forwards packets between them based on IP addresses
* **Switch**: Layer 2 device that connects devices within the same network using MAC addresses
* **Gateway**: The router interface IP address that devices use to reach other networks
* **Routing Table**: List of routes that tells the router where to send packets for different networks
* **Directly Connected Networks**: Networks that are physically connected to the router's interfaces
* **Crossover Cable**: Cable used to connect similar devices (switch to switch) without an uplink port
* **Packet Tracer**: Cisco network simulation tool for designing and testing network configurations

### Commands & Syntax

```
show ip route
```

**What it does**: Displays the routing table showing all known routes and directly connected networks

```
Router(config)# interface FastEthernet 0/0
```

**What it does**: Enters interface configuration mode for the specified interface

```
Router(config-if)# ip address 10.10.10.1 255.255.255.0
```

**What it does**: Assigns an IP address and subnet mask to the interface

```
Router(config-if)# no shutdown
```

**What it does**: Enables (turns on) the interface

---

## Lab Work

### Lab Name: Lab 4-2: Packet Tracer - Single Router Lab

### What we did:

**Part 1: Initial Network Setup**
* Downloaded and opened Packet Tracer files (PT 7.2.1 or 7.3)
* Verified network addresses on PCs (10.10.10.0/24 network)
* Confirmed gateway setting (10.10.10.1) on all PCs
* Added a Cisco 2950-24 switch to the topology
* Connected PC4 to new switch on port Fa0/4
* Verified connectivity between PC0, PC4 and other PCs
* Connected two switches using crossover cable
* Ensured all PCs could successfully ping each other

**Part 2: Creating a Second Network**
* Created separate network using 20.20.20.0/24 address space
* Changed PC4's IP configuration to 20.20.20.4 with gateway 20.20.20.1
* Tested connectivity - PC4 could not ping 10.10.10.0 network (expected)
* Inserted 1841 router between the two switches
* Connected Switch (10.10.10.0/24 network) to router FastEthernet 0/0
* Connected Switch (20.20.20.0/24 network) to router FastEthernet 0/1
* Removed crossover cable between switches

**Part 3: Router Configuration**
* Accessed router Config tab
* Configured FastEthernet 0/0:
  * IP address: 10.10.10.1
  * Subnet mask: 255.255.255.0
  * Enabled interface (checked "On" box)
* Configured FastEthernet 0/1:
  * IP address: 20.20.20.1
  * Subnet mask: 255.255.255.0
  * Enabled interface

**Part 4: Routing Table Verification**
* Accessed router CLI at router# prompt
* Entered privileged mode (if needed: `router>conf# type exit`)
* Ran `show ip route` command
* Analyzed routing table output with directly connected (C) routes

### Key steps:

1. Opened Packet Tracer file and verified initial topology
2. Added switch and connected PC4
3. Verified Layer 2 connectivity with ping tests
4. Reconfigured PC4 for different network (20.20.20.0/24)
5. Confirmed network isolation (10.x cannot reach 20.x without router)
6. Added router to topology between switches
7. Configured router interface IP addresses and enabled interfaces
8. Verified lights turned green on router interfaces
9. Used CLI to access router and view routing table
10. Confirmed directly connected routes appear in routing table
11. Tested end-to-end connectivity between different networks

### Results/observations:

**Initial Network (10.10.10.0/24):**
* All PCs on the same switch could communicate via Layer 2
* Switch forwards frames based on MAC addresses within the network
* Adding a second switch with crossover cable extended the same broadcast domain

**After Creating Second Network (20.20.20.0/24):**
* PC4 (20.20.20.4) could not ping devices on 10.10.10.0/24 network
* This is because switches only operate at Layer 2 (MAC addresses)
* Communication between different IP networks requires Layer 3 (router)
* Demonstrated the need for a router to connect separate networks

**Router Configuration Results:**
* Router interfaces configured with IP addresses for each network
* FastEthernet 0/0: 10.10.10.1 (gateway for 10.10.10.0/24)
* FastEthernet 0/1: 20.20.20.1 (gateway for 20.20.20.0/24)
* After configuration, green lights indicated interfaces were up and operational

**Routing Table Analysis:**
* `show ip route` command displayed routing table
* Two routes marked with "C" indicating Directly Connected networks
* C 10.10.10.0/24 is directly connected, FastEthernet0/0
* C 20.20.20.0/24 is directly connected, FastEthernet0/1
* Router automatically knows about directly connected networks
* No static or dynamic routing needed for directly connected networks
* Router can now forward packets between the two networks

**End-to-End Connectivity:**
* After router configuration, PC4 (20.20.20.4) could ping devices on 10.10.10.0/24
* Devices on 10.10.10.0/24 could ping PC4 on 20.20.20.0/24
* This demonstrates the router's role in Layer 3 forwarding
* Packets travel: PC → Switch → Router → Switch → Destination PC

---

## Notes & Questions

* Switches operate at Layer 2 using MAC addresses - cannot route between networks
* Routers operate at Layer 3 using IP addresses - required for inter-network communication
* Each router interface must have an IP address on the network it's connected to
* The router interface IP serves as the gateway for devices on that network
* Directly connected networks automatically appear in the routing table
* The "C" in routing table means "directly connected" - no configuration needed
* Crossover cables connect similar devices (switch-to-switch) without uplink ports
* Modern switches often have auto-MDIX which eliminates need for crossover cables
* Packet Tracer is valuable for testing network designs before physical implementation
* Understanding routing fundamentals is essential for network design and troubleshooting
* Each network segment needs its own IP subnet and gateway address
* Router interfaces must be enabled with `no shutdown` command (or "On" checkbox in PT)