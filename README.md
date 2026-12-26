# 🌐 Mark Angel Guevarra | Network & Security Infrastructure Portfolio

![Networking](https://img.shields.io/badge/Networking-CCNA%20Level-blue?style=for-the-badge&logo=cisco)
![CyberSecurity](https://img.shields.io/badge/CyberSecurity-CyberOps-red?style=for-the-badge&logo=security)
![Infrastructure](https://img.shields.io/badge/Infrastructure-VirtualBox-green?style=for-the-badge&logo=virtualbox)

Welcome to my professional networking and cybersecurity portfolio. This repository serves as a comprehensive, hands-on documentation of my journey in network administration, infrastructure security, and ethical hacking. 

Through these fully configured `.pkt` and `.pka` labs, as well as a documented Virtual Machine infrastructure, I demonstrate practical, CCNA-level routing and switching capabilities alongside advanced CyberOps methodologies.

---

## 🛠️ Core Competencies Demonstrated

- **Enterprise Routing & Switching**: OSPF, EIGRP, STP/RSTP, EtherChannel, VLSM, HSRP.
- **Network Security**: Standard/Extended ACLs, DHCP Snooping, Dynamic ARP Inspection, PPP Authentication.
- **VPN & Tunneling**: GRE Tunnels, GRE over IPsec.
- **CyberOps & PenTesting**: Security Onion, Kali Linux, Parrot OS, BlackArch.
- **Infrastructure Services**: DHCPv4, DNS, Syslog, NTP, IPv6 configurations.

---

## 📂 Portfolio Structure & Lab Highlights

### 1️⃣ Routing and Protocols
*Complex routing topologies and dynamic protocol implementations.*
- **OSPF & EIGRP**: Single-Area OSPFv2, EIGRP Manual Summary Routes for IPv4/IPv6.
- **IP Addressing**: VLSM planning and comprehensive IPv6 configuration & static routing.
- **Resilience**: Floating Static Routes.

### 2️⃣ Switching and LANs
*Layer 2 technologies focusing on redundancy and performance.*
- **Redundancy Protocols**: Spanning Tree Protocol (STP), Rapid STP, and HSRP Synchronization.
- **Link Aggregation**: EtherChannel implementation.
- **Discovery**: CDP & LLDP configurations.

### 3️⃣ Network Security
*Securing the perimeter and internal network traffic.*
- **Traffic Filtering**: Comprehensive Standard and Extended IPv4 ACLs.
- **Layer 2 Security**: DHCP Snooping and Dynamic ARP Inspection.
- **Secure Communications**: GRE Tunnels and Site-to-Site VPNs.

### 4️⃣ CyberOps & Virtual Infrastructure
*A complete local VirtualBox infrastructure designed for threat hunting and penetration testing.*
- **Security Monitoring**: Dual-adapter Security Onion deployments.
- **Offensive Security**: Dedicated Kali Linux, Parrot OS, and BlackArch instances.
- **Vulnerable Targets**: Metasploitable2 and OWASP-BWA for safe exploitation practice.
- **Cisco NetAcad Environments**: DEVASC-LABVM and Cybersecurity LabVM Workstations.

### 5️⃣ Miscellaneous & Network Services
*Foundational services that keep the network functional and auditable.*
- **Services**: DHCPv4, DNS.
- **Logging & Time**: Syslog and NTP configurations.

### 6️⃣ Capture the Flag (CTF)
*Challenges I designed and solved in Cisco Packet Tracer, covering network troubleshooting, device access and recovery.*

| Challenge | Objective |
|---|---|
| [Router Password Recovery](6_Capture_the_Flag/Capture%20the%20Flag%20-%20Router%20Password%20Recovery.pka) | Use console access to recover a router whose enable secret was lost, then retrieve the flag. |
| [Undocumented Router Investigation](6_Capture_the_Flag/Capture%20the%20Flag%20-%20Undocumented%20Router%20Investigation.pka) | Gain access to a router that was left without documentation and find the flag hidden on it. |
| [VLAN and Routing Repair](6_Capture_the_Flag/Capture%20the%20Flag%20-%20VLAN%20and%20Routing%20Repair.pka) | Correct VLAN, IP addressing and routing errors in a small office network to restore connectivity. |

---

## Labs added in December 2026

Each result below is what the file shows when opened in Packet Tracer 9.0.0 (checked 26 December 2026). File names end in `_Done` or `_InProgress`, with the score where there is one.

### Finished

| Lab | Folder | Result |
|---|---|---|
| [OSPF: DR and BDR election](1_Routing_and_Protocols/2.3.11%20Packet%20Tracer%20-%20Determine%20the%20DR%20and%20BDR_Done.pka) | 1_Routing_and_Protocols | 100% |
| [OSPF: propagate a default route](1_Routing_and_Protocols/2.5.3%20Packet%20Tracer%20-%20Propagate%20a%20Default%20Route%20in%20OSPFv2_Done.pka) | 1_Routing_and_Protocols | 100% |
| [IPv4 and IPv6 static and default routes](1_Routing_and_Protocols/15.6.1%20Packet%20Tracer%20-%20Configure%20IPv4%20and%20IPv6%20Static%20and%20Default%20Routes_Done.pka) | 1_Routing_and_Protocols | 100% |
| [HSRP](2_Switching_and_LANs/9.3.3%20Packet%20Tracer%20-%20HSRP%20Configuration%20Guide_Done.pka) | 2_Switching_and_LANs | 100% |
| [Port security](3_Network_Security/11.1.10%20Packet%20Tracer%20-%20Implement%20Port%20Security_Done.pka) | 3_Network_Security | 100% |
| [Switch security](3_Network_Security/11.6.1%20Packet%20Tracer%20-%20Switch%20Security%20Configuration_Done.pka) | 3_Network_Security | 100% |
| [ACL demonstration](3_Network_Security/4.1.4%20Packet%20Tracer%20-%20ACL%20Demonstration_Done.pka) | 3_Network_Security | No score (observation lab) |
| [Named standard ACLs](3_Network_Security/5.1.9%20Packet%20Tracer%20-%20Configure%20Named%20Standard%20IPv4%20ACLs_Done.pka) | 3_Network_Security | 100% |
| [Modify standard ACLs](3_Network_Security/5.2.7%20Packet%20Tracer%20-%20Configure%20and%20Modify%20Standard%20IPv4%20ACLs_Done.pka) | 3_Network_Security | 100% |
| [Extended ACLs, scenario 1](3_Network_Security/5.4.12%20Packet%20Tracer%20-%20Configure%20Extended%20IPv4%20ACLs%20-%20Scenario%201_Done.pka) | 3_Network_Security | 100% |
| [Extended ACLs, scenario 2](3_Network_Security/5.4.13%20Packet%20Tracer%20-%20Configure%20Extended%20IPv4%20ACLs%20-%20Scenario%202_Done.pka) | 3_Network_Security | 100% |
| [VPN lab: two LANs over a GRE tunnel with OSPF](3_Network_Security/Mark_Guevarra_VPN_Lab_Done.pkt) | 3_Network_Security | Own build, LAN-to-LAN ping works |
| [Class activity: four routers running OSPF between two LANs](3_Network_Security/Activity%20Asynchronous_MarkGuevarra_Done.pkt) | 3_Network_Security | Own build, LAN-to-LAN ping works |
| [Static NAT](5_Miscellaneous_and_Basics/6.4.5%20Packet%20Tracer%20-%20Configure%20Static%20NAT_Done.pka) | 5_Miscellaneous_and_Basics | 100% |
| [Dynamic NAT](5_Miscellaneous_and_Basics/6.5.6%20Packet%20Tracer%20-%20Configure%20Dynamic%20NAT_Done.pka) | 5_Miscellaneous_and_Basics | 100% |
| [PAT](5_Miscellaneous_and_Basics/6.6.7%20Packet%20Tracer%20-%20Configure%20PAT_Done.pka) | 5_Miscellaneous_and_Basics | 100% |
| [DHCPv4](5_Miscellaneous_and_Basics/7.4.1%20Packet%20Tracer%20-%20Implement%20DHCPv4_Done.pka) | 5_Miscellaneous_and_Basics | 100% |
| [Back up configurations to a TFTP server](5_Miscellaneous_and_Basics/10.6.10%20Packet%20Tracer%20-%20Back%20Up%20Configuration%20Files_Done.pka) | 5_Miscellaneous_and_Basics | 100% |
| [Basic switch and PC connectivity](5_Miscellaneous_and_Basics/11.1.4%20Packet%20Tracer%20-%20Implement%20Basic%20Connectivity_Done.pka) | 5_Miscellaneous_and_Basics | 100% |

### In progress

| Lab | Folder | Result |
|---|---|---|
| [Troubleshoot static and default routes](1_Routing_and_Protocols/16.3.1%20Packet%20Tracer%20-%20Troubleshoot%20Static%20and%20Default%20Routes_InProgress_64pct.pka) | 1_Routing_and_Protocols | 64% |
| [Troubleshoot an enterprise network](1_Routing_and_Protocols/9.2.3.12%20Packet%20Tracer%20-%20Troubleshooting%20Enterprise%20Networks%201_InProgress_33of60.pka) | 1_Routing_and_Protocols | 33/60 |
| [PPP with PAP and CHAP](3_Network_Security/3.3.2.7%20Packet%20Tracer%20-%20Configuring%20PAP%20and%20CHAP%20Authentication_InProgress_60of90.pka) | 3_Network_Security | 60/90 |
| [Site-to-site VPN between an ASA firewall and an ISR router](3_Network_Security/CCNA_Security_Site-to-Site_VPN_ASA_ISR_InProgress.pkt) | 3_Network_Security | Own build, sites cannot ping each other yet |

---

## 🚀 Getting Started

To explore these labs on your local machine:

1. **Clone the repository:**
   ```bash
   git clone https://github.com/MarkAngelGuevarra/Packet-Tracer-Labs.git
   ```
2. **Prerequisites:** 
   - Cisco Packet Tracer (Version 8.0+ recommended).
   - VirtualBox (for replicating the CyberOps environment).
3. **Explore:** Open any `.pkt` or `.pka` file directly in Packet Tracer to interact with the topology and review device configurations.

---

## 📬 Let's Connect

I am actively expanding my skill set and seeking opportunities to contribute to network engineering, infrastructure, and cybersecurity teams. 

- **Email**: [marcangelguevarra@gmail.com](mailto:marcangelguevarra@gmail.com)
- **GitHub**: [MarkAngelGuevarra](https://github.com/MarkAngelGuevarra)

> *"Building secure, scalable, and resilient networks."*
