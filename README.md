# TryHackMe — Exploring Wazuh

Hands-on cybersecurity documentation for the **TryHackMe — Exploring Wazuh** room.

**Room:** https://tryhackme.com/room/exploringwazuh

> **Completion status: 100%**
>
> This repository contains the lab notes, security analysis, answers, and screenshot evidence collected while completing the room. Every major observation is linked to its corresponding screenshot under `evidence/`.

---

## 1. Lab Overview

**Exploring Wazuh** introduces Wazuh as a security monitoring platform and provides practical exposure to:

- Wazuh agents and endpoint inventory
- Security Configuration Assessment (SCA)
- IT Hygiene and software inventory
- Vulnerability Detection
- Security log collection
- Wazuh Discover and dashboards
- Custom log collection
- Decoders and rules
- Alert notifications
- Active Response
- YARA integration
- Cloud/security integrations
- Compliance mappings
- Osquery
- Agentless monitoring

The lab was completed in an authorized TryHackMe environment.

---

# 2. Evidence-Based Lab Walkthrough

This section follows the order of the practical work and keeps the evidence next to the observation it proves.

---

## 2.1 Lab Environment and Initial Progress

### Evidence 07 — TryHackMe Lab Environment

**File:** `evidence/07-tryhackme-lab-machine-setup.png`

![TryHackMe lab environment](evidence/07-tryhackme-lab-machine-setup.png)

### What was observed

The TryHackMe virtual environment was successfully provisioned and the lab machine was available for use.

The environment was intentionally configured for the Wazuh exercises used in the room.

---

### Evidence 08 — Initial Room Progress

**File:** `evidence/08-tryhackme-room-progress-42-percent.png`

![Initial room progress](evidence/08-tryhackme-room-progress-42-percent.png)

The room was initially at **42% progress**. This screenshot establishes the starting point of the documented practical work.

---

# 3. Endpoint Visibility and Security Assessment

## 3.1 Linux Security Configuration Assessment

### Evidence 01

**File:** `evidence/01-wazuh-linux-sca-46-percent.png`

![Linux SCA](evidence/01-wazuh-linux-sca-46-percent.png)

### Observation

The Linux endpoint was examined using Wazuh **Configuration Assessment** with:

**CIS Ubuntu Linux 24.04 LTS Benchmark v1.0.0**

| Metric | Result |
|---|---:|
| Passed | 110 |
| Failed | 127 |
| Not applicable | 42 |
| Total checks | 279 |
| Score | **46%** |

### Security Analysis

SCA compares endpoint configuration against defined security policies and benchmarks.

The **46% score** indicates that the captured Linux system had a significant number of configuration checks requiring review or remediation.

From a defensive perspective, SCA can help an analyst:

1. Identify insecure configurations.
2. Prioritize hardening work.
3. Verify compliance with a baseline.
4. Track improvements after remediation.

---

## 3.2 Windows Software Inventory / IT Hygiene

### Evidence 02

**File:** `evidence/02-wazuh-windows-it-hygiene-packages.png`

![Windows software inventory](evidence/02-wazuh-windows-it-hygiene-packages.png)

### Observation

The Windows endpoint was inspected under:

**IT Hygiene → Software → Packages**

The screenshot shows installed software including:

- Microsoft Visual C++ Redistributables
- AWS PV Drivers
- Amazon SSM Agent
- `aws-cfn-bootstrap`
- AWS Tools for Windows
- Wazuh Agent
- Notepad++ Team

The dashboard showed **9 unique packages**.

### Lab Answer

**Custom text editor installed:** `Notepad++`

### Security Analysis

Software inventory provides endpoint visibility.

For a SOC/defender, knowing what software is installed is important because it allows the team to:

- identify unauthorized software,
- identify outdated applications,
- correlate software with vulnerabilities,
- support asset management,
- prioritize remediation.

---

## 3.3 Windows Agent Details

### Evidence 03

