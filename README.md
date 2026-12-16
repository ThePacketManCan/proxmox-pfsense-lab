# Proxmox VE & pfSense Multi-VLAN Home Lab

![Proxmox VE](https://img.shields.io/badge/Proxmox_VE-9.2.2-E57000?style=flat-square&logo=proxmox&logoColor=white)
![pfSense CE](https://img.shields.io/badge/pfSense_CE-2.9.0-212121?style=flat-square&logo=pfsense&logoColor=white)
![Networking](https://img.shields.io/badge/Networking-802.1Q_VLANs-0078D4?style=flat-square)

## Overview

This repository documents the architecture, deployment, and configuration of an isolated, multi-VLAN virtualization lab running on **Proxmox VE** behind a virtualized **pfSense Community Edition (CE)** firewall/router. 

Designed in a **two-tier (double-NAT) topology** behind a primary household router, this environment allows full experimentation with 802.1Q VLAN segmentation, inter-VLAN firewall policies, DHCP services, and server deployments without disrupting household Wi-Fi, gaming traffic, or remote work VPN connections.

---

## Network Topology

<img width="1213" height="1370" alt="Network lab typology" src="https://github.com/user-attachments/assets/d6e7816a-9d4f-43e5-8d12-c22e011c056d" />



## IP Addressing & Subnet Allocation

| Device / Interface | Attachment / VLAN Tag | Subnet (CIDR) | Static IP / Gateway | DHCP Pool Range | Purpose & Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Asus Router** | Primary Home LAN | `192.168.50.0/24` | `192.168.50.1` | Active (Home) | Front-door ISP gateway; handles Wi-Fi & remote work VPN |
| **Proxmox VE Host** | `vmbr0` (`nic0`) | `192.168.50.0/24` | `192.168.50.250` *(GW: `.1`)* | N/A | Hypervisor management interface (`:8006`) |
| **pfSense WAN** | `net0` → `vmbr0` | `192.168.50.0/24` | `192.168.50.251` *(GW: `.1`)* | N/A | Upstream firewall interface; private RFC 1918 networks unblocked |
| **pfSense LAN** | `net1` → `vmbr1` (Untagged) | `10.10.10.0/24` | `10.10.10.1` | `10.10.10.20 – .200` | Default lab management subnet behind pfSense |
| **VLAN 20 (`VLAN20`)** | `vtnet1.20` → `vmbr1` (Tag 20) | `10.10.20.0/24` | `10.10.20.1` | `10.10.20.20 – .200` | Dedicated subnet for Linux and Windows server VMs |
| **VLAN 30 (`VLAN30`)** | `vtnet1.30` → `vmbr1` (Tag 30) | `10.10.30.0/24` | `10.10.30.1` | `10.10.30.20 – .200` | Isolated subnet for security & packet analysis testing |

---

## Hardware & Software Stack

* **Hypervisor Host:** Lenovo ThinkCentre Neo 5 (12th Gen Intel Core i5-12400)
* **Hypervisor OS:** Proxmox Virtual Environment `9.2.2`
* **Virtual Router / Firewall:** pfSense Community Edition `2.9.0-RELEASE` (amd64)
* **Virtual Switching:** Linux Bridge (`vmbr0` for WAN/Management, VLAN-aware `vmbr1` for internal lab segmentation)

---

## Implementation Walkthrough

### 1. Proxmox VE Base & Repository Configuration
1. Installed **Proxmox VE 9.2.2** on the ThinkCentre Neo 5 with static management IP `192.168.50.250/24` and upstream gateway `192.168.50.1`.
2. Navigated to **Node (`pve`) -> Updates -> Repositories**, disabled the enterprise subscription repositories (`pve-enterprise`), and added the free **`pve-no-subscription`** repository.
3. Verified package repository health via **Updates -> Refresh** (`TASK OK`).

### 2. Virtual Network Bridging (`vmbr0` & `vmbr1`)
1. Preserved **`vmbr0`** bound to physical NIC `nic0` to carry Proxmox management traffic and upstream WAN traffic from the Asus router.
2. Created **`vmbr1`** (**System -> Network -> Create -> Linux Bridge**) with the following parameters:
   * **IPv4/CIDR & Gateway:** Left blank (only one default gateway permitted per Proxmox host).
   * **Bridge Ports:** Left blank (creates an internal-only virtual switch isolated from the physical LAN).
   * **VLAN Aware:** **Enabled** (allows 802.1Q VLAN tagging directly between pfSense and guest VMs).

<img width="960" height="540" alt="network" src="https://github.com/user-attachments/assets/e1c20b0f-dd8e-4021-9552-4d1d239e6785" />


### 3. pfSense CE Virtual Machine Provisioning (VM 100)
1. Downloaded, extracted, and uploaded `pfSense-CE-2.9.0-RELEASE-amd64.iso` to `local (pve)` ISO storage.
2. Provisioned **VM 100 (`pfSense`)**:
   * **CPU:** 2 Cores, Type set to `host` (exposes hardware AES-NI instructions to the guest).
   * **Memory:** `2048 MiB` static RAM (Ballooning disabled for FreeBSD stability).
   * **Storage:** `20 GiB` virtual disk formatted with ZFS (Stripe).
   * **Network Interfaces:** `net0` (`VirtIO`) attached to **`vmbr0`** (WAN); `net1` (`VirtIO`) attached to **`vmbr1`** (LAN).
3. Assigned interfaces via the pfSense console (`vtnet0` = WAN at `192.168.50.251/24`, `vtnet1` = LAN at `10.10.10.1/24` with DHCP enabled).

<img width="960" height="540" alt="Screenshot 2026-11-13 192937" src="https://github.com/user-attachments/assets/729bea81-208c-4e30-8df3-a7b3e646090c" />
<img width="960" height="540" alt="Screenshot 2026-11-13 192952" src="https://github.com/user-attachments/assets/6792e21c-0347-4d80-908d-6f7d7d2183d9" />
<img width="960" height="540" alt="Screenshot 2026-11-13 193024" src="https://github.com/user-attachments/assets/e5732aac-c6de-4678-a73b-8ce069ea5328" />
<img width="960" height="540" alt="Screenshot 2026-11-13 194641" src="https://github.com/user-attachments/assets/1bf86eb5-4c9d-4eaf-844f-b7dec4b06b63" />

### 4. WAN Web Configurator Access & Troubleshooting
* **Issue:** By default, pfSense blocks RFC 1918 private networks and incoming management connections on the WAN interface (`192.168.50.251`), blocking browser access from the desktop (`192.168.50.174`). Temporarily disabling packet filtering (`pfctl -d`) allowed initial login, but reloading firewall rules immediately terminated the session.
* **Resolution:** Opened the pfSense shell via the Proxmox console (`Option 8`) and added a permanent WAN allow rule using `easyrule`:
  ```sh
  easyrule pass wan tcp 192.168.50.0/24 192.168.50.251 443
  ```
* Disabled **Block private networks and loopback addresses** under **Interfaces -> WAN** so upstream traffic from `192.168.50.0/24` passes cleanly.

<img width="960" height="540" alt="Screenshot 2026-11-13 200334" src="https://github.com/user-attachments/assets/48dee1f9-a094-4bbe-b5cd-4bd5d098e138" />

### 5. 802.1Q VLAN Configuration (`VLAN 20` & `VLAN 30`)
1. **Define VLAN Tags:** Under **Interfaces -> Assignments -> VLANs**, created two 802.1Q VLAN tags on parent interface **`vtnet1`**:
   * `vtnet1.20` — Tag `20` (`Servers_Lab`)
   * `vtnet1.30` — Tag `30` (`Security_Testing`)
2. **Assign & Enable Interfaces:** Assigned `OPT1` (`VLAN20` → `10.10.20.1/24`) and `OPT2` (`VLAN30` → `10.10.30.1/24`), enabled both interfaces, and applied changes.
3. **Configure DHCP & Firewall Rules:**
   * Enabled DHCP servers under **Services -> DHCP Server** for `VLAN20` (`10.10.20.20 – .200`) and `VLAN30` (`10.10.30.20 – .200`).
   * Configured outbound internet access rules under **Firewall -> Rules** allowing each VLAN subnet to reach external destinations (`*`).

---

## Roadmap & Next Steps
- [ ] **Inter-VLAN Isolation Rules:** Add explicit `Block` rules on `VLAN20` and `VLAN30` targeting `RFC1918` private IP space (above the outbound internet `Pass` rule) so lab VLANs cannot reach each other or the `192.168.50.0/24` home network.
- [ ] **Guest VM Deployment:** Deploy Ubuntu Server 24.04 LTS on `vmbr1` with **VLAN Tag `20`** and verify DHCP lease assignment (`10.10.20.x`) and DNS resolution.
- [ ] **Hardware Crypto Acceleration:** Enable AES-NI cryptographic hardware acceleration under **System -> Advanced -> Miscellaneous** in pfSense.
