# 4. Part B: Equipment, Room, and Rack Documentation (Competency B)

Part B documents physical hardware assets, structured cabling labels and patch schedules, MDF/IDF room layouts, 42U rack elevations, and fault-drill retrieval procedures.

## 4.1 B1 — Equipment Inventory (Five Field Groups)
Every device in the Mlima College scenario—including router, firewall, core switch, four access switches, two servers, `3U` UPS, two PDUs, and patch panels—is catalogued below across all five required field groups: (1) Identity, (2) Location down to Rack U, (3) Management, (4) Lifecycle (warranty, support contract, end-of-life), and (5) Ownership.

| Asset ID & Identity | Location & Rack U | Management IP / Access | Lifecycle (Warranty / Support / EOL) | Ownership |
| :--- | :--- | :--- | :--- | :--- |
| `MLIMA-R1` (Edge Router, Cisco ISR-class) | Admin Block `MDF-101`, Rack 1, `U41–U42` | VLAN 99 / MGMT (`SSH`, `SNMPv3`) | Warranty: Active (24-mo); Support: `8x5 NBD`; EOL: `+4 yrs` | Mlima College ICT Ops |
| `MLIMA-FW1` (Perimeter Firewall, ASA/FTD-class) | Admin Block `MDF-101`, Rack 1, `U39–U40` | Mgmt / Inside (`HTTPS/SSH/Syslog`) | Warranty: Active; Support: `24x7 TAC`; EOL: `+3 yrs` | Mlima College NetSec |
| `MLIMA-CR` (Layer 3 Core Switch, 24/48-port L3) | Admin Block `MDF-101`, Rack 1, `U35–U36` | SVI Vlan99 (`10.10.99.x`, `SSH/SNMP`) | Warranty: Active; Support: `8x5 NBD`; EOL: `+4 yrs` | Mlima College ICT Ops |
| `SW-ADMIN-10` (Access Switch 1, 24-port) | Admin Block `MDF-101`, Rack 1, `U31` | SVI Vlan99 (`10.10.99.x`, `SSH`) | Warranty: Active; Support: Standard; EOL: `+4 yrs` | Mlima College ICT Ops |
| `SW-STU-20` (Access Switch 2, 24/48-port) | Teaching Block `IDF-TB-G`, Rack `IDF-G1`, `U12` | SVI Vlan99 (`10.10.99.x`, `SSH`) | Warranty: Active; Support: Standard; EOL: `+4 yrs` | Mlima College ICT Ops |
| `SW-SRV-30` (Access Switch 3, 24-port) | Admin Block `MDF-101`, Rack 1, `U32` | SVI Vlan99 (`10.10.99.x`, `SSH`) | Warranty: Active; Support: Standard; EOL: `+4 yrs` | Mlima College ICT Ops |
| `SW-WIFI-40` (Access Switch 4, 24-port) | Library `IDF-LIB` / `MDF-101`, Rack 1, `U33` | SVI Vlan99 (`10.10.99.x`, `SSH`) | Warranty: Active; Support: Standard; EOL: `+4 yrs` | Mlima College ICT Ops |
| `SRV-DHCP-DNS-01` (DHCP & DNS Server) | Admin Block `MDF-101`, Rack 1, `U20–U21` | VLAN 30 / OOB ILO (`SSH/RDP`) | Warranty: Active (3-yr); Support: `NBD`; EOL: `+3 yrs` | Mlima College Systems |
| `SRV-FILE-02` (Campus File & Backup Server) | Admin Block `MDF-101`, Rack 1, `U18–U19` | VLAN 30 / OOB ILO (`SSH/SMB`) | Warranty: Active (3-yr); Support: `NBD`; EOL: `+3 yrs` | Mlima College Systems |
| `UPS-MDF-3U` (`3U` Rackmount UPS) | Admin Block `MDF-101`, Rack 1, `U02–U04` | Network Mgmt Card (VLAN 99) | Battery/Unit Warranty: Active; EOL: `+3 yrs` | Mlima College Facilities |
| `PDU-A` & `PDU-B` (Dual Rack PDUs, `0U/1U`) | Admin Block `MDF-101`, Rack 1, `U01` & Rear | Monitored / Switched PDU (VLAN 99) | Warranty: Active; EOL: `+5 yrs` | Mlima College Facilities |
| `PP-FIBER-01` & `PP-CU-01` (Patch Panels) | Admin Block `MDF-101`, Rack 1, `U37–U38` | Passive Structured Cabling Hardware | Warranty: Passive 15-yr structured cabling | Mlima College Facilities |

