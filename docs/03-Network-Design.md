# Stage 2 — Logical Network Design

**Version:** 1.0  
**Status:** Stage 2 design complete; implementation and simulator validation were pending at this stage. See the final thesis for later work.
**Based on:** [Stage 1 requirements](01-Requirements.md), [verification plan](02-Verification-Plan.md) and the supplied Chapter 1.

## 1. Selected architecture

The fictional organization has four sites: headquarters (HQ) and branches BR1, BR2 and BR3. Each site has a local Ethernet LAN, one router and one access switch. HQ hosts three separate logical servers. All four site routers use a shared metropolitan Ethernet transit segment, represented by one additional Layer 2 switch in Packet Tracer.

![Logical MAN topology](../diagrams/01-Logical-Network.png)

This is a multipoint Ethernet MAN abstraction. It represents a managed city-wide transport service, not a literal switch with long copper cables across a city. The provider transport is outside the organization's physical server-room scope. Branch-to-branch traffic can use the transit directly; HQ is the central service location, not a mandatory forwarding hop for all traffic. Local VLANs are routed at their own site and are not stretched across the MAN.

The design deliberately uses static routing instead of a routing protocol, one Ethernet trunk per LAN (router-on-a-stick), and no Internet gateway. Four fixed sites do not justify more complex routing, redundant hardware or a separate firewall appliance. These are acknowledged limitations, not claims of enterprise availability.

## 2. Device inventory

| Device type | Selected Packet Tracer model | HQ | Branches (total) | MAN | Total |
|---|---|---:|---:|---:|---:|
| Router | Cisco 2911 | 1 | 3 | 0 | 4 |
| Layer 2 switch | Cisco 2960-24TT | 1 | 3 | 1 | 5 |
| Client | PC-PT | 8 | 12 | 0 | 20 |
| Server | Server-PT | 3 | 0 | 0 | 3 |
| **All devices** | | **13** | **18** | **1** | **32** |

Use Cisco 2911 with two usable Ethernet interfaces for the local trunk and the MAN link; no add-on modules are planned. The 2960-24TT offers adequate access ports for the sample endpoints. Cisco's published training activity demonstrates these router and switch models in Packet Tracer [1], and its hardware documentation provides port characteristics [2, 3]. Exact palette labels, available interfaces and features were to be checked in the installed Packet Tracer version during Stages 3–4.

The authoritative equipment names and address assignments are in [device-inventory.csv](../design/device-inventory.csv).

## 3. Local network segmentation and IP addressing

Use private IPv4 address space. Each location has one unique /24 address block from which smaller VLAN subnets are allocated. The /24 blocks are routing summaries, **not** the subnet masks configured on clients. Reusing VLAN IDs between sites is intentional because each site's Layer 2 domains are independent.

| Site | Site block | VLAN 10 staff | VLAN 20 IT | VLAN 30 servers | VLAN 99 management |
|---|---|---|---|---|---|
| HQ | 10.10.0.0/24 | 10.10.0.0/27 | 10.10.0.32/27 | 10.10.0.64/27 | 10.10.0.96/28 |
| BR1 | 10.10.1.0/24 | 10.10.1.0/27 | — | — | 10.10.1.96/28 |
| BR2 | 10.10.2.0/24 | 10.10.2.0/27 | — | — | 10.10.2.96/28 |
| BR3 | 10.10.3.0/24 | 10.10.3.0/27 | — | — | 10.10.3.96/28 |

| Subnet size | Mask | Usable host addresses |
|---|---|---:|
| /27 (staff, IT, services) | 255.255.255.224 | 30 |
| /28 (management) | 255.255.255.240 | 14 |
| /29 (MAN transit) | 255.255.255.248 | 6 |

For a site with third octet X (HQ=0, BR1=1, BR2=2, BR3=3):

- Staff default gateway: 10.10.X.1/27; DHCP pool .10–.29, leaving .2–.9 and .30 available for later planned allocation.
- Management default gateway: 10.10.X.97/28; switch management SVI (Switch Virtual Interface): 10.10.X.98/28; .99–.110 reserved for future management devices.
- HQ IT gateway: 10.10.0.33/27; DHCP pool 10.10.0.40–49.
- HQ servers gateway: 10.10.0.65/27; three static server addresses in section 6.
- Reserved addresses are not assigned until needed. Subnet network and broadcast addresses must never be assigned to endpoints.
- No separate IT/client server VLANs are required at branches. The IT group exists only at HQ, as approved in Stage 1.

