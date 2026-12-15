# Mlima College Campus Network Infrastructure Documentation (`MLIMA-NET-DOC-3.3.1`)

- **Institution / Site:** Mlima College Campus — Administration Block (`MDF-101`), Library (`IDF-LIB`), Teaching Block (`IDF-TB-G` & `IDF-TB-1`)
- **Document Identifier:** `MLIMA-NET-DOC-3.3.1` (Revision 1.0 Baseline; Revision 2.0 Post-Change D1–D4)
- **Prepared By:** Mlima College Network Engineering & Infrastructure Team
- **Scope Covered:** Assignment Sections 8.1–8.4 (Parts A, B, C, D, and E Readiness), Provided Device Configurations, and IP/Subnet Calculations

## Segmented Markdown Files
- `README.md` — Executive overview, assignment summary, campus scenario facts, and front-of-report engineering assumptions
- `01-subnetting-and-routing.md` — IPv4 subnetting formulas, `/30` point-to-point links, VLAN subnet table, static route verification, and port/trunk matrix
- `02-part-a-drawings-governance.md` — Part A logical, physical, site, WAN, riser, and floor plan specifications, title block/legend standards, and active drawing procedure
- `03-part-b-equipment-racks.md` — Part B equipment inventory, TIA-606-C labelling and 24-run patch schedule, MDF/IDF room layouts, 42U rack elevation, and 02:00 a.m. fault drill
- `04-part-c-configs-ipam-change.md` — Part C device CLI configurations, running vs. startup config persistence, golden access switch baseline, Git repository workflow, IPAM/DNS records, telemetry baselines, secrets policy, and change management records
- `05-part-d-lab-d-and-audit.md` — Part D RFC `CHG-2026-002` (Computer Lab D on VLAN 50), CAB minutes, implementation and verification, Revision 2.0 document updates, and drift audit report
- `06-part-e-presentation-defence.md` — Part E group role assignments, 10-minute presentation structure, and cross-training defence matrix

## 1. Executive Overview & Assignment Scope
Mlima College is relocating its core network infrastructure into a newly prepared Main Distribution Frame (`MDF`) server room inside the Administration Block while establishing complete, auditable documentation from scratch. Because the prior network administrator departed without usable documentation—leaving only operational facts, an unlabelled rack context, and initial device configuration sets—this manual establishes the authoritative baseline for campus operations and guides the network through a formal planned change (Computer Lab D expansion on VLAN 50) and an independent drift audit.

In accordance with the assignment guidelines, Parts A, B, and C are structured sequentially before Part D (change execution and audit), supporting Part E (10-minute presentation and defence). Every IP address, subnet mask, CIDR prefix, block size, host count, static route, switch port assignment, and trunk configuration in this document is derived directly from the provided Mlima device configurations and verified mathematically.

### 1.1 Assignment Details Summary (Section 8.1)

| Assignment Parameter | Requirement & Operational Baseline |
| :--- | :--- |
| **Group Size & Roles** | Five students per group (a four-person group combines two roles per Section 8.4; each member leads a core workstream and answers questions on non-lead parts). |
| **Duration** | Two weeks from date of issue across sequential phases (Parts A through C prior to Part D change and audit). |
| **Assessment Weight** | 100 marks contributing to continuous assessment (mapped in Section 8.7 and Section 8.8). |
| **Approved Tooling** | Cisco Packet Tracer, draw.io (diagrams.net) or Visio, spreadsheets or NetBox, Git, and ticket/change tracking sheets. |
| **Deliverables** | One comprehensive report (exported to PDF for submission alongside this editable Word source) and one ZIP archive of source files uploaded by the group leader. |
| **Presentation & Defence** | 10-minute group presentation covering the documentation package and Part D change, followed by individual defence questions. |

### 1.2 Campus Scenario Facts (Section 8.2)

