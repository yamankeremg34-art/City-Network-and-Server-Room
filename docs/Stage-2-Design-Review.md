# Stage 2 — Design Review and Handoff

**Status:** Stage 2 design review; Packet Tracer implementation was pending at this stage. The final thesis describes the later work.

## Requirements traceability

| Requirement | Stage 2 evidence | Status |
|---|---|---|
| R-01, R-02 | Four-site topology, device inventory and port map | Design addressed |
| R-03 | Eleven allocated non-overlapping subnets, gateways and twelve static routes | Design addressed |
| R-04, R-05, R-06 | Three centrally addressed servers, five DHCP pools, local DNS names, authenticated FTP equivalent | Design addressed; simulator verification pending |
| R-07 | VLAN segmentation, ordered ACL policy, restricted SSH and firewall concept | Design addressed; security behavior untested |
| R-08 | Physical room/rack diagram, inventory, estimated load, UPS, cooling, backup storage and security | Conceptual design addressed |
| R-09, R-10 | Stage 3 construction handoff and Stage 5 verification plan | Implementation and tests pending |
| R-11 | Preserved source chapter structure and references for later thesis | Thesis work pending |
| R-12 | Isolated academic scope; no deployment, WAN construction or enterprise firewall | Scope retained |
| A-01–A-07 | Communication, central service addressing, security policy, naming, uncomplicated routing and growth planning | Design addressed |

## Structural validation performed

Data-level checks on the design tables confirmed:

- 32 distinct device identifiers: 4 routers, 5 switches, 20 clients and 3 servers.
- 31 link records, with no repeated physical device-port pairing or unknown device.
- 11 active, disjoint IPv4 subnets and valid listed gateway host addresses.
- 5 DHCP pools with correct host-range sizes and no gateway overlap.
- 12 remote-site routes, three per site router, with each next hop in the shared MAN network and corresponding to the correct destination site.
- Source Stage 1 client and server counts preserved.
- No extra real-deployment requirement introduced.

The planned 24U rack uses 16U and reserves 8U. The power estimate of 610 W and illustrative design allowance of 762.5 W are based on assumptions, not measurements. These are documentation checks, **not simulation results**.

## Items to verify next

| Stage | Pending item |
|---|---|
| 3 | Installed Packet Tracer version, device availability, port labels and service options; build and save initial topology. |
| 4 | Correct trunk/VLAN, SVI, routing, relay, DNS, file server and SSH/ACL implementation and device support. |
| 5 | Actual positive/negative tests in the verification plan; capture evidence and fix issues. |
| 6 | Final thesis, citations, diagrams, verified results and honest limitations. |

## Next steps at Stage 2

The planned next step was to review the design choices and build the simulation using the device and link tables in `design/`. Do not create a simulated pass result or treat this document as proof of network operation. Preserve the original project source and requirements.
