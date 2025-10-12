# Final Project Milestone 2
# Outline
***

## Objective
* Initial paragraph from your topic list
* Outline form of main points that will be discussed in paper. Point that will prove your thesis statement. 
Include a section for each paragraph of the proposed paper
For each paragraph, include the information that will be covered. Notably what is the main them of the paragraph and the supporting facts and information you will include
These can just be "bullet" points and not full sentences
* Utilize 3 - 5 credible references and make note in your outline where those references will be used

***

## IDS Thesis Paragraph:
With organizations required to maintain interconnected networks to boost their efficiency, effectiveness and productivity, they create an ever-increasing vulnerability for cyberattacks seeking to infiltrate network systems and undermine the confidentiality, integrity, and availability of data within seconds of successful access. Thesis Statement: Traditionally, Intrusion Detection Systems (IDS) formed the backbone of network security by passively observing and detecting suspicious activity to send alerts to Security Operations Centers for review, however, with advancements in cyber threat knowledge, Intrusion Prevention Systems (IPS) have become a necessary component of modern businesses network infrastructure to evolve security architecture from detection to prevention with a defense-in-depth approach that reduces exploitation windows, limits strain on Security Operations Centers and provides automated remediation support within an integrated framework for intrusion detection and prevention that bests traditional signatures and newer zero-day threats alike.

***
## Detailed Outline of Main Points
* ### Paragraph 1: Introduction
Main Theme: Setting the context for the importance of IDS/IPS in modern cybersecurity
Supporting Points:

Current state of cybersecurity threats and attack sophistication
The limitations of traditional perimeter security (firewalls alone)
Growing need for layered defense mechanisms
Preview of how IDS and IPS address these challenges
Overview of paper structure

References to Use:

IBM (2025) - IDS/IPS statistics and current threat landscape
Khraisat et al. (2019) - Survey establishing need for intrusion detection systems
* ### Paragraph 2: Understanding Intrusion Detection Systems (IDS)
Main Theme: Comprehensive overview of IDS - definition, functionality, types, and detection methods
Supporting Points:

Core definition and purpose:

IDS as vigilant monitoring and pattern recognition system
Primary function: detection and alerting (passive monitoring)
Role as early warning system providing visibility


Detection methodologies:

Signature-based detection (known attack patterns)
Anomaly-based detection (deviations from normal behavior)
Stateful protocol analysis
Behavioral/heuristic analysis


Types and deployment:

Network-based IDS (NIDS) - monitors network segments
Host-based IDS (HIDS) - monitors individual endpoints
Deployment architecture: out-of-band, SPAN ports, network TAPs


Place in network security architecture:

Secondary defense layer after perimeter controls
Integration with SIEM platforms
Role in SOC operations and incident response
Compliance support (PCI-DSS, HIPAA, FISMA)



References to Use:

Fortinet - IDS definition and core functions
Palo Alto Networks - IDS technology and types
IBM (2025) - IDS monitoring capabilities and integration
Proofpoint (2024) - Detection techniques
Khraisat et al. (2019) - Comprehensive IDS survey
* ### Paragraph 3: Limitations of IDS and the Need for Active Prevention
Main Theme: Critical gaps in IDS that necessitate evolution to IPS
Supporting Points:

Passive nature limitations:

Detection without prevention
Cannot stop attacks autonomously
Time gap between detection and response
Relies entirely on human intervention


Operational challenges:

Alert fatigue and false positives
Overwhelming security teams with notifications
Delayed response allows damage to occur


Evasion techniques attackers use:

Fragmentation attacks
Encryption to bypass inspection
Polymorphic malware
Alert flooding to cause operator fatigue


Performance and scalability issues:

Difficulty keeping pace with high-speed networks
Constant need for signature updates


Why organizations need more than detection:

Modern attacks happen too fast for manual response
Need for automated threat neutralization
Transition from reactive to proactive security



References to Use:

IBM (2025) - IDS limitations and evasion techniques
Fortinet - Challenges in intrusion detection
Sultana et al. (2019) - Research trends addressing IDS challenges
* ### Paragraph 4: Understanding Intrusion Prevention Systems (IPS)
Main Theme: Comprehensive overview of IPS - definition, functionality, types, and prevention mechanisms
Supporting Points:

Core definition and evolution:

IPS as inline, active defense mechanism
Evolution from IDS with automated response capabilities
Real-time threat blocking before damage occurs


Prevention mechanisms and response actions:

Packet dropping and blocking
Connection termination/reset
Source IP address blacklisting
Dynamic firewall rule updates
Virtual patching for unpatched vulnerabilities
Protocol enforcement (blocking insecure protocols)
Traffic shaping and rate limiting


Detection methods IPS uses:

Signature-based detection with extensive threat databases
Anomaly-based detection using machine learning
Behavior-based detection for suspicious patterns
Deep packet inspection at wire speed
Deep learning integration for advanced threats


Types and deployment:

Network-based IPS (NIPS) - inline at network boundaries
Host-based IPS (HIPS) - endpoint protection layer
Wireless IPS (WIPS) - Wi-Fi network protection
Network Behavior Analysis (NBA) - unusual traffic patterns
Strategic inline placement: behind firewalls, between segments
High availability and performance requirements


Place in network security architecture:

