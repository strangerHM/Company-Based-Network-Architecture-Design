# Company-Based Network Architecture Design

**Cisco Packet Tracer Project**

## Project Overview

This project represents a **company-based network architecture** designed using **Cisco Packet Tracer**.
The network is structured to support multiple departments across different floors, ensuring **scalability, security, and efficient communication**.

The design follows a **hierarchical network model** consisting of:

* ISP Router
* Core Router
* Multilayer Switch
* Access Layer Switches

---

## Network Structure

The company network is divided into the following departments:

* **1st Floor – Sales Department**
* **2nd Floor – Finance Department**
* **3rd Floor – Admin Department**
* **4th Floor – Server Room**

Each department is assigned its own **VLAN** to improve security and reduce broadcast traffic.

---

## Devices Used

* **ISP Router** – Represents the internet service provider
* **Core Router** – Handles routing between external and internal networks
* **Multilayer Switch** – Performs inter-VLAN routing
* **Access Switches** – Connect end devices within departments
* **Wireless Access Points** – Provide Wi-Fi connectivity
* **End Devices** – PCs, printers, tablets
* **Servers** – Provide internal services

---

##  Network Design Explanation

* **VLANs** are used to logically separate departments
* **Inter-VLAN routing** is implemented using the multilayer switch
* **Trunk links** connect access switches to the multilayer switch
* **Access links** connect end devices
* Each department has its **own printer and wireless access point**

---

##  Security & Efficiency Features

* VLAN-based segmentation for improved security
* Centralized routing for better management
* Scalable design for adding more departments or floors
* Reduced broadcast traffic

---

## Services Implemented

* Internal server connectivity
* Wired and wireless communication
* Department-wise resource sharing (printers)

---

##  How to Run the Project

1. Open **Cisco Packet Tracer**
2. Load the `.pkt` file
3. Switch to **Simulation Mode** to observe packet flow
4. Test connectivity using `ping` between departments

---

##  Learning Outcomes

* Understanding of enterprise network design
* Practical use of VLANs and inter-VLAN routing
* Experience with hierarchical network models
* Hands-on practice with Cisco Packet Tracer

---

## Need to be Improved 

* Use of DHCP
* Strengthen the security by using firewalls

---

##  Author

**Name:** *(Hadia Mazhar)*
**Course:** *(Computer Networks)*
**Tool Used:** Cisco Packet Tracer

