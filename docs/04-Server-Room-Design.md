# Stage 2 — Central Server Room Design

**Version:** 1.0  
**Status:** Conceptual academic design; no physical installation  
**Location:** Headquarters only

## 1. Purpose and design scope

The server room design brings together the DHCP, DNS and file services, HQ network devices, storage/backup equipment and protected power. Its plan covers equipment organization, cabling, power, cooling and physical access, satisfying Stage 1 requirement R-08. The three service servers are represented separately in Packet Tracer. Physical infrastructure is represented by this design document and diagrams; UPS behavior, cooling, physical rack equipment and storage backups are not simulated.

## 2. Proposed equipment and layout

### Physical inventory (conceptual, not a procurement list)

| Equipment | Quantity | Role |
|---|---:|---|
| 19-inch, 24U rack | 1 | Enclosed and lockable equipment housing; U is a standard rack height unit |
| HQ site router | 1 | MAN access and local VLAN routing |
| HQ access switch | 1 | LAN and server connectivity |
| Patch panel and cable manager | 1 each | Ordered, labelled copper network termination |
| Server units | 3 | DHCP, DNS and file services; one 2U unit per logical service for illustration |
| Separate backup storage unit | 1 | Copies of important file data and configuration backups |
| UPS | 1 | Short-duration backup power and orderly shutdown support |
| Rack power distribution unit (PDU) | 1 | Distributes protected power to equipment |
| Dedicated cooling, temperature monitoring | 1 conceptual system | Remove equipment heat and alert the responsible IT staff |
| Lockable door / access log | 1 | Restrict physical entry |

The Packet Tracer 2911 and 2960-24TT are selected for simulation, not recommendations to purchase legacy hardware. The MAN-SW represents external city transport and is **not** part of the headquarters rack inventory. The storage unit, UPS and other non-network devices are conceptual only and are not extra Packet Tracer endpoints.

### Room layout

![Conceptual server room and rack layout](../diagrams/02-Server-Room-and-Rack.png)

Use an illustrative 3 m × 4 m dedicated room (12 m²); no real floor plan was supplied. Keep the rack away from unrelated storage and avoid obstructions in its front/rear service paths. Position the rack's front toward the cool-air supply and keep the rear airflow path clear. A controlled door permits entry from the corridor; the cable entry and power distribution are planned separately. The room and rack drawing is conceptual, not to construction scale, and dimensions and equipment clearances require verification for any real installation.

### Rack elevation (top to bottom)

| Rack units | Item |
|---|---|
| U24 | Patch panel |
| U23 | Cable manager |
| U22 | HQ access switch |
| U21–U20 | HQ router |
| U19–U18 | DHCP server |
| U17–U16 | DNS server |
| U15–U14 | File server |
| U13–U12 | Backup storage |
| U11–U4 | Spare rack space / blanking panels as appropriate |
| U3–U1 | UPS (heaviest planned item near the bottom) |

A vertical PDU is conceptually outside the 24U allocation. The plan uses 16U and leaves 8U unallocated. Rack depth, equipment mounting requirements, ventilation and actual dimensions must be checked against selected physical hardware; no real purchase or assembly is undertaken.

## 3. Power and continuity plan

Illustrative load assumptions, not measured equipment specifications:

| Device group | Quantity | Assumed draw per unit | Estimated total |
|---|---:|---:|---:|
| Servers | 3 | 150 W | 450 W |
| HQ router | 1 | 40 W | 40 W |
| HQ switch | 1 | 40 W | 40 W |
| Backup storage | 1 | 80 W | 80 W |
| **IT load** | | | **610 W** |

Apply a simple 25% planning margin: 610 × 1.25 = 762.5 W. An illustrative UPS class of 1.5 kVA with an output **watt rating of at least 1.0 kW** exceeds that modelled load. Check both watt and VA ratings, actual device consumption and the manufacturer's runtime curve for a real selection. A suggested conceptual objective is enough measured runtime for an orderly shutdown (e.g., 10 minutes); runtime is not calculated or guaranteed here. UPS capacity should leave headroom, as outlined by Schneider Electric [1].

Conceptual power path:

**Building power → UPS → rack PDU → servers, router, switch and backup storage.**

Cooling and room building services are separate from the illustrative UPS IT load. No electrical circuit specification, wiring instructions, real battery installation or compliance claim is provided. Protected power reduces short interruption risk but a single UPS remains a point of failure; there is no generator or dual power feed in scope.

## 4. Cooling and environmental control

The 610 W equipment load corresponds to approximately 2,080 BTU/h (610 × 3.412), representing the IT heat contribution only. Actual cooling assessment must also consider UPS losses, room envelope, occupants, lighting, power variations, ventilation and the desired operating conditions [2]. This is **not** a selected air-conditioner capacity or a guaranteed operating temperature.

- Supply cooler air to equipment intake/front and preserve the hot-air exhaust path.
- Avoid blocking airflow; use blanking panels for unused rack space where appropriate.
- Use a dedicated room cooling concept and temperature sensing, with an alert to IT for abnormal operation.
- Avoid water exposure and unnecessary material storage. Any real room's fire detection, suppression, electrical, ventilation and emergency access requirements need qualified local design and approval.

## 5. Storage, backup and maintenance

The file server is the primary shared-file location. The separate backup storage unit is a conceptual destination for scheduled file and configuration copies. For a small academic example, assume up to 100 GB of primary data, with seven daily complete backup copies as a conservative illustration (up to 700 GB before metadata or overhead). A 1 TB usable storage target gives headroom under that assumption; verify actual volume, backup format and retention in a real system.

- Plan a daily backup, periodic restore checks and copies of network device configurations.
- Restrict backup access to IT administrators, and discuss an offline/offsite copy as a future resilience measure.
- Keep a device inventory, cable/port labels and records of maintenance or configuration changes.
- The simulation evaluated file access. Backup and physical failure recovery were covered in the conceptual design, not simulated.

## 6. Physical and operational security

- Locked room and restricted key/badge access for authorized IT staff; visitor access logged and supervised.
- Lockable rack, clear cable labels, separate organized power and data cable paths, secure patching.
- No real user credentials in academic files; use lab-only credentials.
- Maintain a room access log, a configuration change record and a basic incident/shutdown procedure.
- Review safe room access, heat/UPS alerts and restoration of service after a hypothetical interruption at the documentation level.

## 7. Design verification and limitations

The proposed rack accommodates the conceptual inventory with spare capacity. The load arithmetic is consistent with the explicitly assumed power values. The plan describes placement, backup storage, power/UPS, cooling, cabling and access restriction. It is not an engineering-grade construction, HVAC, electrical or fire-safety design. No physical hardware, floor plan, actual power measurements, capacity tests or backup tests are available.

## 8. Technical references

1. Schneider Electric, [Things to consider in sizing a UPS and load](https://www.se.com/uk/en/faqs/FAQ000268376/) and [UPS buying guide](https://www.se.com/us/en/work/support/product-support/ups-buying-guide-for-selecting-a-battery-backup-system/).
2. Schneider Electric, [Calculating Total Cooling Requirements for Data Centers](https://www.se.com/us/en/download/document/SPD_NRAN-5TE6HE_EN/).

Accessed 17 December 2026.
