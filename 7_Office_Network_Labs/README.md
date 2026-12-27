# Office Network Labs

> **Guided practice labs built with AI help.** I chose the topic. The design, configuration and first tests were done with an AI assistant working in Packet Tracer on my computer. I use them to study how a real office network fits together.

[Back to the main page](../README.md)

Three labs that grow from a small office to a full office that keeps working when a device fails. Built and tested in Packet Tracer 9.0.0 in December 2026.

| Lab | What it shows | Files |
|---|---|---|
| [1. Small office](#lab-1-small-office-network) | Departments kept apart with VLANs, shared internet, safe remote administration | [lab](Lab%201%20-%20Small%20Office%20Network.pkt), [commands](Lab%201%20-%20Commands.txt) |
| [2. Office Wi-Fi](#lab-2-office-wi-fi-with-guest-isolation) | Visitors get internet and nothing else | [lab](Lab%202%20-%20Office%20WiFi%20with%20Guest%20Isolation.pkt), [commands](Lab%202%20-%20Commands.txt) |
| [3. Full office](#lab-3-full-office-with-redundant-core) | Two of each key device, traffic filters, central logs | [lab](Lab%203%20-%20Full%20Office%20with%20Redundant%20Core.pkt), [commands](Lab%203%20-%20Commands.txt) |

The user names, passwords and Wi-Fi keys in these files are **for practice only**. They are printed in the labs on purpose and are used nowhere else. The simulated internet uses address ranges reserved for documentation.

## Lab 1: Small office network

![Topology of the small office lab](Lab%201%20-%20Topology.png)

**Situation.** One building, two floors, about 40 users. Staff, Finance, servers and administrators need separate networks, one internet line and safe remote access.

**What was built**

- Separate VLANs for Staff (10), Finance (20), Servers (30) and Management (99), across two switches.
- Router EDGE-R1 as the gateway for every VLAN, with DHCP for the PCs.
- Address translation so everyone shares one public address.

**Security measures**

- SSH only, and only from the management VLAN.
- Unused ports are shut and parked in VLAN 999.
- PortFast and BPDU Guard on user ports.
- Hashed or encrypted passwords and a login banner.

**Known limit.** Staff can still reach the Finance network here. Lab 3 closes that gap.

**How to check it.** On PC-STAFF1, `ping files.office.lan` works and `ssh -l netadmin 192.168.99.1` is refused. The same SSH command works on PC-ADMIN.

## Lab 2: Office Wi-Fi with guest isolation

![Topology of the office Wi-Fi lab](Lab%202%20-%20Topology.png)

**Situation.** Visitors need internet but must never reach company files, printers or network devices. Staff Wi-Fi should work like a wired desk.

**What was built**

- Two wireless networks with WPA2-AES: staff on VLAN 10, guests on VLAN 40.
- One access list, `GUEST-IN`, on the router. It allows guests to get an address, blocks all private address ranges, then allows the internet.

**Security measures**

- Guests use a public DNS server, not the company one.
- Blocking whole private ranges means that a new office network is protected without editing the rule.

**How to check it.** On LAP-GUEST1, `ping www.example.com` works and `ping 192.168.30.10` is blocked. `show access-lists` on EDGE-R1 shows the counters going up.

## Lab 3: Full office with redundant core

![Topology of the full office lab](Lab%203%20-%20Topology.png)

**Situation.** A mid-size office where one failed device or cable must not stop work, and where every department has its own access rules.

**What was built**

- Two core switches and two edge routers that share gateway addresses with HSRP.
- Rapid PVST+ and two uplinks for every access switch, with a two-cable LACP channel between the cores.
- OSPF between the cores and the edge routers, tuned to notice a failure in about four seconds.
- One server for DHCP, DNS, logs and time.

**Security measures**

| Control | What it does |
|---|---|
| `FINANCE-OUT` | Staff cannot open Finance PCs |
| `GUEST-IN` | Guests reach the internet only |
| `INTERNET-IN` | Only replies to traffic that started inside may come in |
| DHCP snooping | Ignores a fake DHCP server |
| Port security | Limits each user port to two devices, and server and admin ports to one |
| BPDU Guard | Shuts a user port if someone plugs in a switch |
| SSH from VLAN 99 only | Keeps device logins on the management network |
| Syslog and NTP | Sends events to one server, with one shared clock |

**Test results**

| Test | Result |
|---|---|
| Allowed and blocked pings, web pages, SSH from PC-ADMIN only | As designed, also after saving and reopening the file |
| CORE1 switched off | 6 to 7 pings lost, then recovered by itself |
| EDGE-R1 switched off | 3 pings lost, then recovered by itself |
| Main internet link down | 1 ping lost |
| One floor uplink down | 1 ping lost |
| Fake DHCP server connected | Ignored with snooping on. With snooping off, a PC accepted its false address |
| Third device on a two-device port | Blocked |
| BPDU Guard | Configured, not tested |

The last two attack tests (fake DHCP server and extra device) were run on an earlier build of this lab with the same switch protection.

**How to check it.** Open the file and wait about two minutes for the network to settle. On PC-STAFF1, run `ping -n 60 198.51.100.10`, then switch CORE1 off in its Physical tab. `show standby brief` on CORE2 shows it taking over.