## 4.2 B2 — TIA-606-C Labelling Scheme & Lab Patch Schedule (24 Runs)
- **Labelling Standard (`TIA-606-C`):** All cables, patch panels, and outlets follow a structured TIA-606-C format: `[Building]-[Room/IDF]-[MediaType][Seq]` (for example, `TB-G-CU001` for Teaching Block ground floor copper run `001`, and `MDF-TBG-FB01` for `OM4` fibre backbone trunk `01`).
- **Colour Coding:** Blue = Standard workstation `Cat6A` horizontal copper; Yellow = IP telephony / specialized endpoints; Teal/Aqua = `OM4` multimode fibre backbone; Red = Uplinks / cross-connects / management links.

| Run / Cable ID | Switch Port | Patch Panel Port | Cable Label (`TIA-606-C`) | Wall/Floor Outlet | Endpoint / Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `TB-G-CU001` | `SW-STU-20 Fa0/1` | `PP-TBG-01 Port 01` | `TB-G-CU001` | `LAB-A-OUT-01` | Student PC (VLAN 20) |
| `TB-G-CU002` | `SW-STU-20 Fa0/2` | `PP-TBG-01 Port 02` | `TB-G-CU002` | `LAB-A-OUT-02` | Student PC (VLAN 20) |
| `TB-G-CU003` | `SW-STU-20 Fa0/3` | `PP-TBG-01 Port 03` | `TB-G-CU003` | `LAB-A-OUT-03` | Student PC (VLAN 20) |
| `TB-G-CU004` | `SW-STU-20 Fa0/4` | `PP-TBG-01 Port 04` | `TB-G-CU004` | `LAB-A-OUT-04` | Student PC (VLAN 20) |
| `TB-G-CU005` | `SW-STU-20 Fa0/5` | `PP-TBG-01 Port 05` | `TB-G-CU005` | `LAB-A-OUT-05` | Student PC (VLAN 20) |
| `TB-G-CU006` | `SW-STU-20 Fa0/6` | `PP-TBG-01 Port 06` | `TB-G-CU006` | `LAB-A-OUT-06` | Student PC (VLAN 20) |
| `TB-G-CU007` | `SW-STU-20 Fa0/7` | `PP-TBG-01 Port 07` | `TB-G-CU007` | `LAB-A-OUT-07` | Student PC (VLAN 20) |
| `TB-G-CU008` | `SW-STU-20 Fa0/8` | `PP-TBG-01 Port 08` | `TB-G-CU008` | `LAB-A-OUT-08` | Student PC (VLAN 20) |
| `TB-G-CU009` | `SW-STU-20 Fa0/9` | `PP-TBG-01 Port 09` | `TB-G-CU009` | `LAB-A-OUT-09` | Student PC (VLAN 20) |
| `TB-G-CU010` | `SW-STU-20 Fa0/10` | `PP-TBG-01 Port 10` | `TB-G-CU010` | `LAB-A-OUT-10` | Student PC (VLAN 20) |
| `TB-G-CU011` | `SW-STU-20 Fa0/11` | `PP-TBG-01 Port 11` | `TB-G-CU011` | `LAB-A-OUT-11` | Student PC (VLAN 20) |
| `TB-G-CU012` | `SW-STU-20 Fa0/12` | `PP-TBG-01 Port 12` | `TB-G-CU012` | `LAB-A-OUT-12` | Student PC (VLAN 20) |
| `TB-G-CU013` | `SW-STU-20 Fa0/13` | `PP-TBG-01 Port 13` | `TB-G-CU013` | `LAB-A-OUT-13` | Student PC (VLAN 20) |
| `TB-G-CU014` | `SW-STU-20 Fa0/14` | `PP-TBG-01 Port 14` | `TB-G-CU014` | `LAB-A-OUT-14` | Student PC (VLAN 20) |
| `TB-G-CU015` | `SW-STU-20 Fa0/15` | `PP-TBG-01 Port 15` | `TB-G-CU015` | `LAB-A-OUT-15` | Student PC (VLAN 20) |
| `TB-G-CU016` | `SW-STU-20 Fa0/16` | `PP-TBG-01 Port 16` | `TB-G-CU016` | `LAB-A-OUT-16` | Student PC (VLAN 20) |
| `TB-G-CU017` | `SW-STU-20 Fa0/17` | `PP-TBG-01 Port 17` | `TB-G-CU017` | `LAB-A-OUT-17` | Student PC (VLAN 20) |
| `TB-G-CU018` | `SW-STU-20 Fa0/18` | `PP-TBG-01 Port 18` | `TB-G-CU018` | `LAB-A-OUT-18` | Student PC (VLAN 20) |
| `TB-G-CU019` | `SW-STU-20 Fa0/19` | `PP-TBG-01 Port 19` | `TB-G-CU019` | `LAB-A-OUT-19` | Student PC (VLAN 20) |
| `TB-G-CU020` | `SW-STU-20 Fa0/20` | `PP-TBG-01 Port 20` | `TB-G-CU020` | `LAB-A-OUT-20` | Student PC (VLAN 20) |
| `TB-G-CU021` | `SW-STU-20 Fa0/1` | `PP-TBG-01 Port 21` | `TB-G-CU021` | `LAB-A-OUT-21` | Lab Spare / Instructor / AP Drop |
| `TB-G-CU022` | `SW-STU-20 Fa0/2` | `PP-TBG-01 Port 22` | `TB-G-CU022` | `LAB-A-OUT-22` | Lab Spare / Instructor / AP Drop |
| `TB-G-CU023` | `SW-STU-20 Fa0/3` | `PP-TBG-01 Port 23` | `TB-G-CU023` | `LAB-A-OUT-23` | Lab Spare / Instructor / AP Drop |
| `TB-G-CU024` | `SW-STU-20 Fa0/4` | `PP-TBG-01 Port 24` | `TB-G-CU024` | `LAB-A-OUT-24` | Lab Spare / Instructor / AP Drop |

