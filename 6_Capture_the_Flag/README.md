# Capture the Flag

Challenges I designed and solved in Cisco Packet Tracer. This page explains each scenario without giving away the answer.

[Back to the main page](../README.md)

## Labs on this page

| Lab | Result |
|---|---|
| [Router Password Recovery](#router-password-recovery) | Designed and solved by me |
| [Undocumented Router Investigation](#undocumented-router-investigation) | Designed and solved by me |
| [VLAN and Routing Repair](#vlan-and-routing-repair) | Designed and solved by me |

## Challenges

### Router Password Recovery

**File:** [Capture the Flag - Router Password Recovery.pka](Capture%20the%20Flag%20-%20Router%20Password%20Recovery.pka)  
**Result:** Designed and solved by me (saved December 2025)

**Scenario.** The enable secret of router R1 is lost. Your team has physical console access and must get back in and find the flag.

**What it covers**

- Skill tested: the Cisco password recovery procedure, without losing the saved configuration.

**Why it matters.** Anyone with physical access to a console port can take over a router. This is why network rooms are locked and why `no service password-recovery` exists.

**How to check it.** Open the file and start at the console of R1. The flag is not published here.

### Undocumented Router Investigation

**File:** [Capture the Flag - Undocumented Router Investigation.pka](Capture%20the%20Flag%20-%20Undocumented%20Router%20Investigation.pka)  
**Result:** Designed and solved by me

**Scenario.** A device was deployed and its administrator left without documenting it. Get access and find the hidden flag.

**What it covers**

- Skills tested: careful reading of a running device and of the clues left in its configuration.

**Why it matters.** Shows how much a badly documented and badly protected device gives away.

**How to check it.** Open the file and study the setup first. The flag is not published here.

### VLAN and Routing Repair

**File:** [Capture the Flag - VLAN and Routing Repair.pka](Capture%20the%20Flag%20-%20VLAN%20and%20Routing%20Repair.pka)  
**Result:** Designed and solved by me

**Scenario.** An intern left a small office network with wrong VLANs, addresses and routes. Some departments cannot reach the server, where the flag is.

**What it covers**

- Skills tested: VLAN assignment, IP addressing and routing repair.

**Why it matters.** A realistic repair ticket. The proof of success is that every department can reach the server.

**How to check it.** `show vlan brief`, `show ip interface brief`, `show ip route`. The flag is not published here.
