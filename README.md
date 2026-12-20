# 🏢 Corporate Network Project (Part 2): Network Security (ACLs), Shared Server VLAN & NAT Overload

This project represents **Part 2** of a full corporate enterprise network built in **Cisco Packet Tracer**. Building upon the multi-department VLAN and DHCP foundation from Part 1, this phase transforms the infrastructure into a secure, internet-ready enterprise network by isolating shared server resources, enforcing departmental access controls, and implementing Port Address Translation (PAT).

## 🌐 Network Topology
![Network Topology](topology.png)

## 📋 Network Segmentation & IP Addressing

| Department / Segment | VLAN ID | Subnet / Network | Key Devices & IP Allocation | Default Gateway |
| :--- | :--- | :--- | :--- | :--- |
| **HR Department** | `VLAN 10` | `192.168.10.0/24` | Workstations (`PC0`, `PC1`) - DHCP | `192.168.10.1` |
| **Finance Department** | `VLAN 20` | `192.168.20.0/24` | Workstations (`PC2`, `PC3`) - DHCP | `192.168.20.1` |
| **IT Department** | `VLAN 30` | `192.168.30.0/24` | Workstations (`PC4`, `PC5`) - DHCP | `192.168.30.1` |
| **Sales Department** | `VLAN 40` | `192.168.40.0/24` | Workstations (`PC6`, `PC7`) - DHCP | `192.168.40.1` |
| **Server Room & Shared Devices** | `VLAN 50` | `192.168.50.0/24` | `Server0`: `192.168.50.10` (Static)<br>`Printer0`: `192.168.50.2` (Static) | `192.168.50.1` |
| **External WAN / ISP Link** | N/A | `200.10.10.0/30` | Edge Router Outside (`Gi0/1`): `200.10.10.1` | ISP Gateway |

## ⚙️ Key Configurations Implemented in Part 2

### 1. Server Room & Shared Resources (`VLAN 50`)
* Created and isolated `VLAN 50` on the core switching infrastructure (`Fa0/6` & `Fa0/7`) to protect shared corporate assets.
* Configured a dedicated Router-on-a-Stick sub-interface (`Gi0/0.50` - `192.168.50.1/24`) for Inter-VLAN communication.
* Assigned static IP addresses to critical shared devices (`192.168.50.10` for the central server and `192.168.50.2` for the network printer).

### 2. Departmental Security with Standard ACLs (`access-list 10`)
* Configured Standard Access Control List (`access-list 10`) on the edge router to enforce internal departmental security policies.
* Restricted the **Sales subnet (`192.168.40.0/24`)** from accessing sensitive **Finance (`192.168.20.0/24`)** resources while allowing HR, IT, and other authorized teams uninterrupted access.

### 3. Internet Access with NAT Overload (PAT)
* Defined inside (`ip nat inside`) and outside (`ip nat outside`) NAT interfaces on the Cisco 2911 edge router.
* Configured NAT Overload (`ip nat inside source list 1 interface GigabitEthernet0/1 overload`) to dynamically translate multiple internal private VLAN subnets onto a single public ISP IP address (`200.10.10.1`).

## 📂 Repository Contents
* `edge-router-config.txt` - Running configuration (`show running-config`) containing sub-interfaces, DHCP pools, ACLs, and NAT rules.
* `core-switch-config.txt` - Running configuration (`show running-config`) for the Core Switch.
* `topology.png` - Network topology diagram.

## ✅ Verification & Auditing
* **`show ip nat translations`:** Inspected live active NAT/PAT translation sessions when internal hosts accessed external networks.
* **`show access-lists`:** Verified ACL match counters confirming blocked packets from Sales (`192.168.40.0/24`) and permitted traffic from authorized departments.
* **`ping`:** Tested end-to-end connectivity to `VLAN 50` shared resources (`192.168.50.10` & `192.168.50.2`), external internet endpoints, and verified security blocks.
