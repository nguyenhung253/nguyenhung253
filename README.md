<!-- Banner Terminal Typing SVG -->
<p align="center">
  <a href="https://github.com/nguyenhung253">
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=22&duration=3000&pause=1000&color=38BDF8&center=true&vCenter=true&width=750&lines=Hung+%7C+Systems+%26+Engineer;Architecting+Resilient+Enterprise+Networks;Linux+Systems+%26+Active+Directory+Hardening;Virtualization+%7C+Automation+%7C+Packet-Level+Debugging" alt="Typing SVG" />
  </a>
</p>

<!-- Đường kẻ phân cách động nhẹ (Capsule Render) -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=0:0f172a,50:38bdf8,100:0f172a&height=2" width="100%" />
</p>

### Core Engineering Domains

#### 1. Enterprise Networking & Routing
* **Switching & Redundancy:** VLAN segmentation, 802.1Q Trunking, LACP EtherChannel, Rapid-PVST+, and First Hop Redundancy (HSRP) for high-availability topologies.
* **Routing & Edge Security:** Multi-area OSPF (cost tuning & path manipulation), EIGRP, BGP fundamentals, NAT Overload/PAT, DHCP Server/Relay, and stateful firewalling (**OPNsense** / **Cisco ASA**).
* **Traffic Analysis:** Packet-level troubleshooting (Control Plane vs. Data Plane), Wireshark inspection, and encrypted tunneling (GRE / IPsec VPN).

#### 2. Systems Administration & Virtualization
* **Linux Infrastructure:** Enterprise administration on RHEL-based distributions (**Rocky Linux 9**, **Fedora**), storage management (Btrfs/LVM), systemd hardening, and CLI automation.
* **Windows Server & Identity:** Active Directory Domain Services (**AD DS**), OU hierarchy design, Group Policy (**GPO**) security baselines, DHCP Failover, and Role-Based Access Control via **AGDLP** & Access-Based Enumeration.
* **Virtualization & Lab Engineering:** Bare-metal and Type-1 hypervisor deployments using **KVM/libvirt**, **QEMU**, and **GNS3** for multi-node infrastructure simulation.

#### 3. Backend, Integration & Security Tooling
* **Systems Programming & Integration:** Lightweight backend services and system adapters in **Golang** and **Node.js (NestJS)**; cross-database integration (**PostgreSQL**, **MySQL**) and REST workflows.
* **Offensive & Defensive Posture:** Vulnerability assessment, network reconnaissance, DNS-level telemetry filtering, and endpoint hardening.

---

### Infrastructure Architecture & Lab Highlights

* **Multi-VM Enterprise Domain Lab (`10.10.10.0/24` on KVM/libvirt):**
  * Isolated enterprise environment fronted by an **OPNsense** edge gateway.
  * Deployed **Windows Server 2025** Domain Controllers (`corp.internal`) with automated user provisioning, GPO hardening baselines, and DHCP Failover.
  * Integrated **Rocky Linux 9** nodes and Windows workstations with centralized identity and AGDLP file-server permissions.
* **High-Availability Multi-Site Network Topology:**
  * Architected a 3-tier enterprise network featuring dual Core/Distribution layers, LACP link aggregation, load-balanced HSRP gateways, and tuned OSPF routing with edge NAT/ACL enforcement.
* **Enterprise Application Integration (EAI) Middleware:**
  * Designed and implemented a multi-VM synchronization pipeline bridging heterogeneous **MySQL 8** and **PostgreSQL 16** instances via custom adapter services and REST APIs.

---

### Technical Stack

<p align="left">
  <img src="https://skillicons.dev/icons?i=linux,redhat,windows,bash,go,nodejs,nestjs,postgres,mysql,docker,git&theme=dark" alt="Tech Stack" />
</p>

| Layer | Technologies |
| :--- | :--- |
| **Operating Systems** | Rocky Linux 9, Fedora, Windows Server 2022/2025 (Core & GUI) |
| **Networking & Security** | Cisco IOS, OPNsense, OSPF, BGP, HSRP, LACP, VLANs, IPsec VPN, Wireshark |
| **Virtualization & Sim** | KVM / libvirt, QEMU, GNS3, Cisco Packet Tracer, Docker |
| **Languages & Data** | Bash, Go (Golang), TypeScript (NestJS), Python, PostgreSQL, MySQL |

---

### System Telemetry & Activity

<!-- Biểu đồ hoạt động động mượt mà theo tông Dark Slate/Cyan -->
<p align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=nguyenhung253&bg_color=0d1117&color=38bdf8&line=38bdf8&point=ffffff&area=true&hide_border=true" width="100%" alt="Activity Graph" />
</p>

<!-- Hiệu ứng con rắn ăn commit kinh điển của dân dev/infra -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/platane/snk/output/github-contribution-grid-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/platane/snk/output/github-contribution-grid-snake.svg" />
    <img alt="github-snake" src="https://raw.githubusercontent.com/platane/snk/output/github-contribution-grid-snake-dark.svg" />
  </picture>
</p>
