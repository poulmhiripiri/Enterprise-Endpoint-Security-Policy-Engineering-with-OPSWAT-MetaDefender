# 05 - Operational Runbook

## Purpose

This runbook defines how an endpoint/security team can operate OPSWAT MetaDefender Endpoint controls after initial implementation.

## Daily checks

- Review endpoint compliance dashboard.
- Check for new critical threats or malware detections.
- Review unmanaged or offline devices.
- Confirm any failed remediation actions.

## Weekly checks

- Review vulnerability dashboard.
- Export high-risk CVEs for remediation tracking.
- Review removable media events.
- Review application control alerts.
- Confirm scheduled scans completed successfully.
- Produce a weekly compliance snapshot.

## Monthly checks

- Review endpoint policy effectiveness.
- Update application control rules.
- Review patch exceptions.
- Review BYOD and geofencing policy.
- Confirm licence utilisation and onboarding coverage.

## Incident triage workflow

1. Alert received from dashboard or endpoint.
2. Confirm affected device, user and policy category.
3. Determine severity: malware, vulnerable software, USB, application control or compliance failure.
4. Contain endpoint if required.
5. Remediate through patch, uninstall, policy update or user action.
6. Rescan endpoint.
7. Document evidence and close.

## Escalation matrix

| Scenario | Escalation owner |
|---|---|
| Malware detected repeatedly | SOC / Security Operations |
| Critical CVE on production endpoint | Infrastructure and Vulnerability Management |
| USB policy bypass attempt | Endpoint Security / GRC |
| Unauthorised remote access tool | Security Operations and Line Manager |
| Patch failure on business-critical endpoint | Infrastructure Change Advisory Board |

## Operational KPIs

- Percentage of endpoints compliant.
- Number of endpoints with critical CVEs.
- Mean time to remediate critical vulnerabilities.
- Number of blocked removable media events.
- Number of unauthorised applications detected.
- Number of repeated malware detections.
- Agent coverage across Windows, Linux and mobile devices.
