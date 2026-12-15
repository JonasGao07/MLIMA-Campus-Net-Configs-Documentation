# Part A — Mlima College Campus Network Architecture & Diagrams (`MLIMA-NET-DOC-3.3.1`)

This file covers **Part A** for the **Mlima College** network documentation (`Rev 1.0` Baseline / `Rev 2.0` Post-Part D Lab D Change) and includes the draw.io (`<mxfile>`) XML source for version control in your GitHub repository.

## How to Use This in GitHub & draw.io

1. **Save the diagram XML as a `.drawio` file** (for example, `Mlima_College_Network_Diagrams.drawio`) using the XML block at the bottom of this document.
2. **Open in draw.io** (`https://app.diagrams.net` or the draw.io desktop app) via **File** → **Open from...** → **Device** to view, edit icons, and save changes.
3. **Export images (PNG/SVG)** from draw.io when you want visual previews embedded in your GitHub `README.md` or assignment report.

---

## 1. `A1 - Logical Topology`
**Title:** MLIMA COLLEGE CAMPUS NETWORK — A1: LOGICAL TOPOLOGY (VLANs, SVIs, SECURITY ZONES & ROUTING)

- **External / WAN Zone:**
  - **ISP 100 Mbps Fibre Circuit** (`MLIMA-ISP-100M-001`) — Default Route / NAT Outbound.
  - **`MLIMA-R1` (Edge Router):** `Gi0/0: 172.16.0.5/30`, Static Routes to `172.16.0.6` (`10.10.x.x` & `192.168.1.0/24`).
  - **WAN Link:** `100 Mbps WAN` between ISP cloud and `MLIMA-R1`; **Link A (`172.16.0.4/30`, `.5 <-> .6`)** between `MLIMA-R1` and `MLIMA-FW1`.
- **Internal Campus Trusted Zone (`Security-Level 100`):**
  - **`MLIMA-FW1` (Perimeter Firewall):** `Gi1/1 [outside, sec-lvl 0]: 172.16.0.6/30`, `Gi1/2 [inside, sec-lvl 100]: 192.168.1.1/24` (or `172.16.0.2/30`), Static Routes inside to `192.168.1.2` (Core).
  - **Link B:** Core-to-FW Transit (`172.16.0.0/30` or `192.168.1.0/24`).
  - **`MLIMA-CR` (Layer 3 Core Switch — `ip routing` enabled):**
    - `Fa0/1` (Routed Uplink): `172.16.0.1/30` (or `192.168.1.2/24`) | Default Route: `0.0.0.0/0` → FW.
    - **SVIs:** `Vlan10=10.10.10.1/26` | `Vlan20=10.10.20.1/23` | `Vlan30=10.10.30.1/28` | `Vlan40=10.10.40.1/23` | `Vlan99=10.10.99.1/27` | `[Part D] Vlan50=10.10.50.1/27`.
- **Access Switches & VLANs:**
  - **`SW-ADMIN-10` (`Fa0/4` Trunk)** → **VLAN 10 — ADMINISTRATION** (`10.10.10.0/26`, 62 hosts, GW `10.10.10.1`, Bcast `10.10.10.63`; Mgmt SVI 99: `10.10.99.3/27`; `Fa0/2-5` Access VLAN 10, PortFast; 40 Admin Staff, 2 PCs, Printer, IP Phone).
  - **`SW-STU-20` (`Fa0/5` Trunk)** → **VLAN 20 — STUDENTS (LABS A, B, C)** (`10.10.20.0/23`, 510 hosts, GW `10.10.20.1`, Bcast `10.10.21.255`; Mgmt SVI 99: `10.10.99.4/27`; `Fa0/2-5+` Access VLAN 20, PortFast; 250 Lab PCs across Labs A, B, and C).
  - **`SW-SRV-30` (`Fa0/6` Trunk)** → **VLAN 30 — SERVERS** (`10.10.30.0/28`, 14 hosts, GW `10.10.30.1`, Bcast `10.10.30.15`; Mgmt SVI 99: `10.10.99.5/27`; `Fa0/2-3` Access VLAN 30, PortFast; `SRV-DHCP-DNS (.2)`, `SRV-FILE (.3)`).
  - **`SW-WIFI-40` (`Fa0/7` Trunk)** → **VLAN 40 — CAMPUS WI-FI** (`10.10.40.0/23`, 510 hosts, GW `10.10.40.1`, Bcast `10.10.41.255`; Mgmt SVI 99: `10.10.99.6/27`; `Fa0/2-9` Access VLAN 40; `AP-01` to `AP-08`, ~400 active users).
  - **`SW-LABD-50` (`Fa0/8` Trunk [Part D CHG-2026-002])** → **VLAN 50 — COMPUTER LAB D [Rev 2.0]** (`10.10.50.0/27`, 30 hosts, GW `10.10.50.1`, Bcast `10.10.50.31`; Mgmt SVI 99: `10.10.99.9/27`; `Fa0/2-21` Access VLAN 50, PortFast; 20 Student PCs, Teaching Block 1st Flr).
- **VLAN 99 — Management Plane:** `10.10.99.0/27` (GW `10.10.99.1`, Usable `.1–.30`, Bcast `.31`) carrying SSH, SNMPv3, Syslog, NTP, and UPS/PDU out-of-band monitoring.

---

## 2. `A2 - Physical Topology`
**Title:** MLIMA COLLEGE CAMPUS NETWORK — A2: PHYSICAL TOPOLOGY (PORTS, CABLING MEDIA, SPEEDS & LOCATIONS)

- **Administration Block — Room MDF-101 (`4.0m x 3.5m` | Rack 1: 42U):**
  - **ISP Fibre Demarcation Box** (`MLIMA-ISP-100M-001`, MDF-101 wall entry) → Single-Mode Fibre (SMF), 100 Mbps full-duplex → **`MLIMA-R1`** (Rack 1, `U41–U42`).
  - **`MLIMA-R1`** (`Gi0/0`) → Cat6A Patch Cord, 1 Gbps → **`MLIMA-FW1`** (Rack 1, `U39–U40`, `Gi1/1` outside / `Gi1/2` inside).
  - **`MLIMA-FW1`** (`Gi1/2`) → Cat6A Patch Cord, 100M/1Gbps → **`MLIMA-CR`** (Rack 1, `U35–U36`; Patch Panels: `PP-FIBER-01` & `PP-CU-01` at `U37–U38`; `Fa0/1` uplink, `Fa0/4–Fa0/7 [, Fa0/8]` downlink trunks).
  - **`SW-ADMIN-10`** (24-port SW, MDF-101 Rack 1 `U31`) ← Cat6A Patch, 1 Gbps (`CR Fa0/4 <-> SW10 Fa0/1`); `Fa0/2-5` Cat6A to admin drops.
  - **`SW-SRV-30`** (24-port SW, MDF-101 Rack 1 `U32`) ← Cat6A Patch, 1 Gbps (`CR Fa0/6 <-> SW30 Fa0/1`); `Fa0/2-3` Cat6A 1 Gbps to **`SRV-DHCP-DNS-01`** (Rack 1 `U20–21`) and **`SRV-FILE-02`** (Rack 1 `U18–19`), dual PSUs → `PDU-A` & `PDU-B` (`UPS-MDF-3U`).
- **Teaching Block Ground Floor — IDF-TB-G (Rack IDF-G1):**
  - **`SW-STU-20`** (24/48-port access SW, Rack `IDF-G1`, `U12`) ← OM4 Multimode Fibre (Aqua), 1 Gbps backbone (`CR Fa0/5 <-> SW20 Fa0/1`); `PP-TBG-01` (Ports 01–24), horizontal Cat6A (`TB-G-CU001..024`) → Labs A & B PCs.
- **Library — IDF-LIB (1st/Ground Floor Enclosure):**
  - **`SW-WIFI-40`** (24-port access SW, `IDF-LIB` / MDF Rack 1 `U33`) ← OM4 Multimode Fibre (Aqua), 1 Gbps backbone (`CR Fa0/7 <-> SW40 Fa0/1`); `Fa0/2-9` Cat6A horizontal → `AP-01` through `AP-08`.
