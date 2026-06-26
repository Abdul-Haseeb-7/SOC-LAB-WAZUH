# SOC-LAB-WAZUH
Security Operation Center ~SOC Lab using Wazuh SIEM for log collection ,threat detection, attack simulation, and incident responding
# 🛡️ SOC Lab with Wazuh SIEM


## 📖 Overview

This project demonstrates the implementation of a **Security Operations Center (SOC) Lab** using **Wazuh SIEM**. The lab collects and analyzes security events from both **Windows** and **Linux** endpoints, detects suspicious activity, and provides centralized monitoring for incident investigation.

The project also includes attack simulations, custom detection rules, threat hunting, and basic active response capabilities.

---

## 🎯 Objectives

* Deploy a Wazuh SIEM server
* Connect Windows and Linux endpoints
* Collect and analyze security logs
* Simulate real-world attacks using Atomic Red Team
* Create custom detection rules
* Perform threat hunting
* Configure firewall/active response
* Demonstrate incident detection and monitoring


## 🖥️ Lab Architecture

                    +--------------------+
                    |   Wazuh Server     |
                    |      (Kali)        |
                    +---------+----------+
                              |
             ------------------------------
             |                            |
             |                            |
      +------+-------+             +------+-------+
      | Windows VM   |             | Linux VM     |
      | Wazuh Agent  |             | Wazuh Agent  |
      +--------------+             +--------------+
``

---

## 🛠️ Technologies Used

* Wazuh SIEM
* Kali Linux
* Windows 10/11
* Linux (Ubuntu/Kali)
* Atomic Red Team
* Sysmon
* PowerShell
* VirtualBox / VMware



## 🚀 Features

* Centralized log collection
* Windows & Linux endpoint monitoring
* Attack simulation
* Threat detection
* Custom detection rules
* Threat hunting
* Active response
* Firewall configuration
* Security event monitoring



## 📂 Repository Structure

```
SOC-Lab-Wazuh/
│
├── docs/
├── screenshots/
├── configs/
├── rules/
├── scripts/
└── README.md
``

## 🔥 Attack Simulation

The following techniques were executed during testing:

* PowerShell Execution
* Encoded PowerShell
* Scheduled Task Creation
* Registry Persistence
* Discovery Commands
* Atomic Red Team Tests
* File Integrity Monitoring
* Firewall Testing

---

## 🛡️ Detection Engineering

Custom detection rules were created to identify:

* Suspicious PowerShell activity
* Persistence mechanisms
* Discovery commands
* Scheduled task creation
* Registry modifications
* Process execution anomalies

---

## 🔍 Threat Hunting

Threat hunting was performed by:

* Monitoring PowerShell activity
* Investigating Windows Event Logs
* Reviewing Linux audit logs
* Tracking suspicious process execution
* Analyzing generated alerts

---

## 📈 Results

* Successfully deployed Wazuh SIEM
* Connected Windows endpoint
* Connected Linux endpoint
* Generated and detected attack simulations
* Created custom detection rules
* Verified centralized logging
* Demonstrated incident monitoring

---

## 📚 Learning Outcomes

This project improved my understanding of:

* SIEM deployment
* Security monitoring
* Threat detection
* Endpoint logging
* Detection engineering
* Threat hunting
* Incident response

---

## 📜 License

This project is licensed under the MIT License.

---

## 👨‍💻 Author

**Abdul Haseeb**

Cybersecurity Student | SOC & Blue Team Enthusiast
