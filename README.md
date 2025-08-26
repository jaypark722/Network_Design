# Secure Network Design

### Project: Secure and Efficient Network for a New Office

This repository contains the collective work for a network design project, focused on creating a secure, scalable, and cost-effective network for a client's new office relocation. The project leverages **Cisco Packet Tracer** for simulation and testing, with a strong emphasis on documenting all design choices and security measures.

---

### **The Mission**

As a team of network administrators and security professionals, our mission was to modernize a client's network infrastructure. This project's core objectives were to:

* **Establish a Robust Network Plan:** Design a well-structured network topology that is both efficient and easy to manage.
* **Prioritize Security:** Implement foundational security measures, including network segmentation and access control, to protect network assets from potential threats.
* **Optimize Resources:** Make strategic, budget-conscious choices in equipment and configuration to ensure a cost-effective and scalable solution.
* **Justify All Decisions:** Provide clear and comprehensive documentation that explains the rationale behind every design choice, from the IP addressing scheme to the security protocols.

---

### **Team Members & Responsibilities**

This project was a collaborative effort by a team of six members, each with a defined role:

* **Micah:** Served as the Project Lead, overseeing all phases from initial planning to final delivery. Her responsibilities included developing and finalizing the comprehensive VLAN IP plan, performing the cost estimation for all network components, and structuring and compiling the main project documentation.
* **Arno:** Acted as the network consultant, playing a key role in the project's conceptual design. He was instrumental in proposing the final network topology, assisting with the VLAN IP plan, and configuring core servers (DHCP, DNS, HTTP, FTP-to emulate ISCSI in Packet Tracer).
* **Thomas:** Focused on implementing and configuring core security measures. He was primarily responsible for creating and enforcing Access Control Lists (ACLs) to manage traffic flow and serve as a firewall alternative.
* **Asiye:** Specialized in securing the network perimeter. Her responsibilities included the detailed configuration of the Demilitarized Zone (DMZ) and implementing overall device hardening to enhance network resilience against threats.
* **Luca:** Was responsible for provisioning and configuring the RADIUS server. His work involved integrating the server into the network and configuring it to handle centralized authentication, authorization, and accounting (AAA) requests. While attempting to implement this in Packet Tracer, Luca discovered a key limitation in the platform's support for full RADIUS functionality. To overcome this, he utilized GNS3 to successfully demonstrate and validate the RADIUS server's functionality, ensuring this critical security deliverable was met.
* **Jay:** The lead implementer for the physical network topology. Jay was responsible for creating the Packet Tracer layout, configuring the VLANs, inter-VLAN routing, trunk ports, and access ports, and ensuring foundational network connectivity was solid for the handoff to other departments.

---

### **Project Requirements & Completion Status**

Our project successfully met all the specified requirements. Below is a summary of the project requirements and how each was fulfilled:

**Network Simulation:**
* **Requirement:** Use GNS3 or Packet Tracer for network visualization and testing.
* **Status:** **Completed.** The core network design was primarily simulated and validated in Cisco Packet Tracer. Due to Packet Tracer's limitations for certain advanced functionalities, GNS3 was also utilized to implement and test supplemental features, ensuring all project requirements were met.

**Structured Documentation:**
* **Requirement:** Provide clear and comprehensive documentation.
* **Status:** **Completed.** This repository contains the full documentation detailing our design, configurations, and rationale.

**Security Focus:**
* **Requirement:** Prioritize security throughout the design.
* **Status:** **Completed.** Our design incorporates VLAN segmentation, a DMZ, ACLs, and a RADIUS server for robust security.

**Justified Design:**
* **Requirement:** Present and explain our design choices.
* **Status:** **Completed.** The documentation provides a detailed justification for the collapsed core hierarchical topology, IP addressing scheme, and security measures.

**Deliverables:**
* **Network File:** **Completed.** A Packet Tracer (.pkt) file of the final working network is available in this repository.
* **Comprehensive Documentation:** **Completed.** A detailed document is included, covering the network diagram, IP addressing, configuration details, and security explanations.
* **Group Presentation:** **In Progress.** A presentation and demo is being prepared to showcase our work.

**Client Requirements:**
* **DNS & DHCP servers:** **Completed.** Servers were configured to provide these essential network services.
* **DMZ concept:** **Completed.** A DMZ was implemented using a dedicated VLAN and ACLs.
* **iSCSI storage server:** **Completed.** An iSCSI server was initially planned but was implemented as an FTP server, fulfilling the storage service requirement.
* **Four network sectors:** **Completed.** The network includes four distinct sectors: Management/Secretariat, Study, Production, and Support (split into two VLANs), each with its own VLAN.

**Guidelines:**
* **Scalability & Manageability:** **Completed.** The collapsed core design allows for easy, modular expansion.
* **Resource Optimization:** **Completed.** Our design and device choices reflect a cost-effective approach.
* **Clear Documentation:** **Completed.** All configurations and plans are meticulously documented.
* **Robust Security:** **Completed.** Measures like ACLs, VLANs, and the RADIUS server were implemented.
* **Cost-Effectiveness:** **Completed.** A cost breakdown of all components will be included in the final documentation.
* **RADIUS Server:** **Completed.** A RADIUS server was implemented and configured for centralized authentication.

---

### **Repository Structure**

To facilitate collaboration and clarity, the repository is organized as follows:

.
├── docs/                               # Comprehensive documentation for the project

│   ├── Main/                           # Main project documentation files

│   └── Individual_Supplemental/        # Supplemental documents and individual research

├── src/                                # Source and configuration files

│   ├── Main/                           # Main network configuration files

│   └── Individual_Supplemental/        # Individual Packet Tracer files or configurations

└── README.md                           # This file