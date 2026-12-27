# Network Security

Who may reach what, who may plug in, and how traffic between sites is protected.

[Back to the main page](../README.md)

## How to read this page

- **Result** is what the file itself shows. A score comes from Packet Tracer's own checker.
- **What was done** lists the steps the lab asks for, completed as far as the result shows.
- **Finished (settings checked)** means the file has no built-in score. The main settings were read on a device in the lab to confirm the work is there.
- **In progress** labs are kept and labelled on purpose, so the record is honest.

## Labs on this page

| Lab | Result |
|---|---|
| [Access control list demonstration](#access-control-list-demonstration) | No score (observation lab) |
| [Numbered standard ACLs](#numbered-standard-acls) | 100% |
| [Named standard ACLs](#named-standard-acls) | 100% |
| [Modify standard ACLs](#modify-standard-acls) | 100% |
| [Modify standard ACLs (blank starting copy)](#modify-standard-acls-blank-starting-copy) | Not started: 0% |
| [Extended ACLs, scenario 1](#extended-acls-scenario-1) | 100% |
| [Extended ACLs, scenario 2](#extended-acls-scenario-2) | 100% |
| [Extended ACLs](#extended-acls) | Finished (settings checked) |
| [ACL challenge](#acl-challenge) | In progress: 85% |
| [Port security](#port-security) | 100% |
| [Switch security](#switch-security) | 100% |
| [DHCP snooping](#dhcp-snooping) | Finished (settings checked) |
| [Dynamic ARP inspection](#dynamic-arp-inspection) | Finished (settings checked) |
| [PPP with PAP and CHAP](#ppp-with-pap-and-chap) | In progress: 60/90 |
| [Troubleshoot PPP authentication](#troubleshoot-ppp-authentication) | 88/100 |
| [GRE tunnel](#gre-tunnel) | 100/100 |
| [GRE tunnel with OSPF](#gre-tunnel-with-ospf) | Finished (settings checked) |
| [GRE over IPsec](#gre-over-ipsec) | 78/78 |
| [Site-to-site IPsec VPN](#site-to-site-ipsec-vpn) | 60/60 |
| [Troubleshoot GRE](#troubleshoot-gre) | In progress: 20/100 |
| [Own build: VPN between two LANs](#own-build-vpn-between-two-lans) | Own build: LAN-to-LAN ping works |
| [Class activity: OSPF with authentication and VPN settings](#class-activity-ospf-with-authentication-and-vpn-settings) | Own build: LAN-to-LAN ping works |
| [Own build: VPN between an ASA firewall and a router](#own-build-vpn-between-an-asa-firewall-and-a-router) | In progress |

## Access control lists

### Access control list demonstration

**File:** [4.1.4 Packet Tracer - ACL Demonstration_Done.pka](4.1.4%20Packet%20Tracer%20-%20ACL%20Demonstration_Done.pka)  
**Result:** No score (observation lab) (saved October 2025)

**Task.** See how an access control list (ACL) blocks pings to other networks, then what changes when it is removed.

**What was done**

- Tested local and remote pings with the ACL in place.
- Found the ACL and where it was applied, removed it and tested again.

**Why it matters.** Shows the habit of testing before and after every rule change.

**How to check it.** `show access-lists` and `show running-config`.

### Numbered standard ACLs

**File:** [5.1.8 Packet Tracer - Configure Numbered Standard IPv4 ACLs_Done.pka](5.1.8%20Packet%20Tracer%20-%20Configure%20Numbered%20Standard%20IPv4%20ACLs_Done.pka)  
**Result:** 100% (saved January 2026)

**Task.** Filter traffic between LANs by source address on a three-router network.

**What was done**

- Planned which LANs may not reach the web server network and the R3 network.
- Wrote the numbered ACLs on R2 and R3 and applied them close to the destination.

**Why it matters.** Network separation is the first control most security standards ask for.

**How to check it.** `show access-lists` and `show ip interface`.

### Named standard ACLs

**File:** [5.1.9 Packet Tracer - Configure Named Standard IPv4 ACLs_Done.pka](5.1.9%20Packet%20Tracer%20-%20Configure%20Named%20Standard%20IPv4%20ACLs_Done.pka)  
**Result:** 100% (saved October 2025)

**Task.** Protect a file server so only the web manager's PC and the web server can reach it.

**What was done**

- Created the ACL `File_Server_Restrictions` with two allowed hosts and everything else denied.
- Applied it to the file server network and tested from each PC.

**Why it matters.** Least privilege in practice: allow the two that need it, deny the rest.

**How to check it.** `show access-lists` shows the match counters going up.

### Modify standard ACLs

**File:** [5.2.7 Packet Tracer - Configure and Modify Standard IPv4 ACLs_Done.pka](5.2.7%20Packet%20Tracer%20-%20Configure%20and%20Modify%20Standard%20IPv4%20ACLs_Done.pka)  
**Result:** 100% (saved October 2025)

**Task.** Apply access rules between two offices, then change a rule without breaking the others.

**What was done**

- Checked that everything could connect before filtering.
- Wrote standard ACLs on R1 and R3 for the policy between the offices.
- Edited an existing ACL and tested again.

**Why it matters.** Rules change often. Editing them safely matters as much as writing them.

**How to check it.** `show access-lists` on R1 and R3.

### Modify standard ACLs (blank starting copy)

**File:** [5.2.7 Packet Tracer - Configure and Modify Standard IPv4 ACLs.pka](5.2.7%20Packet%20Tracer%20-%20Configure%20and%20Modify%20Standard%20IPv4%20ACLs.pka)  
**Result:** Not started: 0%

**Task.** The untouched starting file of the lab above, kept so anyone can try it.

**Status**

- Nothing configured on purpose. The finished version is the `_Done` file.

**Why it matters.** Useful for comparing before and after.

**How to check it.** Open it beside the finished file and compare `show running-config`.

### Extended ACLs, scenario 1

**File:** [5.4.12 Packet Tracer - Configure Extended IPv4 ACLs - Scenario 1_Done.pka](5.4.12%20Packet%20Tracer%20-%20Configure%20Extended%20IPv4%20ACLs%20-%20Scenario%201_Done.pka)  
**Result:** 100% (saved October 2025)

**Task.** Allow each LAN only the server service it needs.

**What was done**

- Numbered ACL: the PC1 network may use FTP and ping.
- Named ACL: the PC2 network may use the web service and ping.
- Applied both where the traffic enters the router.

**Why it matters.** Filtering by service, not only by address, is how real firewall rules are written.

**How to check it.** `show access-lists` on R1, then try FTP and the web page from each PC.

### Extended ACLs, scenario 2

**File:** [5.4.13 Packet Tracer - Configure Extended IPv4 ACLs - Scenario 2_Done.pka](5.4.13%20Packet%20Tracer%20-%20Configure%20Extended%20IPv4%20ACLs%20-%20Scenario%202_Done.pka)  
**Result:** 100% (saved October 2025)

**Task.** Block different services for three PCs with one named ACL.

**What was done**

- Blocked web access (HTTP and HTTPS) from PC1, FTP from PC2 and ping from PC3 to two internet servers.
- Allowed all other traffic and applied the ACL on RT1.

**Why it matters.** One ordered list can carry a whole policy. The order of the lines decides the result.

**How to check it.** `show access-lists` on RT1.

### Extended ACLs

**File:** [Day 35 Lab - Extended ACLs_Done.pkt](Day%2035%20Lab%20-%20Extended%20ACLs_Done.pkt)  
**Result:** Finished (settings checked)

**Task.** Enforce three rules: one LAN may not reach PC1, one LAN may not use DNS on SRV1, one LAN may not open web pages on SRV2.

**What was done**

- Wrote two named ACLs, `BLOCK_DNS_SRV1` and `BLOCK_PC1_AND_WEB_SRV2`, on R1.
- Applied both inbound, close to the source, so blocked traffic never crosses the WAN link.

**Why it matters.** Clear ACL names tell the next administrator what a rule is for.

**How to check it.** `show access-lists` and `show running-config | include access` on R1.

### ACL challenge

**File:** [5.5.1-Packet-Tracer-IPv4-ACL-Implementation-Challenge(incomplete).pka](5.5.1-Packet-Tracer-IPv4-ACL-Implementation-Challenge%28incomplete%29.pka)  
**Result:** In progress: 85% (saved October 2025)

**Task.** Secure a headquarters and a branch with standard and extended named ACLs, including who may log in to the router.

**Status**

- Most of the required ACLs are in place. The rest of the requirements still need to be completed.

**Why it matters.** Covers user traffic and management access in one policy.

**How to check it.** `show access-lists`, `show ip interface`, `show running-config | section line vty`.

## Protection at the switch port

### Port security

**File:** [11.1.10 Packet Tracer - Implement Port Security_Done.pka](11.1.10%20Packet%20Tracer%20-%20Implement%20Port%20Security_Done.pka)  
**Result:** 100% (saved May 2026)

**Task.** Stop an unknown laptop from using a network port that belongs to a known PC.

**What was done**

- Allowed one device per port on S1 and saved its MAC address (sticky learning).
- Set the ports to drop and log unknown devices (restrict mode).
- Shut every unused port.
- Tested with the "Rogue Laptop".

**Why it matters.** The first barrier against someone plugging in an unauthorised device.

**How to check it.** `show port-security interface f0/2` shows the violation count.

### Switch security

**File:** [11.6.1 Packet Tracer - Switch Security Configuration_Done.pka](11.6.1%20Packet%20Tracer%20-%20Switch%20Security%20Configuration_Done.pka)  
**Result:** 100% (saved May 2026)

**Task.** Harden two access switches in a partly configured network.

**What was done**

- Set the trunks by hand, turned off automatic trunk negotiation and moved the native VLAN to an unused one (100).
- Shut unused ports and moved them to a "BlackHole" VLAN (999).
- Turned on port security with a limit of four devices, plus PortFast and BPDU Guard.

**Why it matters.** Defends against VLAN hopping, rogue switches and open wall ports.

**How to check it.** `show interfaces trunk`, `show port-security`, `show vlan brief`.

### DHCP snooping

**File:** [Day 50 Lab - DHCP Snooping_Done.pkt](Day%2050%20Lab%20-%20DHCP%20Snooping_Done.pkt)  
**Result:** Finished (settings checked)

**Task.** Stop a fake DHCP server from handing out false network settings.

**What was done**

- Set up R1 as the DHCP server.
- Turned on DHCP snooping on the switches and trusted only the uplink ports.
- Turned off option 82 so that PCs get their addresses correctly.

**Why it matters.** A fake DHCP server can send all user traffic through an attacker. Snooping drops its offers.

**How to check it.** `show ip dhcp snooping` and `show ip dhcp snooping binding` on SW2.

### Dynamic ARP inspection

**File:** [Day 51 Lab - Dynamic ARP Inspection_Done.pkt](Day%2051%20Lab%20-%20Dynamic%20ARP%20Inspection_Done.pkt)  
**Result:** Finished (settings checked)

**Task.** Block ARP spoofing, where an attacker pretends to be the gateway.

**What was done**

- Built on DHCP snooping, which supplies the list of valid addresses.
- Turned on ARP inspection for VLAN 1 with the source MAC, destination MAC and IP checks.
- Trusted only ports that lead to a router or switch.

**Why it matters.** Prevents a common man-in-the-middle attack on office networks.

**How to check it.** `show ip arp inspection` on SW2.

## Link authentication

### PPP with PAP and CHAP

**File:** [3.3.2.7 Packet Tracer - Configuring PAP and CHAP Authentication_InProgress_60of90.pka](3.3.2.7%20Packet%20Tracer%20-%20Configuring%20PAP%20and%20CHAP%20Authentication_InProgress_60of90.pka)  
**Result:** In progress: 60/90 (saved April 2026)

**Task.** Make routers prove who they are before a serial link comes up.

**Status**

- Part of the PPP and authentication settings are in place. The remaining links still need to be completed.

**Why it matters.** CHAP never sends the password itself. PAP sends it in clear text, which is why CHAP is preferred.

**How to check it.** `show interfaces serial 0/0/0` and `debug ppp authentication`.

### Troubleshoot PPP authentication

**File:** [3.4.1.4 Packet Tracer - Troubleshooting PPP with Authentication_Done.pka](3.4.1.4%20Packet%20Tracer%20-%20Troubleshooting%20PPP%20with%20Authentication_Done.pka)  
**Result:** 88/100 (saved April 2026)

**Task.** Repair a three-router network where cabling, clock rates, PPP and CHAP were set wrongly.

**What was done**

- The lab goes layer by layer: cabling and interfaces, then clock rates, PPP and CHAP, then addressing and routes.
- 88 of the 100 points are met. The rest is still open.

**Why it matters.** Shows a layer-by-layer method instead of guessing.

**How to check it.** `show ip interface brief`, `show interfaces serial`, `show running-config | include username`.

## Tunnels and VPNs

### GRE tunnel

**File:** [7.2.2.3 Packet Tracer - Configuring GRE_Done.pka](7.2.2.3%20Packet%20Tracer%20-%20Configuring%20GRE_Done.pka)  
**Result:** 100/100 (saved April 2026)

**Task.** Join two office networks across a public network with a GRE tunnel.

**What was done**

- Checked the path between RA and RB.
- Built Tunnel 0 (10.10.10.0/30) between them and routed the office networks through it.
- Confirmed that the PCs can reach each other.

**Why it matters.** GRE connects sites but does not encrypt. That is why the GRE over IPsec lab follows.

**How to check it.** `show interfaces tunnel 0` and `show ip route`.

### GRE tunnel with OSPF

**File:** [Day 53 Lab - GRE Tunnels_Done.pkt](Day%2053%20Lab%20-%20GRE%20Tunnels_Done.pkt)  
**Result:** Finished (settings checked)

**Task.** Connect Office A and Office B across a provider network and let them share routes.

**What was done**

- Built Tunnel 0 (192.168.1.0/30) between R1 and R2.
- Ran OSPF over the tunnel, so R1 learns the Office B network from R2.

**Why it matters.** Shows why GRE is used: it carries routing protocols that a plain IPsec tunnel does not.

**How to check it.** `show ip route ospf` on R1 lists 10.0.2.0/24 through Tunnel0.

### GRE over IPsec

**File:** [7.3.2.8 Packet Tracer - Configuring GRE Over IPsec_Done.pka](7.3.2.8%20Packet%20Tracer%20-%20Configuring%20GRE%20Over%20IPsec_Done.pka)  
**Result:** 78/78 (saved April 2026)

**Task.** Encrypt the tunnels between a main office and two branches.

**What was done**

- Turned on the router security features.
- Configured IPsec: key exchange policy, transform set, crypto map and the traffic to protect.
- Built two GRE tunnels inside the encrypted path and tested them.

**Why it matters.** Combines GRE, which carries routing, with IPsec, which keeps the traffic private.

**How to check it.** `show crypto isakmp sa` and `show crypto ipsec sa` (the packet counters rise with traffic).

### Site-to-site IPsec VPN

**File:** [7.1.2.4 Packet Tracer - Configuring VPNs (Optional)_Done.pka](7.1.2.4%20Packet%20Tracer%20-%20Configuring%20VPNs%20%28Optional%29_Done.pka)  
**Result:** 60/60 (saved April 2026)

**Task.** Encrypt traffic between two office LANs that cross a router you do not control.

**What was done**

- Set the phase 1 policy: AES, SHA-1, pre-shared key and Diffie-Hellman group 2.
- Set the phase 2 transform set, crypto map and the ACL that selects which traffic to encrypt.
- Verified the tunnel in both directions.

**Why it matters.** The standard way to link offices over the internet. The lab uses the older algorithms Packet Tracer offers. A real deployment should use SHA-256 and a stronger group.

**How to check it.** `show crypto ipsec sa` before and after a ping between the LANs.

### Troubleshoot GRE

**File:** [7.2.2.4 Packet Tracer - Troubleshooting GRE_Done.pka](7.2.2.4%20Packet%20Tracer%20-%20Troubleshooting%20GRE_Done.pka)  
**Result:** In progress: 20/100 (saved April 2026)

**Task.** Find and correct every fault in a GRE tunnel left unfinished by a junior administrator.

**Status**

- Started. Most of the faults still need to be found and corrected.

**Why it matters.** Tunnel faults are common: wrong source, wrong destination or missing routes.

**How to check it.** `show interfaces tunnel 0`, `show ip interface brief`, `show ip route`.

### Own build: VPN between two LANs

**File:** [Mark_Guevarra_VPN_Lab_Done.pkt](Mark_Guevarra_VPN_Lab_Done.pkt)  
**Result:** Own build: LAN-to-LAN ping works

**Task.** Link two LANs through four routers and carry their traffic through a tunnel.

**What was done**

- Addressed four routers in a row with a LAN at each end (192.168.1.0/24 and 192.168.4.0/24).
- Ran OSPF area 0 between them and added a GRE tunnel (172.16.1.0/30) from R1 to R4.
- Added IPsec settings with AES and SHA for the traffic between the LANs.

**Why it matters.** Brings routing, tunnelling and encryption settings together in one design.

**How to check it.** Ping from PC1 to PC3, then `show ip route` and `show crypto map` on R1. The ping is confirmed; the encryption counters (`show crypto ipsec sa`) have not been recorded yet.

### Class activity: OSPF with authentication and VPN settings

**File:** [Activity Asynchronous_MarkGuevarra_Done.pkt](Activity%20Asynchronous_MarkGuevarra_Done.pkt)  
**Result:** Own build: LAN-to-LAN ping works

**Task.** Class activity: connect two LANs through four routers and protect the routing.

**What was done**

- Ran OSPF area 0 with MD5 authentication between the routers.
- Added a GRE tunnel from R1 to R4 and IPsec settings with AES and SHA.
- Kept the full configuration as notes beside the diagram.

**Why it matters.** OSPF authentication stops an unknown router from injecting false routes.

**How to check it.** `show ip ospf interface` on R1 shows message digest authentication. The ping is confirmed; the encryption counters have not been recorded yet.

### Own build: VPN between an ASA firewall and a router

**File:** [CCNA_Security_Site-to-Site_VPN_ASA_ISR_InProgress.pkt](CCNA_Security_Site-to-Site_VPN_ASA_ISR_InProgress.pkt)  
**Result:** In progress

**Task.** Link a site behind a Cisco ASA firewall to a site behind a router with an IPsec VPN.

**Status**

- The topology is built: an ASA 5505, three routers, three switches and three PCs.
- Still to do: complete the VPN. The two sites cannot ping each other yet.

**Why it matters.** Mixed firewall and router VPNs are common when two companies connect.

**How to check it.** Ping from PC-B to PC-C, then `show crypto ipsec sa`.
