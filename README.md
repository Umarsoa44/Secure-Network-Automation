# 🔐 Secure Network Automation & Configuration Validation Platform

<p align="center">
  <img src="Assets/Terminal_output.png" alt="Platform Execution - Terminal Audit Output" width="850">
</p>

## 📌 Overview

The **Secure Network Automation & Configuration Validation Platform** is a Python-based security auditing framework designed to automate network configuration reviews, validate security policies, and identify potential misconfigurations across enterprise network infrastructure.

Built around a **Policy-as-Code architecture**, the platform separates security policy definitions from the core validation logic. This allows network engineers and security auditors to modify compliance requirements without changing the underlying application code.

The framework analyzes network device configurations, identifies security weaknesses, evaluates compliance violations, and generates structured audit reports with severity-based risk classifications.

The project demonstrates how Python automation can support network security operations, configuration management, and infrastructure compliance assessments.

## 🏗️ Core Architecture & Workflow

The platform follows a modular workflow that separates device inventory, configuration data, security policies, validation logic, and reporting.

### 1. 📋 Inventory Ingestion
Reads structured device information from `devices.csv`, identifying device names, platforms, roles, and corresponding configuration file locations.

### 2. 📂 Configuration Parsing
Loads raw network configuration files from `Data/Configs/` for analysis. These files represent device configurations collected for security assessment.

### 3. ⚙️ Policy-as-Code Engine
Retrieves security controls from `Policies/network_security_policy.json`. Compliance rules are centrally defined in JSON, allowing security requirements to be updated independently of the validation scripts.

### 4. 🔍 Compliance Auditing & Risk Scoring
Analyzes device configurations against the defined security policies, identifies non-compliant settings, and categorizes findings according to their severity:

- 🔴 HIGH – Critical security misconfigurations.
- 🟠 MEDIUM – Security weaknesses requiring attention.
- 🟡 LOW – Recommended security improvements.

### 5. 📊 Reporting & Audit Trail
Displays audit results in the terminal and generates persistent reports inside the `Reports/` directory for compliance reviews, troubleshooting, and historical tracking.

## 🚀 Key Features & Capabilities

- **⚙️ Dynamic Policy Engine:** Uses an editable JSON policy structure to manage security controls without modifying the core validation logic.

- **📊 Risk-Based Assessment:** Evaluates configuration violations and assigns severity levels to help prioritize remediation activities.

- **🌐 Multi-Device Inventory Management:** Supports structured inventory tracking for different network devices and configuration platforms.

- **🔍 Automated Configuration Auditing:** Inspects configuration files to identify insecure management services, missing security controls, and policy violations.

- **📝 Audit Report Generation:** Produces structured reports containing compliance findings and security assessment results.

- **🧪 Automated Unit Testing:** Includes a Python `unittest` suite to validate application logic and improve execution reliability.

- **🔒 Zero Third-Party Dependencies:** Uses Python's standard library, making the platform lightweight and easy to deploy.

## 🛡️ Security Policy Controls

The default policy engine evaluates network configurations against a set of foundational security controls inspired by common enterprise network security practices.

| Severity | Security Control | Validation Objective |
|---|---|---|
| 🔴 HIGH | SSH Version 2 | Checks whether secure SSH v2 management is configured. |
| 🔴 HIGH | Telnet Mitigation | Identifies insecure, unencrypted Telnet management access. |
| 🟠 MEDIUM | HTTP Management | Detects enabled HTTP management services. |
| 🟡 LOW | Password Encryption | Checks for `service password-encryption`. |
| 🟡 LOW | MOTD Banner | Validates the presence of an organizational warning banner. |

**Note:** These are baseline configuration checks, not a complete security certification. Some controls require contextual validation. For example, the presence of SSH version 2 alone does not guarantee secure SSH access, and Cisco password obfuscation is not equivalent to strong cryptographic password storage.

## 📂 Project Directory Structure

