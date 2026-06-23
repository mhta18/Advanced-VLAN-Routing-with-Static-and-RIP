# Advanced VLAN Routing with Static and RIP

## Project Overview
This project implements a multi-VLAN network topology inside **Cisco Packet Tracer**, demonstrating a hybrid routing environment. The network is segmented into four distinct VLANs across multiple switches and routers. The core objective is to configure specific asymmetric traffic paths: forward paths are statically defined, while return paths are dynamically learned using the **RIP** routing protocol.

---

## Network Architecture & Topology

### 1. VLAN Segmentation
The network infrastructure is partitioned into four virtual local area networks to isolate broadcast domains:
* **VLAN 10:** Blue PCs
* **VLAN 20:** Yellow PCs
* **VLAN 30:** Green PCs
* **VLAN 40:** Pink PCs

### 2. Topology Diagram
Below is the layout of the infrastructure implemented in Cisco Packet Tracer:

![Cisco Packet Tracer Network Topology](topology.png)

---

## Routing Requirements & Path Logic

The network uses a combination of **Static Routing** for forward paths and **RIP** for dynamic return paths, creating engineered asymmetrical routing paths.

### VLAN 10 Path Logic
* **Forward Path (Left to Right):** Configured via explicit **Static Routes** crossing the following router hops:
  * $R0 \rightarrow R1 \rightarrow R3 \rightarrow R4 \rightarrow R6 \rightarrow R7 \rightarrow R8 \rightarrow R10$
* **Return Path (Right to Left):** Dynamically computed and routed back via **RIP**.

### VLAN 20 Path Logic
* **Forward Path (Right to Left):** Configured via explicit **Static Routes** crossing the following router hops:
  * $R10 \rightarrow R8 \rightarrow R4 \rightarrow R3 \rightarrow R1 \rightarrow R0$
* **Return Path (Left to Right):** Dynamically computed and routed back via **RIP**.

---

## Technologies & Protocols Used
* **Cisco Packet Tracer:** Network simulation and configuration platform.
* **VLANs (802.1Q Tagging):** Broadcast domain isolation and logical segmentation.
* **Static Routing:** Manual route entry for granular control over forward traffic flow.
* **RIP (Routing Information Protocol):** Dynamic distance-vector routing protocol configuration for dynamic return paths.
* **Inter-VLAN Routing:** Router-on-a-stick / Layer 3 switching to allow controlled communication between different networks.

---

## How to Run the Project
1. Clone this repository to your local machine:
   ```bash
   git clone [https://github.com/mihta18/Advanced-VLAN-Routing-with-Static-and-RIP.git](https://github.com/mihta18/Advanced-VLAN-Routing-with-Static-and-RIP.git)