- **Teaching Block 1st Floor — IDF-TB-1 (Lab C & Part D Lab D):**
  - **`SW-LABD-50`** (New 24-port access SW — Part D, Rack `IDF-1`, `U10`) ← OM4 MMF Riser [Part D], 1 Gbps (`CR Fa0/8 <-> SW50 Fa0/1`); `Fa0/2-21` Cat6A horizontal → 20 Lab D student PCs.

---

## 3. `A3 - Site Plan, WAN & Riser`
**Title:** MLIMA COLLEGE CAMPUS NETWORK — A3: CAMPUS SITE PLAN, WAN HANDOFF & TEACHING BLOCK RISER

- **Campus Site Plan & WAN Circuit:**
  - **External ISP POP** (100 Mbps symmetrical fibre, `MLIMA-ISP-100M-001`) → Underground SMF conduit (100 Mbps WAN) → **Administration Block** (2 floors; Ground Floor Room `MDF-101` `4.0m x 3.5m` housing `R1`, `FW1`, `CR`, `SW-ADMIN-10`, `SW-SRV-30`, servers, 3U UPS; serves 40 admin staff on VLAN 10 & office APs on VLAN 40).
  - **Library Building** (1 floor; houses `IDF-LIB`, library study area & APs) ← OM4 MMF duct (`MDF-LIB-FB01`) from Administration Block.
  - **Teaching Block** (2 floors; Ground Floor Labs A & B via `IDF-TB-G`; First Floor Lab C + Part D Lab D via `IDF-TB-1`; 250 baseline PCs + 20 Lab D PCs) ← OM4 MMF duct (`MDF-TBG/TB1-FB01`) from Administration Block.
- **Teaching Block Vertical Riser & Lab Floor Plan / AP Coverage:**
  - **First Floor:** `IDF-TB-1` (OM4 riser from `MDF-101`), Computer Lab C (baseline VLAN 20 PCs), Computer Lab D `[Part D CHG-2026-002]` (`SW-LABD-50` + 20 student PCs on VLAN 50 `10.10.50.0/27`), ceiling APs (`AP-05`, `AP-06`) at `-65 dBm` dual-band 2.4/5 GHz coverage.
  - **Ground Floor:** `IDF-TB-G` (Rack `IDF-G1`, `U12`: `SW-STU-20`), `PP-TBG-01` (Ports 01–24) → Cat6A horizontal runs (`TB-G-CU001` to `TB-G-CU024`), Computer Lab A & B (VLAN 20 `10.10.20.0/23`), ceiling APs (`AP-03`, `AP-04`).
  - **Vertical Telecom Riser Shaft:** OM4 multimode fibre trunk + grounding between ground and first floors.
  - **Lab Floor & AP Heatmap Summary:** 4 workstation rows per lab (`LAB-A-OUT-01..24`), ceiling 802.11ax APs spaced `15–18m` apart on non-overlapping channels (`1, 6, 11` / UNII-1 & UNII-3), target RSSI `>= -65 dBm` at lab edges.

---

## 4. `B3 & B4 - MDF Room & 42U Rack`
**Title:** MLIMA COLLEGE CAMPUS NETWORK — B3 & B4: MDF SERVER ROOM LAYOUT (4.0m x 3.5m) & 42U RACK ELEVATION

- **B3: Room MDF-101 As-Built Floor Plan (`4.0m` width x `3.5m` depth):**
  - Wall-mounted AC unit directed at front cold aisle.
  - **Front Cold Aisle:** Minimum `1.0m` (`>= 0.9m`) clearance.
  - **Rack 1 (42U Active):** `600mm x 1000mm`, populated (`U1–U42`).
  - **Rack 2 (42U Future):** `600mm x 1000mm`, floor tape reserved.
  - **Rear Hot Aisle:** Minimum `1.0m` (`>= 0.9m`) service clearance, overhead fibre (aqua) & copper cable trays + TMGB grounding busbar.
  - **Safety & Entry:** Secure entry door (`1.0m` swing, badge/key access & CCTV) + EPO button at `1.2m` height adjacent to exit door, clean-agent extinguisher & smoke/heat detector, fibre conduit entering north wall.
- **B4: Rack 1 — 42U Elevation (`U1` Bottom to `U42` Top):**
  - `U41–U42`: `MLIMA-R1` Edge Router (2U) — Feed A + Feed B
  - `U39–U40`: `MLIMA-FW1` Perimeter Firewall (2U) — Dual PSU
  - `U37–U38`: `PP-FIBER-01` (OM4) & `PP-CU-01` (Cat6A Patch Panels)
  - `U35–U36`: `MLIMA-CR` Layer 3 Core Switch (2U) — Feed A + Feed B
  - `U31–U34`: Access Switches (`U31`: `SW-ADMIN-10` | `U32`: `SW-SRV-30` | `U33`: `SW-WIFI-40` | `U34`: 1U Cable Mgr)
  - `U22–U30`: Blanking panels & reserved expansion space (airflow baffles installed)
  - `U18–U21`: `U20–U21` `SRV-DHCP-DNS-01` (2U, Dual PSU to `PDU-A` & `PDU-B`) and `U18–U19` `SRV-FILE-02` (2U, Dual PSU to `PDU-A` & `PDU-B`)
  - `U05–U17`: Blanking panels & lower reserved space
  - `U02–U04`: `UPS-MDF-3U` (3U rackmount UPS)
  - `U01`: `PDU-A` (Feed A) & `PDU-B` (Feed B) — Dual power distribution

---

## Draw.io XML Source

