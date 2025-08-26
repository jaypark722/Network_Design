# Network Topology & Basic Configuration Documentation

### 1. Introduction
This document details the design and implementation of a secure and efficient network for our client's new office relocation. The project's core objective was to modernize their existing infrastructure with a cost-effective and well-structured plan, prioritizing stringent security best practices and resource optimization. The network design has been simulated and tested using Cisco Packet Tracer, providing a visual and functional representation of the proposed solution.

---

### 2. Network Design & Topology
#### 2.1. Overall Architecture and Topology Type
The network design employs a **collapsed core hierarchical topology**. This architecture is characterized by a central Layer 3 Core Switch (`Switch-L3-CORE`) which effectively combines the traditional core and distribution layers into a single device. This `Switch-L3-CORE` acts as the central point for high-speed inter-VLAN routing and serves as the network backbone.

This hierarchical approach provides several advantages that make it ideal for the client's new office environment:
* **Scalability:** The modular nature of adding access switches to the core allows for easy expansion as the client's needs grow, without significant re-architecting.
* **Manageability:** Centralizing routing and key services on the core switch simplifies configuration, troubleshooting, and overall network administration.
* **Redundancy (Potential for Future):** While not fully implemented in the current single-core design for simplicity, this topology inherently supports adding a redundant core switch in the future to eliminate single points of failure.
* **Cost-Effectiveness:** By collapsing the core and distribution layers, the design reduces the number of high-end switches required, optimizing equipment costs while maintaining robust functionality.
* **Performance:** High-speed links from access switches directly to the core ensure efficient data flow and low latency for all network segments.

Various Layer 2 Access Switches (e.g., `L2-Switch-A`, `L2-Switch-B`, `2960-24TT DMZ-Switch`) connect to the core, providing connectivity for end-user workstations and servers within their respective segments. External connectivity and routing are managed by dedicated routers (`ISR 331 ISP`, `ISR 331 ROUTER A`).

#### 2.2. Network Diagram
A detailed network topology diagram illustrating all devices, connections, and logical groupings will be provided in the final documentation.

#### 2.3. Device Selection Rationale
The selection of devices in Packet Tracer reflects industry-standard equipment known for their reliability, performance, and security features. The use of a Layer 3 core switch is crucial for efficient inter-VLAN routing, while Layer 2 access switches provide cost-effective port density at the access layer.

---

### 3. VLAN Implementation
#### 3.1. Purpose of VLANs
Virtual Local Area Networks (VLANs) are a cornerstone of this network design, serving multiple critical purposes:
* **Network Segmentation:** VLANs logically segment the network into distinct broadcast domains, regardless of physical location. This isolates traffic and prevents unauthorized access to sensitive data across different departments.
* **Enhanced Security:** By separating traffic, VLANs inherently reduce the attack surface. Breaches are contained within a specific segment, limiting lateral movement for attackers.
* **Improved Performance:** Smaller broadcast domains reduce unnecessary network traffic, improving overall network efficiency.
* **Simplified Management:** VLANs allow for easier organization and management of network resources and user groups.

#### 3.2. VLAN Assignment per Network Sector
In adherence to client requirements, specific VLANs have been designated for each network sector:
* **VLAN 10:** Management/Secretariat and Study Workstations
* **VLAN 20:** Production Workstations
* **VLAN 30:** Support A Workstations
* **VLAN 40:** Support B Workstations
* **VLAN 60:** **DMZ (Demilitarized Zone)** - For public-facing servers.
* **VLAN 70:** Internal Servers (DNS, DHCP, RADIUS)
* **VLAN 80:** iSCSI Storage Network
* **VLAN 99:** Network Management - Dedicated for management IP addresses of all network devices.

#### 3.3. Inter-VLAN Routing & Trunking
All inter-VLAN routing is performed by the `Switch-L3-CORE`. Each VLAN has a Switched Virtual Interface (SVI) configured on the L3-CORE, serving as its default gateway. Connections between the `Switch-L3-CORE` and the Layer 2 access switches are manually configured as trunk links. These trunks carry traffic for all relevant VLANs, allowing devices on access switches to communicate with resources across the core. VLAN 99 has been designated as the native VLAN on these trunk links to ensure consistency and proper handling of untagged traffic.

---

### 4. IP Addressing Scheme
#### 4.1. Subnetting Strategy
Our IP addressing scheme utilizes Class C private addressing within the `192.168.10.0/24` and `192.168.11.0/24` ranges. For workstation and server VLANs, a `/27` subnet mask (255.255.255.224) has been primarily employed. This provides 30 usable IP addresses per subnet, which perfectly accommodates the client's requirements for workstations per sector while allowing ample room for future growth without requiring immediate re-addressing or IP waste. This strategy demonstrates effective resource optimization and ensures scalability.

#### 4.2. IP Address Allocation
* **VLAN Gateways (SVIs):** The first usable IP address within each VLAN's subnet is typically assigned to the corresponding SVI on the `Switch-L3-CORE`.
* **Servers:** Dedicated static IP addresses have been assigned to critical servers within their respective VLANs.
* **Network Device Management:** All network devices (switches, routers) are assigned management IP addresses within the VLAN 99 subnet.

