# 🌐 Network Topology Project (Static Routing)

## 📌 Project Overview
This project demonstrates a simple network topology using three routers and two LAN networks. The goal is to enable communication between two end devices (PC0 and PC2) located in different networks using static routing.

---

## 🖥️ Network Topology

### LAN 1 (Left Side)
- Network: 192.168.1.0/24  
- PC0 IP: 192.168.1.2  
- Gateway: 192.168.1.1  

### LAN 2 (Right Side)
- Network: 192.168.2.0/24  
- PC2 IP: 192.168.2.2  
- Gateway: 192.168.2.1  

---

## 🔗 Inter-Router Links

- Router0 ↔ Router1: 10.10.1.0/24  
- Router1 ↔ Router2: 10.10.2.0/24  

---

## ⚙️ Configuration Summary

### Router0
- g0/0 → 10.10.1.1  
- g0/1 → 192.168.1.1  
- Static Route → 192.168.2.0 via 10.10.1.2  

### Router1
- g0/0 → 10.10.1.2  
- g0/1 → 10.10.2.1  
- Static Routes:
  - 192.168.1.0 via 10.10.1.1  
  - 192.168.2.0 via 10.10.2.2  

### Router2
- g0/0 → 10.10.2.2  
- g0/1 → 192.168.2.1  
- Static Route → 192.168.1.0 via 10.10.2.1  

---

## 📡 Testing

- Command used:ping 192.168.2.2

  - Result:
✔ Successful communication between PC0 and PC2  
✔ Packets received with 0% loss  

---

## 🎯 Outcome
- Successful implementation of static routing  
- End-to-end connectivity between different networks  
- Proper configuration of routers and IP addressing  

---

## 🛠️ Tools Used
- Cisco Packet Tracer  
- Static Routing  
- IPv4 Configuration  

---

## 👩‍💻 Author
Hasnaa Montaser
