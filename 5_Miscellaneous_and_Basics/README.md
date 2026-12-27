# Network Services and Basics

The services every office depends on: addresses, names, internet access, logs and backups.

[Back to the main page](../README.md)

## How to read this page

- **Result** is what the file itself shows. A score comes from Packet Tracer's own checker.
- **What was done** lists the steps the lab asks for, completed as far as the result shows.
- **Finished (settings checked)** means the file has no built-in score. The main settings were read on a device in the lab to confirm the work is there.
- **In progress** labs are kept and labelled on purpose, so the record is honest.

## Labs on this page

| Lab | Result |
|---|---|
| [Basic switch and PC connectivity](#basic-switch-and-pc-connectivity) | 100% |
| [Restore and back up configurations](#restore-and-back-up-configurations) | 100% |
| [DHCPv4 with relay, guided](#dhcpv4-with-relay-guided) | 72% |
| [DHCPv4 with relay, full lab](#dhcpv4-with-relay-full-lab) | 100% |
| [DNS](#dns) | Finished (settings checked) |
| [DHCP snooping (second copy)](#dhcp-snooping-second-copy) | Finished (settings checked) |
| [Static NAT](#static-nat) | 100% |
| [Dynamic NAT](#dynamic-nat) | 100% |
| [PAT (NAT overload)](#pat-nat-overload) | 100% |
| [Syslog and NTP](#syslog-and-ntp) | 75/100 |

## Basics and recovery

### Basic switch and PC connectivity

**File:** [11.1.4 Packet Tracer - Implement Basic Connectivity_Done.pka](11.1.4%20Packet%20Tracer%20-%20Implement%20Basic%20Connectivity_Done.pka)  
**Result:** 100% (saved October 2025)

**Task.** Bring two new switches and two PCs into service.

**What was done**

- Set the names and basic settings on S1 and S2.
- Addressed the PCs.
- Gave each switch a management address and tested with ping.

**Why it matters.** The starting point for every managed switch.

**How to check it.** `show ip interface brief` on S1 and S2.

### Restore and back up configurations

**File:** [10.6.10 Packet Tracer - Back Up Configuration Files_Done.pka](10.6.10%20Packet%20Tracer%20-%20Back%20Up%20Configuration%20Files_Done.pka)  
**Result:** 100% (saved January 2026)

**Task.** Replace a failed router and bring it back from a saved configuration.

**What was done**

- Reached the TFTP server from the new router over the console.
- Restored the saved configuration to the router.
- Backed up the new configuration and the system image to the server.

**Why it matters.** A recovery that has been practised is worth more than a backup nobody has tested. TFTP is not encrypted, so real networks should use SCP or a protected management network.

**How to check it.** `show flash` and `show running-config` on RTA.

## DHCP and DNS

### DHCPv4 with relay, guided

**File:** [7.2.10 Packet Tracer - Configure DHCPv4_Done.pka](7.2.10%20Packet%20Tracer%20-%20Configure%20DHCPv4_Done.pka)  
**Result:** 72% (saved April 2026)

**Task.** Run DHCP on one central router for two remote LANs.

**What was done**

- The lab covers address pools and reserved addresses on R2, the relay on the LAN routers and a DHCP client on the internet side. 72% is met and the rest is still open.
- The next lab repeats the task and is complete.

**Why it matters.** Central DHCP gives one place to control and log addresses.

**How to check it.** `show ip dhcp binding` on R2.

### DHCPv4 with relay, full lab

**File:** [7.4.1 Packet Tracer - Implement DHCPv4_Done.pka](7.4.1%20Packet%20Tracer%20-%20Implement%20DHCPv4_Done.pka)  
**Result:** 100% (saved May 2026)

**Task.** The same design from requirements only.

**What was done**

- Reserved the first ten addresses of each LAN.
- Created pools for both LANs with their gateway and DNS server.
- Set the relay on R1 and R3, and let R2 get its internet address by DHCP.

**Why it matters.** Reserved ranges keep servers and network devices off the automatic pool.

**How to check it.** `show ip dhcp binding` and `show ip dhcp pool` on R2.

### DNS

**File:** [Day 38 Lab - DNS_Done.pkt](Day%2038%20Lab%20-%20DNS_Done.pkt)  
**Result:** Finished (settings checked)

**Task.** Let PCs and a router use names instead of addresses.

**What was done**

- Configured a default route to the internet on R1.
- Pointed the PCs and R1 to the DNS server 1.1.1.1.
- Added local host names for R1 and the PCs.
- Followed a DNS request step by step in simulation mode.

**Why it matters.** DNS logs are one of the best sources for spotting infected machines. This shows what a normal lookup looks like.

**How to check it.** `show hosts` on R1, then ping PC1 by name.

### DHCP snooping (second copy)

**File:** [Day 50 Lab - DHCP Snooping_Done.pkt](Day%2050%20Lab%20-%20DHCP%20Snooping_Done.pkt)  
**Result:** Finished (settings checked)

**Task.** The same lab as in [3_Network_Security](../3_Network_Security/README.md#dhcp-snooping), saved here as well.

**What was done**

- See the documentation there.

**Why it matters.** See the documentation there.

**How to check it.** `show ip dhcp snooping` on SW2.

## NAT

### Static NAT

**File:** [6.4.5 Packet Tracer - Configure Static NAT_Done.pka](6.4.5%20Packet%20Tracer%20-%20Configure%20Static%20NAT_Done.pka)  
**Result:** 100% (saved October 2025)

**Task.** Publish an inside server on a fixed public address.

**What was done**

- Showed that outside devices cannot reach the private address.
- Mapped the server's private address to its public one on R1 and marked the inside and outside interfaces.
- Tested the web page from outside.

**Why it matters.** Every published server is a door. Static NAT should be paired with an ACL that opens only the needed ports.

**How to check it.** `show ip nat translations` on R1.

### Dynamic NAT

**File:** [6.5.6 Packet Tracer - Configure Dynamic NAT_Done.pka](6.5.6%20Packet%20Tracer%20-%20Configure%20Dynamic%20NAT_Done.pka)  
**Result:** 100% (saved October 2025)

**Task.** Let inside users share a small pool of public addresses.

**What was done**

- Selected the inside networks with an ACL.
- Created a pool of two public addresses and linked it to the ACL on R2.
- Saw what happens when more devices than addresses connect.

**Why it matters.** Shows the limit of one-to-one NAT, which PAT solves.

**How to check it.** `show ip nat translations` and `show ip nat statistics` on R2.

### PAT (NAT overload)

**File:** [6.6.7 Packet Tracer - Configure PAT_Done.pka](6.6.7%20Packet%20Tracer%20-%20Configure%20PAT_Done.pka)  
**Result:** 100% (saved October 2025)

**Task.** Let many users share one public address.

**What was done**

- Configured PAT with an address pool on R1.
- Configured PAT with the interface address on R2.
- Compared the translations by port number.

**Why it matters.** The way most offices reach the internet. The translation table is what links a public address to an inside PC during an investigation.

**How to check it.** `show ip nat translations` on R1 and R2.

## Logging and time

### Syslog and NTP

**File:** [8.1.2.5 Packet Tracer - Configuring Syslog and NTP_Mark_Done.pka](8.1.2.5%20Packet%20Tracer%20-%20Configuring%20Syslog%20and%20NTP_Mark_Done.pka)  
**Result:** 75/100 (saved April 2026)

**Task.** Send logs from network devices to one server, with correct time stamps.

**What was done**

- The lab covers sending logs from the router and switches to a server, creating test events, turning on time stamps and setting the clocks with NTP.
- 75 of the 100 points are met. The rest is still open.

**Why it matters.** Without central logs and one shared clock, an incident timeline cannot be trusted.

**How to check it.** `show logging`, `show ntp status`, `show clock`.
