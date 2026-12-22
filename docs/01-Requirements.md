# Stage 1 — Project Requirements and Scope

**Version:** 1.0  
**Status:** Working baseline for Stage 2 — the Stage 1 scope informed the design; proposed assumptions remain subject to revision  
**Source:** [Chapter 1: Introduction](../Thesis/Thesis-Initial-Introduction.docx), sections 1.1–1.5

## 1. Project objective

Design and simulate a simple, secure and manageable city network (Metropolitan Area Network, or MAN) that connects one headquarters and three branches within the same city. The headquarters provides shared network services through a central server room. The project demonstrates reliable inter-site communication, centralized services, basic network security and infrastructure planning without deploying a real network.

## 2. Source requirements (mandatory project scope)

These requirements follow the supplied Chapter 1. The identifiers enable traceability during design and verification.

| ID | Requirement | Source |
|---|---|---|
| R-01 | Connect one headquarters and exactly three branches in the same city using a logical network topology. | 1.3, 1.4 |
| R-02 | Include client computers, switching and routing equipment at the sites. Each branch must have a switch and a routing device. | 1.3, 1.4 |
| R-03 | Provide an appropriate IP addressing plan for all sites, with routing that supports inter-site communication. | 1.3, 1.4 |
| R-04 | Provide a central DHCP (Dynamic Host Configuration Protocol) service for automatic client IP configuration. | 1.4 |
| R-05 | Provide a central DNS (Domain Name System) service for name resolution. | 1.4 |
| R-06 | Provide a central file server or a documented simulation equivalent that demonstrates authorized shared file access. The file server itself is part of the intended design. | 1.3, 1.4 |
| R-07 | Demonstrate VLANs (Virtual Local Area Networks) to separate logical groups and ACLs (Access Control Lists) for basic security; address firewall concepts in the design. VLANs are described as optional in section 1.4 but explicitly named in the security objectives in section 1.3, so this baseline includes them. | 1.3, 1.4 |
| R-08 | Plan the central server room, including servers, network equipment, storage and backup power systems, with equipment placement, cooling, power and basic physical security. | 1.1, 1.3, 1.4 |
| R-09 | Build and simulate the proposed logical network in Cisco Packet Tracer. | 1.3, 1.4 |
| R-10 | Evaluate communication, routing, server accessibility and basic security using suitable tests, including ping and connectivity checks. Record the actual results. | 1.3, 1.4, 1.5 |
| R-11 | Document the project in the prescribed six-chapter thesis structure and state project benefits, limitations and potential future improvements. | 1.5 |
| R-12 | Keep the project academic and simulated. Do not require real construction, fiber deployment, enterprise-grade firewall installation or deployment in an actual organization. | 1.4 |

## 3. Proposed baseline (engineering decisions, not assignment mandates)

### 3.1 Organizational scenario

Use an unnamed, fictional organization with four locations in one city. The business sector, city name, real addresses and exact employee population are intentionally unspecified because they are not needed to demonstrate the network functionality. Client PCs represent sample workstations rather than the full employee count.

| Location | Staff PCs | IT administration PCs | Central service servers | Total PCs |
|---|---:|---:|---:|---:|
| Headquarters (HQ) | 6 | 2 | 3 | 8 |
| Branch 1 (BR1) | 4 | 0 | 0 | 4 |
| Branch 2 (BR2) | 4 | 0 | 0 | 4 |
| Branch 3 (BR3) | 4 | 0 | 0 | 4 |
| **Total** | **18** | **2** | **3** | **20** |

**Rationale:** This is large enough for cross-site communication, client/server tests and security demonstrations while keeping Packet Tracer configuration and troubleshooting manageable. Endpoint counts are adjustable before design approval.

### 3.2 Functional groups and services

- Staff: ordinary users at all four locations, consuming central services.
- IT administration: two headquarters workstations authorized to administer network infrastructure.
- Server group: three logical centralized services — DHCP, DNS, and file sharing. For clarity, initially plan one simulated server per service.
- Network infrastructure: routers/routing devices and switches. Plan at least one routing device and one switch per site. The exact equipment models and any additional switch or security components will be selected in Stage 2.
- Physical infrastructure: conceptual rack, suitable power and UPS (Uninterruptible Power Supply, which provides temporary power during an outage), cooling, storage, cable management and controlled server-room access. These are design elements, not assumed simulatable services.

