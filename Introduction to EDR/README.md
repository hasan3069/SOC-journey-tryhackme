# Introduction to EDR

Beginner-friendly notes from the TryHackMe room **Introduction to EDR**.

## 1. What Is EDR?

**EDR** stands for **Endpoint Detection and Response**. It is a security solution that monitors endpoint devices, detects suspicious activity, and helps security teams respond to threats.

An **endpoint** is a device connected to an organisation's systems, such as a desktop, laptop, or server.

**Example:** An employee opens a malicious attachment. EDR can record the process activity, detect suspicious behaviour, alert the SOC, and help an authorised responder isolate the affected computer.

## 2. Why Do Organisations Need EDR?

Employees may work from home, travel, or connect from networks outside the organisation's office. Traditional perimeter security cannot provide all the visibility needed on those devices.

EDR agents run on endpoints and report activity to a central management console, helping the security team monitor devices wherever they are connected.

Examples of endpoint security products include Microsoft Defender for Endpoint, CrowdStrike Falcon, and SentinelOne.

### The three main pillars of EDR

| Pillar | Meaning | Example |
|---|---|---|
| Visibility | Collect detailed information about endpoint activity. | View process trees, command lines, file changes, and network connections. |
| Detection | Identify suspicious or malicious activity. | Detect an unusual process chain or match a known malicious hash. |
| Response | Take action to contain or investigate a threat. | Isolate a host, terminate a malicious process, or quarantine a file. |

### Visibility in practice

A process tree shows which process started another process. For example:

`explorer.exe → winword.exe → powershell.exe → suspicious.exe`

This chain may be suspicious because Microsoft Word normally should not need to launch PowerShell and an unknown executable. The relationship is an investigative clue, not proof of malware by itself.

EDR can also retain historical endpoint data, which helps analysts investigate what happened before an alert.

**Limitation:** EDR focuses on endpoint activity. It does not replace network monitoring, firewalls, or a SIEM.

## 3. EDR vs Traditional Antivirus

Traditional antivirus (AV) is commonly associated with identifying known malicious files through signatures. EDR provides broader endpoint visibility and focuses on behaviour, activity chains, investigation, and response.

Consider this example attack chain:

1. An employee receives a phishing email with a Word document.
2. The document contains a malicious VBA macro.
3. When opened, the macro launches PowerShell.
4. Obfuscated PowerShell downloads another payload.
5. The payload attempts to inject code into a legitimate process such as `svchost.exe`.
6. The attacker attempts to establish remote access.

A traditional signature-only antivirus might not recognise a new or modified payload. EDR can record the process relationships, command line, file activity, and network connections, then detect suspicious behaviour and provide an investigation timeline.

| Traditional AV focus | EDR capabilities |
|---|---|
| Often focuses on known malicious files and signatures. | Examines endpoint behaviour and activity chains. |
| May have limited investigation context. | Provides process, file, registry, command-line, and network telemetry. |
| Primarily blocks or removes malicious files. | Can support investigation and actions such as host isolation and process termination. |

**Important:** Modern antivirus and endpoint protection products may also include behavioural detection and response features. The comparison here is between traditional AV and a broader EDR capability set.

### Important terms

- **Phishing:** A deceptive message designed to trick someone into opening a link or attachment or sharing information.
- **VBA macro:** Code that can run inside Microsoft Office documents.
- **Obfuscation:** Making code difficult to understand or analyse.
- **Payload:** The code or program delivered to perform an action.
- **Process injection:** Placing code into another running process.
- **C2 (Command and Control):** Communication between malware and an attacker-controlled system.

## 4. How EDR Works: Agent and Console

EDR commonly has two main components.

### 4.1 EDR Agent / Sensor

The agent is installed on an endpoint. It acts like the device's eyes and ears.

It can:
- Monitor process creation and termination.
- Record file and registry activity.
- Observe network connections.
- Collect command-line and user activity.
- Perform some local detection and send telemetry or alerts to the central console.

### 4.2 EDR Console

The console is the central management system. It receives information from agents and helps connect related events.

It can:
- Collect and analyse endpoint telemetry.
- Correlate related events.
- Apply detection logic and, depending on the product, machine-learning analysis.
- Compare indicators with threat intelligence.
- Generate alerts for analysts.
- Provide investigation and response controls.

**Basic flow:**

`Endpoint + EDR Agent → Central EDR Console → Alert → SOC Investigation → Response`

### What happens when an alert is generated?