| Scenario Dimension | Campus Fact / Specification |
| :--- | :--- |
| **Buildings & MDF/IDFs** | Administration Block (two floors, houses new MDF server room); Library (one floor, one IDF); Teaching Block (two floors: Computer Labs A and B on ground floor, Lab C on first floor; one IDF per floor). |
| **User & Endpoint Scale** | 40 administration staff, 250 student PCs across three labs (Labs A, B, C), and approximately 400 concurrent/active Wi-Fi users. |
| **WAN / Internet Circuit** | One 100 Mbps fibre circuit from an ISP terminated inside the MDF server room. |
| **Structured Cabling** | `OM4` multimode fibre backbone from the MDF to each IDF; `Cat6A` copper horizontal cabling to endpoints and access points. |
| **Core & Access Devices** | One edge router (`MLIMA-R1`), one firewall, one Layer 3 core switch, four access switches (24- or 48-port), two servers (`DHCP/DNS` and `File`), one `3U` UPS, two PDUs, fibre and copper patch panels. |
| **Server Room (MDF)** | `4.0 m` by `3.5 m` room containing one `42U` rack with floor space for a second `42U` rack, one wall-mounted air-conditioning unit, and one door. |
| **Defined VLANs** | VLAN 10 (Administration), VLAN 20 (Students / Labs), VLAN 30 (Servers), VLAN 40 (Wi-Fi), VLAN 99 (Management), plus VLAN 50 added in Part D. |

### 1.3 Front-of-Report Assumptions List (Missing Details & Reconciliation)
Where specific hardware models, physical port labels, or link parameters were not explicitly named in the raw notes, sensible engineering assumptions are documented below and reconciled consistently across all sections:

- **Device Hostnames & Models:** Edge router is named `MLIMA-R1` (configured with `GigabitEthernet0/0`; note references to `Fa0/0` in subnet notes map to the WAN/edge link interface `Gi0/0` on `MLIMA-R1`). Layer 3 core switch is `MLIMA-CR` (Cisco Catalyst 3560/3650-class L3 switch supporting `dot1q` trunks, SVIs, and `ip routing`). Access switches are named `ASW-ADMIN-10` (VLAN 10), `ASW-STU-20` (VLAN 20), `ASW-SRV-30` (VLAN 30), and `ASW-WIFI-40` (VLAN 40), modeled as 24-port Catalyst 2960-class switches. Firewall is a Cisco ASA/FTD-class appliance (`MLIMA-FW1`) with `GigabitEthernet1/1` (outside) and `GigabitEthernet1/2` (inside).
- **Core-to-Firewall Link Addressing Reconciliation:** The provided Core Switch configuration assigns `ip address 172.16.0.1 255.255.255.252` on `FastEthernet0/1` and sets default route `ip route 0.0.0.0 0.0.0.0 172.16.0.2`. Meanwhile, the provided Firewall configuration sets `GigabitEthernet1/2` (inside, `security-level 100`) to `192.168.1.1 255.255.255.0` and points inside static routes to `192.168.1.2`. Both the `/30` transit option (`172.16.0.0/30`: `.1` Core `Fa0/1`, `.2` Firewall inside) and the `192.168.1.0/24` inside pool option (`.1` Firewall inside, `.2` Core `Fa0/1`) are documented in `01-subnetting-and-routing.md`, with the baseline configuration preserved verbatim and alignment notes provided for Packet Tracer reachability.
- **Access Switch Placement & Port Mapping:** Each functional VLAN block (VLAN 10 Admin, VLAN 20 Students, VLAN 30 Servers, VLAN 40 Wi-Fi) has a dedicated access switch configuration in the provided notes using `FastEthernet0/1` as the trunk uplink and `FastEthernet0/2` upward for access ports. VLAN 99 (Management, `10.10.99.0/27`) is defined on all switches and routed via the core switch SVI `10.10.99.1` and firewall/router static routes.
- **IDF & Rack Locations:** The MDF sits in the Administration Block (`Room MDF-101`, `4.0 m x 3.5 m`). `IDF-LIB` serves the Library; `IDF-TB-G` serves Teaching Block ground floor (Labs A and B); `IDF-TB-1` serves Teaching Block first floor (Lab C and future Lab D).
- **ISP & WAN Addressing:** The `100 Mbps` ISP fibre circuit terminates on the WAN handoff feeding `MLIMA-R1`; the point-to-point link between `MLIMA-R1` (`Gi0/0`: `172.16.0.5/30`) and Firewall outside (`Gi1/1`: `172.16.0.6/30`) uses subnet `172.16.0.4/30`.
- **Placeholder Secrets Policy:** In accordance with requirement C6, no real plaintext passwords, SNMP community strings, or private keys appear anywhere in this document; all credentials use explicit angle-bracket or descriptive placeholders such as `<ENABLE_SECRET_PLACEHOLDER>`.