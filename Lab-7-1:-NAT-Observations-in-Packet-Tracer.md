# Lab 7-1: NAT Observations in Packet Tracer

## NET 215-01 Tech Journal

## Week 7 - [March 3 & 6, 2026]

### Topics Covered

* Network Address Translation (NAT) configuration
* Static NAT vs Dynamic NAT
* NAT inside and outside interfaces
* Public vs private IP addressing
* Port Address Translation (PAT/NAT Overload)
* NAT translation tables

### Key Concepts

* **NAT (Network Address Translation)**: Technology that translates private IP addresses to public IP addresses, allowing multiple devices to share a single public IP
* **Inside Local Address**: The private IP address assigned to a device on the internal network
* **Inside Global Address**: The public IP address that represents the internal device to the outside world
* **Outside Local Address**: The address of an external host as it appears to the internal network
* **Outside Global Address**: The actual IP address of an external host
* **Static NAT**: One-to-one mapping between a private IP and a public IP (permanent translation)
* **Dynamic NAT**: Maps private IPs to a pool of public IPs on a first-come, first-served basis
* **PAT (Port Address Translation) / NAT Overload**: Maps multiple private IPs to a single public IP using different port numbers
* **Inside Interface**: Router interface connected to the internal/private network
* **Outside Interface**: Router interface connected to the external/public network (Internet)

### Commands & Syntax

```
Router(config)# interface [interface-id]
Router(config-if)# ip nat inside
```

**What it does**: Designates an interface as the NAT inside interface (connected to private network)

```
Router(config)# interface [interface-id]
Router(config-if)# ip nat outside
```

**What it does**: Designates an interface as the NAT outside interface (connected to public network)

```
Router(config)# ip nat inside source static [inside-local] [inside-global]
```

**What it does**: Creates a static NAT translation mapping a specific private IP to a specific public IP

```
Router(config)# access-list 1 permit [network] [wildcard-mask]
Router(config)# ip nat pool [pool-name] [start-ip] [end-ip] netmask [mask]
Router(config)# ip nat inside source list 1 pool [pool-name]
```

**What it does**: Configures dynamic NAT using an access list and IP pool

```
Router(config)# ip nat inside source list 1 interface [interface] overload
```

**What it does**: Configures PAT (NAT Overload) to share a single public IP across multiple internal hosts

```
Router# show ip nat translations
```

**What it does**: Displays the current NAT translation table showing mappings

```
Router# show ip nat statistics
```

**What it does**: Shows NAT statistics including total translations and interface designations

```
Router# clear ip nat translation *
```

**What it does**: Clears all dynamic NAT translations from the table

---

## Lab Work

### Lab Name: Lab 7-1: NAT Observations in Packet Tracer

### What we did:

**Part 1: Network Configuration**
* Opened Packet Tracer file with pre-configured topology
* Examined network with Web/FTP Server on public network (209.165.200.0/27)
* Inside network uses private addressing (192.168.10.0/24)
* Router has two interfaces:
  * GigabitEthernet 0/0/0 (inside): 192.168.10.1
  * GigabitEthernet 0/0/1 (outside): 209.165.200.225

**Part 2: Configuring Static NAT**
* Accessed Router CLI
* Designated inside and outside interfaces:
  * `ip nat inside` on Gi0/0/0 (private network side)
  * `ip nat outside` on Gi0/0/1 (public network side)
* Created static NAT translation for Packet Tracer Web Server (192.168.10.10 → 209.165.200.230)
* Created static NAT translation for Packet Tracer FTP Server (192.168.10.11 → 209.165.200.231)
* Verified with `show ip nat translations`

**Part 3: Testing Static NAT**
* From BorderRouters server (public side), accessed internal web server using public IP 209.165.200.230
* From BorderRouters server, accessed internal FTP server using public IP 209.165.200.231
* Verified NAT translations were working correctly
* Examined NAT translation table to see active mappings

**Part 4: Configuring Dynamic NAT**
* Created access list to permit 192.168.10.0/24 network
* Created NAT pool with public addresses 209.165.200.226-229
* Configured dynamic NAT mapping access list to pool
* Tested connectivity from internal PCs to external server
* Observed dynamic translations being created

**Part 5: Configuring PAT (NAT Overload)**
* Removed dynamic NAT configuration
* Configured PAT to use the router's outside interface IP
* Tested multiple internal hosts accessing external server simultaneously
* Verified all hosts shared single public IP with different port numbers
* Examined translation table showing port mappings

**Part 6: Analyzing NAT Translations**
* Used `show ip nat translations` to view active translations
* Used `show ip nat statistics` to view NAT configuration summary
* Observed inside local, inside global, outside local, and outside global addresses
* Noted differences between static, dynamic, and PAT translation table entries

### Key steps:

1. Opened pre-configured Packet Tracer file
2. Examined network topology and IP addressing scheme
3. Configured inside and outside NAT interfaces on router
4. Created static NAT mappings for servers (1:1 translations)
5. Tested static NAT by accessing internal servers via public IPs
6. Configured access list and IP pool for dynamic NAT
7. Tested dynamic NAT with multiple internal clients
8. Reconfigured for PAT using interface overload
9. Tested PAT with multiple simultaneous connections
10. Analyzed NAT translation tables and statistics
11. Documented observations and answered lab questions