The remainder of each site block stays unallocated. This preserves capacity for future departments without changing the present four-site scope. See [addressing-plan.csv](../design/addressing-plan.csv) for all 11 active subnets and exact masks.

## 4. Cabling and interface allocation

All Packet Tracer connections use copper straight-through cables; the MAN segment represents a conceptual Ethernet service over a provider network. Real metropolitan cabling is not specified.

| Link | Site router port | Site switch or MAN port | Mode |
|---|---|---|---|
| HQ local | HQ-R Gi0/0 | HQ-SW Gi0/1 | 802.1Q trunk, VLANs 10,20,30,99 |
| BR1 local | BR1-R Gi0/0 | BR1-SW Gi0/1 | Trunk, VLANs 10,99 |
| BR2 local | BR2-R Gi0/0 | BR2-SW Gi0/1 | Trunk, VLANs 10,99 |
| BR3 local | BR3-R Gi0/0 | BR3-SW Gi0/1 | Trunk, VLANs 10,99 |
| HQ MAN | HQ-R Gi0/1 | MAN-SW Fa0/1 | Access VLAN 200 |
| BR1 MAN | BR1-R Gi0/1 | MAN-SW Fa0/2 | Access VLAN 200 |
| BR2 MAN | BR2-R Gi0/1 | MAN-SW Fa0/3 | Access VLAN 200 |
| BR3 MAN | BR3-R Gi0/1 | MAN-SW Fa0/4 | Access VLAN 200 |

| Switch | Access ports | Endpoint group | VLAN |
|---|---|---|---:|
| HQ-SW | Fa0/1–6 | HQ-PC01–HQ-PC06 | 10 |
| HQ-SW | Fa0/7–8 | HQ-IT01–HQ-IT02 | 20 |
| HQ-SW | Fa0/9–11 | HQ-DHCP, HQ-DNS, HQ-FILE (in order) | 30 |
| BR1-SW, BR2-SW, BR3-SW | Fa0/1–4 on each | Corresponding PC01–PC04 | 10 |

Each endpoint uses FastEthernet0. Router LAN Gi0/0 is an unnumbered physical trunk parent with tagged subinterfaces .10, .20, .30 and .99 as applicable. The switch trunk permits the listed VLANs only. Leave native VLAN 1 unused for user traffic and omit a router native subnet; the router's physical parent has no IP address. Access ports carry one untagged VLAN. Shut down unused switch ports and unused router interfaces in Stage 4. Local switch management VLAN 99 is carried on the trunk, with no staff access ports.

MAN-SW is only the provider Layer 2 abstraction: four used access ports in VLAN 200, no management IP, and no trunk to local LANs. Its switch management is outside the test policy; it is not an organization's remotely managed switch.

All 31 cable connections (23 endpoint links, four local trunks and four MAN links) are specified in [link-plan.csv](../design/link-plan.csv). Verify the actual interface labels before placing the links.

## 5. Routing design

### 5.1 Metro Ethernet transit

Transit network: 10.10.254.0/29. Mask: 255.255.255.248. The MAN switch forwards at Layer 2; no router is a default gateway for the transit itself.

| Router | WAN interface | IP address |
|---|---|---|
| HQ-R | Gi0/1 | 10.10.254.1/29 |
| BR1-R | Gi0/1 | 10.10.254.2/29 |
| BR2-R | Gi0/1 | 10.10.254.3/29 |
| BR3-R | Gi0/1 | 10.10.254.4/29 |

The two spare WAN addresses are .5 and .6. All four routers are directly adjacent in this simulated Ethernet segment.

### 5.2 Inter-VLAN and inter-site routing

Each router routes its locally connected VLAN subnets using IEEE 802.1Q tagged subinterfaces (router-on-a-stick) [4]. Set each router's subinterface IP to the corresponding gateway in section 3. Static routes point directly to the destination site's WAN router. Each router installs **three remote-site /24 routes**; its own local VLANs and the MAN transit are connected networks. No default route or Internet NAT is needed.

