# Network Requirements

## Background

Kestrel Freight & Logistics is a regional freight company with about 120 staff across two sites. The headquarters (HQ) houses executive, finance, operations and IT staff, the server room, and the public customer-tracking portal. The distribution center (DC) runs warehouse operations.

The company needs a network that keeps working when something fails, protects sensitive systems, and gives customers access to the tracking portal. HQ keeps working if any one core switch, access uplink, or gateway fails. The single edge router at HQ and the single router and switch at the DC are accepted risks.

## Sites and users

| Site | Network | Hosts |
|---|---|---|
| HQ | Executive | 12 |
| HQ | Finance | 20 |
| HQ | Operations | 35 |
| HQ | IT | 10 |
| HQ | Servers | 10 |
| HQ | Guest | 30 |
| HQ | DMZ | 3 |
| DC | Warehouse | 30 |
| DC | Office | 15 |

Plan for 30% growth over three years. Device management interfaces are on a separate network at each site and are not counted above.

## Requirements

| ID | Requirement | How it is verified |
|---|---|---|
| R1 | Each network in the table above is its own subnet and VLAN. | Every group has a dedicated subnet; traffic between groups passes through a router or Layer 3 switch. |
| R2 | All internal addresses come from 10.20.0.0/16. Each subnet fits its current hosts plus 30% growth, and each site's subnets form one contiguous block that can be summarized. | The addressing plan shows no overlaps, enough capacity for every subnet, and one summary route per site. |
| R3 | HQ keeps working if any one core switch, access uplink, or gateway fails. The single router and switch at the DC are an accepted risk. | Shut down a core switch, then separately an uplink; hosts keep their connectivity after failover. |
| R4 | The two sites reach each other's networks through dynamic routing, and each site has a default route to the internet. | Routing tables on every router show all internal networks; pings work across sites; routes update when a link is shut down. |
| R5 | Hosts at both sites get their addresses by DHCP from a central server, with the correct gateway and DNS server for their network. | Check the lease on a host in each network at both sites. |
| R6 | Internal hosts resolve company hostnames through an internal DNS server. | Reach the portal and servers by name from hosts at both sites. |
| R7 | Internal users at both sites reach the internet through NAT (PAT). | Ping the internet test host from each site; check the NAT translation table. |
| R8 | The tracking portal in the DMZ is reachable from the internet on HTTP and HTTPS only. | The portal loads from the internet test host; other ports fail. |
| R9 | The finance server is reachable only from the Finance and IT networks. | Allowed networks connect; all other networks fail. |
| R10 | Guests can reach the internet only, not internal networks and not device management. | Guest host reaches the internet test host; it fails to reach any internal address. |
| R11 | DMZ hosts cannot start connections to internal networks. Internal users can reach the portal. | DMZ to internal fails; internal to portal works. |
| R12 | Devices are managed over SSH only, from the IT network only, on a dedicated management network at each site. | SSH works from IT; fails from other networks; Telnet is refused. |
| R13 | Every device has baseline hardening: encrypted passwords, a login banner, and unused switch ports shut down. | Review the running configuration of each device. |
| R14 | User-facing switch ports use port security and DHCP snooping. | An unauthorized device triggers a violation; a rogue DHCP server hands out no leases. |