1. The SOC analyst acknowledges and prioritises the alert.
2. The analyst reviews its severity.
3. The analyst examines the related processes, files, network connections, registry changes, and other evidence.
4. The analyst decides whether the alert is a True Positive or False Positive, based on evidence.
5. If it is a genuine threat, the analyst follows the organisation's response and escalation procedures.

| Severity | General priority |
|---|---|
| Critical | Immediate attention; potentially severe or active threat. |
| High | Urgent investigation. |
| Medium | Investigate according to priority and context. |
| Low | Lower urgency, but still review as required. |
| Informational | Useful event or context; may not indicate a threat. |

A **True Positive** is an alert that correctly identifies suspicious or malicious activity. A **False Positive** is an alert incorrectly raised for benign activity.

### EDR and SIEM

A **SIEM (Security Information and Event Management)** platform collects and correlates logs from multiple sources, such as EDR, firewalls, email security, identity systems, and servers.

- **EDR:** Detailed endpoint monitoring, detection, and response.
- **SIEM:** Centralised collection, correlation, searching, and alerting across many security data sources.

EDR can work alongside firewalls, Data Loss Prevention (DLP), email security gateways, and Identity and Access Management (IAM). Integrating these sources with a SIEM gives analysts a broader view.

## 5. What Is Telemetry?

**Telemetry** is the activity data collected from endpoints by EDR agents and sent to the central console. Think of it as an endpoint's activity record or black box.

### Main types of endpoint telemetry

| Telemetry type | What it records | Example of why it matters |
|---|---|---|
| Process activity | Processes starting and stopping, including parent-child relationships. | Word launching PowerShell may be suspicious. |
| Network connections | Connections, destinations, ports, and related details. | An endpoint contacting an unusual external server may need investigation. |
| Command-line activity | Commands run through tools such as CMD or PowerShell. | An encoded or unusual PowerShell command may deserve review. |
| File and folder changes | Files created, modified, renamed, or deleted. | Many files being modified quickly may indicate ransomware activity. |
| Registry changes | Changes to Windows Registry keys and values. | Unexpected autorun changes may indicate an attempt to maintain persistence. |

### Example: connecting the telemetry

An employee opens a document. EDR records:

1. `winword.exe` starts.
2. `winword.exe` launches `powershell.exe`.
3. PowerShell runs a suspicious command.
4. A new executable is written to disk.
5. The endpoint connects to an unfamiliar external address.

One event alone may not prove an attack. Together, these events can reveal a suspicious sequence and help an analyst understand the timeline and possible root cause.

### Terms to remember

- **Data exfiltration:** Unauthorised transfer of information out of an organisation.
- **Lateral movement:** An attacker moving from one compromised system to another.
- **Persistence:** Methods used to maintain access after a system restart or user logoff.
- **Root cause:** The underlying reason or initial event that led to an incident.

A command such as `powershell.exe -ExecutionPolicy Bypass` is not automatically malicious. Analysts must inspect its parent process, command line, user, timing, destination, and surrounding activity.

## 6. Advanced Detection Techniques

EDR uses multiple detection approaches. They complement one another; no single method detects every threat.

### 6.1 Behavioural Detection

Looks at what a program does rather than checking only its file signature.

**Example:** Microsoft Word unexpectedly starts PowerShell, which then downloads and runs an executable. This process chain may match a suspicious behaviour pattern.

### 6.2 Anomaly Detection

Compares activity with an expected baseline and flags unusual behaviour.

**Example:** A process modifies an unexpected Windows autorun Registry key, even though that process normally does not make such changes.

An unusual action is not automatically malicious. Software updates and legitimate administrative work can also create anomalies.

### 6.3 IOC Matching

Compares observed Indicators of Compromise (IOCs) with known threat intelligence.

IOCs may include:
- File hashes.
- Malicious IP addresses.
- Suspicious domains.
- File paths or other known indicators.

**Example:** EDR calculates a file's hash and finds that it matches a hash associated with known malware.

IOC matching is useful for known threats, but a new threat may not yet have known indicators.

### 6.4 MITRE ATT&CK Mapping

MITRE ATT&CK is a knowledge base that describes common adversary tactics and techniques.

It helps analysts describe and classify observed attacker behaviour.

**Example:** An attacker creates a scheduled task to run malware automatically. This can relate to:
- **Tactic:** Persistence.
- **Technique:** Scheduled Task/Job.
- **Technique ID:** T1053.

Mapping activity to ATT&CK helps analysts communicate what an attacker may be trying to achieve. A mapping is an investigative classification, not proof that the whole attack occurred.

### 6.5 Machine Learning

Some EDR products use machine-learning models to identify patterns across large amounts of endpoint activity.

For example, several individually ordinary events may form a suspicious multi-stage sequence when considered together.

