# 03 - Use Cases and Test Results

## Use Case 1 - Removable media control on Windows endpoint

### Objective

Validate whether OPSWAT MetaDefender can detect and enforce removable media policy on a Windows endpoint.

### Expected outcome

The USB device should be detected and policy should control whether it is blocked, scanned or allowed.

### Evidence

![Removable media control](../screenshots/selected/13-removable-media-control.png)

### Result

The removable media event was visible from the platform and endpoint. This confirms that endpoint policy enforcement can be used to reduce USB-related malware and data loss risk.

### Enterprise interpretation

In a banking or regulated environment, this control supports:

- prevention of unauthorised data transfer;
- reduction of malware introduction via USB;
- endpoint compliance evidence;
- auditability for security operations.

---

## Use Case 2 - Linux endpoint enrolment and vulnerability assessment

### Objective

Validate endpoint posture visibility on a Kali Linux endpoint.

### Evidence

![Kali Linux enrolment](../screenshots/selected/20-kali-linux-agent-enrolment.png)

### Result

The Linux endpoint was enrolled and vulnerabilities were visible on the dashboard.

### Enterprise interpretation

Linux endpoints are commonly used by administrators, developers, security teams and infrastructure engineers. They should be included in endpoint visibility and vulnerability management scope rather than treated as exceptions.

---

## Use Case 3 - Vulnerability exposure monitoring

### Objective

Track critical and high-risk CVEs affecting enrolled devices.

### Evidence

![Vulnerability details](../screenshots/selected/26-vulnerability-details-view.png)

### Result

The dashboard showed affected devices and vulnerability details for remediation planning.

### Enterprise interpretation

This supports vulnerability lifecycle management:

1. identify affected endpoint;
2. assess severity and exploitability;
3. assign remediation owner;
4. patch or remove vulnerable application;
5. rescan and confirm reduced exposure.

---

## Use Case 4 - Application control and unwanted application testing

### Objective

Test the detection and handling of unwanted or high-risk applications.

### Evidence

![P2P application test](../screenshots/selected/22-p2p-application-install-test.png)

### Result

The test demonstrated how application control can be used to identify software that may violate acceptable use or security policy.

### Enterprise interpretation

Application control is useful for:

- reducing unapproved software risk;
- managing P2P and remote access tools;
- enforcing corporate standards;
- supporting incident investigations.

---

## Use Case 5 - Malware/threat monitoring

### Objective

Validate threat visibility from endpoint and dashboard perspectives.

### Evidence

![Endpoint protection threat view](../screenshots/selected/21-endpoint-protection-blocking-malware.png)

### Result

The lab captured endpoint protection behaviour and dashboard evidence of threats or blocked activity.

### Enterprise interpretation

Threat events should be triaged using a SOC-style process:

- confirm affected endpoint;
- review user and application context;
- isolate if required;
- remove threat;
- validate policy and detection coverage;
- document the incident and lessons learned.
