# ACO804: Securing Cloud Environments

[![Azure](https://img.shields.io/badge/azure-%230072C6.svg?style=for-the-badge&logo=microsoftazure&logoColor=white)](https://azure.microsoft.com/)
[![CyberSecurity](https://img.shields.io/badge/CyberSecurity-Security-red.svg?style=for-the-badge)](https://www.nist.gov/cyberframework)
[![Cloud Security](https://img.shields.io/badge/Cloud%20Security-Zero%20Trust-blue.svg?style=for-the-badge)]()

## 📌 Project Overview
This repository contains my final capstone project and technical report for the **ACO804: Securing Cloud Environments** curriculum. It documents a comprehensive series of hands-on security operations, auditing, and threat-hunting deployments within a Microsoft Azure environment.

Using an Azure for Students subscription, this project demonstrates practical enforcement of the **Shared Responsibility Model** and **Zero-Trust Architecture**, emphasizing enterprise-grade security controls while adhering to strict FinOps / cost-control budgets.

## 🏢 Architecture & Capstone
The culmination of this curriculum is a **Secure Mini Azure Landing Zone Blueprint**. This architecture acts as a baseline for a secure SOC sandbox environment.
* **Network Security**: VNet with Management and Application Subnets isolated via NSG firewalls blocking public management ports (SSH 22 / RDP 3389).
* **Data Protection**: Storage Accounts with public blob access disabled, HTTPS transit enforced, and TLS 1.2 minimums mandated.
* **Secrets Management**: Azure Key Vault deployed under the Azure RBAC model with soft-delete and purge protection enabled.
* **Monitoring & Logging**: Activity logs streamed to a central Log Analytics Workspace, monitored continuously by Microsoft Defender for Cloud CSPM.

## 🛠️ Key Security Controls Implemented

### 1. Identity Governance & IAM
* Transitioned administrative accounts from broad-standing Owner roles to specific, time-bound Least Privilege scopes.
* Addressed risks of over-privileged standing access and dangerous scope inheritance.

### 2. Data Security & Storage Hardening
* Hardened Azure Storage services by disabling anonymous access.
* Enforced zero-trust data-in-transit controls by mandating HTTPS-only transit and TLS 1.2 minimums.

### 3. Network Security & Perimeter Defense
* Created network perimeters using Azure Virtual Networks (VNets) and Network Security Groups (NSGs).
* Developed custom rules explicitly denying management ports to the general internet to prevent brute-force and dictionary attacks.

### 4. Monitoring, Compliance & Threat Hunting
* Audited baseline configurations using **Microsoft Defender for Cloud (CSPM)**.
* Enforced structural tagging guardrails and organizational compliance baselines via **Azure Policy**.
* Hunted for unauthorized access and untracked firewall modifications using **Kusto Query Language (KQL)** against Azure Activity Logs.

### 5. Secrets Management
* Centralized application secret handling within **Azure Key Vault**.
* Eliminated hardcoded secrets in deployment code using secure Azure RBAC permission models.

## 📑 Lab Modules Covered
The technical report details the findings, risk impact assessments, and remediations for the following labs:
- **Lab 0**: Azure for Students Activation and Cost-Control Baseline
- **Lab 1**: Azure Resource Group, Tags, and Governance Hygiene
- **Lab 2**: Azure IAM and RBAC Review
- **Lab 3**: Secure Azure Storage Account Configuration
- **Lab 4**: Virtual Network and NSG Security Baseline
- **Lab 5**: Safe Linux VM Deployment and Hardening Drill
- **Lab 6**: Azure Activity Log Investigation
- **Lab 7**: Defender for Cloud Foundational Posture Review
- **Lab 8**: Azure Policy Guardrail for Student Environments
- **Lab 9**: Key Vault and Secret Handling Discipline
- **Lab 10**: Capstone: Secure Azure Mini Landing Zone Blueprint

## 📜 Repository Contents
* **`ACO804_Final_Chizaram Prince Azubuike-1-1.pdf`**: The complete technical lab report containing step-by-step methodologies, findings, risk registers, and remediation steps.
* **`ACO804_Securing_Cloud_Environments_Azure_Updated_Package`**: Supplemental lab resources, Azure Bicep templates, Azure Policy definitions, and KQL scripts used throughout the course.
* **`LBA Screenshots/`**: Documentation and evidence of deployments and configurations.

## 👤 Author
**Chizaram Prince Azubuike**
- Cloud Security & Cybersecurity Analyst

---
*This portfolio project demonstrates adherence to the Microsoft Cloud Security Benchmark (MCSB) and the NIST Cybersecurity Framework (CSF) 2.0, proving operational readiness for cloud threat mitigation.*
