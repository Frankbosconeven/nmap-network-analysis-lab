# 🛡️ Nmap & Network Traffic Analysis Practical Lab

**Author:** Seth Abbey  
**Course:** Cybersecurity  
**Lab Type:** Practical / Educational  

---

## 📌 Introduction
This practical lab focuses on network reconnaissance, service enumeration, and traffic analysis using Nmap, SMB tools, Tcpdump, and Wireshark. All activities were performed in a controlled lab environment for learning purposes.

---

## 🎯 Objectives
- Discover live hosts on a local network
- Identify open ports and services
- Perform OS detection and aggressive scanning
- Enumerate SMB shares
- Capture and analyze network traffic

---

## 🧰 Tools Used
- Nmap
- SMB Client
- Tcpdump
- Wireshark
- Linux Networking Utilities

---

## 🔍 Commands Used & Explanation

### Host Discovery
```bash
nmap -sn 10.6.6.0/24
