# local-network-scan
Scanning the local  network for open ports 
# Task 1 — Port Scan (Cyber Security Internship)

## Overview
This repository contains results and notes from a local network port scan performed as part of the Cyber Security Internship Task 1. The objective was to discover live hosts and open services on my local subnet and evaluate potential security exposure.

> **Note:** All host IPs have been redacted in this public report to preserve privacy. Where useful, `HOST_A`, `HOST_B`, etc. are used as placeholders.

---

## Environment & Tools
- **Operating System:** Kali Linux  
- **Primary tool:** Nmap (network mapper) — used to discover hosts and open ports.  
- **Optional analysis tool:** Wireshark (for packet capture & deeper traffic analysis; not uploaded due to privacy concerns).

---

## Command I Used
```bash
# Command used (example from my scan)
nmap -Pn <target-subnet> -oN port-scan-output.txt
![port scan](https://github.com/user-attachments/assets/65886c60-3d38-4861-b076-fa9aab0b3fb7)

![port scan](https://github.com/user-attachments/assets/191d0fcc-9e4b-48c0-94cc-7f01c52fad20)


