# Stage 1 — Verification and Acceptance Plan

**Version:** 1.1  
**Status:** Stage 1 plan; observed results are reported in the final thesis
**Requirements:** [01-Requirements.md](01-Requirements.md)

This plan defines the evidence needed to assess the Project. Stage 2 defined the expected topology, addresses, names, VLANs and management targets in the design documents and CSV files. Credentials and results were pending when the plan was prepared; a pass requires an observed result. The observed results are presented in Chapter 5 of the final thesis.

## 1. Design reviews

| Check | Requirements | Acceptance condition |
|---|---|---|
| V-01 | R-01, R-02, A-07 | The design and simulation show one headquarters and three branches, each with client, switching and routing equipment. Site labels and simulated links match the design. |
| V-02 | R-03, A-02, A-06 | The addressing table accounts for all planned networks, device gateways, infrastructure addresses and DHCP pools; no unintended overlap or duplicate allocation is present. |
| V-03 | R-07, A-05 | The logical segmentation and allowed/denied traffic policy identify staff, IT administration and server functions. Firewall concepts are explained without claiming physical deployment. |
| V-04 | R-08 | The server-room plan identifies equipment and rack placement, centralized storage/backup approach, UPS/power, cooling, cabling and physical entry control. Physical-only elements and assumptions are explicitly labeled. |
| V-05 | R-09, R-12 | The Packet Tracer project opens and the documented topology matches the simulated equipment. No real deployment or unsupported feature is claimed. |
| V-06 | R-11 | The final thesis has the prescribed six chapters, with actual implementation evidence, test results, limitations and future improvements. |

## 2. Simulation tests

| ID | Requirements | Test procedure | Expected outcome |
|---|---|---|---|
| T-01 | R-03, R-04, A-02 | At each site, request or renew a client address and inspect the resulting network settings. Include one HQ IT client. | Each tested client receives a valid address, correct gateway and DNS information for its network. |
| T-02 | R-03, R-10, A-01 | Test client-to-local-gateway and permitted staff connectivity between HQ and each branch in both directions. Test representative links between branch pairs. Inspect routing on routing devices. | All documented permitted connections work; routing is consistent with the design. |
| T-03 | R-05, A-03 | From a representative client at each site, resolve a known internal service name using the configured central DNS. | The name resolves to the expected service address. |
| T-04 | R-06, A-04 | From a representative client at each site, authenticate to the selected file-service simulation and retrieve a test file. Also attempt access with invalid credentials where supported. | Authorized file retrieval succeeds; invalid credentials are refused. Limitations of the simulation method are recorded. |
| T-05 | R-07, A-05 | From an HQ IT workstation, attempt the documented management operation against a representative managed device; repeat from staff clients at HQ and each branch. Use a permitted management protocol verified in Packet Tracer. | IT management access succeeds; staff management access is denied by the designed controls. |
| T-06 | R-07, A-05 | Inspect the assigned VLAN membership and repeat permitted DHCP, DNS and file-service access after security rules are applied. | VLAN membership matches the plan, and security does not unintentionally block the required services. |
| T-07 | R-09, R-10, A-06 | Save, reopen and inspect the final Packet Tracer project; repeat representative successful service/connectivity tests. | Saved topology and configuration are retained and repeatable. |

For T-04 and T-05, the method and specific supported protocols must be selected and verified during design/implementation. If a test cannot be performed because of a simulator constraint, mark it **Blocked**, explain the limitation and document the best available alternative; do not mark it as passed.

## 3. Stage 2 test targets (design inputs, not results)

| Tests | Planned targets |
|---|---|
| T-01 | All five client DHCP pools in design/dhcp-pools.csv, with the central DHCP at 10.10.0.66 and DNS 10.10.0.67; confirm assigned client address against the correct range rather than assume a specific lease. |
| T-02 | Each site's staff gateway .1 in its 10.10.X.0/27 subnet; representative leased staff PCs in HQ and each branch, in both directions and across every branch pair. |
| T-03 | Resolve files.city.test to 10.10.0.68 at all four sites. |
| T-04 | HQ-FILE 10.10.0.68; lab-only authorized and invalid credentials, known non-sensitive test file. |
| T-05 | SSH to organization router management addresses 10.10.X.97 and switch management addresses 10.10.X.98 (X=0,1,2,3) from HQ IT, then from staff. Also try staff SSH to the staff-facing router gateway (10.10.X.1); it should fail even though staff can ping the gateway. Verify Telnet is not an allowed management transport. MAN-SW has no management IP and is excluded. |
| T-06 | Review HQ VLANs 10/20/30/99 and branch VLANs 10/99, VLAN 200 provider transit, inbound staff ACLs and VTY restrictions. Repeat DHCP, DNS, file access, allowed inter-site pings and denied management access after filtering. |
| T-07 | Reopen simulation/City-Network.pkt, then repeat a known successful client/service path. |

The device-specific inputs are in [03-Network-Design.md](03-Network-Design.md). T-01–T-07 were not run when the plan was prepared; see Chapter 5 of the final thesis for observed results.

## 4. Evidence to collect later

- Logical topology diagram and addresses/subnets table.
- Physical server-room layout diagram and infrastructure notes.
- Relevant configuration text or screenshots from routers, switches and server services.
- Ping/connectivity outputs and positive/negative security test evidence.
- A saved and verified `.pkt` simulation file.
- A concise results table with references to supporting evidence.

## 5. Test result record (template)

Use one record per executed test; this is a blank template, not a result.

| Field | Value |
|---|---|
| Test ID | |
| Date / Packet Tracer version | |
| Specific inputs and procedure | |
| Expected outcome | |
| Observed outcome | |
| Status (Pass / Fail / Blocked / Not run) | Not run |
| Evidence file(s) | |
| Issue and corrective action | |
| Retest result, if required | |

## 6. Project acceptance

Complete all design reviews and required simulation tests, resolve failures and explicitly document any remaining simulator limitations. Verify that the thesis describes what was actually designed and implemented. Record a final acceptance decision only after reviewing the evidence.
