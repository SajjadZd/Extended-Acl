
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
