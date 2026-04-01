# Objective:
This lab is to help get you used to using the programs NMap/ZenMap and netcat for network scanning. Network scanning can reveal a lot about the weak spots for a network, allowing us to patch them before they can be exploited.
***
# Deliverables of the Lab

## Deliverable 1

<img width="718" height="739" alt="{D862BFCF-42E6-4B73-946B-89046FA4D065}" src="https://github.com/user-attachments/assets/80727880-233c-4834-a124-ab8cb0a88c0d" />

***
## Deliverable 2

<img width="501" height="1156" alt="image" src="https://github.com/user-attachments/assets/637c481f-7f40-4d14-8c0f-a99e1e579c73" />

***
## Deliverable 3

<img width="643" height="75" alt="image" src="https://github.com/user-attachments/assets/8f38fba9-12f3-4bbc-9d62-516d0ce43739" />


***
## Deliverable 4
-
***
## Deliverable 5
1. From what you saw, what do you believe are the top 3 security risks on the scanned systems? How would you begin to address these vulnerabilities?
Based on what the scans showed, the three biggest risks I noticed were the exposed SMB ports (135, 139, and 445), the OpenSSH service running on port 22, and the netcat listener on port 5555. SMB being open on a network like this is a well known attack surface so the first thing I'd do is firewall those ports off from anything that doesn't need them. For SSH, keeping it patched and switching to key based authentication instead of passwords makes it a lot harder to exploit. The netcat listener is probably the most concerning since there's no authentication on it at all, so that should just be shut down unless there's a specific reason it needs to be running.
2. How does network scanning help both attackers and defenders? What does this tell you about regular security audits?
Scanning gives whoever is doing it a clear picture of what's running on a network and where. Attackers use that to find ways in, and defenders use the exact same information to find and close those gaps before someone else does. That's why regular security audits are so important. If you aren't actively scanning your own network, you really don't know what it looks like from the outside, and you're just hoping nothing is exposed that shouldn't be.
3. What are the key differences between "Quick scan plus" and "Intense scan plus UDP", and when would you use each in a real world scenario?
Quick scan plus is a lighter and faster option that checks the top 100 ports, grabs service version info, and tries to detect the OS. It's useful when you need a quick look at a network without taking a lot of time or generating a ton of traffic. Intense scan plus UDP adds UDP scanning on top of a full TCP scan which makes it much more thorough but also a lot slower. In a real scenario I'd probably start with Quick scan plus to get a general idea of what's there, then follow up with Intense scan plus UDP on specific hosts when I need a more complete picture of what's actually running on them.
4. Why do you think some ports show as "filtered" instead of "open" or "closed"? What does this tell you about network configuration?
A filtered port means the probe Nmap sent never got a response back, which typically means a firewall is dropping the packets silently rather than sending anything back to indicate the port is closed. Open and closed ports both respond in some way, but filtered ones just don't reply at all. It tells you there's active packet filtering in place somewhere, either on the host itself or at the network level. The Windows 10 machine in our scan had 97 filtered ports which makes sense since Windows Firewall blocks most inbound connections by default.
5. Why is it important to only scan networks and systems you have permission to scan? What could be the consequences of doing so unauthorized?
Scanning a network without permission is illegal under laws like the Computer Fraud and Abuse Act regardless of whether you actually do anything with the results. The scan itself can be treated as unauthorized access. On top of the legal risk, aggressive scans can actually cause problems on a network by flooding services or setting off security alerts. In a professional setting it could get you fired or even lead to criminal charges. The reason we do this kind of lab in a controlled environment is because the same techniques would be considered hostile if pointed at a network you don't have permission to touch.