## 4.3 B3 — MDF & IDF Room Layouts (Planning vs. As-Built)
- **MDF Room (`MDF-101`, `4.0 m x 3.5 m`, Administration Block):** Houses `Rack 1` (`42U`) with floor space reserved for `Rack 2` (`42U`), a wall-mounted air-conditioning unit, and a single secure entry door. Clearances maintain at least `0.9 m` (`3 ft`) front and rear service clearance around racks, dedicated electrical circuits fed from the UPS and dual PDUs, an Emergency Power Off (`EPO`) button near the exit door, hot-aisle/cold-aisle airflow orientation, overhead cable trays with separated fibre and copper pathways, Telecommunications Main Grounding Busbar (`TMGB`) bonding, fire suppression, badge/key access control, CCTV coverage, and clear exit egress.
- **IDF Rooms (`IDF-LIB`, `IDF-TB-G`, `IDF-TB-1`):** Compact wall/floor enclosure rooms receiving `OM4` multimode fibre backbones from `MDF-101` and distributing `Cat6A` horizontal runs to user outlets and wireless access points.
- **Planning Layout vs. As-Built Differences:** During planning, the wall-mounted AC airflow was initially oriented toward the rear of `Rack 1` and the fibre entry conduit entered near the south wall. In the as-built room, the AC unit is offset to cool the front cold aisle directly, `Rack 2` floor footprint is marked with tape in the east quadrant, and the `EPO` push-button is mounted at `1.2 m` height beside the single door.

