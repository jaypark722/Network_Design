### **Core Network Services Configuration**
---
**1.1 DHCP Server Configuration**
---
The DHCP Server (`Server-PT DHCP`) automates the assignment of IP addresses to all client workstations. This is a fundamental service that prevents manual IP conflicts and simplifies network administration.

* **How it Works:** When a client device connects to the network, it sends a broadcast `DHCP Discover` packet. This packet is received by the `Switch-L3-CORE`, which is configured with a DHCP relay agent. The relay agent converts the broadcast to a unicast packet and forwards it directly to the DHCP server's static IP address. The DHCP server then responds with a unicast `DHCP Offer` packet, providing the client with an available IP address, subnet mask, default gateway, and DNS server information.  
* **Static IP Address:** The DHCP server is assigned a static IP address to ensure its location is permanent and known to the L3 switch's relay configuration. It resides in the Internal Servers VLAN (`VLAN 70`).  
  * **IP Address:** `192.168.10.131`  
  * **Subnet Mask:** `255.255.255.224`  
  * **Default Gateway:** `192.168.10.129`  
* **DHCP Pools for Client VLANs:** For each client VLAN (10, 20, 30, 40), a specific DHCP pool has been configured. Each pool defines the range of IP addresses available to clients and specifies the correct default gateway for that VLAN, which is the IP address of the L3 switch's SVI.  
  * `VLAN10_Pool`: Gateway `192.168.10.1`, Start IP `192.168.10.2`  
  * `VLAN20_Pool`: Gateway `192.168.10.33`, Start IP `192.168.10.34`  
  * `VLAN30_Pool`: Gateway `192.168.10.65`, Start IP `192.168.10.66`  
  * `VLAN40_Pool`: Gateway `192.168.10.97`, Start IP `192.168.10.98`  
* **DHCP Relay (`ip helper-address`):** The `ip helper-address` command is a critical component of this design. It is configured on each client VLAN's SVI on the `Switch-L3-CORE`. This command instructs the switch to forward any DHCP broadcast requests it receives on that VLAN interface to the specific unicast address of the DHCP server at `192.168.10.131`. This is what allows clients in separate VLANs to obtain IP addresses from a single, centralized DHCP server.

#### 

#### 

#### 

**1.2 User Guide for DHCP configuration :** 
---
#### **Step 1: Configure the DHCP Server's Static IP Address**

This step ensures the DHCP server has a static IP address within its VLAN to communicate with the L3 switch.

1. Click on the **DHCP Server**.  
2. Go to the **Desktop** tab, then **IP Configuration**.  
3. Enter the following information, which corresponds to the `Internal_Servers` VLAN on your L3 switch:  
   * **IP Address:** `192.168.10.226`  
   * **Subnet Mask:** `255.255.255.224`  
   * **Default Gateway:** `192.168.10.225`

#### **Step 2: Configure the DHCP Pools on the Server**

Each DHCP pool must be configured with the correct gateway IP address for its respective VLAN.

1. On the **DHCP Server**, go to the **Services** tab, and then select **DHCP**.  
2. Ensure the **Service** is set to **On**.  
3. Create a pool for each client VLAN (10, 20, 30, 40\) using these parameters:  
   * **VLAN 10 (Management/Study)**  
     * Pool Name: `VLAN10_Pool`  
     * Default Gateway: `192.168.10.1`  
     * Start IP Address: `192.168.10.2`  
     * Subnet Mask: `255.255.255.224`  
   * **VLAN 20 (Production)**  
     * Pool Name: `VLAN20_Pool`  
     * Default Gateway: `192.168.10.33`  
     * Start IP Address: `192.168.10.34`  
     * Subnet Mask: `255.255.255.224`  
   * **VLAN 30 (Support A)**  
     * Pool Name: `VLAN30_Pool`  
     * Default Gateway: `192.168.10.65`  
     * Start IP Address: `192.168.10.66`  
     * Subnet Mask: `255.255.255.224`  
   * **VLAN 40 (Support B)**  
     * Pool Name: `VLAN40_Pool`  
     * Default Gateway: `192.168.10.97`  
     * Start IP Address: `192.168.10.98`  
     * Subnet Mask: `255.255.255.224`

#### 

#### **Step 3: Configure the L3 Switch**

This step includes the configuration of the ports and the DHCP relay functionality.

