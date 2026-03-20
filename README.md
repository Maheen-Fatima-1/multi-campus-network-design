# 🎓 Multi-Campus University Network (Cisco Packet Tracer)

## 📌 Overview
This project demonstrates the design and implementation of a **multi-campus university network** using Cisco Packet Tracer.

The network consists of **6 campuses**:
- Campus A (Head Office / Data Center)
- Campus B, C, D, E, F (Regional campuses)

The goal is to build a **reliable, scalable, and secure network** where all campuses can communicate efficiently.

---

## 🧠 Key Features
- VLAN segmentation (Students, Faculty, Admin, Servers, WiFi)
- Inter-VLAN Routing using Multilayer Switch (MLS)
- RIP v2 for internal routing
- Static routing for inter-campus communication
- DHCP for automatic IP assignment
- DNS, Email, and Web server simulation
- Redundant links for fault tolerance

---

## 🌐 Network Design
- Hybrid topology
- Each campus includes:
  - Router
  - Multilayer Switch (MLS)
  - Departmental switches
  - Servers
  - Wireless Access Point

- Inter-campus connectivity:
  - All campuses connect to **Campus A (Head Office)**
  - Backup links between campuses for redundancy

---

## 🌐 IP Addressing & Subnetting

Each campus is assigned a /16 network:

- Campus A → 10.1.0.0/16  
- Campus B → 10.2.0.0/16  
- Campus C → 10.3.0.0/16  
- Campus D → 10.4.0.0/16  
- Campus E → 10.5.0.0/16  
- Campus F → 10.6.0.0/16  

### Example (Campus A VLANs)

| Department | Network | Subnet Mask |
|-----------|--------|------------|
| Students  | 10.1.0.0/22 | 255.255.252.0 |
| Faculty   | 10.1.4.0/25 | 255.255.255.128 |
| Admin     | 10.1.4.128/26 | 255.255.255.192 |
| Servers   | 10.1.4.192/29 | 255.255.255.248 |
| WiFi      | 10.1.4.224/27 | 255.255.255.224 |

- VLSM is used for efficient IP allocation based on department size.

---

## ⚙️ Key Configurations

### VLAN Configuration (MLS)
```

vlan 10
name Admin

vlan 20
name Faculty

vlan 30
name Students

vlan 99
name Servers

vlan 200
name WiFi

```

### Inter-VLAN Routing (SVI)
```

interface Vlan30
ip address 10.1.0.1 255.255.252.0
no shutdown

interface Vlan20
ip address 10.1.4.1 255.255.255.128
no shutdown

```

### Routing (RIP v2)
```

router rip
version 2
no auto-summary
network 10.0.0.0

```

### DHCP Configuration
```

ip dhcp pool STUDENTS
network 10.1.0.0 255.255.252.0
default-router 10.1.0.1
dns-server 10.1.4.195

```

---

## 🧪 Testing & Results
- Successful communication within campuses (intra-campus)
- Successful communication between campuses (inter-campus)
- Verified using:
  - Ping tests
  - Simulation mode in Cisco Packet Tracer

---

## 📷 Outputs
Screenshots are available in the `outputs/` folder:
- Network topology
- Inter-campus communication

---

## ▶️ How to Run
1. Open the `.pkt` file in Cisco Packet Tracer  
2. Switch to **Simulation Mode**  
3. Use **ping** to test connectivity between devices and campuses  

---

## 📁 Project Structure
```

multi-campus-network/
│
├── multi-campus-network.pkt
├── README.md
├── outputs/
│     ├── topology.png
│     ├── ping-test.png

```

---

## 👩‍💻 Author
**Maheen Fatima**  
BS Computer Science  

---

## 🚀 Conclusion
This project demonstrates a complete and functional **multi-campus network design** using VLANs, routing protocols, and network services.  
The implementation ensures **scalability, reliability, and efficient communication** across all campuses.
```

---