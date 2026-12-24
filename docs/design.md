# High-Level Design

## Topology

![Network topology](../diagrams/topology.png)

## Devices

| Device | Model | Role |
|---|---|---|
| HQ-CORE1 | 3650-24PS | Core and Layer 3 gateway for HQ networks |
| HQ-CORE2 | 3650-24PS | Core and Layer 3 gateway for HQ networks |
| HQ-ACC1 | 2960 | Access: Executive, Finance, IT |
| HQ-ACC2 | 2960 | Access: Operations, Guest |
| HQ-ACC3 | 2960 | Access: Servers, DMZ |
| HQ-EDGE | 2911 | Internet, WAN to DC, NAT |
| DC-EDGE | 2911 | Internet, WAN to HQ, NAT, routing between DC networks |
| DC-SW1 | 2960 | Access: Warehouse, Office |
| ISP | 2911 | Simulated internet |
| INET-HOST | PC | Internet test host |

## Design decisions

**Two Layer 3 core switches joined by an EtherChannel (R3).** One core would be a single point of failure for all of HQ. The EtherChannel gives a fast, redundant link between them.

**Every access switch connects to both cores, running Rapid PVST+ (R3).** An access switch survives the loss of either core or either uplink. Rapid PVST+ recovers in seconds, and CORE1 is the root.

**HSRP on the cores (R3).** Hosts use a virtual gateway address that survives a core failure. CORE1 is the active gateway, so Layer 2 and Layer 3 paths agree.

**One edge router per site, accepted as a risk (R3).** A second edge router would require dual WAN links and edge redundancy, which is out of proportion for this project. HQ-EDGE connects to both cores so a core failure does not cut off the internet or the WAN.

**Routing between DC networks on DC-EDGE (R1, R4).** The DC has few networks, so router-on-a-stick is enough.

**Serial link between the sites (R4).** A leased-line style WAN. HQ-EDGE provides the clock (DCE).

**Each edge router has its own internet connection (R7).** Each site reaches the internet independently, and NAT runs on the edge routers.

**DMZ as a dedicated VLAN on HQ-ACC3 (R8, R11).** The portal is reachable from the internet through the edge router, and the core blocks the DMZ from reaching internal networks. The DMZ shares the internal switches, so isolation depends on correct VLANs and ACLs.

**Where policy is enforced (R9 to R11).** ACLs on the HQ cores for HQ networks, on DC-EDGE for DC networks, and on the edge routers for internet-facing traffic.