1. **Configure the L3 Switch Ports:**

**For the DHCP Server Port:** Configure the port (`GigabitEthernet1/0/9` in our case) as an `access` port in `VLAN 70`.  
L3-CORE-SW\# configure terminal  
L3-CORE-SW(config)\# interface GigabitEthernet1/0/9  
L3-CORE-SW(config-if)\# switchport mode access  
L3-CORE-SW(config-if)\# switchport access vlan 70  
L3-CORE-SW(config-if)\# no shutdown  
L3-CORE-SW(config-if)\# end

* 

**For the L2 Switch Ports:** (*already made by Jay*) Configure the ports that connect to the L2 switches as `trunk` ports.  
L3-CORE-SW\# configure terminal  
L3-CORE-SW(config)\# interface range \[interface\_range\]  
L3-CORE-SW(config-if-range)\# switchport mode trunk  
L3-CORE-SW(config-if-range)\# no shutdown  
L3-CORE-SW(config-if-range)\# end

*   
2. **Configure the IP Helper Address (DHCP Relay):**  
   * Configure the `ip helper-address` on each client VLAN interface, pointing to the correct DHCP server IP address.

**Configure IP helper addresses**.   
L3-CORE-SW\# configure terminal  
L3-CORE-SW(config)\# interface Vlan10  
L3-CORE-SW(config-if)\# ip helper-address 192.168.10.226  
L3-CORE-SW(config-if)\# exit

* **Repeat these commands for interfaces `Vlan20`, `Vlan30`, and `Vlan40`.**

#### **Step 4: Save the L3 Switch Configuration**

Save all changes on the L3 switch so they are persistent after a reload.

L3-CORE-SW\# copy running-config startup-config

#### 

#### 

#### 

**2.1 DNS Server Configuration**
---
The DNS Server (`Server-PT DNS`) provides name resolution services, translating user-friendly hostnames into IP addresses. This is essential for accessing network resources without needing to remember complex numerical addresses.

* **How it Works:** When a client attempts to access a resource by its hostname (e.g., `sharedstorage.lan`), it first sends a DNS query to the DNS server. The DNS server checks its internal records for a matching hostname. If a record exists, it returns the corresponding IP address to the client, allowing the client to initiate communication with the correct server.  
* **Static IP Address:** Like the DHCP server, the DNS server is assigned a static IP address to ensure all devices know its location. Its address is included in the DHCP pools so that all client devices are automatically configured to use it.  
  * **IP Address:** `192.168.10.130`  
  * **Subnet Mask:** `255.255.255.224`  
  * **Default Gateway:** `192.168.10.129`  
* **DNS Service & Records:** The DNS service is enabled on the server, and **A Records** have been configured for key network services. An A Record maps a domain name directly to an IPv4 address.  
  * **`estateKamkar.be`**: This hostname is mapped to the private IP address of the Web Server in the DMZ.  
    * **Address:** `192.168.10.194`  
  * **`sharedstorage.lan`**: This hostname is mapped to the private IP address of the FTP Server in the storage network.  
    * **Address:** `192.168.10.227`  
* **DHCP Pool Update:** After the DNS server was configured, all DHCP pools were updated to ensure clients receive the DNS server's IP address (`192.168.10.130`). This allows all new and renewing clients to automatically use the DNS service for name resolution.

#### 

#### 

#### 

#### 

#### 

#### 

#### 

#### 

#### 

**2.2 User Guide for DNS configuration :** 
---
#### **Step 1: Configure the DNS Server's Static IP Address**

Since the DNS server is connected to the L3 core switch just like your DHCP server, we will place it in the same VLAN, `VLAN 70` (`Internal_Servers`).

1. Click on the **DNS Server**.  
2. Go to the **Desktop** tab, then select **IP Configuration**.  
3. Enter the following details, using an available IP address within the same subnet as your DHCP server and its gateway:  
   * **IP Address:** `192.168.10.227`  
   * **Subnet Mask:** `255.255.255.224`  
   * **Default Gateway:** `192.168.10.225`  
   * **DNS Server:** `127.0.0.1` (The server refers to itself for DNS resolution).

#### **Step 2: Configure the DNS Service**

