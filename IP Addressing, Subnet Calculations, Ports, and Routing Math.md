# 2. IP Addressing, Subnet Calculations, Ports, and Routing Math

A rigorous subnetting and routing design prevents IP overlap, minimizes broadcast domain overhead, and aligns Layer 2 VLAN segmentation with Layer 3 inter-VLAN and perimeter routing. Below are the exact mathematical derivations for every point-to-point transit subnet, VLAN subnet, host bit calculation, octet rollover, and static route across Mlima College.

## 2.1 Subnetting Formulas & Bitwise Rules
- **Prefix Length to Host Bits:** For an IPv4 CIDR prefix `/n` (where $n$ is from $0$ to $32$), host bits are calculated as $h = 32 - n$.
- **Total IP Addresses per Subnet:** Total addresses equal $2^{(32 - n)}$. This includes one Network ID (lowest address) and one Broadcast Address (highest address).
- **Usable Host IP Addresses:** Usable hosts equal $2^{(32 - n)} - 2$ for standard subnets (when $h \ge 2$).
- **Subnet Mask & Block Step Calculation:** In the boundary octet where subnetting occurs, the decimal mask value is $256 - \text{block\_size}$, and conversely the block size (step increment) is $256 - \text{mask\_octet}$.
- **Octet Rollover Rule (`/23` Blocks):** When prefix length is `/23` (mask `255.255.254.0`), $h = 32 - 23 = 9$ host bits, yielding $2^9 = 512$ total addresses ($510$ usable hosts). Because the third octet mask byte is $254$, the block step in the third octet is $256 - 254 = 2$. Each `/23` spans two consecutive third-octet values (e.g., `.20` and `.21`, or `.40` and `.41`), running from `.X.0` through `.(X+1).255`, with last usable host `.(X+1).254`.

## 2.2 Point-to-Point (`/30`) and Perimeter Link Calculations
Point-to-point links between routing/security devices use `/30` prefixes (`255.255.255.252`) because a link between two interfaces requires only two usable host IP addresses.

- **Prefix `/30` Host Bits & Address Count:** Host bits equal $32 - 30 = 2$. Total addresses equal $2^2 = 4$. Usable host addresses equal $4 - 2 = 2$. Mask is `255.255.255.252` (since $256 - 4 = 252$).
- **Link A — Router `MLIMA-R1` (`Gi0/0`) to Firewall (`Gi1/1` outside):** Assigned block `172.16.0.4/30`. Block step is $4$ in the fourth octet ($4$ is a multiple of $4$). Network ID is `172.16.0.4`; First usable (`.5`) is `172.16.0.5` on Router `MLIMA-R1` `Gi0/0`; Second usable (`.6`) is `172.16.0.6` on Firewall `Gi1/1` (outside); Broadcast is `172.16.0.7`. Next `/30` block starts at `172.16.0.8`.
- **Link B — Firewall (`Gi1/2` inside) to Core Switch (`Fa0/1`):** Two addressing modes appear across the provided device configurations and subnet notes:
  - **Option B1 (`/30` Transit Block `172.16.0.0/30`):** Network ID is `172.16.0.0`; First usable (`.1`) is `172.16.0.1` (shown on Core Switch `Fa0/1`); Second usable (`.2`) is `172.16.0.2` (referenced in Core Switch default route `0.0.0.0 0.0.0.0 172.16.0.2`); Broadcast is `172.16.0.3`.
  - **Option B2 (`192.168.1.0/24` Inside Segment):** Host bits equal $32 - 24 = 8$; Total IPs equal $2^8 = 256$; Usable hosts equal $254$ (`.1` to `.254`); Network ID is `192.168.1.0`; Broadcast is `192.168.1.255`. Firewall `Gi1/2` (inside) uses `192.168.1.1/24` and inside routes point to `192.168.1.2` (Core Switch inside interface). Keeping Firewall inside at `192.168.1.1/24` avoids altering a default `192.168.1.0/24` management/DHCP pool while requiring aligned next-hop IPs between Core `Fa0/1` and Firewall inside.

## 2.3 Master VLAN Subnet Calculation Table

