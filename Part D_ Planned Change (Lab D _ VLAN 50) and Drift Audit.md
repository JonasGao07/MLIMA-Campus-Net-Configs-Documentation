# 6. Part D: Planned Change (Lab D / VLAN 50) and Drift Audit (Competency D)

Part D tests whether the Part A–C documentation set can be maintained accurately through a real planned change (D1–D4) and an independent cross-group drift audit (D5), preparing the team for Part E presentation and defence.

## 6.1 D1 — Request for Change (RFC): Computer Lab D on VLAN 50
- **Summary:** Mlima College opens Computer Lab D on the first floor of the Teaching Block with 20 student PCs and a new 24-port access switch (`SW-LABD-50`) on a new VLAN 50 (`10.10.50.0/27`, mask `255.255.255.224`, gateway `10.10.50.1`, usable hosts `10.10.50.1–10.10.50.30`, broadcast `10.10.50.31`).
- **Classification:** Normal Change.
- **Scope & Impact:** Adds VLAN 50 on Core Switch `MLIMA-CR` (`SVI Vlan50`) and trunk links, deploys `SW-LABD-50` in `IDF-TB-1` connected to 20 Lab D PCs on `Fa0/2–Fa0/21`, updates firewall/router static routes if needed, and updates IPAM/DNS/drawings/rack/patch records. Brief trunk re-negotiation on affected uplink port is isolated to the maintenance window.
- **Method of Procedure (MOP) & Timeline:**
  - `T-00:00`: Capture pre-change baseline & configs;
  - `T-00:15`: Configure VLAN 50 and SVI on `MLIMA-CR` and update trunk allowed VLANs;
  - `T-00:30`: Configure `SW-LABD-50` and connect 20 PCs;
  - `T-00:45`: Run verification tests;
  - `T-01:00`: Complete post-check or rollback.
- **Verification Plan:** Verify `show vlan brief`, `show ip interface brief`, trunk allowed VLANs, DHCP/IP assignment across all 20 Lab D PCs, gateway ping (`10.10.50.1`), inter-VLAN/server/DNS reachability, and save `startup-configs`.
- **Rollback Plan & Time Threshold:** If routing, trunking, or lab reachability fails verification or exceeds the `60-minute` maintenance window rollback threshold, revert trunk/SVI changes on `MLIMA-CR`, isolate `SW-LABD-50` ports, restore pre-change startup configurations, and log rollback reason.
- **Approvals:** Submitted by Change Requester; reviewed by Network Lead; approved by Change Advisory Board (`CAB`) Chair.

## 6.2 D2 — Change Advisory Board (CAB) Decision Minutes
- **CAB Meeting Summary:** Chaired by the Change Manager with representation from network engineering, systems/servers, and facilities. The CAB reviewed `RFC-CHG-2026-002` (Lab D / VLAN 50), confirmed IPAM non-overlap (`10.10.50.0/27`), verified rollback steps and `60-minute` threshold, and **APPROVED** the change for execution during the scheduled maintenance window.

## 6.3 D3 — Implementation, Verification & Post-Implementation Review
- **Execution & Before/After Diffs:** Pre-change running/startup configs and show outputs were captured prior to making edits. VLAN 50 and SVI `10.10.50.1/27` were added to `MLIMA-CR`, allowed VLAN lists on trunks were updated to include VLAN 50, `SW-LABD-50` was configured with access ports `Fa0/2–Fa0/21` in VLAN 50 with `portfast`, and configurations were saved. All 20 Lab D PCs passed gateway ping, DNS resolution, and uplink checks within the scheduled window. Post-implementation review confirmed zero unplanned outages and clean closure of `CHG-2026-002`.

## 6.4 D4 — Revision History & Record Updates Across All Documents
Every affected document—drawings (`A1–A3`), equipment inventory (`B1`), patch schedule (`B2`), `IDF-TB-1` room/rack layouts (`B3–B4`), switch configuration records and baselines (`C1–C2`), IPAM/DNS table (`C4`), and Git repository (`C3`)—is incremented to **Revision 2.0** referencing Change ID `CHG-2026-002` with before-and-after records preserved.

## 6.5 D5 — Drift Audit Report
- **Audit Method:** Following the peer-group swap and undocumented drift injection (such as an unauthorized port VLAN reassignment or unrecorded static route), live device configurations and neighbour tables were compared against golden baselines, drawings, and IPAM tables.
- **Findings & Remediation:** Each detected drift item is logged with device hostname, interface/route affected, expected baseline value vs. observed live value, root cause, and corrective change record (remediating the unauthorized drift on the device or formalizing a valid change through a change record and baseline update so documentation and live state match 100%).