# 🛡️ Mini Enterprise Infrastructure deployment and SIEM installation on Azure

This project demonstrates the deployment of a **small-scale enterprise cloud infrastructure** on **Microsoft Azure** using Linux virtual machines.  
The focus is on **infrastructure deployment and basic logging only**, with the environment intentionally left **unsecured** for future attack simulation and SOC analysis.

---

## 🎯 Objectives
- Deploy a mini company infrastructure on Azure  
- Design Internal and DMZ network segmentation  
- Enable basic system and application logging  
- Centralize logs using **Wazuh SIEM**

---

## 🧱 Architecture Overview
- **Resource Group:** `Skygrid-Solutions`
- **VNet:** `Skygrid-Solutions-VNet (10.0.0.0/16)`
- **Subnets:**
  - Internal-Subnet (VM-Internal, VM-SIEM)
  - DMZ-Subnet (VM-Web)

---

## 🖥️ Virtual Machines

| VM | Role |
|--|--|
| VM-Internal-Server | FreeIPA + File Server |
| VM-Web-Server | Apache Web Server (DMZ) |
| VM-SIEM | Wazuh SIEM & Analyst Workstation |

---

## 📊 Logging
- Syslog & Authentication logs  
- Auditd (default configuration)  
- Apache access & error logs  
- Logs forwarded to **Wazuh SIEM**

---

## 🛠️ Tech Stack
- Microsoft Azure  
- Ubuntu 22.04 LTS  
- Apache Web Server  
- FreeIPA  
- Wazuh SIEM  

---

## 🔮 Future Scope
This infrastructure will be used in the **Major Project** for:
- Attack simulation  
- SOC monitoring  
- Security hardening  

---