| Router | HQ 10.10.0.0/24 | BR1 10.10.1.0/24 | BR2 10.10.2.0/24 | BR3 10.10.3.0/24 |
|---|---|---|---|---|
| HQ-R | Local VLANs | 10.10.254.2 | 10.10.254.3 | 10.10.254.4 |
| BR1-R | 10.10.254.1 | Local VLANs | 10.10.254.3 | 10.10.254.4 |
| BR2-R | 10.10.254.1 | 10.10.254.2 | Local VLANs | 10.10.254.4 |
| BR3-R | 10.10.254.1 | 10.10.254.2 | 10.10.254.3 | Local VLANs |

Local subnet routes are more specific than site summaries. Unallocated destination subnets are not supposed to be reachable; the destination site has no matching connected network or default route. See [static-routes.csv](../design/static-routes.csv).

## 6. Central network services

All three servers are connected to HQ-SW VLAN 30 and use static IPv4 addresses. All have mask 255.255.255.224, gateway 10.10.0.65 and DNS 10.10.0.67.

| Server | Address | Service | Internal DNS name |
|---|---|---|---|
| HQ-DHCP | 10.10.0.66 | DHCP (UDP 67/68) | dhcp.city.test |
| HQ-DNS | 10.10.0.67 | DNS (port 53) | dns.city.test |
| HQ-FILE | 10.10.0.68 | Authenticated FTP file-service demonstration | files.city.test |

The `.test` domain is only a local lab namespace. Configure the three corresponding IPv4 A records on the DNS server. Internet DNS forwarding is not required.

### 6.1 DHCP pool design

Set up five pools on HQ-DHCP, with the DNS address 10.10.0.67 in each.

| Pool | Gateway | Start address | Max users | End address |
|---|---|---|---:|---|
| HQ_STAFF | 10.10.0.1 | 10.10.0.10 | 20 | 10.10.0.29 |
| HQ_IT | 10.10.0.33 | 10.10.0.40 | 10 | 10.10.0.49 |
| BR1_STAFF | 10.10.1.1 | 10.10.1.10 | 20 | 10.10.1.29 |
| BR2_STAFF | 10.10.2.1 | 10.10.2.10 | 20 | 10.10.2.29 |
| BR3_STAFF | 10.10.3.1 | 10.10.3.10 | 20 | 10.10.3.29 |

Every pool has /27 mask. Configure a DHCP relay (forwarding client DHCP broadcasts to the server) on the four staff VLAN gateway subinterfaces and HQ IT VLAN gateway subinterface, pointing to 10.10.0.66. Cisco documents the IOS relay mechanism [5]. No relay or dynamic pool is needed on the static management/server/transit networks. Disable unintended DHCP pools and DHCP services on the other devices. See [dhcp-pools.csv](../design/dhcp-pools.csv).

### 6.2 File service

Use the Server-PT FTP feature as the proposed **simulation equivalent** of a shared file server; Cisco Networking Academy demonstrates this feature [6]. In Stage 4 create lab-only account(s) with the required read/list and, if appropriate, upload permissions; use a non-sensitive sample file and no real credentials. Test successful retrieval and refusal with invalid credentials. FTP is not encrypted and is not a recommendation for production file sharing. If the installed version behaves differently, document the difference and confirm an acceptable demonstration before claiming success.

## 7. Security and access-control design

Implement the Stage 1 security policy with both network segmentation and router/switch access restrictions. This is an isolated academic lab, not a production security architecture.

| Initiator | Destination / operation | Policy |
|---|---|---|
| Staff VLAN 10, any site | DHCP discovery and renewal | Allow |
| Staff VLAN 10, any site | Other staff VLANs, own gateway | Allow |
| Staff VLAN 10, any site | Three central service server IPs | Allow IP reachability; file application authentication still applies |
| Staff VLAN 10, any site | IT VLAN, management VLANs, MAN WAN addresses, unallocated networks | Deny routed access |
| Staff | Administrative SSH or Telnet to organization routers/switches, including staff-facing router addresses | Deny |
| HQ IT VLAN 20 | Central services, staff, organization infrastructure management | Allow |
| Headquarters server VLAN 30 | Necessary service responses and lab service traffic | Allow; trusted server subnet, no separate server-side filter in this baseline |
| Any non-IT source | Organization device remote management | Deny |
| External Internet | Any site | Not connected; no external access provided |

**Enforcement points and rule order**

