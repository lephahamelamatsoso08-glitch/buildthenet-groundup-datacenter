[Completion summary and commands](COMPLETION.md)

# Data center from the ground up

_Level: expert — Data Center & High Availability — VLANs · STP · DHCP · NAT · ACLs · SSH · OSPFv2 · ECMP · Spine-leaf_

**Status: Verified.** Completed on 2026-12-22; every requirement was machine-checked against the network built in BuildTheNet and passed.

Snapshot taken 2026-12-22. Built in a simulation — no physical or production equipment was involved.

## Scenario

Open a single-floor hosting pod for 8 operations staff and 16 servers. Keep the ISP handoff in the meet-me room. Put the spine pair in the first hall cabinet and one leaf above each group of four hosts. Give every leaf two equal-cost paths. Cable management ports to the isolated OOB switch so the jump desk can reach the fabric during an outage. Keep visitor Wi-Fi and the camera off the tenant networks. Install 33 devices from an empty canvas. Earn 360 XP on verification.

### Why it matters

Prove the physical layout, switching, routing and security policy work together before handing over the site.

## Requirements

| # | Requirement | Status | Checked by |
|---|---|---|---|
| 1 | Read the design brief. Install the listed devices in their assigned rooms and racks. Open 3D to inspect the installation. | Passed | Sandbox check |
| 2 | Join each pair of ports using the specified medium. Check both ends before connecting a link. Leave spare ports free. | Passed | Sandbox check |
| 3 | Create the VLANs, assign edge ports and configure uplinks. Inspect the VLAN and spanning-tree tables before routing traffic. | Passed | Sandbox check |
| 4 | Address the interfaces and install the routes below. Inspect show ip route on the routing devices and check the return path. | Passed | Sandbox check |
| 5 | Configure addressing and network services. Check each host’s subnet mask and gateway against the plan. | Passed | Sandbox check |
| 6 | Apply the access and management policies. Review the order of the rules and check the running configuration before handoff. | Passed | Sandbox check |
| 7 | Send the specified echo request. Follow the hops on the canvas and confirm that the reply reaches the source. Then verify the project. | Passed | Sandbox check |

## Topology

![Topology diagram](topology.svg)

## Addressing

