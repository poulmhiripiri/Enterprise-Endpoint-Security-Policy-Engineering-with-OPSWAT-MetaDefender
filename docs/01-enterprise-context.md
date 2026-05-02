# 01 - Enterprise Context

## Background

This project was designed from the perspective of an endpoint professional supporting SME and enterprise-style environments. The approach reflects real operational experience from ISP enterprise customer support and banking infrastructure operations, where endpoint compromise, unmanaged software, removable media and delayed patching can create material business risk.

The author has worked in environments where network availability, infrastructure resilience, security governance and compliance expectations are critical. This lab therefore avoids presenting OPSWAT MetaDefender as just another tool installation. Instead, it presents the platform as part of a broader endpoint security operating model.

## Business problem

Organisations often struggle with the following endpoint challenges:

- unmanaged devices connecting to internal resources;
- outdated applications with known exploitable vulnerabilities;
- weak removable media governance;
- users installing unauthorised tools;
- delayed patching due to operational change windows;
- limited evidence for compliance reporting;
- poor visibility across Windows, Linux and BYOD devices.

## Security objective

The objective is to configure and validate OPSWAT MetaDefender IT Access Platform controls that help an organisation improve endpoint security posture by combining prevention, detection, assessment and reporting.

## Target environment

The lab simulates a mixed estate:

| Endpoint type | Purpose |
|---|---|
| Windows endpoint | Main enterprise workstation / server-style test device |
| Kali Linux endpoint | Linux endpoint vulnerability and package remediation testing |
| Android/BYOD device | Mobile/BYOD enrolment and posture visibility |
| USB removable media | Removable media policy and DLP-oriented test case |

## Enterprise security principles applied

1. **Risk-based prioritisation** - focus on CVSS > 7, known exploitable vulnerabilities and repeated threats.
2. **Defence in depth** - combine endpoint policies with vulnerability assessment, patching, malware detection and application control.
3. **Evidence-based reporting** - use screenshots and dashboard evidence to support compliance and operational review.
4. **Policy before technology** - align tool settings with organisational policy on USB, BYOD, patching and application control.
5. **Operational realism** - recognise that production patches may require testing and maintenance windows before deployment.
