# Switching and LANs

How office switches stay free of loops, carry more traffic and survive a failure.

[Back to the main page](../README.md)

## How to read this page

- **Result** is what the file itself shows. A score comes from Packet Tracer's own checker.
- **What was done** lists the steps the lab asks for, completed as far as the result shows.
- **Finished (settings checked)** means the file has no built-in score. The main settings were read on a device in the lab to confirm the work is there.
- **In progress** labs are kept and labelled on purpose, so the record is honest.

## Labs on this page

| Lab | Result |
|---|---|
| [Spanning tree](#spanning-tree) | Finished (settings checked) |
| [Rapid spanning tree](#rapid-spanning-tree) | Finished (settings checked) |
| [EtherChannel](#etherchannel) | Finished (settings checked) |
| [CDP and LLDP](#cdp-and-lldp) | Finished (settings checked) |
| [HSRP gateway redundancy](#hsrp-gateway-redundancy) | 100% |
| [HSRP matched with spanning tree](#hsrp-matched-with-spanning-tree) | Finished (settings checked) |

## Loop prevention

### Spanning tree

**File:** [Day 21 Lab - Configuring Spanning Tree_Done.pkt](Day%2021%20Lab%20-%20Configuring%20Spanning%20Tree_Done.pkt)  
**Result:** Finished (settings checked)

**Task.** Control which switch leads the spanning tree in a four-switch network with loops, separately for VLAN 1 and VLAN 2.

**What was done**

- Made SW1 the main root for VLAN 1 (priority 24576) and the backup for VLAN 2 (28672), with SW2 the reverse.
- Changed port cost and port priority to see how the blocked port moves.

**Why it matters.** Spanning tree stops loops that can take a whole network down. The root should be chosen, not left to chance.

**How to check it.** `show spanning-tree` on each switch.

### Rapid spanning tree

**File:** [Day 22 Lab - Rapid STP_Done.pkt](Day%2022%20Lab%20-%20Rapid%20STP_Done.pkt)  
**Result:** Finished (settings checked)

**Task.** Read port roles in a Rapid STP network that also contains old hubs.

**What was done**

- Found the root bridge and explained why it has a blocked port (two of its ports meet on the same hub).
- Set the link type by hand: point-to-point between switches, shared where a hub is attached.

**Why it matters.** Rapid STP recovers quickly only on point-to-point links, so the link type matters.

**How to check it.** `show spanning-tree` and `show running-config | include spanning-tree`.

## Link bundling and discovery

### EtherChannel

**File:** [Day 23 Lab - EtherChannel_Done.pkt](Day%2023%20Lab%20-%20EtherChannel_Done.pkt)  
**Result:** Finished (settings checked)

**Task.** Join pairs of cables between switches into single faster links that survive one cable failing.

**What was done**

- Built a layer 2 channel with LACP, one with PAgP, and a static layer 3 channel between the two core switches.
- Added routes so the PCs can reach the server.
- Set load balancing by source and destination IP address.

**Why it matters.** More bandwidth and no outage when one cable is cut.

**How to check it.** `show etherchannel summary` on DSW1 shows the bundles in use.

### CDP and LLDP

**File:** [Day 36 Lab - CDP & LLDP_Done.pkt](Day%2036%20Lab%20-%20CDP%20%26%20LLDP_Done.pkt)  
**Result:** Finished (settings checked)

**Task.** Use discovery protocols to map an unlabelled network, then reduce what the devices reveal.

**What was done**

- Used CDP to find the missing addresses and port names.
- Turned CDP off on ports facing PCs, then on every device.
- Turned on LLDP only where network devices connect to each other.

**Why it matters.** Discovery messages tell an attacker the device model, software version and address. Limiting them is a common audit item.

**How to check it.** `show cdp` answers "CDP is not enabled"; `show lldp neighbors` still lists the network devices.

## Gateway redundancy

### HSRP gateway redundancy

**File:** [9.3.3 Packet Tracer - HSRP Configuration Guide_Done.pka](9.3.3%20Packet%20Tracer%20-%20HSRP%20Configuration%20Guide_Done.pka)  
**Result:** 100% (saved May 2026)

**Task.** Give a LAN two gateways that share one address, so users stay connected if a router fails.

**What was done**

- Configured R1 as the active router and R3 as standby, sharing 192.168.1.254.
- Tested the takeover by making the active router unavailable.

**Why it matters.** Removes a single point of failure at the gateway, with nothing to change on the PCs.

**How to check it.** `show standby` on R1 and R3.

### HSRP matched with spanning tree

**File:** [Day 52 Lab - STP & HSRP Synchronization_Done.pkt](Day%2052%20Lab%20-%20STP%20%26%20HSRP%20Synchronization_Done.pkt)  
**Result:** Finished (settings checked)

**Task.** Make the active gateway and the spanning tree root the same switch for each VLAN.

**What was done**

- DSW1 is root (priority 24576) and has the higher HSRP priority (110) for VLAN 10.
- DSW2 leads VLAN 20 in the same way, so the two switches share the work.

**Why it matters.** If these two roles sit on different switches, traffic takes a longer path across the core.

**How to check it.** `show standby brief` and `show spanning-tree` on DSW1 and DSW2.