**File:** `evidence/03-wazuh-windows-agent-overview.png`

![Windows agent details](evidence/03-wazuh-windows-agent-overview.png)

### Observed values

| Field | Value |
|---|---|
| Agent ID | `002` |
| Status | **Disconnected** |
| IP address | `10.82.99.206` |
| Wazuh version | `v4.14.3` |
| Operating system | Microsoft Windows Server 2019 Datacenter |
| Host name | `WIN-SERVER` |
| Cluster node | `node01` |
| Cores | `2` |
| Memory | `4 GB` |
| CPU | **AMD EPYC 7571** |

### Lab Answers

- **Agent status:** `Disconnected`
- **CPU:** `AMD EPYC 7571`

---

## 3.4 Wazuh Overview / Alert State

### Evidence 04

**File:** `evidence/04-wazuh-overview-dashboard-disconnected-agents.png`

![Wazuh overview](evidence/04-wazuh-overview-dashboard-disconnected-agents.png)

### Captured dashboard state

| Category | Count |
|---|---:|
| Active agents | 0 |
| Disconnected agents | 2 |
| Critical | 0 |
| High | 0 |
| Medium | 15 |
| Low | 1 |

Visible Wazuh modules included:

- Configuration Assessment
- Malware Detection
- Threat Hunting
- Vulnerability Detection
- File Integrity Monitoring
- MITRE ATT&CK
- IT Hygiene
- PCI DSS
- Docker
- Amazon Web Services

> These counts describe the captured lab state and are not permanent Wazuh values.

---

## 3.5 Windows CIS Benchmark

### Evidence 05

**File:** `evidence/05-tryhackme-windows-benchmark.png`

![Windows CIS benchmark](evidence/05-tryhackme-windows-benchmark.png)

### Observation

Policy:

**CIS Microsoft Windows Server 2019 Benchmark v2.0.0**

| Metric | Result |
|---|---:|
| Passed | 85 |
| Failed | 262 |
| Not applicable | 0 |
| Total checks | 347 |
| Score | **24%** |

### Security Analysis

The **24% score** indicates substantial hardening opportunities in the captured Windows Server configuration.

This demonstrates how Wazuh can be used to identify security configuration gaps against a standardized baseline.

---

## 3.6 Completed Initial TryHackMe Questions

### Evidence 06

**File:** `evidence/06-tryhackme-windows-agent-questions.png`

![Completed questions](evidence/06-tryhackme-windows-agent-questions.png)

The screenshot shows the following answers marked **Correct Answer**:

| Question | Answer |
|---|---|
| Status of the agents managed by Wazuh | **Disconnected** |
| CPU field value | **AMD EPYC 7571** |

---

## 3.7 Wazuh Capability Overview

### Evidence 09

**File:** `evidence/09-wazuh-overview-dashboard.png`

![Wazuh overview dashboard](evidence/09-wazuh-overview-dashboard.png)

The overview demonstrates the breadth of Wazuh functionality.

### Endpoint Security

- Configuration Assessment
- Malware Detection
- File Integrity Monitoring

### Threat Detection / Intelligence

- Threat Hunting
- Vulnerability Detection
- MITRE ATT&CK

### Security / Compliance

- IT Hygiene
- PCI DSS

### Cloud / Infrastructure

- Docker
- Amazon Web Services

---

# 4. Task 5 — Vulnerability Detection

## 4.1 Task 5 Answers

### Evidence 10

**File:** `evidence/10-task5-vulnerability-detection-answers.png`

![Task 5 answers](evidence/10-task5-vulnerability-detection-answers.png)

### Completed answers

| Question | Answer |
|---|---|
| Latest Notepad++ vulnerability on the Windows agent | **CVE-2026-25926** |
| Earliest critical vulnerability on the Linux agent | **CVE-2021-3773** |

Both answers are shown as **Correct Answer**.

---

## 4.2 Linux Critical Vulnerabilities

