# 5. Part C: Configuration, IPAM, Baselines, Secrets, and Change Records (Competency C)

Part C consolidates all provided Mlima device configurations, explains `running-config` vs. `startup-config` persistence, defines access switch role baselines, establishes Git versioning and IPAM/DNS records, records performance baselines and secret-handling rules, classifies three changes, and compares configuration management with change management.

## 5.1 C1 — Provided Device Configurations & Running vs. Startup Config
Below are the exact configurations provided for Mlima College's core switch, VLAN access switches, firewall, and edge router:

### 1. Core Switch Configuration (Layer 3 Inter-VLAN Routing & Trunks)
```ios
enable
configure terminal
vlan 10
 name Admin
vlan 20
 name Students
vlan 30
 name Servers
vlan 40
 name WiFi
vlan 99
 name Management
exit
interface Vlan10
 ip address 10.10.10.1 255.255.255.192
 no shutdown
exit
interface Vlan20
 ip address 10.10.20.1 255.255.254.0
 no shutdown
exit
interface Vlan30
 ip address 10.10.30.1 255.255.255.240
 no shutdown
exit
interface Vlan40
 ip address 10.10.40.1 255.255.254.0
 no shutdown
exit
interface Vlan99
 ip address 10.10.99.1 255.255.255.224
 no shutdown
exit
interface FastEthernet0/1
 no switchport
 ip address 172.16.0.1 255.255.255.252
 no shutdown
exit
interface range FastEthernet0/4 - 7
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30,40,99
 no shutdown
exit
ip routing
ip route 0.0.0.0 0.0.0.0 172.16.0.2
end
copy running-config startup-config
```

### 2. VLAN 40 (Wi-Fi) Access Switch Configuration (8 Access Points on `Fa0/2 - Fa0/9`)
```ios
enable
configure terminal
vlan 10
 name Admin
vlan 20
 name Students
vlan 30
 name Servers
vlan 40
 name WiFi
vlan 99
 name Management
exit
interface FastEthernet0/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30,40,99
exit
interface range FastEthernet0/2 - 9
 switchport mode access
 switchport access vlan 40
exit
end
copy running-config startup-config
```

### 3. VLAN 20 (Students) Access Switch Configuration (4 PCs on `Fa0/2 - Fa0/5`)
```ios
enable
configure terminal
vlan 10
 name Admin
vlan 20
 name Students
vlan 30
 name Servers
vlan 40
 name WiFi
vlan 99
 name Management
exit
interface FastEthernet0/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30,40,99
 no shutdown
exit
interface range FastEthernet0/2 - 5
 switchport mode access
 switchport access vlan 20
 spanning-tree portfast
 no shutdown
exit
end
copy running-config startup-config
```

### 4. VLAN 10 (Admin) Access Switch Configuration (2 PCs, Printer, IP Phone on `Fa0/2 - Fa0/5`)
```ios
enable
configure terminal
vlan 10
 name Admin
vlan 20
 name Students
vlan 30
 name Servers
vlan 40
 name WiFi
vlan 99
 name Management
exit
interface FastEthernet0/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30,40,99
 no shutdown
exit
interface range FastEthernet0/2 - 5
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
 no shutdown
exit
end
copy running-config startup-config
```

### 5. VLAN 30 (Servers) Access Switch Configuration (2 Servers on `Fa0/2 - Fa0/3`)
```ios
enable
configure terminal
vlan 10
 name Admin
vlan 20
 name Students
vlan 30
 name Servers
vlan 40
 name WiFi
vlan 99
 name Management
exit
interface FastEthernet0/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30,40,99
 no shutdown
exit
interface range FastEthernet0/2 - 3
 switchport mode access
 switchport access vlan 30
 spanning-tree portfast
 no shutdown
exit
end
copy running-config startup-config
```

### 6. Firewall Configuration (Outside `Gi1/1`, Inside `Gi1/2` & Static Routes)
```ios
configure terminal
interface GigabitEthernet1/1
 no nameif
 no ip address
 shutdown
exit
interface GigabitEthernet1/2
 no nameif
 no ip address
 shutdown
exit
interface GigabitEthernet1/1
 nameif outside
 security-level 0
 ip address 172.16.0.6 255.255.255.252
 no shutdown
exit
interface GigabitEthernet1/2
 nameif inside
 security-level 100
 ip address 192.168.1.1 255.255.255.0
 no shutdown
exit
route inside 10.10.10.0 255.255.255.192 192.168.1.2 1
route inside 10.10.20.0 255.255.254.0 192.168.1.2 1
route inside 10.10.30.0 255.255.255.240 192.168.1.2 1
route inside 10.10.40.0 255.255.254.0 192.168.1.2 1
route inside 10.10.99.0 255.255.255.224 192.168.1.2 1
end
write memory
```

