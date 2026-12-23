# Network Security & Infrastructure Homelab

A compact, 10-inch rack-mounted homelab engineered to practice enterprise network segmentation, perimeter defense, virtualization, and self-hosted infrastructure. This repository tracks the hardware architecture, network design, configuration runbooks, and security lab exercises from initial build to production-style operation.

## Objectives

- **Network Segmentation & Firewalling:** Deploy OPNsense on dedicated dual-port Intel NIC interfaces with 802.1Q VLAN isolation across management, server, and security-testing subnets.
- **Hands-On Security Operations:** Run controlled offensive/defensive exercises from an isolated Kali Linux node while monitoring traffic, firewall rules, and alerts.
- **Private Cloud & Backup Discipline:** Host internal storage and core services with documented backup and recovery procedures.
- **Reproducible Documentation:** Maintain clean topology diagrams, build logs, and step-by-step runbooks suitable for technical review.

## Planned Network Topology

```mermaid
flowchart TB
    ISP["ISP / Home Router"] -->|WAN Uplink| NIC1["Intel I350-T2 Port 1 (WAN)"]

    subgraph RACK["10-inch 8U Mini Rack (DeskPi RackMate T1)"]
        subgraph M920Q["Lenovo ThinkCentre M920q (Proxmox VE)"]
            NIC1 --> OPN["OPNsense Firewall VM"]
            OPN --> NIC2["Intel I350-T2 Port 2 (LAN Trunk)"]
            OPN -.->|Internal Bridge| VMS["Lab VMs & Private Cloud"]
        end

        NIC2 -->|802.1Q VLAN Trunk| PP["0.5U 12-Port Cat6 Patch Panel"]
        PP --> SW["TP-Link TL-SG1210MPE (Managed PoE+ Switch)"]
    end

    SW -->|VLAN 10: Management| MAC["Mac (Admin Workstation via UGREEN GbE)"]
    SW -->|VLAN 20: Lab / Services| SERV["Future Nodes & Lab Devices"]
    SW -->|VLAN 30: Isolated SecLab| KALI["ASUS Laptop (Kali Linux)"]
```

## Hardware Architecture

### Core Infrastructure

| Category | Component | Specifications | Role |
|----------|-----------|----------------|------|
| Compute | Lenovo ThinkCentre M920q Tiny | Intel Core i5-8400T, 16 GB RAM, 512 GB SSD, HDMI | Primary Proxmox VE hypervisor, OPNsense firewall, and private cloud host |
| Networking | Intel I350-T2 NIC | Dual-port Gigabit RJ45, PCIe x4, Low Profile | Dedicated hardware WAN and LAN trunk interfaces for OPNsense |
| Expansion | Lenovo PCIe x16 Riser Card | Model 01AJ902 (M920q/M720q) | Mounts the Intel I350-T2 NIC inside the M920q chassis |
| Switching | TP-Link TL-SG1210MPE | 10-port Easy Smart Managed Switch (8× PoE+ 123W, 2× Uplink) | 802.1Q VLAN segmentation, traffic isolation, and PoE+ distribution |
| Rack | DeskPi RackMate T1 | 10-inch, 8U, 20 cm depth | Compact rack enclosure for compute, switching, and cabling |
| Cabling | DeskPi RackMate Patch Panel | 10-inch, 0.5U, 12-port Cat6 | Structured front-panel terminations |
| Cabling | Slim Cat6A Patch Cables + Uplink | 1FT (10-pack, 28AWG) + existing uplink cable | Rack patching and router-to-firewall uplink |
| Power | Belkin Surge Protector | 4-outlet UK, 2× USB, 2m cord | Surge-protected rack power distribution |
| Organization | OneLeaf Velcro Cable Ties | 80 pcs, 15.2 cm | Reusable cable routing and airflow management |

### Administration, Console & Existing Endpoints