### Evidence 11

**File:** `evidence/11-linux-critical-vulnerabilities.png`

![Linux critical vulnerabilities](evidence/11-linux-critical-vulnerabilities.png)

The Wazuh vulnerability inventory was filtered for the Linux agent and critical vulnerabilities.

The captured results include:

- `CVE-2024-56180`
- `CVE-2025-27558`
- `CVE-2021-3773`

The affected package shown is:

`linux-aws`

### Security Analysis

This demonstrates how Wazuh can associate installed packages with known vulnerabilities and expose:

- package name,
- package version,
- vulnerability description,
- severity,
- CVE identifier.

This is useful for vulnerability triage and remediation prioritization.

---

## 4.3 Windows Notepad++ Vulnerabilities

### Evidence 12

**File:** `evidence/12-windows-notepad-vulnerabilities.png`

![Windows Notepad++ vulnerabilities](evidence/12-windows-notepad-vulnerabilities.png)

The Windows agent was filtered for:

`package.name: Notepad++ (64-bit x64)`

The captured results included:

- `CVE-2025-15556`
- `CVE-2023-40031`
- `CVE-2022-32168`
- `CVE-2026-25926`

The installed package version shown was:

`8.4`

### Security Analysis

The practical workflow demonstrated here is:

```text
Software Inventory
      ↓
Installed Package + Version
      ↓
Vulnerability Detection
      ↓
CVE Identification
      ↓
Severity / Risk Review
      ↓
Remediation
```

This is directly relevant to vulnerability management in a SOC or security operations environment.

---

## 4.4 Task 5 Completion

### Evidence 13

**File:** `evidence/13-task5-completed-and-room-progress-57-percent.png`

![Task 5 completion](evidence/13-task5-completed-and-room-progress-57-percent.png)

Task 5 was completed successfully and the room showed **57% progress** at this stage.

---

# 5. Task 6 — Logging and Reporting

## 5.1 Wazuh Discover

### Evidence 14

**File:** `evidence/14-task6-logging-and-reporting.png`

![Task 6 logging](evidence/14-task6-logging-and-reporting.png)

Task 6 introduced Wazuh **Discover** for searching and investigating collected events.

The task demonstrated an SSH-related search using:

```text
decoder.name: sshd
```

with the time range:

```text
Last 5 years
```

### What this demonstrates

- Searching raw security events
- Filtering events using fields
- Investigating authentication activity
- Expanding individual events
- Preparing event data for visualization
- Building dashboards from collected telemetry

---

## 5.2 Task 6 Investigation Results

### Evidence 15

**File:** `evidence/15-task6-answers.png`

![Task 6 answers](evidence/15-task6-answers.png)

### Completed answers

| Question | Answer |
|---|---|
| Threat name of detected malware | **Trojan:Win32/CobaltStrike.PU!MTB** |
| Total events on the Demo Dashboard | **5495** |

Both answers are shown as **Correct Answer**.

### SOC Analysis

This task demonstrates a basic investigation workflow:

```text
Event Search
    ↓
Filtering
    ↓
Event Analysis
    ↓
Visualization
    ↓
Dashboard Reporting
```

---

# 6. Task 7 — Custom Log Collection

## 6.1 Agent Configuration

### Evidence 16

**File:** `evidence/16-task7-custom-log-collection.png`

![Task 7 custom log collection](evidence/16-task7-custom-log-collection.png)

Task 7 demonstrates configuring Wazuh to collect additional log sources.

The task shows an example configuration for Windows Sysmon:

```xml
<localfile os="Windows">
    <location>Microsoft-Windows-Sysmon/Operational</location>
    <log_format>eventchannel</log_format>
</localfile>
```

### Security Analysis

Custom log collection allows a SOC team to collect telemetry that is important to its environment.

Examples demonstrated by the lab include:

- Linux authentication logs
- Windows Defender events
- Windows Sysmon events
- Application logs