### 7. Edge Router (`MLIMA-R1`) Configuration
```ios
enable
configure terminal
hostname MLIMA-R1
interface GigabitEthernet0/0
 description Link to Firewall outside Gi1/1
 ip address 172.16.0.5 255.255.255.252
 no shutdown
exit
ip route 192.168.1.0 255.255.255.0 172.16.0.6
ip route 10.10.10.0 255.255.255.192 172.16.0.6
ip route 10.10.20.0 255.255.254.0 172.16.0.6
ip route 10.10.30.0 255.255.255.240 172.16.0.6
ip route 10.10.40.0 255.255.254.0 172.16.0.6
ip route 10.10.99.0 255.255.255.224 172.16.0.6
end
copy running-config startup-config
```

- **Running-Config vs. Startup-Config & Difference Explanation:** Before `copy running-config startup-config` (or `write memory` on the firewall) is executed, active changes reside solely in volatile RAM (`running-config`) and will be lost upon reload or power loss. After saving to `startup-config` (NVRAM/flash), the saved configuration persists across reboots. Comparing `running-config` and `startup-config` before saving reveals unsaved edits; after saving, `running-config` and `startup-config` match.

## 5.2 C2 — Access-Switch Role Golden Baseline & Human-Readable Records
- **Golden Baseline for Access-Switch Role:** Every campus access switch defines VLANs `10, 20, 30, 40, and 99` (plus VLAN `50` post-change), configures its uplink port as a `dot1q` trunk allowing required VLANs, assigns unused ports to a blackhole/parking VLAN or shutdown state, applies `switchport mode access` and `spanning-tree portfast` on end-user access ports, enforces management security (`SSH`, management VLAN 99 SVI, `NTP`, `syslog`, placeholder secrets), and saves to `startup-config`.
- **Human-Readable Switch Configuration Records:** Each switch has an annotated human-readable record documenting its hostname, management IP/SVI, trunk port(s), access port ranges and assigned VLANs (Admin VLAN 10: 2 PCs, printer, IP phone; Students VLAN 20: 4 PCs; Servers VLAN 30: 2 servers; Wi-Fi VLAN 40: 8 APs), and operational notes.

## 5.3 C3 — Git Repository & Configuration Diffs
All device configurations and documentation artifacts are stored in a structured Git repository (`mlima-campus-netops`). Golden baselines and initial device configurations are committed first (commit tag `v1.0-baseline`), and every subsequent change (including Part D Lab D / VLAN 50 updates) is committed with a clear message and diff record showing exact line additions and modifications.

## 5.4 C4 — IPAM & DNS Records Table

| Subnet / VLAN | Gateway IP | DHCP Scope | Static Reservations | DNS Records (`A`, `PTR`, `CNAME`) |
| :--- | :--- | :--- | :--- | :--- |
| **VLAN 10 Admin (`10.10.10.0/26`)** | `10.10.10.1` | `10.10.10.20 – 10.10.10.50` (`/26`) | `.10.10.2–.3` Admin PCs; `.10.10` Printer; `.10.11` IP Phone | `A: admin-pc1.mlima.ac.tz -> 10.10.10.2`; `PTR: 2.10.10.10.in-addr.arpa`; `CNAME: print.mlima.ac.tz` |
| **VLAN 20 Students (`10.10.20.0/23`)** | `10.10.20.1` | `10.10.20.10 – 10.10.21.200` (`/23`) | `.10.20.2–.5` Lab PCs | `A: lab-a-pc1.mlima.ac.tz -> 10.10.20.2`; `PTR: 2.20.10.10.in-addr.arpa`; `CNAME: labs.mlima.ac.tz` |
| **VLAN 30 Servers (`10.10.30.0/28`)** | `10.10.30.1` | None (Static Only) | `.10.30.2` `SRV-DHCP-DNS-01`; `.10.30.3` `SRV-FILE-02` | `A: ns1.mlima.ac.tz -> 10.10.30.2`, `files.mlima.ac.tz -> 10.10.30.3`; `PTR` records; `CNAME: portal.mlima.ac.tz` |
| **VLAN 40 Wi-Fi (`10.10.40.0/23`)** | `10.10.40.1` | `10.10.40.20 – 10.10.41.240` (`/23`) | `.10.40.2–.9` `AP-01` through `AP-08` | `A: ap01.mlima.ac.tz -> 10.10.40.2`; `PTR: 2.40.10.10.in-addr.arpa`; `CNAME: wifi.mlima.ac.tz` |
| **VLAN 99 Mgmt (`10.10.99.0/27`)** | `10.10.99.1` | None (Static Only) | `.10.99.2` Core; `.10.99.3–.6` Access SW; `.10.99.7` FW; `.10.99.8` R1 | `A: core.mlima.ac.tz -> 10.10.99.2`; `PTR: 2.99.10.10.in-addr.arpa`; `CNAME: gw.mlima.ac.tz` |
| **VLAN 50 Lab D [Part D] (`10.10.50.0/27`)** | `10.10.50.1` | `10.10.50.10 – 10.10.50.28` (`/27`) | `.10.50.2–.21` Lab D 20 PCs | `A: lab-d-pc1.mlima.ac.tz -> 10.10.50.2`; `PTR: 2.50.10.10.in-addr.arpa`; `CNAME: labd.mlima.ac.tz` |

