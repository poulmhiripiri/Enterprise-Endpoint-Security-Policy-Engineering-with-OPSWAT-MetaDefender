# 02 - OPSWAT MetaDefender Endpoint Policy Configuration Guide

## 1. Platform registration and onboarding

The project begins with platform registration and access to OPSWAT MetaDefender IT Access Platform.

Evidence:

![Platform registration](../screenshots/selected/01-platform-registration.png)

## 2. Endpoint agent deployment

Agents were deployed to test endpoints to provide device posture, vulnerability, threat and compliance visibility.

Evidence:

![Endpoint dashboard overview](../screenshots/selected/02-endpoint-dashboard-overview.png)

## 3. Custom endpoint security policy

A custom endpoint security policy was used so controls could be tailored to a realistic organisation rather than relying only on default settings.

Policy areas configured or reviewed:

- anti-malware / advanced malware detection;
- anti-phishing;
- removable media controls;
- application control;
- vulnerability exposure monitoring;
- patch management;
- secure download;
- browser extensions;
- BYOD and mobile device policy;
- geofencing;
- reporting.

Evidence:

![Endpoint policy settings](../screenshots/selected/07-endpoint-security-policy-settings.png)

## 4. Advanced malware detection policy

The malware detection policy focused on stopping risky removable media and detecting threat activity on endpoints.

Control intent:

- block or assess removable media before access;
- reduce BadUSB-style risk;
- alert on malware detections;
- provide dashboard evidence for repeated threats.

Evidence:

![Device risk summary](../screenshots/selected/12-device-risk-compliance-summary.png)

## 5. Removable media / USB control

A key test case was to enforce removable media governance. In a banking or regulated environment, USB storage can be a major exfiltration and malware introduction path.

Policy intent:

- always block removable media, or;
- allow removable media only where no threat is found;
- report endpoint events for audit review.

Evidence:

![Removable media control](../screenshots/selected/13-removable-media-control.png)

## 6. Custom scan policy

Custom scan settings were reviewed to support periodic endpoint scanning.

Recommended enterprise approach:

- schedule full scans outside business-critical hours;
- use targeted scans for high-risk endpoints;
- ensure scanning does not disrupt production workloads;
- report scan failures and unmanaged endpoints.

Evidence:

![Custom scan settings](../screenshots/selected/14-custom-scan-settings.png)

## 7. Application control policy

Application control was used to test how unwanted or high-risk software could be identified and remediated.

Example risk category:

- P2P applications;
- remote access tools;
- unauthorised utilities;
- outdated security agents;
- unsupported software.

Evidence:

![Application control settings](../screenshots/selected/09-application-control-settings.png)

## 8. Vulnerability management policy

The vulnerability policy monitored devices with high-risk CVEs and supported remediation tracking.

Recommended rule:

- prioritise vulnerabilities with CVSS score above 7;
- prioritise known exploited vulnerabilities;
- track vulnerable products and affected endpoints;
- validate remediation with a rescan.

Evidence:

![Vulnerability assessment dashboard](../screenshots/selected/06-vulnerability-assessment-dashboard.png)

## 9. Patch management policy

Patch management was reviewed from both a technical and operational perspective.

Recommended operating model:

- test critical patches before production deployment;
- align deployment with change windows;
- track failed deployments;
- record before/after vulnerability counts;
- use dashboard evidence for governance review.

## 10. Reporting configuration

Reports were used to create an audit trail for endpoint compliance, policy enforcement and remediation.

Reporting audiences:

- endpoint/security engineers;
- SOC analysts;
- infrastructure managers;
- GRC teams;
- IT leadership.
