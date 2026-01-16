# NET 215-01 Tech Journal

## Week 1 - [January 14 & 17, 2025]

### Topics Covered
- Import Kali virtual machine into VirtualBox
- Import Windows virtual machine into VirtualBox
- Basic network configuration commands

### Key Concepts
- **Virtual Machine (VM):** A software-based computer that runs on a physical machine, allowing multiple operating systems to run simultaneously
- **VirtualBox:** Free virtualization software used to run VMs
- **Kali Linux:** Security-focused Linux distribution used for penetration testing and security auditing
- **IP configuration:** Network settings that define how a device communicates on a network

### Commands & Syntax
```bash
ip addr
```
**What it does:** Displays IP address information and network interface details on Linux systems
```bash
ipconfig /all
```
**What it does:** Displays detailed IP configuration information on Windows systems

### Lab Work
**Lab Name:** Lab 1-0: Import VMs into VirtualBox

**What we did:**
- Imported two VMs (Kali Linux and Windows 10) into VirtualBox from the course share drive

**Key steps:**
- Opened VirtualBox and used File > Import Appliance
- Navigated to X:\VMs\SP26\Net_150_215_330
- Imported Kali2025.3 (credentials: kali/badPassword!26)
- Imported Windows10 (credentials: champuser/badPassword!26)
- Powered on each VM and verified login
- Ran network configuration commands in terminal/cmd

**Results/observations:**
- Successfully imported and accessed both VMs
- Verified network configuration using ip addr (Kali) and ipconfig /all (Windows)
- Both systems operational and ready for future labs

### Notes & Questions
- Keep VM credentials handy for future labs
- Remember: ip addr for Linux, ipconfig for Windows
- VMs located at X:\VMs\SP26\Net_150_215_330 on campus network

---