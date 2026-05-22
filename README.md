# Governance, Risk & Compliance (GRC) Lab

## Overview
This project simulates a small Governance, Risk & Compliance (GRC) environment focused on vulnerability management, risk assessment, and security policies aligned with ISO 27001 principles.

The objective of this lab is to demonstrate practical knowledge of:
- Risk analysis and risk registers
- Asset inventory and criticality classification
- Vulnerability management processes
- Security policy documentation
- Basic ISO 27001 Annex A controls mapping

The lab is based on a small Active Directory home environment used in previous cybersecurity projects.

---

## Lab Environment

| Asset | IP Address | Role |
|-------|------------|------|
| DC01 | 192.168.100.50 | Domain Controller |
| WIN10-CLIENT | 192.168.100.30 | Workstation |
| Kali | 192.168.100.10 | Security Testing |

---

## Repository Structure

```text
governance-risk-compliance/
├── README.md
├── assets/
│   └── asset-inventory.csv
├── policies/
│   ├── password-policy.md
│   ├── access-control-policy.md
│   ├── vulnerability-management-policy.md
│   └── iso-mapping.md
├── risk-assessment/
│   ├── risk-matrix.md
│   └── risk-register.csv
├── vulnerability-management/
│   ├── nessus-scan-summary.md
│   └── remediation-plan.md
└── screenshots/
```

---

## Key Documents

### Asset Inventory (`assets/asset-inventory.csv`)
Contains a list of critical assets including:
- Asset name
- Owner
- Role
- IP address
- Criticality level

### Policies (`policies/`)
This folder contains several basic security policies:

#### Password Policy
- Password length and complexity requirements
- Expiration and lockout settings

#### Access Control Policy
- Least privilege principle
- User account separation
- Administrative account usage

#### Vulnerability Management Policy
- Scan frequency
- Risk prioritization
- Remediation SLAs

#### ISO 27001 Mapping
Maps implemented policies to ISO 27001:2022 Annex A controls.

---

## Risk Assessment (`risk-assessment/`)

### Risk Matrix
Defines risk severity based on:
- Likelihood
- Impact

Risk levels:
- Critical
- High
- Medium
- Low

### Risk Register
Includes identified risks such as:
- Weak passwords
- Kerberoasting exposure
- Missing security updates
- Legacy protocols

Each risk contains:
- Description
- Affected assets
- Risk score
- Existing controls
- Proposed remediation
- Owner
- Due date

---

## Vulnerability Management (`vulnerability-management/`)

### Nessus Scan Summary
Simulated vulnerability scan findings from the lab environment, including:
- SMB signing disabled
- Weak password exposure
- Missing Windows updates
- Deprecated TLS protocols

### Remediation Plan
Tracks remediation actions with:
- Severity
- Asset affected
- Recommended fix
- Responsible owner
- Deadline
- Current status

---

## Screenshots

Example evidence stored inside the `screenshots/` folder:
- `01_nessus_scan.png`
- `02_risk_matrix.png`

---

## Skills Demonstrated

- Asset inventory management
- Risk analysis and scoring
- Vulnerability management workflows
- Security policy creation
- ISO 27001 aligned documentation
- Basic governance and compliance processes
- Remediation tracking and prioritization

---

## Tools Used

- Microsoft Excel / CSV
- Markdown documentation
- Nessus Essentials (optional)
- GitHub
- Active Directory lab environment

---

## Conclusion

This project demonstrates how technical vulnerabilities can be translated into business risks and managed through structured security processes.

The lab focuses on practical governance, risk, and compliance tasks commonly performed in junior cybersecurity, auditing, SOC governance, and ISO 27001 related roles.

---

## References

- ISO 27001:2022 Annex A Controls
- MITRE ATT&CK T1558.003 – Kerberoasting
- NIST Risk Management Framework
