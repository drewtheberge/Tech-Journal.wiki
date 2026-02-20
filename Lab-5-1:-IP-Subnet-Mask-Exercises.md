# Lab 5-1: Subnetting Worksheet

## NET 215-01 Tech Journal

## Week 5 - [February 17 & 20, 2026]

### Topics Covered

* Binary representation of IP addresses
* Subnet mask notation (CIDR vs dotted decimal)
* Network ID vs Host ID bit identification
* Efficient subnet mask selection
* Subnetting calculations

### Key Concepts

* **CIDR Notation (Classless Inter-Domain Routing)**: Uses a slash followed by the number of network bits (e.g., /24, /26)
* **Dotted Decimal Notation**: Expresses subnet masks as four octets (e.g., 255.255.255.0)
* **Network ID**: The portion of an IP address that identifies the network (bits set to 1 in the subnet mask)
* **Host ID**: The portion of an IP address that identifies individual hosts (bits set to 0 in the subnet mask)
* **Subnet Mask**: A 32-bit number that separates the network portion from the host portion of an IP address
* **Binary Conversion**: Converting decimal IP addresses to their 8-bit binary equivalents
* **Host Calculation**: Formula: 2^(host bits) - 2 (subtract 2 for network and broadcast addresses)

---

## Challenge 1: Binary Decode of IP

### 153.104.28.14/23 (subnet mask 255.255.254.0)

**Decimal IP:** 153.104.28.14

**Binary IP:**
```
1st Octet: 1 0 0 1 1 0 0 1   (153)
2nd Octet: 0 1 1 0 1 0 0 0   (104)
3rd Octet: 0 0 0 1 1 1 0 0   (28)
4th Octet: 0 0 0 0 1 1 1 0   (14)
```

**Subnet Mask (255.255.254.0 = /23):**
```
1st Octet: 1 1 1 1 1 1 1 1   (255)
2nd Octet: 1 1 1 1 1 1 1 1   (255)
3rd Octet: 1 1 1 1 1 1 1 0   (254)
4th Octet: 0 0 0 0 0 0 0 0   (0)
```

**Network ID bits (RED - first 23 bits):** 10011001.01101000.0001110
**Host ID bits (BLUE - last 9 bits):** 0.00001110

---

### 129.170.162.100/26 (subnet mask 255.255.255.192)

**Decimal IP:** 129.170.162.100

**Binary IP:**
```
1st Octet: 1 0 0 0 0 0 0 1   (129)
2nd Octet: 1 0 1 0 1 0 1 0   (170)
3rd Octet: 1 0 1 0 0 0 1 0   (162)
4th Octet: 0 1 1 0 0 1 0 0   (100)
```

**Subnet Mask (255.255.255.192 = /26):**
```
1st Octet: 1 1 1 1 1 1 1 1   (255)
2nd Octet: 1 1 1 1 1 1 1 1   (255)
3rd Octet: 1 1 1 1 1 1 1 1   (255)
4th Octet: 1 1 0 0 0 0 0 0   (192)
```

**Network ID bits (RED - first 26 bits):** 10000001.10101010.10100010.01
**Host ID bits (BLUE - last 6 bits):** 100100

---

### 216.93.152.211/22 (subnet mask 255.255.252.0)

**Decimal IP:** 216.93.152.211

**Binary IP:**
```
1st Octet: 1 1 0 1 1 0 0 0   (216)
2nd Octet: 0 1 0 1 1 1 0 1   (93)
3rd Octet: 1 0 0 1 1 0 0 0   (152)
4th Octet: 1 1 0 1 0 0 1 1   (211)
```

**Subnet Mask (255.255.252.0 = /22):**
```
1st Octet: 1 1 1 1 1 1 1 1   (255)
2nd Octet: 1 1 1 1 1 1 1 1   (255)
3rd Octet: 1 1 1 1 1 1 0 0   (252)
4th Octet: 0 0 0 0 0 0 0 0   (0)
```

**Network ID bits (RED - first 22 bits):** 11011000.01011101.100110
**Host ID bits (BLUE - last 10 bits):** 00.11010011