## 5.5 C5 — Performance Baseline & Telemetry Notes
Normal operating baselines for Mlima College include Core Switch CPU utilization typically below `15–25%` during routine traffic and under `45%` during peak class transitions, trunk interface utilization below `30–40%` of link capacity under normal load (with burst headroom toward the `100 Mbps` ISP circuit limit), and low interface error/CRC counters. Where Packet Tracer does not simulate granular hardware CPU/SNMP telemetry, values are recorded as baseline lab/production reference benchmarks to be verified via SNMP/CLI on physical hardware.

## 5.6 C6 — Secrets Management Policy
All enable secrets, local/RADIUS credentials, SSH keys, and SNMPv3 authentication/privacy keys or community strings are stored in a restricted, access-controlled secrets vault/key store—never in plain text inside documentation or Git repositories. Only sanitized placeholders (such as `<SECRET_PLACEHOLDER>`) appear in this submission.

## 5.7 C7 — Classification & Change Records for Three Changes
- **(i) Moving One Staff PC Port into VLAN 10 — Standard Change:** Pre-approved, low-risk routine move following a standard template. Change record documents port move to `switchport access vlan 10`, `spanning-tree portfast`, and IP/DHCP verification.
- **(ii) Computer Lab D Change in Part D (New VLAN 50 + 20 PCs + New 24-Port Switch) — Normal Change:** Introduces new VLAN 50, SVI/subnet, trunk updates, and a new access switch; requires formal RFC, CAB approval, MOP, rollback plan, and post-implementation review.
- **(iii) Restoring Service After Firewall Loses Configuration on Monday Morning — Emergency Change:** Unplanned service outage affecting campus perimeter/routing; requires rapid restoration from last known-good backup/startup baseline followed by formal post-incident emergency review and root-cause documentation.

## 5.8 C8 — Master Change Log & Configuration Management vs. Change Management

| Change ID | Date | Type | Summary & Affected Scope | Status / Outcome |
| :--- | :--- | :--- | :--- | :--- |
| `CHG-2026-001` | `2026-12-10` | **Standard** | Moved staff workstation port to VLAN 10 (`10.10.10.0/26`) and verified connectivity. | Completed & Verified |
| `CHG-2026-002` | `2026-12-13` | **Normal (Part D)** | Provisioned VLAN 50 (`10.10.50.0/27`), new 24-port Lab D access switch, and 20 PCs. | Planned / Executed in Part D |
| `CHG-2026-003` | `2026-12-14` | **Emergency** | Restored firewall configuration after Monday morning configuration loss. | Documented for Emergency Review |

- **Configuration Management vs. Change Management (Part D Example):** Configuration management focuses on identifying, baselining, version-controlling, and auditing exact device states and configuration items (such as the exact CLI commands for VLAN 50, trunk allowed VLAN lists, SVI `10.10.50.1 255.255.255.224`, and IPAM/Git diffs for Computer Lab D). Change management governs the lifecycle process around introducing that change—raising the RFC, evaluating scope/impact, securing CAB approval, executing the MOP within a maintenance window, validating rollback thresholds, and conducting post-implementation review. Together in Part D, change management ensures Lab D is authorized and safely deployed while configuration management guarantees every device config, baseline, and record remains accurate and auditable.