# OPSWAT MetaDefender Endpoint Security Policy Configuration Lab

**Enterprise endpoint security project covering policy design, agent enrolment, vulnerability reduction, removable media control, application control, patch management evidence, compliance dashboards and operational reporting.**

This repository presents a hands-on endpoint security implementation using **OPSWAT MetaDefender IT Access Platform**. The project was built from a practical lab environment and is positioned as an enterprise-style endpoint security portfolio piece, inspired by experience supporting ISP enterprise customers and working in a banking environment as a hands-on Network and Infrastructure Manager / AVP.

The aim is to show recruiters and hiring managers that the author can translate technical endpoint controls into a structured governance, risk and operational security programme.

---

## Why this project matters

Endpoint security is no longer only about installing an antivirus agent. In modern organisations, endpoints must be continuously assessed for:

- malware exposure;
- vulnerable software and critical CVEs;
- removable media risk;
- data leakage paths;
- unauthorised or high-risk applications;
- patching posture;
- device compliance;
- user behaviour and repeated threats.

This project demonstrates how an endpoint professional can design and validate these controls in a realistic SME / enterprise customer environment.

---

## Skills demonstrated

| Area | Evidence in this repository |
|---|---|
| Endpoint security engineering | MetaDefender agent enrolment, endpoint policy configuration and dashboard validation |
| Vulnerability management | CVE monitoring, CVSS-based prioritisation and remediation evidence |
| Patch management | Linux package upgrades, application version upgrades and post-remediation validation |
| Application control | High-risk/P2P application testing and uninstall/remediation workflow |
| Malware protection | Malware/threat dashboard evidence and endpoint protection interaction |
| Data protection | Removable media control and DLP-focused policy design |
| Governance and reporting | Security policy mapping, operational runbook and recruiter-facing evidence pack |
| Infrastructure/security leadership | AVP-style documentation, risk rationale and enterprise control mapping |

---

## Repository structure

```text
.
├── README.md
├── docs/
│   ├── 01-enterprise-context.md
│   ├── 02-policy-configuration-guide.md
│   ├── 03-use-cases-and-test-results.md
│   ├── 04-vulnerability-and-patch-management.md
│   ├── 05-operational-runbook.md
│   └── 06-recruiter-project-summary.md
├── diagrams/
│   ├── endpoint-security-architecture.mmd
│   └── endpoint-policy-lifecycle.mmd
├── policies/
│   ├── endpoint-policy-matrix.md
│   └── control-mapping.md
├── reports/
│   └── sample-reporting-pack.md
├── screenshots/
│   ├── selected/
│   └── raw-reference/
└── evidence/
    └── evidence-register.md
```

---

## High-level architecture

```mermaid
flowchart LR
    A[Windows Endpoint] --> B[OPSWAT MetaDefender Endpoint Agent]
    C[Kali Linux Endpoint] --> B
    D[Android / BYOD Device] --> B
    B --> E[MetaDefender IT Access Platform]
    E --> F[Endpoint Security Policies]
    E --> G[Vulnerability Assessment]
    E --> H[Patch and Remediation Tracking]
    E --> I[Threat and Malware Monitoring]
    E --> J[Compliance Reporting]
    J --> K[Security / Infrastructure Team]
    K --> L[Risk-based Remediation]
```

---

## Featured screenshots

| Evidence | Screenshot |
|---|---|
| Platform registration and onboarding | `screenshots/selected/01-platform-registration.png` |
| Endpoint dashboard overview | `screenshots/selected/02-endpoint-dashboard-overview.png` |
| Vulnerability assessment dashboard | `screenshots/selected/06-vulnerability-assessment-dashboard.png` |
| Removable media control | `screenshots/selected/13-removable-media-control.png` |
| Custom scan configuration | `screenshots/selected/14-custom-scan-settings.png` |
| Linux remediation terminal evidence | `screenshots/selected/19-linux-package-remediation-terminal.png` |
| Endpoint security score | `screenshots/selected/24-endpoint-security-score.png` |
| Windows compliance issues | `screenshots/selected/27-windows-compliance-issues.png` |

---

## Key outcomes demonstrated

- Configured endpoint security policies aligned to malware protection, vulnerability management, patching, application control and removable media governance.
- Enrolled and assessed multiple endpoint types, including Windows, Kali Linux and mobile/BYOD test devices.
- Used dashboard evidence to identify vulnerable software and endpoint compliance issues.
- Reduced Linux endpoint vulnerability exposure by upgrading outdated applications such as Firefox, PHP and Wireshark.
- Tested removable media control and documented platform behaviour across Windows and Linux endpoints.
- Created a governance-style evidence pack suitable for recruiter review, technical interviews and LinkedIn portfolio presentation.

---

## Professional positioning

This project supports the author's profile as an infrastructure and security professional with experience across:

- ISP enterprise customer support;
- banking infrastructure operations;
- network and infrastructure management;
- endpoint security policy design;
- vulnerability and patch management;
- practical SOC and security operations workflows.

The documentation is intentionally written in an enterprise-friendly style to show both hands-on implementation and management-level control ownership.

---

## Notes

This is a lab-based implementation. Screenshots and evidence were produced in a controlled virtualised environment and should be treated as portfolio evidence rather than production customer data.