Active defense layer in the data path
Integration with Next-Generation Firewalls (NGFW)
Component of Unified Threat Management (UTM)
Part of SASE and Zero Trust architectures
Automated threat response reducing SOC workload
Compliance framework support (NIST, ISO 27001, PCI-DSS)



References to Use:

Fortinet - IPS definition and active prevention
Palo Alto Networks - IPS functionality, detection, and deep learning
IBM (2025) - IPS evolution and integration
Check Point Software (2024) - IPS response mechanisms and detection
Cato Networks (2024) - Real-time protection and modern architecture
Juniper Networks - Prevention techniques and deployment
* ### Paragraph 5: IDS vs. IPS - Critical Comparison and Complementary Deployment
Main Theme: Understanding the differences, when to use each, and the value of integrated approaches
Supporting Points:

Critical differences:

Deployment: Out-of-band (IDS) vs. Inline (IPS)
Response: Passive alerting vs. Active blocking
Network impact: No impact vs. Must maintain throughput
False positive consequences: Extra alerts vs. Blocked legitimate traffic
Performance: IDS flexibility vs. IPS latency concerns


Specific use cases for each:

IDS strengths: forensics, monitoring, threat research, compliance logging, visibility
IPS strengths: real-time protection, automated response, exploit prevention, zero-day mitigation


Why both are valuable:

IDS provides comprehensive visibility without network impact
IPS provides immediate protection against active threats
Complementary deployment in defense-in-depth strategy


Unified IDPS solutions:

Combining detection and prevention in single platform
Flexibility to operate in IDS or IPS mode
Best of both approaches for comprehensive security



References to Use:

Sophos - IDS vs. IPS differences and use cases
Gupta et al. (2023) - Comparative analysis
Thapa & Mailewa (2020) - Role of both systems in modern networks
GeeksforGeeks - IDS vs IPS technical comparison
* ### Paragraph 6: Implementation Challenges and Best Practices
Main Theme: Practical considerations for deploying IDS/IPS effectively
Supporting Points:

IPS-specific challenges:

False positive management (blocking legitimate traffic risk)
Performance overhead and maintaining network speed
High availability requirements (cannot afford downtime)
Tuning complexity to balance security and usability


General implementation challenges:

Signature database management and keeping protections current
Evasion techniques attackers use to bypass systems
Cost considerations (hardware, licensing, personnel)
Skill requirements for effective management
Testing and validation without disrupting operations


Best practices for deployment:

Strategic placement of sensors and inline devices
Defense-in-depth approach with multiple detection points
Regular tuning and optimization to reduce false positives
Continuous updates for signatures and rules
Integration with SIEM, SOAR, and firewalls
Incident response procedures and workflows
Regular testing and security assessments
Comprehensive documentation and team training



References to Use:

Shafi et al. (2010) - IPS effectiveness in fast networks
Scarfone & Mell (2015) - Implementation challenges
Abdelkarim & Nasereddin (2011) - IPS advantages and disadvantages
Check Point Software (2024) - Best practices
Juniper Networks - Deployment guidelines
* ### Paragraph 7: Machine Learning, AI, and Future Trends
Main Theme: How advanced technologies are enhancing IDS/IPS and future directions
Supporting Points:

Current AI/ML enhancements:

Evolution beyond signature-based detection
Deep learning for advanced pattern recognition
AI-powered anomaly detection with reduced false positives
Behavioral analysis and predictive capabilities
Adaptive systems learning from new threats
Real-time threat intelligence integration


Real-world applications:

Enterprise network protection
Cloud security and virtualized environments
IoT and wireless network protection
Specific threat prevention: ransomware, DDoS, APTs, data exfiltration


Future trends and evolution:

Integration with cloud-native security
SASE and Zero Trust architecture evolution
Enhanced automation and orchestration
5G network security requirements
Convergence with endpoint detection and response (EDR)
Shift toward unified security platforms
Quantum-resistant cryptography considerations



References to Use:

Almiani et al. (2023) - Comprehensive review of AI-based IDS
Aldweesh et al. (2022) - Machine learning in network intrusion detection
Mazini et al. (2023) - Machine learning for cybersecurity
Derhab et al. (2022) - IDS/IPS for IoT networks and future trends
Sultana et al. (2019) - Research trends in network-based IDS
Cato Networks (2024) - Modern use cases and SASE integration
* ### Paragraph 8: Conclusion
Main Theme: Synthesizing the critical importance of integrated IDS/IPS approach
Supporting Points:

Restate thesis: Necessity of combining detection and prevention for comprehensive security
Summary of key findings:

IDS strengths: visibility, forensics, compliance, threat intelligence
IPS strengths: real-time protection, automation, exploit prevention, zero-day defense
Complementary nature creates defense-in-depth


Critical importance for modern threats:

Speed and sophistication of attacks require automated response
Human-only response is insufficient for modern threat landscape
Integration reduces SOC burden while improving security posture


Value of unified IDPS solutions:

Single platform combining detection and prevention
Flexibility to adapt to organizational needs
Essential component of comprehensive security architecture


Final thoughts:

Organizations must move beyond detection-only approaches
Proactive prevention is critical for protecting digital assets
Continuous evolution needed to stay ahead of emerging threats


Call to action: Implementing comprehensive intrusion detection AND prevention for robust security posture

References to Use:

Review and synthesize key sources used throughout paper
Final emphasis on integrated approach from primary academic sources