This improves visibility and gives detection rules more security telemetry to work with.

---

## 6.2 Alert Notifications

### Evidence 17

**File:** `evidence/17-task7-alert-notifications-answers.png`

![Task 7 alert notifications](evidence/17-task7-alert-notifications-answers.png)

The task demonstrates notification channels including:

- Slack
- Chime
- Microsoft Teams
- Custom webhook
- Email
- Amazon SNS

The example alert condition shown is:

```text
rule.level >= 12
```

### Task 7 Answers

| Question | Answer |
|---|---|
| Wazuh element that extracts fields from raw logs | **Decoder** |
| More critical: rule level 10 or 15 | **15** |

Both answers are shown as **Correct Answer**.

### SOC workflow

```text
Raw Log
   ↓
Decoder
   ↓
Rule Matching
   ↓
Alert
   ↓
Notification
```

---

# 7. Task 8 — Unique Wazuh Features

## 7.1 Core and Advanced Features

### Evidence 18

**File:** `evidence/18-task8-unique-wazuh-features.png`

![Task 8 Wazuh features](evidence/18-task8-unique-wazuh-features.png)

The task reviewed Wazuh capabilities including:

### IT / GRC

- Vulnerability Detection
- Configuration Assessment
- IT Hygiene

### SIEM

- Decoders and Rules
- Discover and Dashboards

### Active Response

Wazuh Active Response can send response commands to an agent when configured events trigger the response mechanism.

Examples shown in the lab include:

- Running a script
- Deleting a file
- Blocking a network connection

### YARA

The task also demonstrates a YARA-related workflow in which YARA events can be processed by Wazuh and generate alerts.

---

## 7.2 Additional Wazuh Features

### Evidence 19

**File:** `evidence/19-task8-additional-features.png`

![Additional Wazuh features](evidence/19-task8-additional-features.png)

| Feature | Purpose demonstrated in the lab |
|---|---|
| Cloud Security | Log collection/integration for AWS, Azure, M365 and GitHub |
| Compliance Mappings | Mapping events to frameworks such as MITRE ATT&CK and PCI DSS |
| Osquery Integration | Running queries on agents for custom IT/SOC checks |
| Agentless Monitoring | Monitoring selected systems through methods such as SSH without a standard agent |

### Security Analysis

These features show that Wazuh can be used for more than basic endpoint alerting. It can combine endpoint visibility, vulnerability information, configuration assessment, log monitoring, compliance context and response capabilities.

---

# 8. Task 9 — Conclusion and 100% Completion

## 8.1 Final Room Completion

### Evidence 20

**File:** `evidence/20-task9-conclusion-room-completed.png`

![Room completed](evidence/20-task9-conclusion-room-completed.png)

The final screenshot shows:

**Room completed: 100%**

Task 9 is marked completed.

The conclusion also demonstrates Wazuh's Sample Data functionality, including datasets for:

- Security information
- Malware detection
- Threat detection and response
- System inventory
- Vulnerability detection

---

# 9. Final Lab Results

The complete room was successfully completed at **100%**.

## Key findings

| Area | Finding |
|---|---|
| Linux CIS score | **46%** |
| Windows Server 2019 CIS score | **24%** |
| Windows custom text editor | **Notepad++** |
| Notepad++ installed version | **8.4** |
| Latest Notepad++ CVE found in lab | **CVE-2026-25926** |
| Earliest critical Linux CVE found in lab | **CVE-2021-3773** |
| Detected malware | **Trojan:Win32/CobaltStrike.PU!MTB** |
| Demo Dashboard events | **5495** |
| Raw-log parsing component | **Decoder** |
| More critical rule level | **15** |
| Final room status | **100% completed** |

---

# 10. SOC Analyst Perspective

The room demonstrates a practical defensive workflow rather than only learning Wazuh's interface.

## 10.1 Asset Visibility

Identify:

- agents,
- operating systems,
- hardware,
- installed software.