1. On the **DNS Server**, go to the **Services** tab, then select **DNS**.  
2. Set the **Service** to **On**.  
3. Create a sample DNS entry:  
   * **Name:** `test.lan`  
   * **Type:** `A Record`  
   * **Address:** `192.168.10.227` (The IP address of the DNS server itself).  
4. Click **Add**.

#### **Step 3: Configure the L3 Switch Port for the DNS Server**

The port on the L3 switch connecting to the DNS server must be an access port in `VLAN 70`.

1. **Identify the port** on the L3 switch that connects to the DNS server (e.g., `GigabitEthernet1/0/10`).

**Enter Global Configuration Mode:**  
	L3-CORE-SW\# configure terminal

2. **Configure the port:**  
   L3-CORE-SW(config)\# interface \[dns\_server\_port\]  
   L3-CORE-SW(config-if)\# switchport mode access  
   L3-CORE-SW(config-if)\# switchport access vlan 70  
   L3-CORE-SW(config-if)\# no shutdown  
   L3-CORE-SW(config-if)\# end  
     
   

#### **Step 4: Update the DHCP Pools**

This is a crucial step to ensure all client PCs can resolve hostnames.

1. Click on the **DHCP Server**.  
2. Go to the **Services** tab, then **DHCP**.  
3. For each pool (`VLAN10_Pool`, `VLAN20_Pool`, etc.), update the **DNS Server** field with the new DNS server's IP address: `192.168.10.227`.  
4. Click **Save** for each modified pool.

#### 

#### 

#### 

#### 

#### 

#### 

#### 

#### 

#### 

#### 

#### 

#### 

#### 

#### 

#### 

#### 

#### 

#### 

#### 

#### 

**3.1 FTP Server Configuration**
---
The FTP Server provides a secure and centralized location for file sharing and storage for network users.

Note : While the iSCSI storage was intended for implementation, its protocol cannot be simulated directly in Packet Tracer. PT is a network simulator focused on L2/L3 protocols and does not emulate the necessary disk and operating system functionalities required for iSCSI. The FTP server is used here as a functional stand-in to demonstrate a dedicated server in this network segment.

* **How it Works:** The FTP (File Transfer Protocol) service allows clients to connect to the server, authenticate with a username and password, and then upload, download, or manage files based on their assigned permissions.  
* **Static IP Address:** The FTP server has a dedicated static IP address within the iSCSI storage network (`VLAN 80`). This ensures it is always accessible at a predictable location, and its IP can be referenced by the DNS server.  
  * **IP Address:** `192.168.10.227`  
  * **Subnet Mask:** `255.255.255.248`  
  * **Default Gateway:** `192.168.10.225`  
* **FTP Service & User Account:** The FTP service is enabled, and a user account (`ftpuser`) has been created to provide secure access. User permissions are set to control file operations.

**3.2 User Guide for FTP configuration :** 
---
**Objective:** To configure an FTP server in `VLAN 80` accessible via the hostname `sharedstorage.lan`.

#### **Step 1: Configure the Static IP Address of the FTP Server**

Your FTP server's IP address is `192.168.10.226`, as confirmed by DNS resolution.

* **FTP Server** \> **Desktop** \> **IP Configuration**  
  * **IP Address:** `192.168.10.226`  
  * **Subnet Mask:** `255.255.255.248`  
  * **Default Gateway:** `192.168.10.225`

#### **Step 2: Enable the FTP Service on the Server**

You must enable the FTP service and create a user account.

* **FTP Server** \> **Services** \> **FTP**  
  * **Service:** `On`  
  * **User:** `ftpuser`  
  * **Password:** `cisco`  
  * **Permissions:** Check all boxes (Write, Read, Delete, etc.).  
  * Click **Add**.

#### **Step 3: Configure the DNS Server**

The DNS entry is necessary to link the hostname `sharedstorage.lan` to your server's IP address.

* **DNS Server** \> **Services** \> **DNS**  
  * **Service:** `On`  
  * **Name:** `sharedstorage.lan`  
  * **Type:** `A Record`  
  * **Address:** `192.168.10.226`  
  * Click **Add** (or **Save** if the entry already exists).

#### **Step 4: Test the Connection from a Client**

To verify that the configuration is working, connect to the FTP server from a client PC.

* **Client PC** \> **Command Prompt**  
  * To connect to the FTP server:  
    `ftp sharedstorage.lan`