Machine learning can help identify previously unseen patterns, but it can also produce false positives or miss threats. Analysts must validate alerts using evidence and context.

## 7. EDR Response Capabilities

Detection identifies a possible threat. Response actions help contain it, investigate it, or remove it.

### 7.1 Isolate Host

Disconnects an affected endpoint from its normal network to reduce the chance of an attacker spreading to other systems.

Some EDR products preserve a protected management connection so the security team can continue managing the isolated device.

**SOC example:** If a laptop appears infected with ransomware, an authorised responder may isolate it while investigating.

**Caution:** Isolation can interrupt business work. Follow the organisation's incident-response procedure.

### 7.2 Terminate Process

Stops a suspicious or malicious running process.

**Example:** An analyst confirms that an unauthorised process is running and uses the approved EDR response action to stop it.

**Caution:** Do not terminate a process only because its name looks unusual. Check its path, signature, parent process, user, and business purpose.

### 7.3 Quarantine

Moves a suspicious file to a restricted location so it cannot run or be accessed normally.

After investigation, an authorised responder can decide whether to delete it or restore it if it is confirmed to be safe.

### 7.4 Remote Access / RTR

**RTR** means **Real Time Response**. It allows authorised security personnel to interact with an endpoint remotely through the EDR platform.

Depending on the product and permissions, an analyst may:
- Run approved commands.
- Collect investigation information.
- Inspect files and processes.
- Execute approved response scripts.

Remote response should be limited to authorised personnel and follow documented procedures.

### 7.5 Artefact Collection

An artefact is an item of digital evidence that can help explain an incident.

Examples include:
- Memory dumps.
- Windows event logs.
- Selected files and folders.
- Registry hives.
- Process and endpoint information.

These artefacts help investigators reconstruct what happened, build a timeline, and prepare an incident report. Evidence should be handled carefully and according to organisational procedures so its integrity is preserved.

## 8. SOC L1 Investigation Checklist

When an EDR alert appears, an L1 analyst can use this checklist, following the organisation's playbook:

1. **Understand the alert:** Read the detection name, description, severity, timestamp, and affected endpoint.
2. **Identify the endpoint and user:** Record the hostname, logged-in user, and relevant asset details.
3. **Inspect the process tree:** Identify the parent process, child processes, executable paths, and command lines.
4. **Review telemetry:** Check related file, registry, and network activity.
5. **Check threat indicators:** Review hashes, domains, and IP addresses against approved threat-intelligence sources.
6. **Build a timeline:** Connect the events and determine what happened before and after the alert.
7. **Assess the evidence:** Decide whether the activity is benign, suspicious, or a confirmed threat according to the SOC's classification process.
8. **Escalate when needed:** Escalate serious, unclear, or out-of-scope activity promptly.
9. **Document findings:** Record evidence, actions, timestamps, and the reason for the decision.
10. **Follow response procedures:** Do not isolate devices, terminate processes, or collect sensitive evidence outside your authorisation.

## 9. Quick Revision

| Term | Simple meaning |
|---|---|
| EDR | Endpoint Detection and Response |
| Endpoint | A connected device, such as a laptop or server |
| Agent / Sensor | Software on the endpoint that monitors activity |
| Console | Central system that receives and analyses endpoint data |
| Telemetry | Activity data collected from an endpoint |
| Visibility | Understanding what is happening on endpoints |
| Behavioural detection | Detecting suspicious activity by analysing behaviour |
| Anomaly detection | Finding activity that differs from the expected baseline |
| IOC matching | Comparing activity with known threat indicators |
| MITRE ATT&CK | Knowledge base of adversary tactics and techniques |
| C2 | Command and Control communication |
| RTR | Real Time Response |
| Quarantine | Restricting a suspicious file so it cannot run normally |
| Host isolation | Disconnecting an endpoint from its normal network |
| Artefact | Digital evidence used in an investigation |
| SIEM | Central platform for collecting and correlating security logs |

## 10. Key Lessons

1. EDR provides endpoint visibility, detection, and response.
2. Agents collect telemetry; the console analyses and presents it.
3. Process trees and command lines help reveal suspicious behaviour.
4. Behavioural detection can identify malicious patterns even when a file has no known signature.
5. Anomaly detection, IOC matching, ATT&CK mapping, and machine learning provide different kinds of detection support.
6. A suspicious event is not automatically proof of an attack; investigate context and evidence.
7. Host isolation, process termination, quarantine, remote access, and artefact collection are response capabilities that must be used with proper authorisation.
8. L1 analysts should document evidence, follow playbooks, and escalate serious or uncertain cases.