1. Inbound extended ACL on each router's staff subinterface Gi0/0.10. Permit DHCP client traffic (UDP source 68, destination 67) before source-subnet matching so initial 0.0.0.0 broadcasts can be relayed. Permit IP from that site's staff subnet to all four staff subnets and to the three named server IPs. Explicitly deny all other routed traffic (with counters if the simulated model supports them). This includes IT, management and transit destinations. Return traffic from servers and DHCP replies does not traverse this inbound staff ACL in the direction that would block it. Same-VLAN switching is intentionally allowed and does not traverse the router ACL.
2. Standard VTY (virtual terminal) source ACL on all four organization routers and four organization access switches: allow only 10.10.0.32/27 (HQ IT), deny other sources. Require authenticated SSH; disable Telnet. Restrict every available VTY line range. This also protects router staff gateway addresses that must remain reachable for ordinary IP functions. Cisco documents SSH-based restricted management [7].
3. Assign switch management only to VLAN 99, set the management default gateway to its respective router's .97 address and restrict unused ports. Do not configure management credentials or IP on MAN-SW.
4. No separate firewall device: routers and ACLs illustrate basic internal packet filtering. Discuss how a stateful firewall would protect an Internet/provider boundary in real deployment and what a firewall could add to server segregation; the supplied scope excludes enterprise firewall installation. ACLs are not a full stateful firewall.
5. Physical and operational security are described in [04-Server-Room-Design.md](04-Server-Room-Design.md). Do not use real passwords or private organizational data in the simulation.

The ACL rules are design specifications only. Actual IOS configuration and behavior tests were planned for Stage 4, not this design stage. The provider network is considered a closed lab transport; encrypted WAN connections, authentication infrastructure, advanced spoofing prevention, security monitoring and enterprise firewalls remain future extensions.

## 8. Stage 3 construction handoff

1. Install or open Cisco Packet Tracer and record the version. Confirm the 2911, 2960-24TT, PC-PT, Server-PT, interfaces and server service options are present.
2. Build four labelled site groups and central MAN-SW according to the diagram. Place 32 devices and apply the names in the inventory.
3. Connect the 31 cables according to the link plan. Save the initial simulation as `simulation/City-Network.pkt`.
4. Review the topology against the inventory and port map. Stage 4 will apply IPs, VLANs, routing, services and ACLs. Stage 5 will verify actual results.

No .pkt file or configurations have been produced during Stage 2. If a selected model is unavailable, propose a compatible replacement using equivalent interfaces and revise the port map before construction.

## 9. Technical references

These sources support the selected networking concepts and simulator model choices, rather than proving operation in the current project.

1. Cisco Networking Academy, *Packet Tracer – Skills Integration Challenge* (2020), [training activity](https://community.cisco.com/kxiwq67737/attachments/kxiwq67737/5991-discussions-wan-routing-switching/374752/2/11.3.1.1%20Packet%20Tracer%20-%20Skills%20Integration%20Challenge-5.pdf?inline=true).
2. Cisco, [Cisco 2900 Series Integrated Services Routers Data Sheet](https://www.cisco.com/c/en/us/products/collateral/routers/2900-series-integrated-services-routers-isr/data_sheet_c78_553896.html).
3. Cisco, [Catalyst 2960 Switch Hardware Installation Guide – Product Overview](https://www.cisco.com/en/US/docs/switches/lan/catalyst2960/hardware/installation/guide_/higover_ps6406_TSD_Products_Installation_Guide_Chapter.html).
4. Cisco, [Configure Inter VLAN Routing with the Use of an External Router](https://www.cisco.com/c/en/us/support/docs/lan-switching/inter-vlan-routing/14976-50.html).
5. Cisco, [Troubleshoot DHCP in Enterprise Networks](https://www.cisco.com/c/en/us/support/docs/ip/dynamic-address-allocation-resolution/27470-100.html).
6. Cisco Networking Academy, [Packet Tracer – Creating a Cyber World](https://contenthub.netacad.com/legacy/CyberEss/1.1/en/course/files/1.5.3.5%20Packet%20Tracer%20-%20Creating%20a%20Cyber%20World.pdf), FTP and DNS service examples.
7. Cisco, [Configure SSH on Routers](https://www.cisco.com/c/en/us/support/docs/security-vpn/secure-shell-ssh/4145-ssh.html).

Accessed 17 December 2026.