## 10.2 Security Posture

Use SCA to identify configuration weaknesses against a benchmark.

## 10.3 Vulnerability Management

Use software inventory and CVE information to identify potentially vulnerable software.

## 10.4 Log Collection

Collect authentication, security, application and custom telemetry.

## 10.5 Detection

Use decoders and rules to turn raw logs into security alerts.

## 10.6 Investigation

Use Discover, queries, filters and time ranges to investigate events.

## 10.7 Reporting

Use visualizations and dashboards to summarize security activity.

## 10.8 Response

Use alert notifications and Active Response to support defensive action.

### Overall SOC workflow

```text
Endpoint
   ↓
Wazuh Agent
   ↓
Inventory + Logs
   ↓
Decoders
   ↓
Rules
   ↓
Alerts
   ↓
Investigation
   ↓
Dashboard / Reporting
   ↓
Notification
   ↓
Response / Remediation
```

---

# 11. Skills Demonstrated

Through this room, the following practical skills were demonstrated:

- Wazuh dashboard navigation
- Wazuh agent management
- Endpoint inventory
- Software inventory
- IT Hygiene
- CIS Security Configuration Assessment
- Configuration hardening analysis
- Vulnerability Detection
- CVE identification
- Vulnerability severity review
- Log collection
- SSH event investigation
- Windows Defender event analysis
- Wazuh Discover
- Visualization and dashboards
- Custom log collection
- Wazuh decoders
- Wazuh rules
- Alert notifications
- Active Response concepts
- YARA integration concepts
- Cloud security integrations
- Compliance mappings
- Osquery
- Agentless monitoring
- Security evidence collection
- Technical cybersecurity documentation

---

# 12. Evidence Directory

All supplied screenshots are retained under `evidence/`.

```text
evidence/
├── 01-wazuh-linux-sca-46-percent.png
├── 02-wazuh-windows-it-hygiene-packages.png
├── 03-wazuh-windows-agent-overview.png
├── 04-wazuh-overview-dashboard-disconnected-agents.png
├── 05-tryhackme-windows-benchmark.png
├── 06-tryhackme-windows-agent-questions.png
├── 07-tryhackme-lab-machine-setup.png
├── 08-tryhackme-room-progress-42-percent.png
├── 09-wazuh-overview-dashboard.png
├── 10-task5-vulnerability-detection-answers.png
├── 11-linux-critical-vulnerabilities.png
├── 12-windows-notepad-vulnerabilities.png
├── 13-task5-completed-and-room-progress-57-percent.png
├── 14-task6-logging-and-reporting.png
├── 15-task6-answers.png
├── 16-task7-custom-log-collection.png
├── 17-task7-alert-notifications-answers.png
├── 18-task8-unique-wazuh-features.png
├── 19-task8-additional-features.png
├── 20-task9-conclusion-room-completed.png
└── README.md
```

Each numbered screenshot is referenced directly in the relevant section above.

---

# 13. What This Lab Added to My Cybersecurity Learning

This lab connected several SOC concepts into one practical platform:

```text
Asset Management
      +
Configuration Assessment
      +
Vulnerability Management
      +
Log Management
      +
Detection Engineering
      +
Alerting
      +
Investigation
      +
Response
```

The most important takeaway is that a SOC analyst needs to connect these areas rather than treat them as separate tools or isolated tasks.

---

# 14. References

- TryHackMe — Exploring Wazuh: https://tryhackme.com/room/exploringwazuh
- Wazuh Documentation: https://documentation.wazuh.com/current/
- Wazuh User Manual: https://documentation.wazuh.com/current/user-manual/
- Wazuh Documentation Repository: https://github.com/wazuh/wazuh-documentation

---

# 15. Disclaimer

This repository is for cybersecurity learning and portfolio documentation.

All practical work documented here was performed in the authorized TryHackMe training environment. No unauthorized systems were targeted.