#### 4.3. IP Addressing Table
A comprehensive IP addressing table, detailing all VLANs, subnets, gateway IPs, server IPs, and management IPs, will be provided in the final documentation.

---

### 5. Core Network Services Configuration
#### 5.1. DHCP Server
A dedicated DHCP Server (`Server-PT DHCP` at `192.168.10.131`) has been configured to automate the assignment of IP addresses, subnet masks, default gateways, and DNS server information to all client workstations. `ip helper-address` commands are configured on the VLAN SVIs of the `Switch-L3-CORE` to ensure DHCP requests from all workstation VLANs are forwarded to the central DHCP server. This greatly simplifies network administration and reduces the potential for IP addressing errors.

#### 5.2. DNS Server
The DNS Server (`Server-PT DNS` at `192.168.10.130`) is configured to provide name resolution services for the entire network. This allows users and applications to access resources using human-readable names rather than IP addresses.

#### 5.3. Centralized Syslog Server
For enhanced network monitoring, troubleshooting, and security auditing, the DNS Server (`192.168.10.130`) has been repurposed to also function as the central Syslog Server.
* **Purpose:** Centralized logging provides a single repository for system messages and events from all network devices. This is crucial for real-time monitoring, identifying anomalies, diagnosing network issues, and maintaining a historical record for security investigations.
* **Configuration:** All network devices are configured to send their logs to `192.168.10.130` using the `logging 192.168.10.130` command.
* **Packet Tracer Limitations & Workarounds:** During configuration, certain limitations within Packet Tracer's emulation were observed. However, the core logging functionality is active, and basic system events are being successfully captured and forwarded to the Syslog server at an "informational" level. The source IP for the `L3-CORE` defaults to its Vlan70 SVI due to its direct connectivity with the DNS server, while other devices' logs will originate from their respective management VLAN IPs.

#### 5.4. RADIUS Server Provisioning
The network design includes a dedicated RADIUS Server (`Server-PT RADIUS` at `192.168.10.132`) provisioned within the Internal Servers VLAN (VLAN 70).
* **Purpose of RADIUS:** RADIUS (Remote Authentication Dial-In User Service) is a networking protocol designed to centralize authentication, authorization, and accounting (AAA) for network access. This enhances security by moving user credentials from individual network devices to a dedicated, secure server, allowing for stronger, centrally enforced password policies and streamlined user management.
* **Current Status:** The RADIUS server hardware is in place and has been assigned its static IP address. The detailed configuration of network devices to utilize this RADIUS server for authentication, along with appropriate fallback mechanisms, will be elaborated upon by the team member responsible for this security aspect.

---

### 6. Security Foundations (Initial Measures)
Our design incorporates several foundational security measures, with more advanced security implementations to be detailed by other team members.

#### 6.1. Network Segmentation via VLANs
As detailed in Section 3, the extensive use of VLANs provides the primary layer of security segmentation. By isolating traffic from different departments and functions, we prevent unauthorized access and limit the potential spread of security breaches. Each VLAN operates as its own secure broadcast domain.

#### 6.2. Demilitarized Zone (DMZ) Implementation
The creation of VLAN 60 for the DMZ is a critical security measure. This dedicated segment provides a buffer zone for public-facing servers that need to be accessible from external networks. By isolating these servers in a separate VLAN, they can be subjected to stricter access controls and monitoring, protecting the internal network from direct threats.

#### 6.3. Centralized Logging for Monitoring
The implementation of a centralized Syslog server significantly enhances the network's security posture. By aggregating logs from all devices, administrators gain comprehensive visibility into network activity, enabling quicker detection of suspicious behavior, policy violations, and potential security incidents.

#### 6.4. VLAN Trunking and Control Plane Security
While VLAN trunks are essential for carrying traffic from multiple VLANs, the protocols that manage them can pose security risks if not handled correctly.
* **VLAN Trunking Protocol (VTP):** This protocol automatically propagates VLAN configuration information across the network. If a misconfigured switch is introduced, it can accidentally wipe out the entire VLAN database. To prevent this, a best practice is to manually configure all VLANs and set switches to `vtp mode transparent` or `vtp mode off`, which is the approach we've taken in this design.
* **Dynamic Trunking Protocol (DTP):** This protocol negotiates whether a port should become a trunk. It is a security risk as a malicious user could potentially exploit it to turn an access port into a trunk, gaining unauthorized access to multiple VLANs. The best practice is to manually configure trunk ports and disable DTP using the `switchport nonegotiate` command.
* **Native VLAN:** The native VLAN is changed from the default VLAN 1 to a dedicated, unused VLAN 99 on all trunks. This prevents common "VLAN hopping" attacks where a malicious user could send a double-tagged frame to bypass network segmentation.

---

### 7. Configuration Details for Key Devices
The foundational configurations have been completed to establish a secure and functional network environment. This includes the manual creation and assignment of all VLANs, the configuration of Switched Virtual Interfaces (SVIs) on the Layer 3 core switch to enable inter-VLAN routing, the manual configuration of trunk ports between the core and access switches, and the assignment of access ports to the appropriate VLANs for end devices. These manual configurations ensure strict control and adherence to security best practices.