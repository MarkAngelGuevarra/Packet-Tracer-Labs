# 🌐 Mark Angel Guevarra | Network & Security Infrastructure Portfolio

![Networking](https://img.shields.io/badge/Networking-CCNA%20Level-blue?style=for-the-badge&logo=cisco)
![CyberSecurity](https://img.shields.io/badge/CyberSecurity-CyberOps-red?style=for-the-badge&logo=security)
![Infrastructure](https://img.shields.io/badge/Infrastructure-VirtualBox-green?style=for-the-badge&logo=virtualbox)

Welcome to my professional networking and cybersecurity portfolio. This repository serves as a comprehensive, hands-on documentation of my journey in network administration, infrastructure security, and ethical hacking. 

Through these `.pkt` and `.pka` labs, as well as a documented Virtual Machine infrastructure, I demonstrate practical, CCNA-level routing and switching capabilities alongside advanced CyberOps methodologies.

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

### 7️⃣ Office Network Labs
*Guided practice labs built with AI help: a small office, office Wi-Fi with a guest network, and a full office that survives a device failure.*
- **Read more**: [design, security measures and test results](7_Office_Network_Labs/README.md)

---

## 🔐 For security reviewers

Where to find each control in this repository. Only labs where the control is in place are listed.

| Control | Labs |
|---|---|
| Network separation and access rules | [file server access](3_Network_Security/README.md#named-standard-acls), [per-service rules](3_Network_Security/README.md#extended-acls-scenario-1), [named policy](3_Network_Security/README.md#extended-acls-scenario-2), [extended ACLs](3_Network_Security/README.md#extended-acls), [full office](7_Office_Network_Labs/README.md#lab-3-full-office-with-redundant-core) |
| Unauthorised devices on network ports | [port security](3_Network_Security/README.md#port-security), [switch security](3_Network_Security/README.md#switch-security) |
| Fake DHCP servers and ARP spoofing | [DHCP snooping](3_Network_Security/README.md#dhcp-snooping), [ARP inspection](3_Network_Security/README.md#dynamic-arp-inspection) |
| Guest Wi-Fi isolation | [office Wi-Fi](7_Office_Network_Labs/README.md#lab-2-office-wi-fi-with-guest-isolation) |
| Encryption between sites | [IPsec VPN](3_Network_Security/README.md#site-to-site-ipsec-vpn), [GRE over IPsec](3_Network_Security/README.md#gre-over-ipsec) |
| Protected device administration (SSH) | [OSPF challenge](1_Routing_and_Protocols/README.md#skills-challenge-ospf), [small office](7_Office_Network_Labs/README.md#lab-1-small-office-network) |
| Limiting what devices reveal | [CDP and LLDP](2_Switching_and_LANs/README.md#cdp-and-lldp) |
| Availability and failover | [HSRP](2_Switching_and_LANs/README.md#hsrp-gateway-redundancy), [HSRP with spanning tree](2_Switching_and_LANs/README.md#hsrp-matched-with-spanning-tree), [floating routes](1_Routing_and_Protocols/README.md#floating-static-routes), [full office](7_Office_Network_Labs/README.md#lab-3-full-office-with-redundant-core) |
| Backup and recovery | [restore a router](5_Miscellaneous_and_Basics/README.md#restore-and-back-up-configurations), [password recovery](6_Capture_the_Flag/README.md#router-password-recovery) |
| Central logs and shared time | [Syslog and NTP, 75/100](5_Miscellaneous_and_Basics/README.md#syslog-and-ntp), [full office](7_Office_Network_Labs/README.md#lab-3-full-office-with-redundant-core) |

---

## 📖 Lab documentation

Every lab file has its own entry: the task, what was done, the result, why it matters for security or operations, and how to check it. There are 58 coursework, practice and challenge files, plus 3 office labs.

Results were read by opening a copy of each file in Packet Tracer 9.0.0 on 26 and 27 December 2026. Labs that are unfinished or below full marks are shown as they are.

| Folder | Files | Documentation |
|---|---|---|
| Routing and Protocols | 16 | [Read](1_Routing_and_Protocols/README.md) |
| Switching and LANs | 6 | [Read](2_Switching_and_LANs/README.md) |
| Network Security | 23 | [Read](3_Network_Security/README.md) |
| Network Services and Basics | 10 | [Read](5_Miscellaneous_and_Basics/README.md) |
| Capture the Flag | 3 | [Read](6_Capture_the_Flag/README.md) |
| CyberOps virtual machines | Setup notes | [Read](4_CyberOps_and_Industrial/README.md) |
| Office Network Labs (guided practice labs built with AI help) | 3 | [Read](7_Office_Network_Labs/README.md) |

### All results

<details>
<summary><b>Routing and Protocols</b></summary>

| Lab | Result | File |
|---|---|---|
| [VLSM subnetting](1_Routing_and_Protocols/README.md#vlsm-subnetting) | Finished (settings checked) | [open](1_Routing_and_Protocols/Day%2015%20Lab%20-%20VLSM_Done.pkt) |
| [IPv6 addressing practice](1_Routing_and_Protocols/README.md#ipv6-addressing-practice) | 100% | [open](1_Routing_and_Protocols/4_4_6_Packet_Tracer_Configure_IPv6_Addressing%28Practice%29.pka) |
| [IPv6 configuration, part 1](1_Routing_and_Protocols/README.md#ipv6-configuration-part-1) | Finished (settings checked) | [open](1_Routing_and_Protocols/Day%2031%20Lab%20-%20IPv6%20Configuration%20%28Part%201%29_Done.pkt) |
| [IPv6 configuration, part 2](1_Routing_and_Protocols/README.md#ipv6-configuration-part-2) | Not finished | [open](1_Routing_and_Protocols/Day%2032%20Lab%20-%20IPv6%20Configuration%20%28Part%202%29_NotDone.pkt) |
| [Static and default routes for IPv4 and IPv6](1_Routing_and_Protocols/README.md#static-and-default-routes-for-ipv4-and-ipv6) | 100% | [open](1_Routing_and_Protocols/15.6.1%20Packet%20Tracer%20-%20Configure%20IPv4%20and%20IPv6%20Static%20and%20Default%20Routes_Done.pka) |
| [Floating static routes](1_Routing_and_Protocols/README.md#floating-static-routes) | Finished (settings checked) | [open](1_Routing_and_Protocols/Day%2024%20Lab%20-%20Floating%20Static%20Routes_Done.pkt) |
| [IPv6 static routes with a backup path](1_Routing_and_Protocols/README.md#ipv6-static-routes-with-a-backup-path) | Finished (settings checked) | [open](1_Routing_and_Protocols/Day%2033%20Lab%20-%20IPv6%20Static%20Routes_Done.pkt) |
| [Troubleshoot static and default routes](1_Routing_and_Protocols/README.md#troubleshoot-static-and-default-routes) | In progress: 64% | [open](1_Routing_and_Protocols/16.3.1%20Packet%20Tracer%20-%20Troubleshoot%20Static%20and%20Default%20Routes_InProgress_64pct.pka) |
| [Single-area OSPFv2 on point-to-point links](1_Routing_and_Protocols/README.md#single-area-ospfv2-on-point-to-point-links) | 100% | [open](1_Routing_and_Protocols/2.2.13%20Packet%20Tracer%20-%20Point-to-Point%20Single-Area%20OSPFv2%20Configuration_Done.pka) |
| [OSPF designated router election](1_Routing_and_Protocols/README.md#ospf-designated-router-election) | 100% | [open](1_Routing_and_Protocols/2.3.11%20Packet%20Tracer%20-%20Determine%20the%20DR%20and%20BDR_Done.pka) |
| [Tune single-area OSPFv2](1_Routing_and_Protocols/README.md#tune-single-area-ospfv2) | 100% | [open](1_Routing_and_Protocols/2.4.11%20Packet%20Tracer%20-%20Modify%20Single-Area%20OSPFv2_Done.pka) |
| [Share a default route through OSPF](1_Routing_and_Protocols/README.md#share-a-default-route-through-ospf) | 100% | [open](1_Routing_and_Protocols/2.5.3%20Packet%20Tracer%20-%20Propagate%20a%20Default%20Route%20in%20OSPFv2_Done.pka) |
| [Skills challenge: OSPF](1_Routing_and_Protocols/README.md#skills-challenge-ospf) | 98/100 | [open](1_Routing_and_Protocols/1.4.1.2%20Packet%20Tracer%20-%20Skills%20Integration%20Challenge%20OSPF_Mark%20Guevarra_Done.pka) |
| [EIGRP summary routes for IPv4 and IPv6](1_Routing_and_Protocols/README.md#eigrp-summary-routes-for-ipv4-and-ipv6) | 50/50 | [open](1_Routing_and_Protocols/8.1.2.5%20Packet%20Tracer%20-%20Configuring%20EIGRP%20Manual%20Summary%20Routes%20for%20IPv4%20and%20IPv6_Mark_Done.pka) |
| [Skills challenge: EIGRP and switching](1_Routing_and_Protocols/README.md#skills-challenge-eigrp-and-switching) | 100/100 | [open](1_Routing_and_Protocols/1.4.1.3%20Packet%20Tracer%20-%20Skills%20Integration%20Challenge%20EIGRP_Done.pka) |
| [Troubleshoot an enterprise network](1_Routing_and_Protocols/README.md#troubleshoot-an-enterprise-network) | In progress: 33/60 | [open](1_Routing_and_Protocols/9.2.3.12%20Packet%20Tracer%20-%20Troubleshooting%20Enterprise%20Networks%201_InProgress_33of60.pka) |

</details>

<details>
<summary><b>Switching and LANs</b></summary>

| Lab | Result | File |
|---|---|---|
| [Spanning tree](2_Switching_and_LANs/README.md#spanning-tree) | Finished (settings checked) | [open](2_Switching_and_LANs/Day%2021%20Lab%20-%20Configuring%20Spanning%20Tree_Done.pkt) |
| [Rapid spanning tree](2_Switching_and_LANs/README.md#rapid-spanning-tree) | Finished (settings checked) | [open](2_Switching_and_LANs/Day%2022%20Lab%20-%20Rapid%20STP_Done.pkt) |
| [EtherChannel](2_Switching_and_LANs/README.md#etherchannel) | Finished (settings checked) | [open](2_Switching_and_LANs/Day%2023%20Lab%20-%20EtherChannel_Done.pkt) |
| [CDP and LLDP](2_Switching_and_LANs/README.md#cdp-and-lldp) | Finished (settings checked) | [open](2_Switching_and_LANs/Day%2036%20Lab%20-%20CDP%20%26%20LLDP_Done.pkt) |
| [HSRP gateway redundancy](2_Switching_and_LANs/README.md#hsrp-gateway-redundancy) | 100% | [open](2_Switching_and_LANs/9.3.3%20Packet%20Tracer%20-%20HSRP%20Configuration%20Guide_Done.pka) |
| [HSRP matched with spanning tree](2_Switching_and_LANs/README.md#hsrp-matched-with-spanning-tree) | Finished (settings checked) | [open](2_Switching_and_LANs/Day%2052%20Lab%20-%20STP%20%26%20HSRP%20Synchronization_Done.pkt) |

</details>

<details>
<summary><b>Network Security</b></summary>

| Lab | Result | File |
|---|---|---|
| [Access control list demonstration](3_Network_Security/README.md#access-control-list-demonstration) | No score (observation lab) | [open](3_Network_Security/4.1.4%20Packet%20Tracer%20-%20ACL%20Demonstration_Done.pka) |
| [Numbered standard ACLs](3_Network_Security/README.md#numbered-standard-acls) | 100% | [open](3_Network_Security/5.1.8%20Packet%20Tracer%20-%20Configure%20Numbered%20Standard%20IPv4%20ACLs_Done.pka) |
| [Named standard ACLs](3_Network_Security/README.md#named-standard-acls) | 100% | [open](3_Network_Security/5.1.9%20Packet%20Tracer%20-%20Configure%20Named%20Standard%20IPv4%20ACLs_Done.pka) |
| [Modify standard ACLs](3_Network_Security/README.md#modify-standard-acls) | 100% | [open](3_Network_Security/5.2.7%20Packet%20Tracer%20-%20Configure%20and%20Modify%20Standard%20IPv4%20ACLs_Done.pka) |
| [Modify standard ACLs (blank starting copy)](3_Network_Security/README.md#modify-standard-acls-blank-starting-copy) | Not started: 0% | [open](3_Network_Security/5.2.7%20Packet%20Tracer%20-%20Configure%20and%20Modify%20Standard%20IPv4%20ACLs.pka) |
| [Extended ACLs, scenario 1](3_Network_Security/README.md#extended-acls-scenario-1) | 100% | [open](3_Network_Security/5.4.12%20Packet%20Tracer%20-%20Configure%20Extended%20IPv4%20ACLs%20-%20Scenario%201_Done.pka) |
| [Extended ACLs, scenario 2](3_Network_Security/README.md#extended-acls-scenario-2) | 100% | [open](3_Network_Security/5.4.13%20Packet%20Tracer%20-%20Configure%20Extended%20IPv4%20ACLs%20-%20Scenario%202_Done.pka) |
| [Extended ACLs](3_Network_Security/README.md#extended-acls) | Finished (settings checked) | [open](3_Network_Security/Day%2035%20Lab%20-%20Extended%20ACLs_Done.pkt) |
| [ACL challenge](3_Network_Security/README.md#acl-challenge) | In progress: 85% | [open](3_Network_Security/5.5.1-Packet-Tracer-IPv4-ACL-Implementation-Challenge%28incomplete%29.pka) |
| [Port security](3_Network_Security/README.md#port-security) | 100% | [open](3_Network_Security/11.1.10%20Packet%20Tracer%20-%20Implement%20Port%20Security_Done.pka) |
| [Switch security](3_Network_Security/README.md#switch-security) | 100% | [open](3_Network_Security/11.6.1%20Packet%20Tracer%20-%20Switch%20Security%20Configuration_Done.pka) |
| [DHCP snooping](3_Network_Security/README.md#dhcp-snooping) | Finished (settings checked) | [open](3_Network_Security/Day%2050%20Lab%20-%20DHCP%20Snooping_Done.pkt) |
| [Dynamic ARP inspection](3_Network_Security/README.md#dynamic-arp-inspection) | Finished (settings checked) | [open](3_Network_Security/Day%2051%20Lab%20-%20Dynamic%20ARP%20Inspection_Done.pkt) |
| [PPP with PAP and CHAP](3_Network_Security/README.md#ppp-with-pap-and-chap) | In progress: 60/90 | [open](3_Network_Security/3.3.2.7%20Packet%20Tracer%20-%20Configuring%20PAP%20and%20CHAP%20Authentication_InProgress_60of90.pka) |
| [Troubleshoot PPP authentication](3_Network_Security/README.md#troubleshoot-ppp-authentication) | 88/100 | [open](3_Network_Security/3.4.1.4%20Packet%20Tracer%20-%20Troubleshooting%20PPP%20with%20Authentication_Done.pka) |
| [GRE tunnel](3_Network_Security/README.md#gre-tunnel) | 100/100 | [open](3_Network_Security/7.2.2.3%20Packet%20Tracer%20-%20Configuring%20GRE_Done.pka) |
| [GRE tunnel with OSPF](3_Network_Security/README.md#gre-tunnel-with-ospf) | Finished (settings checked) | [open](3_Network_Security/Day%2053%20Lab%20-%20GRE%20Tunnels_Done.pkt) |
| [GRE over IPsec](3_Network_Security/README.md#gre-over-ipsec) | 78/78 | [open](3_Network_Security/7.3.2.8%20Packet%20Tracer%20-%20Configuring%20GRE%20Over%20IPsec_Done.pka) |
| [Site-to-site IPsec VPN](3_Network_Security/README.md#site-to-site-ipsec-vpn) | 60/60 | [open](3_Network_Security/7.1.2.4%20Packet%20Tracer%20-%20Configuring%20VPNs%20%28Optional%29_Done.pka) |
| [Troubleshoot GRE](3_Network_Security/README.md#troubleshoot-gre) | In progress: 20/100 | [open](3_Network_Security/7.2.2.4%20Packet%20Tracer%20-%20Troubleshooting%20GRE_Done.pka) |
| [Own build: VPN between two LANs](3_Network_Security/README.md#own-build-vpn-between-two-lans) | Own build: LAN-to-LAN ping works | [open](3_Network_Security/Mark_Guevarra_VPN_Lab_Done.pkt) |
| [Class activity: OSPF with authentication and VPN settings](3_Network_Security/README.md#class-activity-ospf-with-authentication-and-vpn-settings) | Own build: LAN-to-LAN ping works | [open](3_Network_Security/Activity%20Asynchronous_MarkGuevarra_Done.pkt) |
| [Own build: VPN between an ASA firewall and a router](3_Network_Security/README.md#own-build-vpn-between-an-asa-firewall-and-a-router) | In progress | [open](3_Network_Security/CCNA_Security_Site-to-Site_VPN_ASA_ISR_InProgress.pkt) |

</details>

<details>
<summary><b>Network Services and Basics</b></summary>

| Lab | Result | File |
|---|---|---|
| [Basic switch and PC connectivity](5_Miscellaneous_and_Basics/README.md#basic-switch-and-pc-connectivity) | 100% | [open](5_Miscellaneous_and_Basics/11.1.4%20Packet%20Tracer%20-%20Implement%20Basic%20Connectivity_Done.pka) |
| [Restore and back up configurations](5_Miscellaneous_and_Basics/README.md#restore-and-back-up-configurations) | 100% | [open](5_Miscellaneous_and_Basics/10.6.10%20Packet%20Tracer%20-%20Back%20Up%20Configuration%20Files_Done.pka) |
| [DHCPv4 with relay, guided](5_Miscellaneous_and_Basics/README.md#dhcpv4-with-relay-guided) | 72% | [open](5_Miscellaneous_and_Basics/7.2.10%20Packet%20Tracer%20-%20Configure%20DHCPv4_Done.pka) |
| [DHCPv4 with relay, full lab](5_Miscellaneous_and_Basics/README.md#dhcpv4-with-relay-full-lab) | 100% | [open](5_Miscellaneous_and_Basics/7.4.1%20Packet%20Tracer%20-%20Implement%20DHCPv4_Done.pka) |
| [DNS](5_Miscellaneous_and_Basics/README.md#dns) | Finished (settings checked) | [open](5_Miscellaneous_and_Basics/Day%2038%20Lab%20-%20DNS_Done.pkt) |
| [DHCP snooping (second copy)](5_Miscellaneous_and_Basics/README.md#dhcp-snooping-second-copy) | Finished (settings checked) | [open](5_Miscellaneous_and_Basics/Day%2050%20Lab%20-%20DHCP%20Snooping_Done.pkt) |
| [Static NAT](5_Miscellaneous_and_Basics/README.md#static-nat) | 100% | [open](5_Miscellaneous_and_Basics/6.4.5%20Packet%20Tracer%20-%20Configure%20Static%20NAT_Done.pka) |
| [Dynamic NAT](5_Miscellaneous_and_Basics/README.md#dynamic-nat) | 100% | [open](5_Miscellaneous_and_Basics/6.5.6%20Packet%20Tracer%20-%20Configure%20Dynamic%20NAT_Done.pka) |
| [PAT (NAT overload)](5_Miscellaneous_and_Basics/README.md#pat-nat-overload) | 100% | [open](5_Miscellaneous_and_Basics/6.6.7%20Packet%20Tracer%20-%20Configure%20PAT_Done.pka) |
| [Syslog and NTP](5_Miscellaneous_and_Basics/README.md#syslog-and-ntp) | 75/100 | [open](5_Miscellaneous_and_Basics/8.1.2.5%20Packet%20Tracer%20-%20Configuring%20Syslog%20and%20NTP_Mark_Done.pka) |

</details>

<details>
<summary><b>Capture the Flag</b></summary>

| Lab | Result | File |
|---|---|---|
| [Router Password Recovery](6_Capture_the_Flag/README.md#router-password-recovery) | Designed and solved by me | [open](6_Capture_the_Flag/Capture%20the%20Flag%20-%20Router%20Password%20Recovery.pka) |
| [Undocumented Router Investigation](6_Capture_the_Flag/README.md#undocumented-router-investigation) | Designed and solved by me | [open](6_Capture_the_Flag/Capture%20the%20Flag%20-%20Undocumented%20Router%20Investigation.pka) |
| [VLAN and Routing Repair](6_Capture_the_Flag/README.md#vlan-and-routing-repair) | Designed and solved by me | [open](6_Capture_the_Flag/Capture%20the%20Flag%20-%20VLAN%20and%20Routing%20Repair.pka) |

</details>

### Not finished or below full marks

| Lab | Result |
|---|---|
| [Troubleshoot static and default routes](1_Routing_and_Protocols/README.md#troubleshoot-static-and-default-routes) | In progress: 64% |
| [IPv6 configuration, part 2](1_Routing_and_Protocols/README.md#ipv6-configuration-part-2) | Not finished |
| [Skills challenge: OSPF](1_Routing_and_Protocols/README.md#skills-challenge-ospf) | 98/100 |
| [Troubleshoot an enterprise network](1_Routing_and_Protocols/README.md#troubleshoot-an-enterprise-network) | In progress: 33/60 |
| [Modify standard ACLs (blank starting copy)](3_Network_Security/README.md#modify-standard-acls-blank-starting-copy) | Not started: 0% |
| [ACL challenge](3_Network_Security/README.md#acl-challenge) | In progress: 85% |
| [PPP with PAP and CHAP](3_Network_Security/README.md#ppp-with-pap-and-chap) | In progress: 60/90 |
| [Troubleshoot PPP authentication](3_Network_Security/README.md#troubleshoot-ppp-authentication) | 88/100 |
| [Troubleshoot GRE](3_Network_Security/README.md#troubleshoot-gre) | In progress: 20/100 |
| [Own build: VPN between an ASA firewall and a router](3_Network_Security/README.md#own-build-vpn-between-an-asa-firewall-and-a-router) | In progress |
| [DHCPv4 with relay, guided](5_Miscellaneous_and_Basics/README.md#dhcpv4-with-relay-guided) | 72% |
| [Syslog and NTP](5_Miscellaneous_and_Basics/README.md#syslog-and-ntp) | 75/100 |

Some of these files still have `_Done` in their name. The result in the table is the correct one.

---

## 🚀 Getting Started

To explore these labs on your local machine:

1. **Clone the repository:**
   ```bash
   git clone https://github.com/MarkAngelGuevarra/Packet-Tracer-Labs.git
   ```
2. **Prerequisites:** 
   - Cisco Packet Tracer (version 9.0.0 recommended; the office labs were built in it).
   - VirtualBox (for replicating the CyberOps environment).
3. **Explore:** Open any `.pkt` or `.pka` file directly in Packet Tracer to interact with the topology and review device configurations.

---

## 📬 Let's Connect

I am actively expanding my skill set and seeking opportunities to contribute to network engineering, infrastructure, and cybersecurity teams. 

- **Email**: [marcangelguevarra@gmail.com](mailto:marcangelguevarra@gmail.com)
- **GitHub**: [MarkAngelGuevarra](https://github.com/MarkAngelGuevarra)

> *"Building secure, scalable, and resilient networks."*