---

## Challenge 2: CIDR Notation to Dotted Decimal

### Part A-D: CIDR to Dotted Decimal

**A. /20**
* 20 bits = 11111111.11111111.11110000.00000000
* **Dotted Decimal = 255.255.240.0**

**B. /26**
* 26 bits = 11111111.11111111.11111111.11000000
* **Dotted Decimal = 255.255.255.192**

**C. /22**
* 22 bits = 11111111.11111111.11111100.00000000
* **Dotted Decimal = 255.255.252.0**

**D. /30**
* 30 bits = 11111111.11111111.11111111.11111100
* **Dotted Decimal = 255.255.255.252**

### Part E-H: Dotted Decimal to CIDR

**E. 255.255.224.0**
* Binary: 11111111.11111111.11100000.00000000
* Count the 1's: 8 + 8 + 3 + 0 = 19
* **CIDR Notation = /19**

**F. 255.255.255.192**
* Binary: 11111111.11111111.11111111.11000000
* Count the 1's: 8 + 8 + 8 + 2 = 26
* **CIDR Notation = /26**

**G. 255.255.255.252**
* Binary: 11111111.11111111.11111111.11111100
* Count the 1's: 8 + 8 + 8 + 6 = 30
* **CIDR Notation = /30**

**H. 255.255.248.0**
* Binary: 11111111.11111111.11111000.00000000
* Count the 1's: 8 + 8 + 5 + 0 = 21
* **CIDR Notation = /21**

---

## Challenge 3: Proper Subnet Mask

### Situation #1: A wireless network with 1,500 hosts

* Need at least 1,500 usable host addresses
* Formula: 2^n - 2 ≥ 1,500 (where n = host bits)
* 2^11 - 2 = 2,046 usable hosts ✓
* Host bits = 11, so network bits = 32 - 11 = 21
* **Answer: /21 or 255.255.248.0**

### Situation #2: A backbone network with 9 hosts

* Need at least 9 usable host addresses
* 2^4 - 2 = 14 usable hosts ✓
* Host bits = 4, so network bits = 32 - 4 = 28
* **Answer: /28 or 255.255.255.240**

### Situation #3: A research lab with 54 hosts

* Need at least 54 usable host addresses
* 2^6 - 2 = 62 usable hosts ✓
* Host bits = 6, so network bits = 32 - 6 = 26
* **Answer: /26 or 255.255.255.192**

### Situation #4: A sales department network with 400 hosts

* Need at least 400 usable host addresses
* 2^9 - 2 = 510 usable hosts ✓
* Host bits = 9, so network bits = 32 - 9 = 23
* **Answer: /23 or 255.255.254.0**

---

## Results/observations:

* Converting between binary, decimal, and CIDR notation is fundamental to understanding subnetting
* The subnet mask determines which bits represent the network and which represent hosts
* Network ID bits (1's in the mask) must come before Host ID bits (0's in the mask)
* More network bits = smaller networks with fewer hosts per network
* Fewer network bits = larger networks with more hosts per network
* Always subtract 2 from total hosts (one for network address, one for broadcast address)
* Efficient subnetting means using the smallest subnet mask that accommodates the required hosts
* /30 subnets (2 usable hosts) are perfect for point-to-point links between routers
* Modern networks use CIDR notation more commonly than dotted decimal

---

## Notes & Questions

* A /24 network (255.255.255.0) provides 254 usable host addresses - the most common subnet
* A /32 represents a single host (all 32 bits are network bits)
* A /0 represents all possible IP addresses (no network bits, all host bits)
* Subnetting allows efficient use of IP address space by dividing large networks into smaller ones
* VLSM (Variable Length Subnet Masking) allows different subnets to have different mask sizes
* The formula 2^n - 2 accounts for the network address (all host bits = 0) and broadcast address (all host bits = 1)
* Quick reference: /24 = 256 addresses, /25 = 128, /26 = 64, /27 = 32, /28 = 16, /29 = 8, /30 = 4
* Practice converting between binary and decimal is essential for network troubleshooting