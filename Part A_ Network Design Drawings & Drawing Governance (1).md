# 3. Part A: Network Design Drawings & Drawing Governance (Competency A)

Part A establishes the architectural diagrams and lifecycle governance required to maintain accurate logical, physical, site, and floor-level representations of the Mlima College network. Every drawing includes a standardized title block and symbol legend.

## 3.1 A1 — Logical Topology Specification
The logical topology separates campus traffic into five baseline VLANs—VLAN 10 (Admin: `10.10.10.0/26`), VLAN 20 (Students: `10.10.20.0/23`), VLAN 30 (Servers: `10.10.30.0/28`), VLAN 40 (Wi-Fi: `10.10.40.0/23`), and VLAN 99 (Management: `10.10.99.0/27`)—with inter-VLAN routing handled by Switched Virtual Interfaces (SVIs) on the Layer 3 core switch (`MLIMA-CR`). IEEE 802.1Q trunk links carry allowed VLANs `10`, `20`, `30`, `40`, and `99` from the core switch to the access switches.

Security zone separation places the inside zone (`security-level 100`) behind the firewall's inside interface and the outside zone (`security-level 0`) facing the edge router (`MLIMA-R1`) over the `172.16.0.4/30` transit link. Network Address Translation (NAT/PAT) operates at the firewall/edge boundary so internal RFC 1918 / private campus subnets translate cleanly toward the `100 Mbps` ISP uplink, while `MLIMA-R1` provides the default route to the ISP gateway.

```text
[ISP 100 Mbps Fibre]
        |
[MLIMA-R1 Edge Router]  Gi0/0 = 172.16.0.5/30
        |  (Point-to-Point /30: 172.16.0.4/30)
[MLIMA-FW1 Firewall]    Gi1/1 (outside, sec 0) = 172.16.0.6/30 | Gi1/2 (inside, sec 100) = 192.168.1.1/24
        |  (Inside / Core Uplink: Fa0/1 = 172.16.0.1/30 or 192.168.1.2 ref)
[MLIMA-CR Core L3]      SVIs: .10.1 (/26), .20.1 (/23), .30.1 (/28), .40.1 (/23), .99.1 (/27)
    |   |   |   |
 Fa0/4 Fa0/5 Fa0/6 Fa0/7  [802.1Q Trunks: VLANs 10,20,30,40,99]
    |   |   |   |
[SW-10][SW-20][SW-30][SW-40]  Access Switches (Admin, Students, Servers, Wi-Fi + VLAN 50 in Part D)
```

## 3.2 A2 — Physical Topology Specification
The physical topology maps every hardware device by hostname, role/model, and physical location down to port numbers at both link ends, cable medium, and link speed:

| Source Device & Port | Destination Device & Port | Media & Speed | Redundancy / Path Notes |
| :--- | :--- | :--- | :--- |
| ISP Fibre Handoff (`MDF-101`) | `MLIMA-R1` (`WAN / Gi0/0`) | Single-Mode Fibre / `100 Mbps` | Primary external circuit; ISP demarcation box inside `MDF-101`. |
| `MLIMA-R1` (`Gi0/0`) | `MLIMA-FW1` (`Gi1/1` outside) | `Cat6A` Patch / `1 Gbps` | Dedicated point-to-point perimeter link (`172.16.0.4/30`). |
| `MLIMA-FW1` (`Gi1/2` inside) | `MLIMA-CR` (`Fa0/1` routed) | `Cat6A` Patch / `100 Mbps–1 Gbps` | Core-to-firewall inside link; space reserved for HA link in Rack 2. |
| `MLIMA-CR` (`Fa0/4`) | `SW-ADMIN-10` (`Fa0/1` trunk) | `OM4 MMF` / `Cat6A` / `1 Gbps` | Admin access switch trunk carrying VLANs `10,20,30,40,99`. |
| `MLIMA-CR` (`Fa0/5`) | `SW-STU-20` (`Fa0/1` trunk) | `OM4 MMF` / `1 Gbps` | Student lab access switch trunk (Labs A/B/C baseline). |
| `MLIMA-CR` (`Fa0/6`) | `SW-SRV-30` (`Fa0/1` trunk) | `OM4 MMF` / `Cat6A` / `1 Gbps` | Server access switch trunk hosting DHCP/DNS and File servers. |
| `MLIMA-CR` (`Fa0/7`) | `SW-WIFI-40` (`Fa0/1` trunk) | `OM4 MMF` / `1 Gbps` | Wi-Fi access switch trunk serving 8 campus access points. |