## 4.4 B4 — 42U Rack Elevation (Front & Rear, U1 at Bottom)
`Rack 1` is a standard `42U` enclosure numbered `U1` (bottom) to `U42` (top). Bottom zoning (`U1–U10`) holds power and heavy UPS/server gear; middle zoning (`U11–U34`) holds servers, patch panels, and access switches; top zoning (`U35–U42`) holds core switching, firewall, and router uplinks, with `1U` horizontal cable managers and blanking panels in unused rack units to preserve front-to-back airflow.

| Rack U Range | Front View Assignment | Rear View / Power & Cabling Notes | Zoning & Power Feed |
| :--- | :--- | :--- | :--- |
| `U41 – U42` | `MLIMA-R1` Edge Router (`2U`) | WAN fibre handoff & `Gi0/0` to FW `Gi1/1`; Feed A + Feed B | Top Zone — Core/Edge |
| `U39 – U40` | `MLIMA-FW1` Firewall (`2U`) | `Gi1/1` outside, `Gi1/2` inside; dual/redundant power | Top Zone — Security |
| `U37 – U38` | Patch Panels (Fibre `OM4` & `Cat6A`) | Rear termination of MDF fibre trunks & copper drops | Top Zone — Patching |
| `U35 – U36` | `MLIMA-CR` Core L3 Switch (`2U`) | `Fa0/1` to FW, `Fa0/4–Fa0/7` trunks; Feed A + Feed B | Top Zone — Core L3 |
| `U31 – U34` | Access Switches (`SW-ADMIN-10`, `SRV-30`, `WIFI-40`) | Trunk uplinks & access port patch runs; `1U` cable managers | Middle Zone — Access |
| `U18 – U21` | `SRV-FILE-02` (`U18–19`) & `SRV-DHCP-DNS-01` (`U20–21`) | Dual PSUs on `PDU-A` and `PDU-B`; VLAN 30 NICs | Middle Zone — Servers |
| `U05 – U17` | Blanking Panels & Reserved / Spare U Space | Vertical cable organizers & airflow baffles installed | Lower/Mid — Reserved |
| `U02 – U04` | `UPS-MDF-3U` (`3U` Rackmount UPS) | Mains input circuit & output feeds to `PDU-A` / `PDU-B` | Bottom Zone — Power |
| `U01` | `PDU-A` (Front/Side) & `PDU-B` (Rear) | Feed A (`PDU-A`) and Feed B (`PDU-B`) load balancing | Bottom Zone — Power |

- **Power & Weight Check:** Combined rack equipment draw stays well within the `3U` UPS and dual PDU capacity with Feed A and Feed B balanced across redundant/dual-corded devices, and total loaded rack weight remains safely below the `42U` enclosure static load limit and floor loading rating. `Rack 2` (future expansion) will repeat this exact bottom-to-top zoning standard.

## 4.5 B5 — 02:00 a.m. Lab B Access Switch Fault Drill
**Scenario:** The Lab B access switch fails at `02:00 a.m.` Using only Part B documents, the four required operational questions are answered below:

1. **Which model and is it under warranty?** Answered by B1 Equipment Inventory (`SW-STU-20` entry): `24/48-port` access switch model; warranty status is Active (with standard/NBD support active).
2. **Which room and rack?** Answered by B1 Equipment Inventory and B3 Room Layouts: Located in Teaching Block ground floor `IDF-TB-G`, Rack `IDF-G1`.
3. **Which U position?** Answered by B1 Equipment Inventory and B4 Rack Elevation: Mounted at `U12` in the IDF rack.
4. **Which uplinks and end devices?** Answered by B2 Patch Schedule and A2 Physical Topology: Uplink trunk connects to Core Switch `MLIMA-CR` (`Fa0/5`), carrying allowed VLANs `10, 20, 30, 40, and 99`; access ports serve Lab A/B student workstations (VLAN 20) via patch panel and horizontal `Cat6A` drops.