| Device | Interface | Address | Mask | Mode | Gateway |
|---|---|---|---|---|---|
| SPINE-1 | TenGigabitEthernet1/0/1 | 10.0.0.1/30 | 255.255.255.252 | routed |  |
| SPINE-1 | TenGigabitEthernet1/0/2 | 10.0.0.9/30 | 255.255.255.252 | routed |  |
| SPINE-1 | TenGigabitEthernet1/0/3 | 10.0.0.17/30 | 255.255.255.252 | routed |  |
| SPINE-1 | TenGigabitEthernet1/0/4 | 10.0.0.25/30 | 255.255.255.252 | routed |  |
| SPINE-1 | GigabitEthernet0/0 | 10.1.199.11/24 | 255.255.255.0 | routed |  |
| SPINE-1 | Loopback0 | 10.255.0.1/32 | 255.255.255.255 | routed |  |
| SPINE-2 | TenGigabitEthernet1/0/1 | 10.0.0.5/30 | 255.255.255.252 | routed |  |
| SPINE-2 | TenGigabitEthernet1/0/2 | 10.0.0.13/30 | 255.255.255.252 | routed |  |
| SPINE-2 | TenGigabitEthernet1/0/3 | 10.0.0.21/30 | 255.255.255.252 | routed |  |
| SPINE-2 | TenGigabitEthernet1/0/4 | 10.0.0.29/30 | 255.255.255.252 | routed |  |
| SPINE-2 | GigabitEthernet0/0 | 10.1.199.12/24 | 255.255.255.0 | routed |  |
| SPINE-2 | Loopback0 | 10.255.0.2/32 | 255.255.255.255 | routed |  |
| LEAF-1 | TenGigabitEthernet1/0/1 | 10.0.0.2/30 | 255.255.255.252 | routed |  |
| LEAF-1 | TenGigabitEthernet1/0/2 | 10.0.0.6/30 | 255.255.255.252 | routed |  |
| LEAF-1 | GigabitEthernet0/0 | 10.1.199.13/24 | 255.255.255.0 | routed |  |
| LEAF-1 | Loopback0 | 10.255.0.3/32 | 255.255.255.255 | routed |  |
| LEAF-1 | Vlan110 | 10.1.110.1/24 | 255.255.255.0 | routed |  |
| LEAF-1 | Vlan10 | 10.1.10.1/24 | 255.255.255.0 | routed |  |
| LEAF-1 | Vlan20 | 10.1.20.1/24 | 255.255.255.0 | routed |  |
| LEAF-1 | Vlan30 | 10.1.30.1/24 | 255.255.255.0 | routed |  |
| LEAF-1 | Vlan40 | 10.1.40.1/24 | 255.255.255.0 | routed |  |
| LEAF-1 | Vlan99 | 10.1.99.1/24 | 255.255.255.0 | routed |  |
| LEAF-2 | TenGigabitEthernet1/0/1 | 10.0.0.10/30 | 255.255.255.252 | routed |  |
| LEAF-2 | TenGigabitEthernet1/0/2 | 10.0.0.14/30 | 255.255.255.252 | routed |  |
| LEAF-2 | GigabitEthernet0/0 | 10.1.199.14/24 | 255.255.255.0 | routed |  |
| LEAF-2 | Loopback0 | 10.255.0.4/32 | 255.255.255.255 | routed |  |
| LEAF-2 | Vlan111 | 10.1.111.1/24 | 255.255.255.0 | routed |  |
| LEAF-3 | TenGigabitEthernet1/0/1 | 10.0.0.18/30 | 255.255.255.252 | routed |  |
| LEAF-3 | TenGigabitEthernet1/0/2 | 10.0.0.22/30 | 255.255.255.252 | routed |  |
| LEAF-3 | GigabitEthernet0/0 | 10.1.199.15/24 | 255.255.255.0 | routed |  |
| LEAF-3 | Loopback0 | 10.255.0.5/32 | 255.255.255.255 | routed |  |
| LEAF-3 | Vlan112 | 10.1.112.1/24 | 255.255.255.0 | routed |  |
| LEAF-4 | TenGigabitEthernet1/0/1 | 10.0.0.26/30 | 255.255.255.252 | routed |  |
| LEAF-4 | TenGigabitEthernet1/0/2 | 10.0.0.30/30 | 255.255.255.252 | routed |  |
| LEAF-4 | TenGigabitEthernet1/0/20 | 10.0.250.2/30 | 255.255.255.252 | routed |  |
| LEAF-4 | GigabitEthernet0/0 | 10.1.199.16/24 | 255.255.255.0 | routed |  |
| LEAF-4 | Loopback0 | 10.255.0.6/32 | 255.255.255.255 | routed |  |
| LEAF-4 | Vlan113 | 10.1.113.1/24 | 255.255.255.0 | routed |  |
| ISP | GigabitEthernet0/0/0 | 198.51.100.1/30 | 255.255.255.252 | routed |  |
| ISP | Loopback0 | 1.1.1.1/32 | 255.255.255.255 | routed |  |
| EDGE | GigabitEthernet0/0/0 | 198.51.100.2/30 | 255.255.255.252 | routed |  |
| EDGE | TenGigabitEthernet0/1/0 | 203.0.113.1/30 | 255.255.255.252 | routed |  |
| FW | GigabitEthernet0/0 | 203.0.113.2/30 | 255.255.255.252 | routed |  |
| FW | GigabitEthernet0/1 | 10.0.250.1/30 | 255.255.255.252 | routed |  |
| OOB | Vlan199 | 10.1.199.1/24 | 255.255.255.0 | routed |  |
| JUMP | Eth0 | 10.1.199.250/24 | 255.255.255.0 | VLAN 1 |  |
| SRV-1 | Eth0 | 10.1.110.10/24 | 255.255.255.0 | VLAN 1 | 10.1.110.1 |
| SRV-1 | Eth1 | 10.1.110.10/24 | 255.255.255.0 | VLAN 1 | 10.1.110.1 |
| SRV-2 | Eth0 | 10.1.110.11/24 | 255.255.255.0 | VLAN 1 | 10.1.110.1 |
| SRV-2 | Eth1 | 10.1.110.11/24 | 255.255.255.0 | VLAN 1 | 10.1.110.1 |
| SRV-3 | Eth0 | 10.1.110.12/24 | 255.255.255.0 | VLAN 1 | 10.1.110.1 |
| SRV-3 | Eth1 | 10.1.110.12/24 | 255.255.255.0 | VLAN 1 | 10.1.110.1 |
| SRV-4 | Eth0 | 10.1.110.13/24 | 255.255.255.0 | VLAN 1 | 10.1.110.1 |
| SRV-4 | Eth1 | 10.1.110.13/24 | 255.255.255.0 | VLAN 1 | 10.1.110.1 |
| SRV-5 | Eth0 | 10.1.111.10/24 | 255.255.255.0 | VLAN 1 | 10.1.111.1 |
| SRV-5 | Eth1 | 10.1.111.10/24 | 255.255.255.0 | VLAN 1 | 10.1.111.1 |
| SRV-6 | Eth0 | 10.1.111.11/24 | 255.255.255.0 | VLAN 1 | 10.1.111.1 |
| SRV-6 | Eth1 | 10.1.111.11/24 | 255.255.255.0 | VLAN 1 | 10.1.111.1 |
| SRV-7 | Eth0 | 10.1.111.12/24 | 255.255.255.0 | VLAN 1 | 10.1.111.1 |
| SRV-7 | Eth1 | 10.1.111.12/24 | 255.255.255.0 | VLAN 1 | 10.1.111.1 |
| SRV-8 | Eth0 | 10.1.111.13/24 | 255.255.255.0 | VLAN 1 | 10.1.111.1 |
| SRV-8 | Eth1 | 10.1.111.13/24 | 255.255.255.0 | VLAN 1 | 10.1.111.1 |
| SRV-9 | Eth0 | 10.1.112.10/24 | 255.255.255.0 | VLAN 1 | 10.1.112.1 |
| SRV-9 | Eth1 | 10.1.112.10/24 | 255.255.255.0 | VLAN 1 | 10.1.112.1 |
| SRV-10 | Eth0 | 10.1.112.11/24 | 255.255.255.0 | VLAN 1 | 10.1.112.1 |
| SRV-10 | Eth1 | 10.1.112.11/24 | 255.255.255.0 | VLAN 1 | 10.1.112.1 |
| SRV-11 | Eth0 | 10.1.112.12/24 | 255.255.255.0 | VLAN 1 | 10.1.112.1 |
| SRV-11 | Eth1 | 10.1.112.12/24 | 255.255.255.0 | VLAN 1 | 10.1.112.1 |
| SRV-12 | Eth0 | 10.1.112.13/24 | 255.255.255.0 | VLAN 1 | 10.1.112.1 |
| SRV-12 | Eth1 | 10.1.112.13/24 | 255.255.255.0 | VLAN 1 | 10.1.112.1 |
| SRV-13 | Eth0 | 10.1.113.10/24 | 255.255.255.0 | VLAN 1 | 10.1.113.1 |
| SRV-13 | Eth1 | 10.1.113.10/24 | 255.255.255.0 | VLAN 1 | 10.1.113.1 |
| SRV-14 | Eth0 | 10.1.113.11/24 | 255.255.255.0 | VLAN 1 | 10.1.113.1 |
| SRV-14 | Eth1 | 10.1.113.11/24 | 255.255.255.0 | VLAN 1 | 10.1.113.1 |
| SRV-15 | Eth0 | 10.1.113.12/24 | 255.255.255.0 | VLAN 1 | 10.1.113.1 |
| SRV-15 | Eth1 | 10.1.113.12/24 | 255.255.255.0 | VLAN 1 | 10.1.113.1 |
| SRV-16 | Eth0 | 10.1.113.13/24 | 255.255.255.0 | VLAN 1 | 10.1.113.1 |
| SRV-16 | Eth1 | 10.1.113.13/24 | 255.255.255.0 | VLAN 1 | 10.1.113.1 |
| ACC-1 | Vlan99 | 10.1.99.11/24 | 255.255.255.0 | routed |  |
| PC-1A | Eth0 | 10.1.10.22/24 | 255.255.255.0 | VLAN 1 | 10.1.10.1 |
| PC-1B | Eth0 | 10.1.10.23/24 | 255.255.255.0 | VLAN 1 | 10.1.10.1 |
| PHONE-1 | Eth0 | 10.1.20.21/24 | 255.255.255.0 | VLAN 1 | 10.1.20.1 |
| CAM-1 | Eth0 | 10.1.30.21/24 | 255.255.255.0 | VLAN 1 |  |
| AP-1 | GigabitEthernet0 | 10.1.40.21/24 | 255.255.255.0 | VLAN 1 |  |

## Device configurations

Running-configs as `show running-config` prints them in the BuildTheNet sandbox. <removed>

- [SPINE-1](configs/SPINE-1.txt)
- [SPINE-2](configs/SPINE-2.txt)
- [LEAF-1](configs/LEAF-1.txt)
- [LEAF-2](configs/LEAF-2.txt)
- [LEAF-3](configs/LEAF-3.txt)
- [LEAF-4](configs/LEAF-4.txt)
- [ISP](configs/ISP.txt)
- [EDGE](configs/EDGE.txt)
- [FW](configs/FW.txt)
- [OOB](configs/OOB.txt)
- [ACC-1](configs/ACC-1.txt)

---

Built on [BuildTheNet](https://www.buildthenet.io/projects/proj-groundup-datacenter)
