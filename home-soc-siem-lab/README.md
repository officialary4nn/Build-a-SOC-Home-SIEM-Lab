# Home SOC SIEM Lab Setup

## 📌 Project Overview
This project documents the setup of a home-based Security Operations 
Center (SOC) lab. The goal was to build a working log collection and 
monitoring pipeline using Splunk, similar to what a SOC L1 analyst 
works with in a real environment.

## 🏗️ Lab Architecture

Host: Windows 11
│
├── VM1: Ubuntu Server → Splunk Enterprise (SIEM / Indexer)
├── VM2: Windows 10 → Splunk Universal Forwarder (Monitored Endpoint)
└── VM3: Kali Linux → Attacker machine (for future detection projects)

## 🛠️ Tools & Technologies
- Splunk Enterprise
- Splunk Universal Forwarder
- VirtualBox / VMware
- Windows 10, Ubuntu Server, Kali Linux

## ⚙️ Setup Steps

1. Created 3 virtual machines (Ubuntu Server, Windows 10, Kali Linux)
2. Configured networking so all VMs could communicate
3. Installed Splunk Enterprise on Ubuntu Server
4. Configured Splunk to receive forwarded data on port 9997
5. Installed Splunk Universal Forwarder on Windows 10
6. Configured `inputs.conf` to forward Windows Security Event Logs

## ✅ Verification

Search query used to confirm pipeline:
```spl
index=wineventlog EventCode=4625
```

Result: Failed login events were received in Splunk, correctly showing 
the source computer name, IP address, and matching the number of 
login attempts made.

## 📷 Screenshots
See `/screenshots` folder for setup proof.

## 🎯 Key Learning
- How Splunk Universal Forwarder collects and ships Windows Event Logs
- How to configure a receiving indexer
- Basics of Windows Security Event IDs (4624 - success, 4625 - failure)
- Fundamentals of SIEM data pipelines used in real SOC environments

## ⚠️ Disclaimer
This lab was built entirely in an isolated home environment for 
educational purposes only.