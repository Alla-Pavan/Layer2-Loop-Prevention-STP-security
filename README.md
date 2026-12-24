# Layer2-Loop-Prevention-STP-security
Layer 2 Loop Prevention & STP Security Lab (Cisco Catalyst 3850)

  

📌 Project Overview

This repository documents the configuration, verification, and BPDU troubleshooting of a physical three-switch Layer 2 topology built on Cisco Catalyst 3850 Layer 3 switches (R2, R3, and R4). The lab demonstrates deterministic Rapid PVST+ root bridge convergence across multiple VLANs alongside enterprise STP edge-protection mechanisms (PortFast, BPDU Guard, BPDU Filter, and Root Guard).

🏗️ Lab Topology & Architecture

Three Cisco Catalyst 3850 switches (R2, R3, and R4) are interconnected in a redundant Layer 2 triangle carrying VLAN 1 (default), VLAN 10 (intervlan1), and VLAN 20 (intervlan2), with an end-host workstation connected to verify Layer 2/Layer 3 reachability (192.168.20.0/24).

                 [ R4 — Catalyst 3850 (192.168.1.113) ]
                   /                                \
         Gi2/0/19 /                                  \ Gi2/0/39
                 /                                    \
         Gi5/0/37                                      Gi6/0/40
 [ R3 — Catalyst 3850 ] ------------------------ [ R2 — Catalyst 3850 ]
   (192.168.1.112)        Gi5/0/41 — Gi6/0/19        (192.168.1.111)
         |
     Gi5/0/47 (Edge Port: PortFast / BPDU Guard / BPDU Filter)
         |
  [ End Host / PC ]
  (192.168.20.0/24)

📋 Switch & Interface Summary

Switch Hostname

Management IP

Key Interfaces

VLANs Configured

STP Role / Features Tested

R2

192.168.1.111

Gi6/0/19 (Altn BLK), Gi6/0/40 (Root)

1, 10, 20

Rapid PVST+ mode transition & redundant path blocking (BLK)

R3

192.168.1.112

Gi5/0/37 (Desg), Gi5/0/41 (Root), Gi5/0/47 (Edge)

1 (default), 10 (intervlan1), 20 (intervlan2)

Edge port tuning: PortFast, BPDU Guard, BPDU Filter

R4

192.168.1.113

Gi2/0/3, Gi2/0/19, Gi2/0/39

1, 10, 20

Root Bridge election (Priority 32769 -> 24577) & Root Guard failover testing

⚙️ STP & BPDU Protection Configurations

1. Enabling Rapid PVST+ Across All Switches

Transitioned the switching domain from legacy PVST (ieee) to Rapid PVST+ (rstp) for sub-second topology reconvergence.

spanning-tree mode rapid-pvst

2. Edge Port Optimization & BPDU Security (R3 — Gi5/0/47)

Configured access-edge protection features on GigabitEthernet5/0/47 and tested interface behavior when BPDUs are received or suppressed:

interface GigabitEthernet5/0/47
 switchport mode access
 switchport access vlan 20
 ! Bypass Listening/Learning states for immediate host connectivity
 spanning-tree portfast
 ! Err-disable port immediately if an unauthorized switch sends a BPDU
 spanning-tree bpduguard enable

Engineering Note on BPDU Filter: In a separate test step on Gi5/0/47, spanning-tree bpdufilter enable was evaluated to observe how interface-level filtering suppresses inbound and outbound BPDUs. In production networks, BPDU Guard is preferred over interface-level BPDU Filter because silencing BPDUs can mask accidental switch-to-switch loops.

3. Core Root Protection (Root Guard)

Configured Root Guard on designated distribution/core links facing downstream switches to prevent a rogue or misconfigured switch advertising a superior Bridge ID (e.g., priority 24577) from hijacking the root bridge role:

interface GigabitEthernet2/0/39
 spanning-tree guard root

✅ Verification & Troubleshooting Summary

Test Case

Verification Command

Observed Result

STP Mode & Convergence

show spanning-tree active

Confirmed Spanning tree enabled protocol rstp; R2 placed Gi6/0/19 in Altn BLK to eliminate Layer 2 loops.

VLAN Assignment

show vlan brief

Verified VLAN 10 (intervlan1) (Gi5/0/1-12) and VLAN 20 (intervlan2) (Gi5/0/13-24) active on R3.

Root Election & Shift

show spanning-tree active (on R4)

Observed Root ID transition from 32769 (50f7.22d0.ea00) to 24577 (94d4.69d3.3680) and port role transitions (FWD / LRN).

BPDU Guard / Filter Behavior

show spanning-tree interface Gi5/0/47 detail

Verified PortFast non-trunk warning, bpduguard enable syntax validation, and BPDU filtering state changes.

End-Host Connectivity

ping 192.168.20.1 & ping 192.168.20.2

0% packet loss (<1ms RTT, TTL=128) from Windows client across the converged Rapid PVST+ topology.

📸 Lab Evidence & Screenshots

images/r2-rapid-pvst.png — R2 Rapid PVST+ activation and Gi6/0/19 Alternate Blocking (BLK) state.

images/r3-vlan-stp.png — R3 VLAN database (VLAN 10, VLAN 20) and Rapid PVST+ status.

images/r4-root-election.png — R4 initial Root Bridge verification (50f7.22d0.ea00).

images/r4-root-guard-shift.png — R4 Root ID priority shift (24577) and port state reconvergence (LRN/FWD).

images/r3-bpduguard-bpdufilter.png — R3 (Gi5/0/47) PortFast, BPDU Guard, and BPDU Filter configuration outputs.

images/host-ping-verification.png — End-host ICMP verification to 192.168.20.1 and 192.168.20.2.

📂 Recommended Repository Structure

├── README.md
├── configs/
│   ├── R2-C3850-config.txt
│   ├── R3-C3850-config.txt
│   └── R4-C3850-config.txt
└── images/
    ├── c3850-stp-topology.png
    ├── r2-rapid-pvst.png
    ├── r3-vlan-stp.png
    ├── r4-root-election.png
    ├── r4-root-guard-shift.png
    ├── r3-bpduguard-bpdufilter.png
    └── host-ping-verification.png

👤 Author

Alla Pavan Durga PrasadEntry-Level Network Engineer | B.Tech CSE (AIML) • https://www.linkedin.com/in/allapavan 