| VLAN & Name | CIDR & Subnet Mask | Host Bits (`32-n`) | Total IPs (`2^h`) | Usable Hosts | Network ID | Gateway / SVI | Usable Host Range | Broadcast IP |
| :--- | :--- | :---: | :---: | :---: | :--- | :--- | :--- | :--- |
| **VLAN 10 (Admin)** | `10.10.10.0/26` (`255.255.255.192`) | 6 | 64 | 62 | `10.10.10.0` | `10.10.10.1` | `10.10.10.1 – 10.10.10.62` | `10.10.10.63` |
| **VLAN 20 (Students)** | `10.10.20.0/23` (`255.255.254.0`) | 9 | 512 | 510 | `10.10.20.0` | `10.10.20.1` | `10.10.20.1 – 10.10.21.254` | `10.10.21.255` |
| **VLAN 30 (Servers)** | `10.10.30.0/28` (`255.255.255.240`) | 4 | 16 | 14 | `10.10.30.0` | `10.10.30.1` | `10.10.30.1 – 10.10.30.14` | `10.10.30.15` |
| **VLAN 40 (WiFi)** | `10.10.40.0/23` (`255.255.254.0`) | 9 | 512 | 510 | `10.10.40.0` | `10.10.40.1` | `10.10.40.1 – 10.10.41.254` | `10.10.41.255` |
| **VLAN 99 (Management)** | `10.10.99.0/27` (`255.255.255.224`) | 5 | 32 | 30 | `10.10.99.0` | `10.10.99.1` | `10.10.99.1 – 10.10.99.30` | `10.10.99.31` |
| **Link A (`R1 <-> FW`)** | `172.16.0.4/30` (`255.255.255.252`) | 2 | 4 | 2 | `172.16.0.4` | N/A (P2P) | `172.16.0.5 – 172.16.0.6` | `172.16.0.7` |
| **Link B Ref (`Core <-> FW`)** | `172.16.0.0/30` (`255.255.255.252`) | 2 | 4 | 2 | `172.16.0.0` | N/A (P2P) | `172.16.0.1 – 172.16.0.2` | `172.16.0.3` |
| **FW Inside Segment** | `192.168.1.0/24` (`255.255.255.0`) | 8 | 256 | 254 | `192.168.1.0` | `192.168.1.1` | `192.168.1.1 – 192.168.1.254` | `192.168.1.255` |

## 2.4 Detailed Per-Subnet Capacity & Endpoint Allocation Analysis
- **VLAN 10 (Admin — `10.10.10.0/26`):** Provides $62$ usable IP addresses. Accommodates $40$ administration staff endpoints across the campus plus printers, IP phones, and future administrative expansion (configured sample topology includes 2 PCs, 1 printer, and 1 IP phone on switch ports). Gateway SVI is `10.10.10.1`; recommended DHCP pool starts at `10.10.10.20–10.10.10.50` with static reservations for printers, phones, and key workstations.
- **VLAN 20 (Students — `10.10.20.0/23`):** Provides $510$ usable IP addresses across `10.10.20.1` through `10.10.21.254`. Easily supports $250$ student PCs across Labs A, B, and C (configured sample topology includes 4 PCs) while leaving $260$ addresses for lab growth and future labs. Gateway SVI is `10.10.20.1`.
- **VLAN 30 (Servers — `10.10.30.0/28`):** Provides $14$ usable IP addresses across `10.10.30.1` through `10.10.30.14`. Sized tightly for infrastructure servers (`DHCP/DNS` server, `File` server, syslog/monitoring/management hosts; configured sample topology includes 2 servers). Gateway SVI is `10.10.30.1`; servers use static IP assignments (e.g., `10.10.30.2` and `10.10.30.3`).
- **VLAN 40 (Wi-Fi — `10.10.40.0/23`):** Provides $510$ usable IP addresses across `10.10.40.1` through `10.10.41.254`. Sized for approximately $400$ concurrent wireless users and mobile devices across the campus (configured sample topology includes 8 wireless access points). Gateway SVI is `10.10.40.1`.
- **VLAN 99 (Management — `10.10.99.0/27`):** Provides $30$ usable IP addresses across `10.10.99.1` through `10.10.99.30`. Dedicated out-of-band/in-band management plane for network switches, wireless controllers/AP management interfaces, UPS/PDU network cards, and firewall-to-router management path. Gateway SVI is `10.10.99.1`.

## 2.5 Static Route Math & Path Verification
Static routing ties the routed core switch, firewall security zones, and edge router together so packets in both directions follow deterministic paths:

- **Core Switch (`MLIMA-CR`) Routing:** With `ip routing` enabled, `MLIMA-CR` directly routes all local SVIs (`10.10.10.1`, `10.10.20.1`, `10.10.30.1`, `10.10.40.1`, `10.10.99.1`) and forwards non-local traffic via `ip route 0.0.0.0 0.0.0.0 172.16.0.2` (or `192.168.1.1` when paired with the `192.168.1.0/24` inside interface).
- **Firewall (`MLIMA-FW1`) Routing:** `GigabitEthernet1/1` is named `outside` (`security-level 0`) with IP `172.16.0.6/30`; `GigabitEthernet1/2` is named `inside` (`security-level 100`) with IP `192.168.1.1/24`. Static routes with administrative distance `1` direct all internal VLAN subnets (`10.10.10.0/26`, `10.10.20.0/23`, `10.10.30.0/28`, `10.10.40.0/23`, `10.10.99.0/27`) to the inside next-hop (`192.168.1.2` in the provided config, or `172.16.0.1` in a `/30` transit alignment).
- **Edge Router (`MLIMA-R1`) Routing:** `GigabitEthernet0/0` uses `172.16.0.5/30` facing Firewall outside (`172.16.0.6/30`). Static routes for `192.168.1.0/24` and all five internal VLAN subnets point to next-hop `172.16.0.6` so return traffic from external/WAN networks enters the firewall cleanly.

## 2.6 Port Assignments & Trunking Matrix

| Device / Switch | Port / Interface | Mode / Role | VLAN / IP Assignment | Connected Peer / Endpoint Notes |
| :--- | :--- | :--- | :--- | :--- |
| `MLIMA-R1` (Router) | `GigabitEthernet0/0` | Routed (Layer 3) | `172.16.0.5 / 255.255.255.252` | Connects to Firewall outside (`Gi1/1`: `172.16.0.6/30`). |
| `MLIMA-FW1` (Firewall) | `GigabitEthernet1/1` | Outside (`Sec-Level 0`) | `172.16.0.6 / 255.255.255.252` | Connects to Router `MLIMA-R1` (`Gi0/0`: `172.16.0.5/30`). |
| `MLIMA-FW1` (Firewall) | `GigabitEthernet1/2` | Inside (`Sec-Level 100`) | `192.168.1.1 / 255.255.255.0` | Connects to inside/core segment (next-hop `192.168.1.2` in config). |
| Core Switch | `FastEthernet0/1` | Routed (`no switchport`) | `172.16.0.1 / 255.255.255.252` | Uplink to firewall/inside link; default route -> `172.16.0.2`. |
| Core Switch | `Fa0/4 - Fa0/7` | Trunk (`dot1q`) | Allowed VLANs: `10,20,30,40,99` | Downlink trunks to access switches (`no shutdown`). |
| Core Switch | `SVI Vlan10/20/30/40/99` | Routed SVI | `.10.1, .20.1, .30.1, .40.1, .99.1` | Default gateways for Admin, Students, Servers, Wi-Fi, Management. |
| VLAN 40 Switch (WiFi) | `FastEthernet0/1` | Trunk | Allowed VLANs: `10,20,30,40,99` | Trunk uplink to Core Switch. |
| VLAN 40 Switch (WiFi) | `Fa0/2 - Fa0/9` | Access | Access VLAN 40 (Wi-Fi) | 8 Wireless Access Points (`AP-01` through `AP-08`). |
| VLAN 20 Switch (Students) | `FastEthernet0/1` | Trunk | Allowed VLANs: `10,20,30,40,99` | Trunk uplink to Core Switch (`no shutdown`). |
| VLAN 20 Switch (Students) | `Fa0/2 - Fa0/5` | Access + PortFast | Access VLAN 20 (Students) | 4 Student PCs in lab segment (`spanning-tree portfast`). |
| VLAN 10 Switch (Admin) | `FastEthernet0/1` | Trunk | Allowed VLANs: `10,20,30,40,99` | Trunk uplink to Core Switch (`no shutdown`). |
| VLAN 10 Switch (Admin) | `Fa0/2 - Fa0/5` | Access + PortFast | Access VLAN 10 (Admin) | 2 Admin PCs, 1 Network Printer, 1 IP Phone (4 active ports). |
| VLAN 30 Switch (Servers) | `FastEthernet0/1` | Trunk | Allowed VLANs: `10,20,30,40,99` | Trunk uplink to Core Switch (`no shutdown`). |
| VLAN 30 Switch (Servers) | `Fa0/2 - Fa0/3` | Access + PortFast | Access VLAN 30 (Servers) | 2 Servers (`Server-01` DHCP/DNS, `Server-02` File). |