### 3.3 Functional and operational policy

| ID | Proposed requirement | Rationale |
|---|---|---|
| A-01 | Staff clients at all four sites can communicate with permitted clients and reach central services. Representative staff-to-staff inter-site traffic is permitted for the academic demonstration. | Meets the communication goal while keeping policy simple. |
| A-02 | Staff and IT client endpoints receive their network configuration from the central DHCP service. Servers and infrastructure use stable addresses chosen in Stage 2. | Makes centralized administration and DHCP testing visible. |
| A-03 | Clients at all locations can resolve a documented test service name using central DNS. | Demonstrates name resolution as well as IP connectivity. |
| A-04 | Staff and IT users may access the shared file service using authorized credentials where supported; unauthorized file access must be refused. Use Packet Tracer's supported simulation equivalent, such as authenticated file transfer (FTP), only if verified in the installed version. Describe the limitations; do not claim production-grade file sharing. | Gives the file service a concrete demonstration without expanding the project. |
| A-05 | Separate staff, infrastructure administration and server functions through appropriate logical network segmentation. Only IT administration workstations are authorized to manage infrastructure. Staff must not gain administrative access, while approved service access remains available. | Provides a meaningful positive/negative ACL test instead of security in name only. |
| A-06 | Use clear device, site and network naming; keep addressing and configuration documented so additional endpoints can be planned later. | Improves maintainability and supports the expansion discussion. |
| A-07 | Select uncomplicated routing and simulated inter-site links that satisfy connectivity, with the exact choices justified at Stage 2. | Avoids unnecessary complexity while respecting the MAN scenario. |

### 3.4 Quality objectives

- **Manageability:** Central service roles, readable naming and a documented configuration.
- **Security:** Network segmentation, limited administrative access, controlled shared-file access and a conceptual physical-access policy.
- **Reliability:** Consider server-room UPS, cooling, storage/backup and operational limitations; verify simulated connectivity and services.
- **Scalability:** An addressing and topology design that leaves documented room for modest growth.
- **Reproducibility:** Save the Packet Tracer project and configuration details; mark test results as pass, fail or blocked with supporting evidence.

No uptime target, bandwidth guarantee, real throughput benchmark, hardware procurement budget, redundancy target or production security certification is required by the source. Do not invent such targets. Physical cooling, power and storage sizing may use clearly labeled academic assumptions if needed in Stage 2.

## 4. Boundaries

### In scope

- Four-site logical network design and Packet Tracer simulation.
- IP addressing, routing, central DHCP/DNS/file service, VLANs and ACL-based access control.
- Conceptual firewall role and physical server-room plan.
- Tests, reproducible documentation, limitations and thesis chapters.

### Out of scope

- Real-world network deployment, physical construction or fiber installation.
- Enterprise firewall procurement/installation and production-grade high availability.
- An actual employee directory, business application, public Internet service or cloud integration.
- Real building floor plans, exact geographic locations, commercial quotes or unsupported performance guarantees.

## 5. What Stage 2 must decide (not yet specified)

| Decision | Expected outcome |
|---|---|
| Inter-site and local network topology | Logical diagram, WAN/link assumptions, connection and interface plan |
| Addressing | Subnets, masks, gateways, infrastructure addresses, DHCP scopes and IP allocation records |
| Segmentation and security | VLAN plan, management reachability, permitted/denied traffic, ACL policy, conceptual firewall placement |
| Equipment | Packet Tracer-compatible device models, quantities, ports and rationale |
| Central services | Service addressing, DNS names, DHCP implementation including remote-network access, file-service simulation method |
| Physical server room | Rack/equipment placement, approximate infrastructure requirements, power/UPS, cooling, storage and physical access |
| Evidence | Diagrams, design choices and traceability to R-01–R-12 and A-01–A-07 |

Compatibility of the selected devices and services must be checked before relying on specific Packet Tracer features. If the simulator cannot represent a requirement directly, document the limitation and an appropriate academic demonstration, without falsely claiming that the real-world feature was implemented.

## 6. Stage 1 baseline

The Stage 1 scope includes the four-site baseline, counts, central services and staff/IT separation. It forms the working baseline for the Stage 2 design; any later requirement changes and their reasons should be documented.

