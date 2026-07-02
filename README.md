````markdown
# 🛡️ Firewall Configuration Using Extended Access Control Lists (Extended ACLs)

<p align="center">

![Cisco](https://img.shields.io/badge/Cisco-IOS-1BA0D7?style=for-the-badge&logo=cisco)
![Packet Tracer](https://img.shields.io/badge/Cisco-Packet%20Tracer-blue?style=for-the-badge)
![Networking](https://img.shields.io/badge/Computer-Networking-success?style=for-the-badge)
![ACL](https://img.shields.io/badge/Extended-ACL-orange?style=for-the-badge)
![VLAN](https://img.shields.io/badge/VLAN-Segmentation-green?style=for-the-badge)
![GitHub](https://img.shields.io/badge/Open%20Source-GitHub-black?style=for-the-badge&logo=github)

</p>

---

# 📖 Table of Contents

- [📌 Project Overview](#-project-overview)
- [🎯 Objectives](#-objectives)
- [🏛️ Network Architecture](#️-network-architecture)
- [🛡️ Security Policies](#️-security-policies)
- [📋 ACL Design](#-acl-design)
- [🛠 Technologies Used](#-technologies-used)
- [✨ Project Features](#-project-features)
- [🗺️ Network Topology](#️-network-topology)
- [🎥 Demonstration](#-demonstration)
- [📂 Repository Structure](#-repository-structure)
- [⚙️ How It Works](#️-how-it-works)
- [🧪 Testing & Verification](#-testing--verification)
- [📚 Learning Outcomes](#-learning-outcomes)
- [👥 Team Members](#-team-members)
- [🚀 Future Improvements](#-future-improvements)
- [📝 Conclusion](#-conclusion)
- [📄 License](#-license)
- [🙏 Acknowledgements](#-acknowledgements)

---

# 📌 Project Overview

Modern enterprise networks require strong security policies to protect critical resources while allowing legitimate communication between users and services.

This project demonstrates how **Extended Access Control Lists (Extended ACLs)** can be used to implement **firewall-like security policies** in a university campus network **without deploying a dedicated hardware firewall**.

Instead of relying on specialized security appliances, the project leverages native Cisco IOS capabilities to control traffic between different departments using Layer 3 packet filtering.

The network is logically divided into multiple Virtual Local Area Networks (VLANs), each representing a different department within the university. Inter-VLAN routing enables communication between VLANs, while carefully designed Extended ACLs enforce departmental security requirements.

This project simulates a realistic enterprise campus network where users require different levels of access based on their organizational roles.

---

# 🎯 Objectives

The primary objectives of this project are:

- Design a secure enterprise campus network
- Implement VLAN segmentation
- Configure Inter-VLAN Routing
- Deploy Extended Access Control Lists
- Enforce firewall-like traffic filtering
- Protect sensitive departmental resources
- Allow legitimate network communication
- Demonstrate enterprise network security concepts
- Practice Cisco IOS configuration
- Improve troubleshooting and verification skills

---

# 🏛️ Network Architecture

The simulated university network consists of six independent departments.

| Department | Purpose |
|------------|----------|
| Administration | Administrative staff |
| Finance | Financial operations |
| Faculty | Teaching staff |
| Students | Student computers |
| IT | Network administrators |
| Server Farm | Centralized servers |

Each department resides in its own VLAN to achieve:

- Better security
- Reduced broadcast traffic
- Logical network separation
- Easier administration
- Improved scalability

---

# 🛡️ Security Policies

The following security requirements were implemented using Extended ACLs.

| Department | Permission |
|------------|------------|
| IT | ✅ Full unrestricted access |
| Administration | ✅ Access to all servers |
| Faculty | ❌ Cannot access Web Server |
| Faculty | ✅ Can access FTP Server |
| Students | ❌ Cannot access Finance VLAN |
| Students | ❌ Cannot access FTP Server |
| Students | ✅ Can access University Website only |

These rules simulate common enterprise security requirements where users are granted only the minimum level of access required to perform their responsibilities.

---

# 📋 ACL Design

To keep the configuration efficient and maintainable, only two Extended ACLs were created.

| ACL | Purpose |
|------|----------|
| Student ACL | Restricts student traffic according to university policy |
| Faculty ACL | Restricts faculty access to the web server while allowing FTP access |

The ACLs were strategically applied near the traffic source, minimizing unnecessary traffic across the network and following Cisco best practices.

The implemented ACLs perform Layer 3 and Layer 4 filtering by evaluating:

- Source IP address
- Destination IP address
- TCP ports
- UDP ports
- Application-specific services

This approach closely resembles the behavior of a traditional packet-filtering firewall.

---

# 🛠 Technologies Used

| Technology | Description |
|------------|-------------|
| Cisco Packet Tracer | Network simulation |
| Cisco IOS | Router and switch operating system |
| VLANs | Logical network segmentation |
| Inter-VLAN Routing | Communication between VLANs |
| Extended ACLs | Packet filtering |
| IPv4 | Addressing |
| HTTP | Web service |
| FTP | File Transfer Protocol |

---

# ✨ Project Features

### ✅ VLAN Segmentation

Separated departments into independent broadcast domains.

---

### ✅ Inter-VLAN Routing

Configured routing to allow controlled communication between VLANs.

---

### ✅ Extended Access Control Lists

Implemented packet filtering based on:

- Source
- Destination
- Protocol
- Port number

---

### ✅ Firewall-Like Security

Enforced organizational policies without dedicated firewall hardware.

---

### ✅ Web Server

Hosted a simple **Number Guessing Game** to verify HTTP connectivity.

---

### ✅ FTP Server

Configured FTP services for authorized departments.

---

### ✅ Enterprise Security

Implemented role-based access control similar to production enterprise environments.

---

# 🗺️ Network Topology

Insert your topology image below.

```markdown
## Network Topology

![Network Topology](images/topology.png)
````

---

# 🎥 Demonstration

This section can later include:

## 📹 Project Demo

* Network walkthrough
* ACL explanation
* Connectivity tests

---

## 🎮 Gameplay Demo

* Number Guessing Game
* HTTP access verification

---

## 📷 Screenshots

Suggested screenshots:

* VLAN Configuration
* Router Configuration
* ACL Configuration
* Successful Ping
* Blocked Ping
* HTTP Success
* FTP Access
* Packet Tracer Simulation Mode

---

# 📂 Repository Structure

```text
.
├── configs/
│   ├── router-config.txt
│   ├── switch-config.txt
│   └── acl-config.txt
│
├── screenshots/
│
├── topology/
│   └── topology.png
│
├── videos/
│
├── README.md
│
└── Project_Report.pdf
```

---

# ⚙️ How It Works

## 1️⃣ VLAN Creation

Each department was assigned its own VLAN.

Example:

* VLAN 10 – Administration
* VLAN 20 – Finance
* VLAN 30 – Faculty
* VLAN 40 – Students
* VLAN 50 – IT
* VLAN 60 – Server Farm

This creates isolated Layer 2 broadcast domains.

---

## 2️⃣ IP Addressing

Each VLAN uses a separate IPv4 subnet.

This allows efficient routing while maintaining logical separation between departments.

---

## 3️⃣ Inter-VLAN Routing

Router-on-a-Stick (or Layer 3 routing depending on your topology) enables communication between VLANs.

Subinterfaces were configured with:

* Encapsulation dot1Q
* Gateway IP addresses
* VLAN tagging

This allows controlled communication across departments.

---

## 4️⃣ Server Configuration

The Server Farm contains:

### Web Server

Hosts a Number Guessing Game used for connectivity verification.

### FTP Server

Provides file transfer services to authorized departments.

---

## 5️⃣ ACL Configuration

Extended ACLs inspect:

* Source IP
* Destination IP
* Protocol
* Port Number

Traffic is either:

* Permitted
* Denied

based on organizational policy.

The ACLs are placed close to the traffic source to optimize network performance.

---

## 6️⃣ Testing

Connectivity testing includes:

* Ping
* HTTP
* FTP

Each policy was verified individually.

Examples:

✅ Student → Web Server → Allowed

❌ Student → FTP Server → Blocked

❌ Student → Finance VLAN → Blocked

✅ Faculty → FTP Server → Allowed

❌ Faculty → Web Server → Blocked

✅ IT → Everywhere → Allowed

---

## 7️⃣ Verification

Verification was performed using:

* Ping tests
* Packet Tracer Simulation Mode
* Web Browser
* FTP Client
* ACL hit counters
* Cisco IOS show commands

---

# 🧪 Testing & Verification

| Test Case                | Expected Result | Status |
| ------------------------ | --------------- | ------ |
| IT → All Networks        | Allowed         | ✅      |
| Administration → Servers | Allowed         | ✅      |
| Faculty → FTP            | Allowed         | ✅      |
| Faculty → Web            | Blocked         | ✅      |
| Students → Finance       | Blocked         | ✅      |
| Students → FTP           | Blocked         | ✅      |
| Students → Website       | Allowed         | ✅      |

---

# 📚 Learning Outcomes

This project helped reinforce important networking concepts, including:

* VLAN segmentation
* Enterprise network design
* Inter-VLAN routing
* Cisco IOS configuration
* Extended ACL implementation
* Packet filtering
* Role-based network security
* Firewall policy design
* Network troubleshooting
* Traffic verification
* Secure campus networking
* Layer 2 and Layer 3 communication
* Access control best practices
* Network documentation

---

# 👥 Team Members

| Name   | Role        |
| ------ | ----------- |
| Sajjad | Team Leader |
| Qasim  | Team Member |
| Me     | Team Member |

---

# 🚀 Future Improvements

Possible enhancements include:

* Dynamic Routing (OSPF)
* Dynamic Routing (EIGRP)
* DHCP Server
* Network Address Translation (NAT)
* IPv6 Deployment
* Cisco ASA Firewall Integration
* Intrusion Detection System (IDS)
* Intrusion Prevention System (IPS)
* VPN Connectivity
* SSH Remote Management
* Syslog Server
* SNMP Monitoring
* AAA Authentication
* High Availability
* Redundant Links using EtherChannel

---

# 📝 Conclusion

This project demonstrates that Cisco Extended Access Control Lists can effectively implement firewall-like security policies in a campus network without requiring dedicated firewall hardware.

By combining VLAN segmentation, Inter-VLAN Routing, and carefully designed Extended ACLs, the network successfully enforces departmental security policies while maintaining legitimate communication between authorized users and services.

The project also provides valuable hands-on experience with Cisco networking technologies commonly used in enterprise environments, including packet filtering, role-based access control, and structured network design.

Beyond meeting the project objectives, this implementation highlights the importance of designing scalable, secure, and well-documented networks. It serves as an excellent learning platform for students seeking practical experience in enterprise networking, network security, and Cisco IOS administration.

---

# 📄 License

This project is licensed under the **MIT License**.

You are free to use, modify, and distribute this project in accordance with the terms of the MIT License.

---

# 🙏 Acknowledgements

Special thanks to:

* **Our Instructor** for guidance, mentorship, and valuable feedback throughout the project.
* **Sajjad (Team Leader)** for coordinating the implementation and overall project management.
* **Qasim** for contributing to the network design and testing.
* **All Team Members** for their collaboration, troubleshooting efforts, and commitment to successfully completing the project.

We also acknowledge Cisco Packet Tracer and the Cisco Networking Academy for providing an excellent platform for learning enterprise networking concepts.

---

<p align="center">

⭐ If you found this project useful, consider giving it a star!

</p>
```
