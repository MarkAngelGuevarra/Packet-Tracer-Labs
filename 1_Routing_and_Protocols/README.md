# Routing and Protocols

How networks find each other, and how they keep working when a link or provider fails.

[Back to the main page](../README.md)

## How to read this page

- **Result** is what the file itself shows. A score comes from Packet Tracer's own checker.
- **What was done** lists the steps the lab asks for, completed as far as the result shows.
- **Finished (settings checked)** means the file has no built-in score. The main settings were read on a device in the lab to confirm the work is there.
- **In progress** labs are kept and labelled on purpose, so the record is honest.

## Labs on this page

| Lab | Result |
|---|---|
| [VLSM subnetting](#vlsm-subnetting) | Finished (settings checked) |
| [IPv6 addressing practice](#ipv6-addressing-practice) | 100% |
| [IPv6 configuration, part 1](#ipv6-configuration-part-1) | Finished (settings checked) |
| [IPv6 configuration, part 2](#ipv6-configuration-part-2) | Not finished |
| [Static and default routes for IPv4 and IPv6](#static-and-default-routes-for-ipv4-and-ipv6) | 100% |
| [Floating static routes](#floating-static-routes) | Finished (settings checked) |
| [IPv6 static routes with a backup path](#ipv6-static-routes-with-a-backup-path) | Finished (settings checked) |
| [Troubleshoot static and default routes](#troubleshoot-static-and-default-routes) | In progress: 64% |
| [Single-area OSPFv2 on point-to-point links](#single-area-ospfv2-on-point-to-point-links) | 100% |
| [OSPF designated router election](#ospf-designated-router-election) | 100% |
| [Tune single-area OSPFv2](#tune-single-area-ospfv2) | 100% |
| [Share a default route through OSPF](#share-a-default-route-through-ospf) | 100% |
| [Skills challenge: OSPF](#skills-challenge-ospf) | 98/100 |
| [EIGRP summary routes for IPv4 and IPv6](#eigrp-summary-routes-for-ipv4-and-ipv6) | 50/50 |
| [Skills challenge: EIGRP and switching](#skills-challenge-eigrp-and-switching) | 100/100 |
| [Troubleshoot an enterprise network](#troubleshoot-an-enterprise-network) | In progress: 33/60 |

## Addressing

### VLSM subnetting

**File:** [Day 15 Lab - VLSM_Done.pkt](Day%2015%20Lab%20-%20VLSM_Done.pkt)  
**Result:** Finished (settings checked)

**Task.** Split 192.168.5.0/24 so four LANs with 45, 64, 14 and 9 hosts, plus the link between two routers, each get a network that fits.

**What was done**

- Planned the subnets largest first: a /25 for 64 hosts, a /26 for 45 hosts, two /28 networks for 14 and 9 hosts, and a /30 for the router link.
- Gave each router the last usable address of its LANs.
- Added static routes so all four LANs can reach each other.

**Why it matters.** Right-sized subnets waste fewer addresses and make firewall rules and logs easier to read.

**How to check it.** `show ip route` on R1 lists the /25, /26, /28 and /30 networks and the two static routes.

### IPv6 addressing practice

**File:** [4_4_6_Packet_Tracer_Configure_IPv6_Addressing(Practice).pka](4_4_6_Packet_Tracer_Configure_IPv6_Addressing%28Practice%29.pka)  
**Result:** 100% (saved October 2025)

**Task.** Address a router, servers and clients on two IPv6 LANs with a link to the internet provider.

**What was done**

- Configured global and link-local IPv6 addresses on R1.
- Addressed the Sales, Billing and Accounting clients and the Design, Engineering and CAD group.
- Tested the connections between them.

**Why it matters.** Foundation for every other IPv6 lab in this folder.

**How to check it.** `show ipv6 interface brief` on R1, then ping between the LANs.

### IPv6 configuration, part 1

**File:** [Day 31 Lab - IPv6 Configuration (Part 1)_Done.pkt](Day%2031%20Lab%20-%20IPv6%20Configuration%20%28Part%201%29_Done.pkt)  
**Result:** Finished (settings checked)

**Task.** Add IPv6 to a small network that already runs IPv4 (dual stack).

**What was done**

- Turned on IPv6 routing on R1.
- Gave R1 an IPv6 address on each of its three LANs (2001:db8:0:1::/64 to 2001:db8:0:3::/64).

**Why it matters.** IPv6 is often on by default. Knowing how it is addressed is needed before it can be secured.

**How to check it.** `show ipv6 interface brief` on R1.

### IPv6 configuration, part 2

**File:** [Day 32 Lab - IPv6 Configuration (Part 2)_NotDone.pkt](Day%2032%20Lab%20-%20IPv6%20Configuration%20%28Part%202%29_NotDone.pkt)  
**Result:** Not finished

**Task.** Use EUI-64 addresses, link-local-only links and IPv6 static routes so PC1 can reach PC2.

**Status**

- On R2, IPv6 routing, the EUI-64 LAN address and a static route to the other LAN are in place.
- Still to do: remove an extra route on R2 that points its own LAN out of the wrong interface, then prove the PC-to-PC ping.

**Why it matters.** Shows how routers build an address from their MAC address, and why stray routes need cleaning up.

**How to check it.** `show running-config | include ipv6` on R2 shows the leftover route.

## Static routing

### Static and default routes for IPv4 and IPv6

**File:** [15.6.1 Packet Tracer - Configure IPv4 and IPv6 Static and Default Routes_Done.pka](15.6.1%20Packet%20Tracer%20-%20Configure%20IPv4%20and%20IPv6%20Static%20and%20Default%20Routes_Done.pka)  
**Result:** 100% (saved May 2026)

**Task.** Connect an edge router to two internet providers, with one as the backup, using both IPv4 and IPv6.

**What was done**

- Configured default routes to the main provider.
- Added floating static default routes (administrative distance 5) that take over if the main provider fails.
- Added static and floating routes to the company LANs, and host routes to a customer server.

**Why it matters.** This is how a site keeps its internet connection when one provider goes down.

**How to check it.** `show ip route static` and `show ipv6 route static`; shut the main provider link and run them again.

### Floating static routes

**File:** [Day 24 Lab - Floating Static Routes_Done.pkt](Day%2024%20Lab%20-%20Floating%20Static%20Routes_Done.pkt)  
**Result:** Finished (settings checked)

**Task.** Keep two company routers talking through the provider if the direct link between them fails.

**What was done**

- Read the routing tables and identified OSPF as the dynamic protocol in use.
- Configured default routes to the internet.
- Added floating static routes with administrative distance 130, so they are used only when the OSPF route (110) disappears.

**Why it matters.** A backup path that stays out of the way until it is needed is a basic availability control.

**How to check it.** `show running-config | include ip route` on R2 shows the backup route ending in `130`.

### IPv6 static routes with a backup path

**File:** [Day 33 Lab - IPv6 Static Routes_Done.pkt](Day%2033%20Lab%20-%20IPv6%20Static%20Routes_Done.pkt)  
**Result:** Finished (settings checked)

**Task.** Connect two IPv6 LANs through a direct link, with a second path through R2 used only as backup.

**What was done**

- Turned on IPv6 routing on the routers.
- Set the PCs to build their own addresses with SLAAC.
- Added a main static route over the direct link and a backup route with distance 10 over the serial link.

**Why it matters.** The same backup idea as the IPv4 lab, applied to IPv6.

**How to check it.** `show running-config | include ipv6 route` on R3 shows the main and backup routes.

### Troubleshoot static and default routes

**File:** [16.3.1 Packet Tracer - Troubleshoot Static and Default Routes_InProgress_64pct.pka](16.3.1%20Packet%20Tracer%20-%20Troubleshoot%20Static%20and%20Default%20Routes_InProgress_64pct.pka)  
**Result:** In progress: 64% (saved May 2026)

**Task.** Find and repair wrong IPv4 and IPv6 static and default routes left by a new technician, until three LANs can reach each other.

**Status**

- Part of the faults are repaired. The remaining routes still need to be found and corrected.

**Why it matters.** Reading someone else's configuration and proving what is wrong is daily support work.

**How to check it.** `show ip route`, `show ipv6 route`, then ping between the PCs and the server.

## OSPF

### Single-area OSPFv2 on point-to-point links

**File:** [2.2.13 Packet Tracer - Point-to-Point Single-Area OSPFv2 Configuration_Done.pka](2.2.13%20Packet%20Tracer%20-%20Point-to-Point%20Single-Area%20OSPFv2%20Configuration_Done.pka)  
**Result:** 100% (saved January 2026)

**Task.** Run OSPF between three routers connected in a triangle, each with its own LAN.

**What was done**

- Started OSPF in area 0 and set the router IDs.
- Advertised the LANs and the serial links with matching wildcard masks.
- Made the LAN interfaces passive, so routing messages are not sent to users.

**Why it matters.** Passive interfaces stop a device on a user port from joining the routing conversation.

**How to check it.** `show ip ospf neighbor` and `show ip protocols`.

### OSPF designated router election

**File:** [2.3.11 Packet Tracer - Determine the DR and BDR_Done.pka](2.3.11%20Packet%20Tracer%20-%20Determine%20the%20DR%20and%20BDR_Done.pka)  
**Result:** 100% (saved January 2026)

**Task.** Watch which router on a shared network becomes the designated router (DR) and backup (BDR), then control the result.

**What was done**

- Checked the roles of RA, RB and RC as the network changed.
- Changed the OSPF priority and forced new elections.

**Why it matters.** On a shared network, the DR should be a router you chose, not one that won by accident.

**How to check it.** `show ip ospf neighbor` shows the DR and BDR roles.

### Tune single-area OSPFv2

**File:** [2.4.11 Packet Tracer - Modify Single-Area OSPFv2_Done.pka](2.4.11%20Packet%20Tracer%20-%20Modify%20Single-Area%20OSPFv2_Done.pka)  
**Result:** 100% (saved January 2026)

**Task.** Change OSPF from its default settings on a three-router network with an internet link.

**What was done**

- Changed the hello and dead timers on a link.
- Changed a link bandwidth value so OSPF picks a different path.

**Why it matters.** Shorter timers find a failed link sooner. Timers must match on both ends or the routers stop being neighbours.

**How to check it.** `show ip ospf interface` and `show ip route ospf`.

### Share a default route through OSPF

**File:** [2.5.3 Packet Tracer - Propagate a Default Route in OSPFv2_Done.pka](2.5.3%20Packet%20Tracer%20-%20Propagate%20a%20Default%20Route%20in%20OSPFv2_Done.pka)  
**Result:** 100% (saved January 2026)

**Task.** Give every router in the network a path to the internet through one edge router.

**What was done**

- Configured a default route to the provider on R2.
- Shared it with the other routers through OSPF.

**Why it matters.** One controlled exit to the internet is easier to filter and watch than many.

**How to check it.** `show ip route` on R1 or R3 shows the `O*E2` default route.

### Skills challenge: OSPF

**File:** [1.4.1.2 Packet Tracer - Skills Integration Challenge OSPF_Mark Guevarra_Done.pka](1.4.1.2%20Packet%20Tracer%20-%20Skills%20Integration%20Challenge%20OSPF_Mark%20Guevarra_Done.pka)  
**Result:** 98/100 (saved April 2026)

**Task.** Build a network from a list of requirements, without step-by-step instructions.

**What was done**

- Secured remote access on R4 with SSH, a 2048-bit RSA key and a local user.
- Set up DHCP, port address translation (PAT) and a static NAT entry that publishes only web ports 80 and 443.
- Ran OSPFv2 and OSPFv3 in area 0 with passive LAN interfaces and a shared default route.

**Why it matters.** Combines routing with real edge-security choices: encrypted management and publishing only the ports a server needs.

**How to check it.** `show ip ssh`, `show ip nat translations`, `show ip ospf neighbor`.

## EIGRP and mixed networks

### EIGRP summary routes for IPv4 and IPv6

**File:** [8.1.2.5 Packet Tracer - Configuring EIGRP Manual Summary Routes for IPv4 and IPv6_Mark_Done.pka](8.1.2.5%20Packet%20Tracer%20-%20Configuring%20EIGRP%20Manual%20Summary%20Routes%20for%20IPv4%20and%20IPv6_Mark_Done.pka)  
**Result:** 50/50 (saved April 2026)

**Task.** Shrink the routing tables of a headquarters and branch network by advertising one summary instead of many networks.

**What was done**

- Worked out the IPv4 and IPv6 summary networks.
- Configured the manual summaries on the router interfaces.

**Why it matters.** Smaller routing tables are easier to audit, and a fault in one branch disturbs fewer routers.

**How to check it.** `show ip route eigrp` and `show ipv6 route eigrp`.

### Skills challenge: EIGRP and switching

**File:** [1.4.1.3 Packet Tracer - Skills Integration Challenge EIGRP_Done.pka](1.4.1.3%20Packet%20Tracer%20-%20Skills%20Integration%20Challenge%20EIGRP_Done.pka)  
**Result:** 100/100 (saved April 2026)

**Task.** Complete a multi-branch network covering subnetting, routing, VLANs and switch security.

**What was done**

- Subnetted 192.168.1.0/24 and set up inter-VLAN routing and DHCP on Branch3.
- Ran EIGRP for IPv4 and IPv6 with summary routes and passive LANs.
- Hardened switch S3: login banner, encrypted passwords, unused ports shut, port security (one device per port), PortFast and BPDU Guard.
- Set the Rapid STP roots, two EtherChannels, trunks and the native VLAN.

**Why it matters.** The widest lab in this folder: routing, switching and access-layer security in one build.

**How to check it.** `show port-security`, `show etherchannel summary`, `show ip eigrp neighbors`.

### Troubleshoot an enterprise network

**File:** [9.2.3.12 Packet Tracer - Troubleshooting Enterprise Networks 1_InProgress_33of60.pka](9.2.3.12%20Packet%20Tracer%20-%20Troubleshooting%20Enterprise%20Networks%201_InProgress_33of60.pka)  
**Result:** In progress: 33/60 (saved April 2026)

**Task.** Repair a faulty network that combines VLANs, spanning tree, EIGRP, DHCP, NAT, PPP with CHAP and Frame Relay.

**Status**

- Part of the faults are repaired. The rest still need to be found, fixed and written down.

**Why it matters.** Closest to a real incident: many technologies, several faults, no hints.

**How to check it.** `show interfaces trunk`, `show ip eigrp neighbors`, `show ip nat translations`, `show interfaces serial`.
