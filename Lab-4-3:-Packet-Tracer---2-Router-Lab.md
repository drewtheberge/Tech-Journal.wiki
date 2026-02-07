# Lab 4-3: Packet Tracer - 2 Router Lab

## NET 215-01 Tech Journal

## Week 4 - [February 10 & 13, 2026]

### Topics Covered

* Routing protocols and their role in internetworks
* Multiple router configurations
* RIP (Routing Information Protocol)
* Static vs dynamic routing
* Serial interfaces and WAN connections
* Router-to-router communication
* Routing table propagation

### Key Concepts

* **Routing Protocol**: Software that enables routers to dynamically share routing information with each other
* **RIP (Routing Information Protocol)**: A distance-vector routing protocol that uses hop count as a metric
* **Directly Connected Networks**: Networks physically connected to a router's interfaces (appear automatically in routing table)
* **Dynamic Routing**: Routers automatically learn about remote networks through routing protocols
* **Static Routing**: Manually configured routes that don't change unless administrator modifies them
* **Serial Interface**: WAN interface used to connect routers over longer distances
* **Routing Table**: Database containing all known routes and how to reach different networks
* **Network Convergence**: Process where all routers learn about all networks in the topology

### Commands & Syntax

```
show ip route
```

**What it does**: Displays the routing table showing all known routes (directly connected, static, and dynamic)

```
Router(config)# router rip
```

**What it does**: Enters RIP routing protocol configuration mode

```
Router(config-router)# network 10.0.0.0
```

**What it does**: Tells RIP to advertise networks starting with 10.x.x.x to neighboring routers

```
copy running-config startup-config
```

**What it does**: Saves the current configuration to NVRAM so it persists after reboot (also: `copy run start`)

---

## Lab Work

### Lab Name: Lab 4-3: Packet Tracer - 2 Router Lab

### What we did:

**Part 1: Building the Topology**
* Opened Lab 4-2 Packet Tracer file as starting point
* Added third network (30.30.30.0/24) to the right of existing topology
* Added Cisco 2950-24 switch for new network
* Configured PC5 (30.30.30.105) and PC6 (30.30.30.106) with gateway 30.30.30.1
* Connected PCs to switch using FastEthernet interfaces
* Added second 1841 router for the new LAN
* Configured Router 1 FastEthernet 0/0 with IP 30.30.30.1 and netmask 255.255.255.0

**Part 2: Connecting the Routers**
* Connected Router 0 and Router 1 using Serial interfaces (WAN connection)
* Added Serial 0/1/0 interface card (WIC-1T) to both routers
* Configured Serial 0/1/0 on Router 0:
  * IP: 1.1.1.1
  * Netmask: 255.255.255.252 (/30 - point-to-point link)
* Configured Serial 0/1/0 on Router 1:
  * IP: 1.1.1.2
  * Netmask: 255.255.255.252
* Used cable that looks like red lightning bolt (serial cable) to connect routers
* Saved configuration on both routers with `copy run start`

**Part 3: Testing Initial Communication**
* Tested connectivity within same networks (PC0 to PC4 - success)
* Tested connectivity within new network (PC5 to PC6 - success)
* Attempted cross-network communication (PC0 to PC5 - failed)
* Used `show ip route` on Router 0 - recorded routing table
* Used `show ip route` on Router 1 - recorded routing table
* Observed that each router only knows about directly connected networks

**Part 4: Configuring RIP**
* Accessed Router 0 Config tab → RIP
* Added networks to advertise:
  * 1.1.1.0 (serial connection network)
  * 10.10.10.0 (first LAN)
  * 20.20.20.0 (second LAN)
* Note: RIPv1 is classful - converts to 1.0.0.0, 10.0.0.0, 20.0.0.0
* Accessed Router 1 Config tab → RIP
* Added networks to advertise:
  * 1.1.1.0 (serial connection network)
  * 30.30.30.0 (third LAN)
* Saved configuration on both routers: `copy run start`
* Used "Fast Forward Time" to allow RIP broadcasts to propagate

**Part 5: Validating RIP and Routing Tables**
* Used `show ip route` on Router 0 - verified all networks visible
* Used `show ip route` on Router 1 - verified all networks visible
* Successfully pinged PC0 to PC6 (cross-network communication works!)
* Switched to Simulation Mode (stopwatch icon)
* Edited filters to show only RIP traffic (unchecked ARP, STP, CDP, DTP)
* Ran Auto Capture to collect RIP packets
* Analyzed RIP packet from Router 0 to Router 1
* Examined Inbound PDU Details for RIP packet

### Key steps:

1. Extended topology from Lab 4-2 with third network
2. Added and configured new switch and PCs
3. Added second router with appropriate IP addressing
4. Connected routers via Serial interfaces (WAN link)
5. Tested connectivity - confirmed isolation between networks
6. Viewed routing tables - confirmed only directly connected routes
7. Configured RIP on both routers with network statements
8. Allowed time for RIP convergence
9. Verified full routing tables on both routers
10. Tested end-to-end connectivity across all networks
11. Analyzed RIP protocol operation in Simulation Mode

### Results/observations:

**Initial Routing Tables (Before RIP):**

**Router 0 - show ip route (before RIP):**
```
C    1.1.1.0/30 is directly connected, Serial0/1/0
C    10.10.10.0/24 is directly connected, FastEthernet0/0
C    20.20.20.0/24 is directly connected, FastEthernet0/1
```
* Router 0 only knows about its three directly connected networks
* No knowledge of 30.30.30.0/24 network on Router 1

**Router 1 - show ip route (before RIP):**
```
C    1.1.1.0/30 is directly connected, Serial0/1/0
C    30.30.30.0/24 is directly connected, FastEthernet0/0
```
* Router 1 only knows about its two directly connected networks
* No knowledge of 10.10.10.0/24 or 20.20.20.0/24 networks on Router 0

**Why networks were isolated:**
* Each router only knew about directly connected networks
* When PC0 tried to ping PC6, Router 0 had no route to 30.30.30.0/24
* Packets were dropped because router didn't know where to send them
* This demonstrates the need for routing protocols

**After Configuring RIP:**

**Router 0 - show ip route (after RIP):**
```
C    1.1.1.0/30 is directly connected, Serial0/1/0
C    10.10.10.0/24 is directly connected, FastEthernet0/0
C    20.20.20.0/24 is directly connected, FastEthernet0/1
R    30.30.30.0/24 [120/1] via 1.1.1.2, 00:00:15, Serial0/1/0
```
* "R" indicates route learned via RIP
* [120/1] means administrative distance 120, metric 1 hop
* via 1.1.1.2 means next hop is Router 1's serial interface
* Router 0 now knows how to reach the 30.30.30.0/24 network

**Router 1 - show ip route (after RIP):**
```
R    10.10.10.0/8 [120/1] via 1.1.1.1, 00:00:18, Serial0/1/0
R    20.20.20.0/8 [120/1] via 1.1.1.1, 00:00:18, Serial0/1/0
C    1.1.1.0/30 is directly connected, Serial0/1/0
C    30.30.30.0/24 is directly connected, FastEthernet0/0
```
* Router 1 learned about 10.10.10.0 and 20.20.20.0 networks from Router 0
* Both routes point to next hop 1.1.1.1 (Router 0's serial interface)
* All networks now reachable from Router 1

**Successful Ping PC0 to PC6:**
* PC0 (10.10.10.100) successfully pinged PC6 (30.30.30.106)
* Packet path: PC0 → Switch → Router0 → Serial link → Router1 → Switch → PC6
* Demonstrates successful routing across multiple networks

**RIP Protocol Analysis (Simulation Mode):**

**RIP Packet Details:**
* **Destination IP Address**: 255.255.255.255 (broadcast address)
* **What this indicates**: RIP uses broadcast to send routing updates to all routers on the network segment. This is how RIP propagates routing information to neighbors.

**RIP Route Packet Section Contents:**
* **Network information included**: 
  * Networks known to the sending router
  * Example: Router 0 advertises 10.10.10.0, 20.20.20.0, and 1.1.1.0
  * Example: Router 1 advertises 30.30.30.0 and 1.1.1.0
  
* **Why this information is included**: 
  * So neighboring routers can learn about remote networks
  * Allows routers to build complete routing tables
  * Enables dynamic routing without manual configuration
  * Each router shares what it knows, and learns from what others share
  * This is the fundamental principle of dynamic routing protocols

**RIP Operation:**
* RIP broadcasts routing updates every 30 seconds by default
* Routers listen for updates from neighbors and add new routes
* Convergence occurs when all routers have learned all routes
* After convergence, full network connectivity is achieved

---

## Notes & Questions

* Routing protocols eliminate need for manual static route configuration
* RIP is a distance-vector protocol using hop count as metric
* RIPv1 is classful (doesn't support VLSM - Variable Length Subnet Masks)
* Maximum hop count in RIP is 15 hops (16 = unreachable)
* Serial interfaces are used for WAN connections between routers
* /30 subnet (255.255.255.252) is common for point-to-point links (only 2 usable IPs)
* "C" in routing table = directly connected, "R" = learned via RIP
* Administrative distance: RIP = 120, directly connected = 0
* Lower administrative distance is more trusted
* Dynamic routing scales better than static routing in large networks
* RIP uses broadcasts (255.255.255.255) to share routing information
* Modern networks often use OSPF or EIGRP instead of RIP (faster convergence)
* Understanding routing fundamentals is critical for network design and troubleshooting