| Category | Component | Role |
|----------|-----------|------|
| Upstream | Home Router | ISP gateway and upstream WAN connection |
| Admin | Mac + UGREEN USB-C to Gigabit Ethernet Adapter | Wired management access for Proxmox, OPNsense, and switch configuration |
| Security Node | ASUS Laptop (Kali Linux) | Dedicated endpoint for isolated security testing and lab validation |
| Local Console | GeeekPi 10.1-inch IPS HDMI Monitor (1024×600) | Rack-side display for BIOS, Proxmox install, and console troubleshooting |
| Local Console | Keyboard *(local purchase)* | Direct BIOS and local terminal input |
| Backup | External Backup Drive *(local purchase)* | Offline/secondary backup target for VM snapshots and personal data |

### Planned Expansion

| Component | Target Phase | Purpose |
|-----------|--------------|---------|
| Uninterruptible Power Supply (UPS) | Phase 4 | Graceful shutdown protection against power outages |
| Secondary Mini PC Node | Phase 4 | Multi-node clustering and Kubernetes workloads |

## Implementation Roadmap

- [x] **Phase 0 — Architecture & BOM:** Define lab scope, verify 10-inch rack physical clearance, and finalize hardware list.
- [ ] **Phase 1 — Physical Assembly:** Install PCIe riser and Intel I350-T2 in the M920q, mount hardware in the DeskPi T1 rack, and wire patch panel.
- [ ] **Phase 2 — Core Networking & Virtualization:** Install Proxmox VE, deploy OPNsense VM, and configure 802.1Q VLANs on the TL-SG1210MPE switch.
- [ ] **Phase 3 — Security & Storage Labs:** Segment Kali Linux into an isolated testing VLAN, configure firewall rules/logging, and deploy private cloud storage with backups.
- [ ] **Phase 4 — Resilience & Scaling:** Add UPS power protection and expand with a second compute node.

## Planned Repository Structure

```text
.
├── README.md                  # Architecture overview, BOM, and roadmap
├── docs/
│   ├── architecture/          # VLAN plan, IP addressing, and physical diagrams
│   ├── runbooks/              # Step-by-step Proxmox, OPNsense, and switch setup
│   └── security-labs/         # Documented firewall, IDS, and testing exercises
└── assets/
    └── photos/                # Rack assembly and cable management photos
```

## Procurement Log (Amazon.sa)

*Local purchases (external backup drive, keyboard) and already-owned equipment (home router, Mac, ASUS laptop, uplink cable) are excluded from the online order total below.*

| Date | Item | Cost (SAR) |
|------|------|------------|
| 2026-12-23 | Lenovo ThinkCentre M920q Tiny (i5-8400T, 16 GB RAM, 512 GB SSD, HDMI) | 1,229.43 |
| 2026-12-23 | DeskPi RackMate T1 10-inch 8U mini rack | 485.42 |
| 2026-12-23 | TP-Link TL-SG1210MPE 10-port Easy Smart PoE+ switch | 379.00 |
| 2026-12-23 | GeeekPi 10.1-inch IPS HDMI LCD portable monitor (1024×600) | 259.99 |
| 2026-12-23 | Intel I350-T2 dual-port Gigabit PCIe NIC (Low Profile) | 214.11 |
| 2026-12-23 | DeskPi RackMate 10-inch 0.5U 12-port Cat6 patch panel | 112.53 |
| 2026-12-23 | Belkin 4-outlet UK surge protector (2m, 2× USB) | 89.00 |
| 2026-12-23 | UGREEN USB-C to Gigabit Ethernet adapter | 83.00 |
| 2026-12-23 | Slim Cat6A Ethernet patch cables, 1FT (10-pack, blue, 28AWG) | 68.30 |
| 2026-12-23 | Lenovo M920q/M720q PCIe x16 riser card (01AJ902) | 63.80 |
| 2026-12-23 | OneLeaf Velcro cable ties (80 pcs, 15.2 cm) | 10.07 |
| **Total** | **11 items (Amazon.sa)** | **2,994.65** |