```text
Secure-Network-Automation/
│
├── 📁 Assets/
│   ├── .gitkeep
│   └── Terminal_output.png
│
├── 📁 Backups/
│   ├── .gitkeep
│   └── EDGE-RTR-02_backup.txt
│
├── 📁 Data/
│   ├── 📁 Configs/
│   │   ├── CORE-SW-02.txt
│   │   ├── DMZ-FW-02.txt
│   │   └── EDGE-RTR-02.txt
│   │
│   └── devices.csv
│
├── 📁 Policies/
│   └── network_security_policy.json
│
├── 📁 Reports/
│   └── network_security_report.txt
│
├── 📁 Scripts/
│   └── main.py
│
├── 📁 Tests/
│   └── test_validator.py
│
└── README.md
```

## 💻 Installation & Setup

### Prerequisites

- Python 3.10 or higher.
- Git.
- Windows, Linux, or macOS.
- Terminal or PowerShell.

No external Python packages are required. The project uses Python's built-in standard library.

### 1. Clone the Repository

```bash
git clone https://github.com/Umar-Farooq-Shaikh/Secure-Network-Automation.git
```

### 2. Navigate to the Project Directory

```bash
cd Secure-Network-Automation
```

### 3. Verify Python Installation

```bash
python --version
```

Ensure Python 3.10 or higher is installed.

## ▶️ Usage Guide

### 🔍 Running Configuration Audits

Execute the main validation script from the project root directory:

```bash
python Scripts/main.py
```

The application loads the device inventory, retrieves the corresponding configuration files, evaluates them against the defined security policies, and displays the audit results.

### 🧪 Executing Unit Tests

Run the automated test suite to verify the validation logic:

```bash
python -m unittest discover -s Tests -v
```

The test suite helps identify unexpected behavior and ensures that the core validation functions operate as intended.

## 📊 Output & Reporting

After executing the audit process, the platform generates two forms of output:

**1. Terminal Dashboard**

Displays the audit execution summary, device-level findings, and severity classifications directly in the terminal.

**2. Persistent Audit Report**

Saves the assessment results to:

```text
Reports/network_security_report.txt
```

The generated report provides a record of detected configuration weaknesses and can be used for further investigation and remediation planning.

## 🛣️ Future Development Roadmap

The following enhancements are planned to extend the platform towards enterprise network automation and continuous security monitoring.

- [ ] 🌐 **Live Device Connectivity:** Integrate Netmiko or NAPALM to retrieve configurations directly from network devices through secure management connections.
- [ ] 🔐 **Advanced Routing Security:** Introduce validation checks for BGP authentication, OSPF authentication, and routing security configurations.
- [ ] 🛡️ **Advanced Access Controls:** Add ACL validation, SNMP security checks, and management-plane hardening.
- [ ] 📊 **Compliance Dashboard:** Develop a web-based dashboard for visualizing device compliance and risk distribution.
- [ ] 📁 **Configuration Change Detection:** Compare current configurations against approved baselines to identify unauthorized changes and configuration drift.
- [ ] 📈 **Historical Risk Tracking:** Maintain historical audit records and track remediation progress.
- [ ] 🔄 **CI/CD Integration:** Integrate automated configuration validation into network configuration deployment workflows.

## 🎯 Learning Outcomes

This project demonstrates practical experience and learning in:

- Python-based network automation.
- Policy-as-Code architecture.
- Network configuration analysis.
- Security baseline validation.
- Risk classification and compliance auditing.
- JSON-based policy management.
- Automated testing using Python `unittest`.
- Infrastructure security and configuration management.

## 🧰 Technology Stack

| Technology | Purpose |
|---|---|
| 🐍 Python 3.10+ | Core application and validation logic |
| 📄 JSON | Security policy definitions |
| 📊 CSV | Network device inventory |
| 🧪 unittest | Automated testing |
| 🌐 Cisco IOS | Sample network configurations |
| 🖥️ CLI | Audit execution and reporting |

## 📌 Project Information

| Category | Details |
|---|---|
| Project Type | Network Security Automation |
| Architecture | Policy-as-Code |
| Language | Python |
| Dependencies | Python Standard Library |
| Environment | Cross-platform |
| Current Implementation | File-based configuration auditing |
| Development Status | Ongoing |

---

⭐ **Project Objective**

To develop a scalable foundation for automated network security auditing by combining Python programming, configuration validation, and policy-driven compliance checks.

*Developed as a hands-on portfolio project exploring network automation, infrastructure security, and security compliance engineering.*