## 3.3 A3 — Site, WAN, Riser, and Floor Plan Drawings
- **Campus Site Plan (Three Buildings & Backbone):** Connects the Administration Block (two floors; houses MDF server room in `Room MDF-101`), the Library (one floor; houses `IDF-LIB`), and the Teaching Block (two floors: Computer Labs A and B on ground floor with `IDF-TB-G`; Computer Lab C on first floor with `IDF-TB-1`) via `OM4` multimode fibre backbone runs between MDF and IDFs.
- **WAN Diagram:** Illustrates ISP Circuit ID `MLIMA-ISP-100M-001` delivering `100 Mbps` symmetrical/burstable campus internet into the MDF demarcation panel, terminating at `MLIMA-R1` and passing through `MLIMA-FW1` before entering the campus core.
- **Teaching Block Riser Diagram:** Traces vertical `OM4` multimode fibre risers and copper risers from `MDF-101` to `IDF-TB-G` (ground floor serving Labs A and B) and `IDF-TB-1` (first floor serving Lab C and planned Lab D).
- **Computer Lab Floor Plan & AP Coverage Heatmap:** Depicts workstation rows, wall/floor `Cat6A` outlets, cable IDs, and ceiling/wall-mounted Wireless Access Points (`AP-01` to `AP-08`) positioned to provide overlapping `2.4 GHz` / `5 GHz` coverage ($-65\text{ dBm}$ target edge RSSI) across labs, study areas, and administrative offices.

## 3.4 A4 — Title Block and Symbol Legend Standard
Every network drawing generated in Packet Tracer, draw.io, or Visio must display a structured title block in the lower-right corner and a symbol legend along the border:

| Title Block Field | Standard Format |
| :--- | :--- |
| **Drawing Title** | Explicit name (e.g., `A1 Logical Topology`, `A2 Physical Topology`, `A3 Campus Site Plan`, `A3 Lab A Floor Plan`) |
| **Author / Group** | Mlima College Network Team — Group Members & Lead Name |
| **Revision Number** | `Rev 1.0` (Baseline) or `Rev 2.0` (Post-Part D Lab D Change) |
| **Date of Last Update** | ISO Date (`YYYY-MM-DD`, e.g., `2026-12-13`) |

- **Symbol & Line Legend:** Router icon = Edge Router (`MLIMA-R1`); Firewall icon = Security Appliance (`MLIMA-FW1`); Multilayer Switch icon = Core Switch (`MLIMA-CR`); Access Switch icon = IDF/Access Switch; Solid line = Copper `Cat6A` / Trunk or Access link; Dashed/heavy line = `OM4` Multimode Fibre backbone; Double/annotated line = Redundant or planned link.

## 3.5 A5 — One-Page Procedure: Keeping Drawings Active
1. **Discovery & Verification:** Network engineers verify live topology state weekly and prior to any change window by inspecting LLDP/CDP neighbour tables (`show cdp neighbors detail` / `show lldp neighbors`), MAC address tables, ARP tables, routing tables, and SNMP polling counters. Any discrepancy between live device state and drawings triggers an immediate diagram update.
2. **Custodianship, Storage & Editing Rights:** The designated Part A Lead serves as custodian for all network drawings. Master editable source files (`.pkt`, `.drawio`/`.vsdx`) and exported reference images are stored in the controlled campus network repository/Git directory. Only authorized network engineering group members/custodians may edit master files, with all revisions tracked via commit messages and revision numbers.
3. **Review Cadence & Retired Devices:** Drawings undergo formal review monthly and immediately after any approved change (`Normal` or `Emergency`). When a device is decommissioned or retired, its icon, port labels, IP allocations, and cable runs are removed from active drawings and archived into the historical baseline tag so active diagrams reflect only live production infrastructure.