```xml
<mxfile host="app.diagrams.net" pages="4">
  <diagram name="A1 - Logical Topology" id="t8AhCpGsup1vAezBhxNR">
    <mxGraphModel dx="1147" dy="868" grid="1" gridSize="10" guides="1" tooltips="1" connect="1" arrows="1" fold="1" page="1" pageScale="1" pageWidth="1654" pageHeight="1169" math="0" shadow="0">
      <root>
        <mxCell id="0" />
        <mxCell id="1" parent="0" />
        <mxCell id="a1_border" parent="1" style="rounded=0;whiteSpace=wrap;html=1;fillColor=none;strokeColor=#000000;strokeWidth=2;" value="" vertex="1">
          <mxGeometry height="1660" width="1610" x="20" y="20" as="geometry" />
        </mxCell>
        <mxCell id="a1_hdr" parent="1" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#f5f5f5;strokeColor=#000000;fontStyle=1;fontSize=15;align=left;spacingLeft=15;" value="MLIMA COLLEGE CAMPUS NETWORK — A1: LOGICAL TOPOLOGY (VLANs, SVIs, SECURITY ZONES &amp; ROUTING)" vertex="1">
          <mxGeometry height="45" width="1610" x="20" y="20" as="geometry" />
        </mxCell>
        <mxCell id="zone_ext" parent="1" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#fff2cc;strokeColor=#d6b656;dashed=1;verticalAlign=top;fontStyle=1;fontSize=12;" value="EXTERNAL / WAN ZONE" vertex="1">
          <mxGeometry height="260" width="750" x="420" y="80" as="geometry" />
        </mxCell>
        <mxCell id="zone_int" parent="1" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#dae8fc;strokeColor=#6c8ebf;dashed=1;verticalAlign=top;fontStyle=1;fontSize=12;fillOpacity=35;" value="INTERNAL CAMPUS TRUSTED ZONE (Security-Level 100)" vertex="1">
          <mxGeometry height="1127.5" width="1570" x="40" y="380" as="geometry" />
        </mxCell>
        <mxCell id="isp_cloud" parent="1" style="ellipse;shape=cloud;whiteSpace=wrap;html=1;fillColor=#ffffff;strokeColor=#000000;fontStyle=1;fontSize=11;" value="ISP 100 Mbps Fibre Circuit&#xa;Circuit ID: MLIMA-ISP-100M-001&#xa;Default Route / NAT Outbound" vertex="1">
          <mxGeometry height="90" width="260" x="665" y="100" as="geometry" />
        </mxCell>
        <mxCell id="r1_node" parent="1" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#036897;strokeColor=#ffffff;fontStyle=1;fontSize=11;sketch=0;pointerEvents=1;dashed=0;strokeWidth=2;verticalLabelPosition=bottom;verticalAlign=top;outlineConnect=0;shape=mxgraph.cisco.routers.router;labelPerimeter=1;" value="MLIMA-R1 (Edge Router)&#xa;Gi0/0: 172.16.0.5/30&#xa;Static Routes -&gt; 172.16.0.6&#xa;(10.10.x.x &amp; 192.168.1.0/24)" vertex="1">
          <mxGeometry height="45" width="130" x="730" y="195" as="geometry" />
        </mxCell>
        <mxCell id="e_isp_r1" edge="1" parent="1" source="isp_cloud" style="endArrow=classic;startArrow=classic;html=1;strokeWidth=2;strokeColor=#000000;fontSize=10;fontStyle=1;" target="r1_node" value="100 Mbps WAN">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="fw1_node" parent="1" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#036897;strokeColor=#ffffff;fontStyle=1;fontSize=11;sketch=0;pointerEvents=1;dashed=0;strokeWidth=2;verticalLabelPosition=bottom;verticalAlign=top;outlineConnect=0;shape=mxgraph.cisco.security.firewall;labelPerimeter=1;" value="MLIMA-FW1 (Perimeter Firewall)&#xa;Gi1/1 [outside, sec-lvl 0]: 172.16.0.6/30&#xa;Gi1/2 [inside, sec-lvl 100]: 192.168.1.1/24 (or 172.16.0.2/30)&#xa;Static Routes inside -&gt; 192.168.1.2 (Core)" vertex="1">
          <mxGeometry height="30" width="155" x="722.5" y="410" as="geometry" />
        </mxCell>
        <mxCell id="e_r1_fw1" edge="1" parent="1" source="r1_node" style="endArrow=classic;startArrow=classic;html=1;strokeWidth=2;strokeColor=#b85450;fontSize=10;fontStyle=1;" target="fw1_node" value="Link A: 172.16.0.4/30 (.5 &lt;-&gt; .6)">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="cr_node" parent="1" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#036897;strokeColor=#ffffff;fontStyle=1;fontSize=11;sketch=0;pointerEvents=1;dashed=0;strokeWidth=2;verticalLabelPosition=bottom;verticalAlign=top;outlineConnect=0;shape=mxgraph.cisco.switches.layer_3_switch;labelPerimeter=1;" value="MLIMA-CR (Layer 3 Core Switch — ip routing enabled)&#xa;Fa0/1 (Routed Uplink): 172.16.0.1/30 (or 192.168.1.2/24) | Default Route: 0.0.0.0/0 -&gt; FW&#xa;SVIs: Vlan10=10.10.10.1/26 | Vlan20=10.10.20.1/23 | Vlan30=10.10.30.1/28&#xa;Vlan40=10.10.40.1/23 | Vlan99=10.10.99.1/27 | [Part D] Vlan50=10.10.50.1/27" vertex="1">
          <mxGeometry height="80" width="140" x="730" y="585" as="geometry" />
        </mxCell>
        <mxCell id="e_fw1_cr" edge="1" parent="1" source="fw1_node" style="endArrow=classic;startArrow=classic;html=1;strokeWidth=2;strokeColor=#000000;fontSize=10;fontStyle=1;" target="cr_node" value="Link B: Core-to-FW Transit (172.16.0.0/30 or 192.168.1.0/24)">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="sw10" parent="1" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#036897;strokeColor=#ffffff;fontStyle=1;fontSize=10;sketch=0;pointerEvents=1;dashed=0;strokeWidth=2;verticalLabelPosition=bottom;verticalAlign=top;outlineConnect=0;shape=mxgraph.cisco.switches.layer_2_remote_switch;labelPerimeter=1;" value="SW-ADMIN-10 (Access SW)&#xa;Fa0/1: 802.1Q Trunk&#xa;Mgmt SVI 99: 10.10.99.3/27&#xa;Fa0/2-5: Access VLAN 10 (PortFast)" vertex="1">
          <mxGeometry height="75" width="120" x="120" y="920" as="geometry" />
        </mxCell>
        <mxCell id="v10_box" parent="1" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#036897;strokeColor=#ffffff;fontSize=10;sketch=0;pointerEvents=1;dashed=0;strokeWidth=2;verticalLabelPosition=bottom;verticalAlign=top;outlineConnect=0;shape=mxgraph.cisco.computers_and_peripherals.workstation;labelPerimeter=1;" value="VLAN 10 — ADMINISTRATION&#xa;Subnet: 10.10.10.0/26 (62 Hosts)&#xa;GW: 10.10.10.1 | Bcast: 10.10.10.63&#xa;40 Admin Staff, 2 PCs, Printer, IP Phone" vertex="1">
          <mxGeometry height="100" width="183" x="88.5" y="1210" as="geometry" />
        </mxCell>
        <mxCell id="e_cr_sw10" edge="1" parent="1" source="cr_node" style="endArrow=classic;startArrow=classic;html=1;strokeWidth=2;strokeColor=#0066cc;fontSize=9;" target="sw10" value="Fa0/4 Trunk&#xa;(10,20,30,40,99[,50])">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="e_sw10_v10" edge="1" parent="1" source="sw10" style="endArrow=none;html=1;strokeWidth=1.5;strokeColor=#000000;fontSize=9;" target="v10_box" value="Access VLAN 10">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="sw20" parent="1" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#036897;strokeColor=#ffffff;fontStyle=1;fontSize=10;sketch=0;pointerEvents=1;dashed=0;strokeWidth=2;verticalLabelPosition=bottom;verticalAlign=top;outlineConnect=0;shape=mxgraph.cisco.switches.layer_2_remote_switch;labelPerimeter=1;" value="SW-STU-20 (Access SW)&#xa;Fa0/1: 802.1Q Trunk&#xa;Mgmt SVI 99: 10.10.99.4/27&#xa;Fa0/2-5+: Access VLAN 20 (PortFast)" vertex="1">
          <mxGeometry height="75" width="130" x="430" y="940" as="geometry" />
        </mxCell>
        <mxCell id="v20_box" parent="1" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#036897;strokeColor=#ffffff;fontSize=10;sketch=0;pointerEvents=1;dashed=0;strokeWidth=2;verticalLabelPosition=bottom;verticalAlign=top;outlineConnect=0;shape=mxgraph.cisco.computers_and_peripherals.pc;labelPerimeter=1;" value="VLAN 20 — STUDENTS (LABS A, B, C)&#xa;Subnet: 10.10.20.0/23 (510 Hosts)&#xa;GW: 10.10.20.1 | Bcast: 10.10.21.255&#xa;250 Lab PCs across Labs A, B, and C" vertex="1">
          <mxGeometry height="110" width="170" x="420" y="1180" as="geometry" />
        </mxCell>
        <mxCell id="e_cr_sw20" edge="1" parent="1" source="cr_node" style="endArrow=classic;startArrow=classic;html=1;strokeWidth=2;strokeColor=#0066cc;fontSize=9;" target="sw20" value="Fa0/5 Trunk&#xa;(10,20,30,40,99[,50])">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="e_sw20_v20" edge="1" parent="1" source="sw20" style="endArrow=none;html=1;strokeWidth=1.5;strokeColor=#000000;fontSize=9;" target="v20_box" value="Access VLAN 20">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="sw30" parent="1" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#036897;strokeColor=#ffffff;fontStyle=1;fontSize=10;sketch=0;pointerEvents=1;dashed=0;strokeWidth=2;verticalLabelPosition=bottom;verticalAlign=top;outlineConnect=0;shape=mxgraph.cisco.switches.layer_2_remote_switch;labelPerimeter=1;" value="SW-SRV-30 (Access SW)&#xa;Fa0/1: 802.1Q Trunk&#xa;Mgmt SVI 99: 10.10.99.5/27&#xa;Fa0/2-3: Access VLAN 30 (PortFast)" vertex="1">
          <mxGeometry height="75" width="130" x="735" y="930" as="geometry" />
        </mxCell>
        <mxCell id="v30_box" parent="1" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#036897;strokeColor=#ffffff;fontSize=10;sketch=0;pointerEvents=1;dashed=0;strokeWidth=2;verticalLabelPosition=bottom;verticalAlign=top;outlineConnect=0;shape=mxgraph.cisco.servers.communications_server;labelPerimeter=1;" value="VLAN 30 — SERVERS&#xa;Subnet: 10.10.30.0/28 (14 Hosts)&#xa;GW: 10.10.30.1 | Bcast: 10.10.30.15&#xa;SRV-DHCP-DNS (.2), SRV-FILE (.3)" vertex="1">
          <mxGeometry height="110" width="97" x="751.5" y="1140" as="geometry" />
        </mxCell>
        <mxCell id="e_cr_sw30" edge="1" parent="1" source="cr_node" style="endArrow=classic;startArrow=classic;html=1;strokeWidth=2;strokeColor=#0066cc;fontSize=9;" target="sw30" value="Fa0/6 Trunk&#xa;(10,20,30,40,99[,50])">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="e_sw30_v30" edge="1" parent="1" source="sw30" style="endArrow=none;html=1;strokeWidth=1.5;strokeColor=#000000;fontSize=9;" target="v30_box" value="Access VLAN 30">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="sw40" parent="1" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#036897;strokeColor=#ffffff;fontStyle=1;fontSize=10;sketch=0;pointerEvents=1;dashed=0;strokeWidth=2;verticalLabelPosition=bottom;verticalAlign=top;outlineConnect=0;shape=mxgraph.cisco.switches.layer_2_remote_switch;labelPerimeter=1;" value="SW-WIFI-40 (Access SW)&#xa;Fa0/1: 802.1Q Trunk&#xa;Mgmt SVI 99: 10.10.99.6/27&#xa;Fa0/2-9: Access VLAN 40" vertex="1">
          <mxGeometry height="75" width="120" x="1050" y="900" as="geometry" />
        </mxCell>
        <mxCell id="v40_box" parent="1" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#036897;strokeColor=#ffffff;fontSize=10;sketch=0;pointerEvents=1;dashed=0;strokeWidth=2;verticalLabelPosition=bottom;verticalAlign=top;outlineConnect=0;shape=mxgraph.cisco.wireless.wireless;labelPerimeter=1;" value="VLAN 40 — CAMPUS WI-FI&#xa;Subnet: 10.10.40.0/23 (510 Hosts)&#xa;GW: 10.10.40.1 | Bcast: 10.10.41.255&#xa;AP-01 to AP-08 (~400 Active Users)" vertex="1">
          <mxGeometry height="80" width="120" x="1060" y="1180" as="geometry" />
        </mxCell>
        <mxCell id="e_cr_sw40" edge="1" parent="1" source="cr_node" style="endArrow=classic;startArrow=classic;html=1;strokeWidth=2;strokeColor=#0066cc;fontSize=9;" target="sw40" value="Fa0/7 Trunk&#xa;(10,20,30,40,99[,50])">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="e_sw40_v40" edge="1" parent="1" source="sw40" style="endArrow=none;html=1;strokeWidth=1.5;strokeColor=#000000;fontSize=9;" target="v40_box" value="Access VLAN 40">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="sw50" parent="1" style="rounded=1;whiteSpace=wrap;html=1;fillColor=#036897;strokeColor=#ffffff;dashed=0;fontStyle=1;fontSize=10;sketch=0;pointerEvents=1;strokeWidth=2;verticalLabelPosition=bottom;verticalAlign=top;outlineConnect=0;shape=mxgraph.cisco.switches.layer_2_remote_switch;labelPerimeter=1;" value="SW-LABD-50 [Part D CHG-2026-002]&#xa;Fa0/1: 802.1Q Trunk (IDF-TB-1)&#xa;Mgmt SVI 99: 10.10.99.9/27&#xa;Fa0/2-21: Access VLAN 50 (PortFast)" vertex="1">
          <mxGeometry height="75" width="120" x="1430" y="865" as="geometry" />
        </mxCell>
        <mxCell id="v50_box" parent="1" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#036897;strokeColor=#ffffff;dashed=0;fontSize=10;sketch=0;pointerEvents=1;strokeWidth=2;verticalLabelPosition=bottom;verticalAlign=top;outlineConnect=0;shape=mxgraph.cisco.computers_and_peripherals.pc;labelPerimeter=1;" value="VLAN 50 — COMPUTER LAB D [Rev 2.0]&#xa;Subnet: 10.10.50.0/27 (30 Hosts)&#xa;GW: 10.10.50.1 | Bcast: 10.10.50.31&#xa;20 Student PCs (Teaching Block 1st Flr)" vertex="1">
          <mxGeometry height="90" width="155" x="1445" y="1190" as="geometry" />
        </mxCell>
        <mxCell id="e_cr_sw50" edge="1" parent="1" source="cr_node" style="endArrow=classic;startArrow=classic;html=1;strokeWidth=2;strokeColor=#b85450;dashed=1;fontSize=9;" target="sw50" value="Fa0/8 Trunk [Part D]&#xa;(Allowed: 10,20,30,40,50,99)">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="e_sw50_v50" edge="1" parent="1" source="sw50" style="endArrow=none;html=1;strokeWidth=1.5;strokeColor=#b85450;dashed=1;fontSize=9;" target="v50_box" value="Access VLAN 50">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="mgmt_note" parent="1" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#f5f5f5;strokeColor=#666666;fontSize=10;fontStyle=1;" value="VLAN 99 — MANAGEMENT PLANE (10.10.99.0/27 | GW: 10.10.99.1 | Usable: .1–.30 | Bcast: .31)&#xa;Carries SSH, SNMPv3, Syslog, NTP, and UPS/PDU Out-of-Band Monitoring across all switches, router, and firewall." vertex="1">
          <mxGeometry height="45" width="1480" x="87" y="1370" as="geometry" />
        </mxCell>
        <mxCell id="a1_legend" parent="1" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#ffffff;strokeColor=#000000;align=left;spacingLeft=10;fontSize=10;" value="SYMBOL &amp; LINE LEGEND (A4 Standard)&#xa;• Solid Blue Line: 802.1Q Trunk (VLANs 10, 20, 30, 40, 99)&#xa;• Solid Red Line: Layer 3 Point-to-Point Transit (/30)&#xa;• Dashed Red Line: Part D Planned Expansion (CHG-2026-002, VLAN 50)&#xa;• Solid Black Line: Access Port VLAN Assignment" vertex="1">
          <mxGeometry height="130" width="680" x="87" y="1530" as="geometry" />
        </mxCell>
        <mxCell id="a1_titleblock" parent="1" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#f5f5f5;strokeColor=#000000;align=left;spacingLeft=12;fontStyle=1;fontSize=10;" value="DRAWING TITLE: A1 — Mlima College Logical Network Topology&#xa;AUTHOR / GROUP: Mlima College Network Engineering &amp; Infrastructure Team (Part A Lead)&#xa;DOCUMENT ID: MLIMA-NET-DOC-3.3.1 | SITE: Mlima College Campus (MDF &amp; IDFs)&#xa;REVISION: Rev 1.0 (Baseline) / Rev 2.0 (Post-Part D Lab D Change) | DATE: 2026-12-15" vertex="1">
          <mxGeometry height="130" width="680" x="920" y="1530" as="geometry" />
        </mxCell>
      </root>
    </mxGraphModel>
  </diagram>
  <diagram name="A2 - Physical Topology" id="3CJJ4bl9r6Dz7HZw_tBg">
    <mxGraphModel grid="1" page="1" gridSize="10" guides="1" tooltips="1" connect="1" arrows="1" fold="1" pageScale="1" pageWidth="1654" pageHeight="1169" math="0" shadow="0">
      <root>
        <mxCell id="0" />
        <mxCell id="1" parent="0" />
        <mxCell id="a2_border" parent="1" style="rounded=0;whiteSpace=wrap;html=1;fillColor=none;strokeColor=#000000;strokeWidth=2;" value="" vertex="1">
          <mxGeometry height="1120" width="1610" x="20" y="20" as="geometry" />
        </mxCell>
        <mxCell id="a2_hdr" parent="1" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#f5f5f5;strokeColor=#000000;fontStyle=1;fontSize=15;align=left;spacingLeft=15;" value="MLIMA COLLEGE CAMPUS NETWORK — A2: PHYSICAL TOPOLOGY (PORTS, CABLING MEDIA, SPEEDS &amp; LOCATIONS)" vertex="1">
          <mxGeometry height="45" width="1610" x="20" y="20" as="geometry" />
        </mxCell>
        <mxCell id="mdf_box" parent="1" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#f5f5f5;strokeColor=#000000;verticalAlign=top;fontStyle=1;fontSize=12;" value="ADMINISTRATION BLOCK — ROOM MDF-101 (4.0m x 3.5m | Rack 1: 42U)" vertex="1">
          <mxGeometry height="510" width="1550" x="50" y="85" as="geometry" />
        </mxCell>
        <mxCell id="isp_demarc" parent="1" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#fff2cc;strokeColor=#000000;fontStyle=1;fontSize=10;" value="ISP Fibre Demarcation Box&#xa;Circuit: MLIMA-ISP-100M-001&#xa;MDF-101 Wall Entry" vertex="1">
          <mxGeometry height="70" width="220" x="90" y="135" as="geometry" />
        </mxCell>
        <mxCell id="p_r1" parent="1" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#ffe6cc;strokeColor=#000000;fontStyle=1;fontSize=10;" value="MLIMA-R1 (Cisco ISR-Class Router)&#xa;Rack 1, U41–U42&#xa;WAN Port &lt;-&gt; ISP | Gi0/0 &lt;-&gt; FW Gi1/1" vertex="1">
          <mxGeometry height="70" width="270" x="440" y="135" as="geometry" />
        </mxCell>
        <mxCell id="pe_isp_r1" edge="1" parent="1" source="isp_demarc" style="endArrow=none;html=1;strokeWidth=3;strokeColor=#d79b00;fontSize=9;fontStyle=1;" target="p_r1" value="Single-Mode Fibre (SMF)&#xa;100 Mbps Full-Duplex">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="p_fw1" parent="1" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#f8cecc;strokeColor=#000000;fontStyle=1;fontSize=10;" value="MLIMA-FW1 (Cisco ASA/FTD Firewall)&#xa;Rack 1, U39–U40&#xa;Gi1/1 (outside) | Gi1/2 (inside)" vertex="1">
          <mxGeometry height="70" width="270" x="860" y="135" as="geometry" />
        </mxCell>
        <mxCell id="pe_r1_fw1" edge="1" parent="1" source="p_r1" style="endArrow=none;html=1;strokeWidth=2;strokeColor=#000000;fontSize=9;fontStyle=1;" target="p_fw1" value="Cat6A Patch Cord&#xa;1 Gbps (Gi0/0 &lt;-&gt; Gi1/1)">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="p_cr" parent="1" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#d5e8d4;strokeColor=#000000;fontStyle=1;fontSize=10;" value="MLIMA-CR (Cisco Catalyst L3 Core Switch)&#xa;Rack 1, U35–U36 | Patch Panels: PP-FIBER-01 &amp; PP-CU-01 (U37–U38)&#xa;Fa0/1 (Uplink) | Fa0/4, Fa0/5, Fa0/6, Fa0/7 [, Fa0/8] (Downlink Trunks)" vertex="1">
          <mxGeometry height="80" width="520" x="560" y="275" as="geometry" />
        </mxCell>
        <mxCell id="pe_fw1_cr" edge="1" parent="1" source="p_fw1" style="endArrow=none;html=1;strokeWidth=2;strokeColor=#000000;fontSize=9;fontStyle=1;" target="p_cr" value="Cat6A Patch Cord | 100M/1Gbps (Gi1/2 &lt;-&gt; Fa0/1)">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="p_sw10" parent="1" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#ffffff;strokeColor=#000000;fontSize=10;" value="SW-ADMIN-10 (24-Port SW)&#xa;MDF-101, Rack 1, U31&#xa;Fa0/1 &lt;-&gt; CR Fa0/4&#xa;Fa0/2-5: Cat6A to Admin Drops" vertex="1">
          <mxGeometry height="85" width="240" x="120" y="450" as="geometry" />
        </mxCell>
        <mxCell id="pe_cr_sw10" edge="1" parent="1" source="p_cr" style="endArrow=none;html=1;strokeWidth=2;strokeColor=#0066cc;fontSize=9;" target="p_sw10" value="Cat6A Patch | 1 Gbps&#xa;(CR Fa0/4 &lt;-&gt; SW10 Fa0/1)">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="p_sw30" parent="1" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#ffffff;strokeColor=#000000;fontSize=10;" value="SW-SRV-30 (24-Port SW)&#xa;MDF-101, Rack 1, U32&#xa;Fa0/1 &lt;-&gt; CR Fa0/6&#xa;Fa0/2-3: Cat6A to Servers" vertex="1">
          <mxGeometry height="85" width="240" x="520" y="450" as="geometry" />
        </mxCell>
        <mxCell id="pe_cr_sw30" edge="1" parent="1" source="p_cr" style="endArrow=none;html=1;strokeWidth=2;strokeColor=#0066cc;fontSize=9;" target="p_sw30" value="Cat6A Patch | 1 Gbps&#xa;(CR Fa0/6 &lt;-&gt; SW30 Fa0/1)">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="p_srvs" parent="1" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#e1d5e7;strokeColor=#000000;fontSize=10;" value="SRV-DHCP-DNS-01 (Rack 1 U20–21)&#xa;SRV-FILE-02 (Rack 1 U18–19)&#xa;Dual PSUs -&gt; PDU-A &amp; PDU-B (UPS-MDF-3U)" vertex="1">
          <mxGeometry height="85" width="270" x="830" y="450" as="geometry" />
        </mxCell>
        <mxCell id="pe_sw30_srvs" edge="1" parent="1" source="p_sw30" style="endArrow=none;html=1;strokeWidth=2;strokeColor=#000000;fontSize=9;" target="p_srvs" value="Cat6A 1 Gbps">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="idf_tbg_box" parent="1" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#dae8fc;strokeColor=#000000;verticalAlign=top;fontStyle=1;fontSize=11;fillOpacity=40;" value="TEACHING BLOCK GROUND FLOOR — IDF-TB-G (Rack IDF-G1)" vertex="1">
          <mxGeometry height="310" width="480" x="50" y="640" as="geometry" />
        </mxCell>
        <mxCell id="p_sw20" parent="1" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#ffffff;strokeColor=#000000;fontSize=10;" value="SW-STU-20 (24/48-Port Access SW)&#xa;IDF-TB-G, Rack IDF-G1, U12&#xa;Fa0/1 &lt;-&gt; CR Fa0/5 | PP-TBG-01 (Ports 01–24)&#xa;Horizontal Cat6A (TB-G-CU001..024) -&gt; Labs A &amp; B PCs" vertex="1">
          <mxGeometry height="100" width="410" x="85" y="700" as="geometry" />
        </mxCell>
        <mxCell id="pe_cr_sw20" edge="1" parent="1" source="p_cr" style="endArrow=none;html=1;strokeWidth=3;strokeColor=#009999;fontSize=9;fontStyle=1;" target="p_sw20" value="OM4 Multimode Fibre (Aqua)&#xa;1 Gbps Backbone (CR Fa0/5 &lt;-&gt; SW20 Fa0/1)">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="idf_lib_box" parent="1" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#fff2cc;strokeColor=#000000;verticalAlign=top;fontStyle=1;fontSize=11;fillOpacity=40;" value="LIBRARY — IDF-LIB (1st/Ground Floor Enclosure)" vertex="1">
          <mxGeometry height="310" width="480" x="580" y="640" as="geometry" />
        </mxCell>
        <mxCell id="p_sw40" parent="1" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#ffffff;strokeColor=#000000;fontSize=10;" value="SW-WIFI-40 (24-Port Access SW)&#xa;IDF-LIB / MDF Rack 1 U33&#xa;Fa0/1 &lt;-&gt; CR Fa0/7&#xa;Fa0/2-9: Cat6A Horizontal -&gt; AP-01 through AP-08" vertex="1">
          <mxGeometry height="100" width="410" x="615" y="700" as="geometry" />
        </mxCell>
        <mxCell id="pe_cr_sw40" edge="1" parent="1" source="p_cr" style="endArrow=none;html=1;strokeWidth=3;strokeColor=#009999;fontSize=9;fontStyle=1;" target="p_sw40" value="OM4 Multimode Fibre (Aqua)&#xa;1 Gbps Backbone (CR Fa0/7 &lt;-&gt; SW40 Fa0/1)">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="idf_tb1_box" parent="1" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#f8cecc;strokeColor=#000000;verticalAlign=top;fontStyle=1;fontSize=11;fillOpacity=40;" value="TEACHING BLOCK 1ST FLOOR — IDF-TB-1 (Lab C &amp; Part D Lab D)" vertex="1">
          <mxGeometry height="310" width="490" x="1110" y="640" as="geometry" />
        </mxCell>
        <mxCell id="p_sw50" parent="1" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#ffffff;strokeColor=#b85450;dashed=1;fontSize=10;" value="SW-LABD-50 (New 24-Port Access SW — Part D)&#xa;IDF-TB-1, Rack IDF-1, U10&#xa;Fa0/1 &lt;-&gt; CR Fa0/8 (OM4 MMF Riser)&#xa;Fa0/2-21: Cat6A Horizontal -&gt; 20 Lab D Student PCs" vertex="1">
          <mxGeometry height="100" width="420" x="1145" y="700" as="geometry" />
        </mxCell>
        <mxCell id="pe_cr_sw50" edge="1" parent="1" source="p_cr" style="endArrow=none;html=1;strokeWidth=3;strokeColor=#b85450;dashed=1;fontSize=9;fontStyle=1;" target="p_sw50" value="OM4 MMF Riser [Part D]&#xa;1 Gbps (CR Fa0/8 &lt;-&gt; SW50 Fa0/1)">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="a2_legend" parent="1" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#ffffff;strokeColor=#000000;align=left;spacingLeft=10;fontSize=10;" value="PHYSICAL MEDIA &amp; COLOUR CODE LEGEND (TIA-606-C / A4)&#xa;• Heavy Orange Line: Single-Mode Fibre (ISP 100 Mbps WAN Circuit)&#xa;• Heavy Teal/Aqua Line: OM4 Multimode Fibre Backbone (MDF &lt;-&gt; IDFs, 1 Gbps)&#xa;• Solid Blue/Black Line: Cat6A Copper Patch / Horizontal Run (Blue = Workstation, Red = Uplink)&#xa;• Dashed Red Line: Part D Expansion Hardware &amp; Riser (CHG-2026-002)" vertex="1">
          <mxGeometry height="130" width="760" x="40" y="990" as="geometry" />
        </mxCell>
        <mxCell id="a2_titleblock" parent="1" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#f5f5f5;strokeColor=#000000;align=left;spacingLeft=12;fontStyle=1;fontSize=10;" value="DRAWING TITLE: A2 — Mlima College Physical Topology &amp; Port Map&#xa;AUTHOR / GROUP: Mlima College Network Engineering &amp; Infrastructure Team (Part A/B Leads)&#xa;DOCUMENT ID: MLIMA-NET-DOC-3.3.1 | SITE: Admin Block MDF-101, IDF-LIB, IDF-TB-G, IDF-TB-1&#xa;REVISION: Rev 1.0 (Baseline) / Rev 2.0 (Post-Part D Lab D Change) | DATE: 2026-12-15" vertex="1">
          <mxGeometry height="130" width="680" x="930" y="990" as="geometry" />
        </mxCell>
      </root>
    </mxGraphModel>
  </diagram>
  <diagram name="A3 - Site Plan, WAN &amp; Riser" id="SWlEzcOmlsRKayE5CzZN">
    <mxGraphModel grid="1" page="1" gridSize="10" guides="1" tooltips="1" connect="1" arrows="1" fold="1" pageScale="1" pageWidth="1654" pageHeight="1169" math="0" shadow="0">
      <root>
        <mxCell id="0" />
        <mxCell id="1" parent="0" />
        <mxCell id="a3_border" parent="1" style="rounded=0;whiteSpace=wrap;html=1;fillColor=none;strokeColor=#000000;strokeWidth=2;" value="" vertex="1">
          <mxGeometry height="1120" width="1610" x="20" y="20" as="geometry" />
        </mxCell>
        <mxCell id="a3_hdr" parent="1" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#f5f5f5;strokeColor=#000000;fontStyle=1;fontSize=15;align=left;spacingLeft=15;" value="MLIMA COLLEGE CAMPUS NETWORK — A3: CAMPUS SITE PLAN, WAN HANDOFF &amp; TEACHING BLOCK RISER" vertex="1">
          <mxGeometry height="45" width="1610" x="20" y="20" as="geometry" />
        </mxCell>
        <mxCell id="site_panel" parent="1" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#ffffff;strokeColor=#000000;verticalAlign=top;fontStyle=1;fontSize=12;" value="1. CAMPUS SITE PLAN &amp; WAN CIRCUIT (THREE BUILDINGS &amp; OM4 BACKBONE)" vertex="1">
          <mxGeometry height="870" width="770" x="40" y="85" as="geometry" />
        </mxCell>
        <mxCell id="site_isp" parent="1" style="ellipse;shape=cloud;whiteSpace=wrap;html=1;fillColor=#fff2cc;strokeColor=#d6b656;fontStyle=1;fontSize=11;" value="EXTERNAL ISP POP&#xa;100 Mbps Symmetrical Fibre&#xa;Circuit: MLIMA-ISP-100M-001" vertex="1">
          <mxGeometry height="90" width="260" x="290" y="130" as="geometry" />
        </mxCell>
        <mxCell id="bldg_admin" parent="1" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#d5e8d4;strokeColor=#000000;fontStyle=1;fontSize=11;" value="ADMINISTRATION BLOCK (2 Floors)&#xa;• Ground Floor Room MDF-101 (4.0m x 3.5m)&#xa;• Houses Core MDF: R1, FW1, CR, SW-ADMIN-10, SW-SRV-30, Servers, 3U UPS&#xa;• Serves 40 Admin Staff (VLAN 10) &amp; Office APs (VLAN 40)" vertex="1">
          <mxGeometry height="140" width="540" x="150" y="290" as="geometry" />
        </mxCell>
        <mxCell id="se_isp_admin" edge="1" parent="1" source="site_isp" style="endArrow=classic;startArrow=classic;html=1;strokeWidth=3;strokeColor=#d79b00;fontSize=10;fontStyle=1;" target="bldg_admin" value="Underground SMF Conduit (100 Mbps WAN)">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="bldg_lib" parent="1" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#fff2cc;strokeColor=#000000;fontStyle=1;fontSize=11;" value="LIBRARY BUILDING (1 Floor)&#xa;• Houses IDF-LIB&#xa;• Serves Library Study Area &amp; APs&#xa;• OM4 MMF Backbone from MDF-101" vertex="1">
          <mxGeometry height="140" width="320" x="70" y="580" as="geometry" />
        </mxCell>
        <mxCell id="bldg_tb" parent="1" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#dae8fc;strokeColor=#000000;fontStyle=1;fontSize=11;" value="TEACHING BLOCK (2 Floors)&#xa;• Ground Floor: Labs A &amp; B (IDF-TB-G)&#xa;• First Floor: Lab C + Part D Lab D (IDF-TB-1)&#xa;• 250 Baseline PCs + 20 Lab D PCs" vertex="1">
          <mxGeometry height="140" width="330" x="450" y="580" as="geometry" />
        </mxCell>
        <mxCell id="se_admin_lib" edge="1" parent="1" source="bldg_admin" style="endArrow=classic;startArrow=classic;html=1;strokeWidth=3;strokeColor=#009999;fontSize=10;fontStyle=1;" target="bldg_lib" value="OM4 MMF Duct&#xa;(MDF-LIB-FB01)">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="se_admin_tb" edge="1" parent="1" source="bldg_admin" style="endArrow=classic;startArrow=classic;html=1;strokeWidth=3;strokeColor=#009999;fontSize=10;fontStyle=1;" target="bldg_tb" value="OM4 MMF Duct&#xa;(MDF-TBG/TB1-FB01)">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="riser_panel" parent="1" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#ffffff;strokeColor=#000000;verticalAlign=top;fontStyle=1;fontSize=12;" value="2. TEACHING BLOCK VERTICAL RISER &amp; LAB FLOOR PLAN / AP COVERAGE" vertex="1">
          <mxGeometry height="870" width="770" x="840" y="85" as="geometry" />
        </mxCell>
        <mxCell id="tb_flr1" parent="1" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#f8cecc;strokeColor=#000000;align=left;spacingLeft=15;fontSize=11;fillOpacity=45;" value="FIRST FLOOR — TEACHING BLOCK&#xa;• IDF-TB-1: Terminates OM4 Riser from MDF-101&#xa;• Computer Lab C (Baseline VLAN 20 Student PCs)&#xa;• Computer Lab D [Part D CHG-2026-002]: SW-LABD-50 + 20 Student PCs (VLAN 50: 10.10.50.0/27)&#xa;• Ceiling APs (AP-05, AP-06): -65 dBm Dual-Band 2.4/5 GHz Coverage" vertex="1">
          <mxGeometry height="220" width="690" x="880" y="140" as="geometry" />
        </mxCell>
        <mxCell id="tb_flrg" parent="1" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#dae8fc;strokeColor=#000000;align=left;spacingLeft=15;fontSize=11;fillOpacity=45;" value="GROUND FLOOR — TEACHING BLOCK&#xa;• IDF-TB-G (Rack IDF-G1, U12: SW-STU-20): Terminates OM4 Backbone from MDF-101&#xa;• Patch Panel PP-TBG-01 (Ports 01–24) -&gt; Cat6A Horizontal Runs (TB-G-CU001 to TB-G-CU024)&#xa;• Computer Lab A &amp; Computer Lab B: Student Workstations (VLAN 20: 10.10.20.0/23)&#xa;• Ceiling APs (AP-03, AP-04): Overlapping Wireless Coverage across Labs &amp; Corridor" vertex="1">
          <mxGeometry height="220" width="690" x="880" y="460" as="geometry" />
        </mxCell>
        <mxCell id="riser_shaft" edge="1" parent="1" source="tb_flrg" style="endArrow=classic;startArrow=classic;html=1;strokeWidth=4;strokeColor=#009999;fontSize=10;fontStyle=1;" target="tb_flr1" value="Vertical Telecom Riser Shaft&#xa;OM4 Multimode Fibre Trunk + Grounding">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="lab_floor_box" parent="1" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#f5f5f5;strokeColor=#000000;align=left;spacingLeft=15;fontSize=10;" value="COMPUTER LAB FLOOR PLAN &amp; AP HEATMAP SUMMARY (LABS A, B, C &amp; D)&#xa;• Workstation Rows: 4 rows per lab with Cat6A wall/floor perimeter trunking (LAB-A-OUT-01..24)&#xa;• AP Placement: Ceiling-mounted 802.11ax APs spaced 15–18m apart, non-overlapping channels (1, 6, 11 / UNII-1 &amp; UNII-3)&#xa;• Signal Target: &gt;= -65 dBm at lab edges; zero dead zones in adjacent corridors" vertex="1">
          <mxGeometry height="190" width="690" x="880" y="730" as="geometry" />
        </mxCell>
        <mxCell id="a3_legend" parent="1" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#ffffff;strokeColor=#000000;align=left;spacingLeft=10;fontSize=10;" value="SITE &amp; RISER LEGEND (A4 Standard)&#xa;• Orange Line: Single-Mode Fibre WAN Circuit (100 Mbps)&#xa;• Teal Line: OM4 Multimode Fibre Campus Backbone &amp; Vertical Riser&#xa;• Target Wireless RSSI: &gt;= -65 dBm across all labs, library, and admin offices" vertex="1">
          <mxGeometry height="130" width="760" x="40" y="990" as="geometry" />
        </mxCell>
        <mxCell id="a3_titleblock" parent="1" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#f5f5f5;strokeColor=#000000;align=left;spacingLeft=12;fontStyle=1;fontSize=10;" value="DRAWING TITLE: A3 — Campus Site Plan, WAN Diagram &amp; Teaching Block Riser&#xa;AUTHOR / GROUP: Mlima College Network Engineering &amp; Infrastructure Team (Part A Lead)&#xa;DOCUMENT ID: MLIMA-NET-DOC-3.3.1 | SITE: Mlima College Campus&#xa;REVISION: Rev 1.0 (Baseline) / Rev 2.0 (Post-Part D Lab D Change) | DATE: 2026-12-15" vertex="1">
          <mxGeometry height="130" width="680" x="930" y="990" as="geometry" />
        </mxCell>
      </root>
    </mxGraphModel>
  </diagram>
  <diagram name="B3 &amp; B4 - MDF Room &amp; 42U Rack" id="Rg5HJIU0-Hgh6plw7AUD">
    <mxGraphModel grid="1" page="1" gridSize="10" guides="1" tooltips="1" connect="1" arrows="1" fold="1" pageScale="1" pageWidth="1654" pageHeight="1169" math="0" shadow="0">
      <root>
        <mxCell id="0" />
        <mxCell id="1" parent="0" />
        <mxCell id="b_border" parent="1" style="rounded=0;whiteSpace=wrap;html=1;fillColor=none;strokeColor=#000000;strokeWidth=2;" value="" vertex="1">
          <mxGeometry height="1120" width="1610" x="20" y="20" as="geometry" />
        </mxCell>
        <mxCell id="b_hdr" parent="1" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#f5f5f5;strokeColor=#000000;fontStyle=1;fontSize=15;align=left;spacingLeft=15;" value="MLIMA COLLEGE CAMPUS NETWORK — B3 &amp; B4: MDF SERVER ROOM LAYOUT (4.0m x 3.5m) &amp; 42U RACK ELEVATION" vertex="1">
          <mxGeometry height="45" width="1610" x="20" y="20" as="geometry" />
        </mxCell>
        <mxCell id="b3_room" parent="1" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#ffffff;strokeColor=#000000;verticalAlign=top;fontStyle=1;fontSize=12;" value="B3: ROOM MDF-101 AS-BUILT FLOOR PLAN (4.0m Width x 3.5m Depth)" vertex="1">
          <mxGeometry height="870" width="760" x="40" y="85" as="geometry" />
        </mxCell>
        <mxCell id="ac_unit" parent="1" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#dae8fc;strokeColor=#000000;fontStyle=1;fontSize=10;" value="Wall-Mounted AC Unit (As-Built: Directed at Front Cold Aisle)" vertex="1">
          <mxGeometry height="45" width="420" x="210" y="125" as="geometry" />
        </mxCell>
        <mxCell id="cold_aisle" parent="1" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#e1f5fe;strokeColor=#6c8ebf;dashed=1;fontSize=10;fontStyle=1;" value="FRONT COLD AISLE — Minimum 1.0m (&gt;= 0.9m) Clearance" vertex="1">
          <mxGeometry height="75" width="600" x="120" y="210" as="geometry" />
        </mxCell>
        <mxCell id="rack1_plan" parent="1" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#d5e8d4;strokeColor=#000000;fontStyle=1;fontSize=11;" value="RACK 1 (42U Active)&#xa;600mm x 1000mm&#xa;Populated (U1–U42)" vertex="1">
          <mxGeometry height="170" width="220" x="160" y="310" as="geometry" />
        </mxCell>
        <mxCell id="rack2_plan" parent="1" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#f5f5f5;strokeColor=#000000;dashed=1;fontStyle=1;fontSize=11;" value="RACK 2 (42U Future)&#xa;600mm x 1000mm&#xa;Floor Tape Reserved" vertex="1">
          <mxGeometry height="170" width="220" x="460" y="310" as="geometry" />
        </mxCell>
        <mxCell id="hot_aisle" parent="1" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#f8cecc;strokeColor=#b85450;dashed=1;fontSize=10;fontStyle=1;" value="REAR HOT AISLE — Minimum 1.0m (&gt;= 0.9m) Service Clearance&#xa;Overhead Fibre (Aqua) &amp; Copper Cable Trays + TMGB Grounding Busbar" vertex="1">
          <mxGeometry height="90" width="600" x="120" y="505" as="geometry" />
        </mxCell>
        <mxCell id="mdf_notes" parent="1" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#fff2cc;strokeColor=#000000;align=left;spacingLeft=12;fontSize=10;" value="SAFETY, POWER &amp; AS-BUILT NOTES:&#xa;• Entry Door: 1.0m inward/outward swing with badge/key access &amp; CCTV coverage&#xa;• EPO Button: Mounted at 1.2m height adjacent to exit door&#xa;• Fire Suppression: Clean-agent extinguisher &amp; smoke/heat detector&#xa;• Planning vs. As-Built: AC offset to cool front aisle directly; fibre conduit enters north wall" vertex="1">
          <mxGeometry height="150" width="680" x="80" y="630" as="geometry" />
        </mxCell>
        <mxCell id="mdf_door" parent="1" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#ffe6cc;strokeColor=#000000;fontStyle=1;fontSize=11;" value="SECURE ENTRY DOOR + EPO (1.2m)" vertex="1">
          <mxGeometry height="45" width="250" x="80" y="905" as="geometry" />
        </mxCell>
        <mxCell id="b4_panel" parent="1" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#ffffff;strokeColor=#000000;verticalAlign=top;fontStyle=1;fontSize=12;" value="B4: RACK 1 — 42U ELEVATION (U1 BOTTOM TO U42 TOP)" vertex="1">
          <mxGeometry height="870" width="770" x="840" y="85" as="geometry" />
        </mxCell>
        <mxCell id="u41_42" parent="1" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#ffe6cc;strokeColor=#000000;fontStyle=1;fontSize=10;" value="U41–U42 | MLIMA-R1 Edge Router (2U) — Feed A + Feed B" vertex="1">
          <mxGeometry height="55" width="630" x="910" y="135" as="geometry" />
        </mxCell>
        <mxCell id="u39_40" parent="1" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#f8cecc;strokeColor=#000000;fontStyle=1;fontSize=10;" value="U39–U40 | MLIMA-FW1 Perimeter Firewall (2U) — Dual PSU" vertex="1">
          <mxGeometry height="55" width="630" x="910" y="195" as="geometry" />
        </mxCell>
        <mxCell id="u37_38" parent="1" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#e1d5e7;strokeColor=#000000;fontStyle=1;fontSize=10;" value="U37–U38 | PP-FIBER-01 (OM4) &amp; PP-CU-01 (Cat6A Patch Panels)" vertex="1">
          <mxGeometry height="50" width="630" x="910" y="255" as="geometry" />
        </mxCell>
        <mxCell id="u35_36" parent="1" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#d5e8d4;strokeColor=#000000;fontStyle=1;fontSize=10;" value="U35–U36 | MLIMA-CR Layer 3 Core Switch (2U) — Feed A + Feed B" vertex="1">
          <mxGeometry height="55" width="630" x="910" y="310" as="geometry" />
        </mxCell>
        <mxCell id="u31_34" parent="1" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#dae8fc;strokeColor=#000000;fontStyle=1;fontSize=10;" value="U31–U34 | Access Switches (U31: SW-ADMIN-10 | U32: SW-SRV-30 | U33: SW-WIFI-40 | U34: 1U Cable Mgr)" vertex="1">
          <mxGeometry height="90" width="630" x="910" y="370" as="geometry" />
        </mxCell>
        <mxCell id="u22_30" parent="1" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#f5f5f5;strokeColor=#666666;dashed=1;fontSize=10;" value="U22–U30 | Blanking Panels &amp; Reserved Expansion Space (Airflow Baffles Installed)" vertex="1">
          <mxGeometry height="120" width="630" x="910" y="465" as="geometry" />
        </mxCell>
        <mxCell id="u18_21" parent="1" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#e1d5e7;strokeColor=#000000;fontStyle=1;fontSize=10;" value="U20–U21 | SRV-DHCP-DNS-01 (2U) — Dual PSU (PDU-A &amp; PDU-B)&#xa;U18–U19 | SRV-FILE-02 (2U) — Dual PSU (PDU-A &amp; PDU-B)" vertex="1">
          <mxGeometry height="95" width="630" x="910" y="590" as="geometry" />
        </mxCell>
        <mxCell id="u05_17" parent="1" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#f5f5f5;strokeColor=#666666;dashed=1;fontSize=10;" value="U05–U17 | Blanking Panels &amp; Lower Reserved Space" vertex="1">
          <mxGeometry height="110" width="630" x="910" y="690" as="geometry" />
        </mxCell>
        <mxCell id="u02_04" parent="1" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#fff2cc;strokeColor=#000000;fontStyle=1;fontSize=10;" value="U02–U04 | UPS-MDF-3U (3U Rackmount Uninterruptible Power Supply)" vertex="1">
          <mxGeometry height="75" width="630" x="910" y="805" as="geometry" />
        </mxCell>
        <mxCell id="u01" parent="1" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#ffe6cc;strokeColor=#000000;fontStyle=1;fontSize=10;" value="U01 | PDU-A (Feed A) &amp; PDU-B (Feed B) — Dual Power Distribution" vertex="1">
          <mxGeometry height="45" width="630" x="910" y="885" as="geometry" />
        </mxCell>
        <mxCell id="b_legend" parent="1" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#ffffff;strokeColor=#000000;align=left;spacingLeft=10;fontSize=10;" value="RACK ZONING &amp; POWER BALANCE NOTES (B3/B4)&#xa;• Bottom-to-Top Zoning: Power/UPS at U1–U4; Servers at U18–U21; Access/Patch/Core/Edge at U31–U42&#xa;• Redundant Power: Dual-corded gear split evenly across PDU-A and PDU-B fed from UPS-MDF-3U" vertex="1">
          <mxGeometry height="130" width="760" x="40" y="990" as="geometry" />
        </mxCell>
        <mxCell id="b_titleblock" parent="1" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#f5f5f5;strokeColor=#000000;align=left;spacingLeft=12;fontStyle=1;fontSize=10;" value="DRAWING TITLE: B3 &amp; B4 — MDF Server Room Layout &amp; 42U Rack Elevation&#xa;AUTHOR / GROUP: Mlima College Network Engineering &amp; Infrastructure Team (Part B Lead)&#xa;DOCUMENT ID: MLIMA-NET-DOC-3.3.1 | SITE: Admin Block Room MDF-101, Rack 1&#xa;REVISION: Rev 1.0 (Baseline) / Rev 2.0 (Post-Part D Lab D Change) | DATE: 2026-12-15" vertex="1">
          <mxGeometry height="130" width="680" x="930" y="990" as="geometry" />
        </mxCell>
      </root>
    </mxGraphModel>
  </diagram>
</mxfile>
```