### Results/observations:

**Static NAT Configuration:**
* Successfully mapped 192.168.10.10 to 209.165.200.230 (Web Server)
* Successfully mapped 192.168.10.11 to 209.165.200.231 (FTP Server)
* External hosts could access internal servers using public IPs
* Translation table showed permanent 1:1 mappings
* Static NAT is ideal for servers that need consistent public IP addresses

**Dynamic NAT Observations:**
* NAT pool provided 4 public addresses (209.165.200.226-229)
* First 4 internal hosts received public IPs from pool
* 5th host connection failed (pool exhausted - no available public IPs)
* Dynamic translations timeout after period of inactivity
* Once a translation expires, public IP returns to pool for reuse
* Dynamic NAT doesn't scale well for many users

**PAT (NAT Overload) Observations:**
* All internal hosts shared single public IP (209.165.200.225)
* Each connection assigned unique source port number
* Translation table showed format: inside-local:port → inside-global:port
* Example: 192.168.10.2:1025 → 209.165.200.225:1025
* PAT allows theoretically 65,535 simultaneous connections per public IP
* Most common NAT implementation in real networks (home routers use this)

**NAT Translation Table Analysis:**

Static NAT entry format:
```
Pro  Inside global      Inside local       Outside local      Outside global
---  209.165.200.230    192.168.10.10      ---                ---
```

Dynamic NAT entry format:
```
Pro  Inside global      Inside local       Outside local      Outside global
icmp 209.165.200.226    192.168.10.2       209.165.200.254    209.165.200.254
```

PAT entry format:
```
Pro  Inside global           Inside local          Outside local           Outside global
tcp  209.165.200.225:1025    192.168.10.2:1025     209.165.200.254:80      209.165.200.254:80
```

**Why NAT is Essential:**
* Conserves public IPv4 addresses (billions of devices share limited IPv4 space)
* Provides security through obscurity (internal network structure hidden)
* Allows use of private addressing (10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16)
* Enables organizational flexibility (can change ISP without renumbering internal network)

**NAT Limitations:**
* Breaks end-to-end connectivity principle of IP
* Complicates certain protocols (FTP, VoIP, IPsec)
* Adds processing overhead on router
* Can make troubleshooting more difficult
* Not necessary with IPv6 (though still sometimes used)

---

## Lab Questions & Answers

**Q1: What is the difference between inside local and inside global addresses?**

Inside local is the private IP address actually assigned to a device on the internal network (e.g., 192.168.10.2). Inside global is the public IP address that represents that internal device to the outside world after NAT translation (e.g., 209.165.200.226). The router performs the translation between these two addresses.

**Q2: Why do we need NAT?**

NAT was created to address IPv4 address exhaustion. There aren't enough public IPv4 addresses for every device on Earth. NAT allows thousands of devices on private networks (using addresses like 192.168.x.x) to share a small pool of public IP addresses when accessing the Internet. It also provides security by hiding the internal network structure.

**Q3: What happens when the NAT pool is exhausted in dynamic NAT?**

When all public IP addresses in the pool are in use, any additional internal hosts trying to establish outbound connections will fail. The connection attempt is dropped, and the user receives no connectivity. The host must wait until an existing translation times out and returns an IP to the pool. This is a major limitation of dynamic NAT.

**Q4: How does PAT solve the pool exhaustion problem?**

PAT (Port Address Translation) uses port numbers in addition to IP addresses for translation. Instead of needing one public IP per internal host, PAT can map thousands of internal hosts to a single public IP by assigning each connection a unique source port number. Since there are 65,535 available ports, a single public IP can theoretically support thousands of simultaneous connections.

**Q5: Can external hosts initiate connections to internal hosts behind NAT?**

With standard dynamic NAT or PAT, no - external hosts cannot initiate inbound connections because there's no translation table entry. However, with static NAT, yes - the permanent mapping allows external hosts to reach internal servers. This is why static NAT is used for web servers, email servers, and other services that need to be accessible from the Internet.

---

## Notes & Questions

* NAT operates at Layer 3 (Network Layer) but modifies Layer 4 (Transport Layer) port numbers in PAT
* RFC 1918 defines private address ranges: 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16
* NAT is transparent to end users and applications (they don't know it's happening)
* Modern home routers all use PAT by default
* NAT creates a stateful firewall effect (only allowing return traffic for outbound connections)
* Static NAT entries remain in the table permanently
* Dynamic NAT entries timeout after inactivity (default typically 24 hours for TCP, 5 minutes for UDP)
* PAT is also called NAT Overload, NAPT, or IP Masquerading
* IPv6 was designed to eliminate the need for NAT through massive address space
* Some applications (like peer-to-peer gaming) struggle with NAT and require port forwarding
* Enterprise networks often use multiple public IPs with dynamic NAT for better performance
* Understanding NAT is critical for network troubleshooting and security analysis