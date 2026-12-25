# SOC Metrics and Objectives

Beginner-friendly notes from the TryHackMe room **SOC Metrics and Objectives**.

## 1. Main Goal of a SOC

A Security Operations Center (SOC) protects an organisation's digital assets by maintaining the CIA Triad:

| Principle | Meaning | Example |
|---|---|---|
| Confidentiality | Only authorised people can access information. | Prevent unauthorised access to employee records. |
| Integrity | Information remains accurate and is not changed without authorisation. | Prevent unauthorised modification of financial records. |
| Availability | Systems and data remain accessible when needed. | Keep business servers available. |

A SOC develops detection rules, receives alerts, investigates and triages them, and responds to security incidents. L1 analysts investigate alerts and reliably escalate genuine or uncertain threats to L2 according to SOC procedures.

## 2. Four Basic SOC Metrics

### 2.1 Alerts Count (AC)

**Meaning:** Total number of alerts received during a specific period.

`AC = Total count of alerts received`

A very high alert count can overwhelm analysts and hide genuine threats in alert noise. A very low count can also be concerning: log collection, SIEM monitoring, or detection rules may have stopped working.

The room gives **5–30 alerts per day per L1 analyst** as a general benchmark. This is not a universal industry standard; appropriate workload depends on the organisation, alert complexity, and shift.

### 2.2 False Positive Rate (FPR)

**Meaning:** Percentage of alerts that turn out to be harmless or incorrectly triggered.

`FPR = (False Positive Alerts / Total Alerts) × 100`

Example: 75 of 80 alerts are False Positives.

`FPR = (75 / 80) × 100 = 93.75%`

A high FPR creates alert noise, wastes analyst time, and can cause alert fatigue. The room describes 0% as an ideal but practically unachievable target and 80% or higher as a serious warning sign.

**False Positive Remediation** means reducing unnecessary alerts by carefully tuning detection rules and security tools. Do not exclude activity blindly; ensure legitimate activity is distinguished from suspicious behaviour.

### 2.3 Alert Escalation Rate (AER)

**Meaning:** Percentage of all alerts escalated by L1 to L2.

`AER = (Escalated Alerts / Total Alerts) × 100`

Example: 20 of 100 alerts are escalated.

`AER = (20 / 100) × 100 = 20%`

The room suggests aiming below 50%, ideally below 20%. A low rate is not automatically good: analysts must still escalate serious or unclear cases. Escalation quality matters, not just the percentage.

### 2.4 Threat Detection Rate (TDR)

**Meaning:** Percentage of actual threats detected by the SOC.

`TDR = (Detected Threats / Total Actual Threats) × 100`

Example: The SOC detects 4 out of 6 attacks.

`TDR = (4 / 6) × 100 = 66.67%`

A missed threat may lead to ransomware, unauthorised access, or data exfiltration. The room presents 100% as the target, although perfect detection is difficult in real environments because some activity may not be visible to monitoring tools.

### Metric comparison

| Metric | Measures | Room guidance |
|---|---|---|
| Alerts Count | SOC workload | 5–30 per day per L1 analyst (general benchmark) |
| FPR | Level of alert noise | 80% or higher is a serious problem |
| AER | How often L1 escalates alerts | Below 50%, ideally below 20% |
| TDR | Threat detection reliability | Aim for 100% |

### FPR practice question

**Question:** What is the FPR if only 10 out of 50 alerts appear to be real threats?

False Positives = 50 − 10 = 40.

`FPR = (40 / 50) × 100 = 80%`

**Answer: 80%.**

## 3. Service Level Agreements (SLAs)

An alert by itself does not stop an attack. The SOC must detect the activity, acknowledge the alert, investigate it, and respond in time.

A **Service Level Agreement (SLA)** is a formal agreement defining expected service levels and time targets. It may be agreed between an internal SOC and company management, or between a Managed Security Service Provider (MSSP) and its customer.

Common SOC SLA measures include:

| Metric | Common room SLA | Meaning |
|---|---:|---|
| SOC Team Availability | 24/7 (or another agreed schedule such as 8/5) | When the SOC is staffed and monitoring |
| MTTD | 5 minutes | Average time from attack occurrence to detection by SOC tools |
| MTTA | 10 minutes | Average time from alert arrival until L1 acknowledges it and starts triage |
| MTTR | 60 minutes | In this room, average time from SOC receiving the alert until the breach is stopped; includes MTTA |

**Important:** Metric definitions can differ between organisations. MTTR may mean Mean Time to Respond, Repair, or Recover in different contexts. For this TryHackMe room, use the definition in the table above.

### 3.1 MTTD — Mean Time to Detect

Measures how long it takes security tools to detect an attack after it begins.

Example:
- Malicious activity begins at 10:00.
- SIEM detects it at 10:04.
- MTTD = 4 minutes.

### 3.2 MTTA — Mean Time to Acknowledge

Measures how long it takes an L1 analyst to acknowledge a new alert and start triage.

Example:
- Alert arrives at 10:04.
- L1 starts triage at 10:10.
- MTTA = 6 minutes.

### 3.3 MTTR — Mean Time to Respond

For this room, measures the time from SOC alert receipt until the breach is stopped. It includes the time spent waiting for acknowledgement and the response work.

Possible response actions include isolating an infected endpoint, securing a compromised account, or blocking malicious traffic, following approved procedures.

Example:
- Alert received at 10:04.
- L1 starts triage at 10:10.
- Breach is stopped at 10:35.
- MTTR = 31 minutes.

**Remember the sequence:**
1. MTTD — Detect.
2. MTTA — Acknowledge and start triage.
3. MTTR — Respond and stop the breach.

### 8/5 SOC schedule question

**Question:** A critical alert arrives on Saturday. If the SOC works 8/5 (eight hours per day, five days per week, Monday–Friday), on which day will it be acknowledged?

**Answer: Monday**, when the team returns to work, assuming no weekend on-call coverage.

### MTTD, MTTA, MTTR calculation exercise

Scenario:
1. The SOC receives a Redline Stealer C2 alert 12 minutes after the attack begins.
2. An L1 analyst moves the alert to In Progress 10 minutes later.
3. Six minutes later, the alert is escalated to L2.
4. L2 spends 35 minutes cleaning the malware and stopping the breach.

Calculations:
- MTTD = 12 minutes.
- MTTA = 10 minutes.
- MTTR = 10 + 6 + 35 = 51 minutes (from SOC alert receipt until the breach is stopped).

**Answer format:** `12,10,51`.

## 4. Why Metrics Matter to L1 Analysts

Metrics help the SOC become more efficient and reduce the chance that attacks succeed. They also help managers evaluate SOC processes and analyst performance.

Good work, sound judgement, consistent investigation, and appropriate escalation can support career development toward more senior roles such as L2. Metrics should not be used alone to judge an analyst: context, investigation quality, and correct decisions matter too.

## 5. How to Improve SOC Metrics

### 5.1 FPR above 80% — too much alert noise

Recommended actions:
1. Review and tune EDR/SIEM detection rules to reduce alerts caused by known trusted activity, such as legitimate system updates. Make exclusions carefully so malicious activity is not hidden.
2. Consider automating triage for common, well-understood alerts using SOAR or custom scripts, with suitable safeguards and human review.

### 5.2 MTTD above 30 minutes — slow detection

Recommended actions:
1. Work with SOC engineers to review detection-rule execution speed and frequency.
2. Check whether SIEM logs are collected and ingested in real time rather than arriving with a delay, such as 10 minutes.

### 5.3 MTTA above 30 minutes — delayed L1 triage

Recommended actions:
1. Ensure analysts receive real-time notifications when new alerts arrive.
2. Distribute alerts fairly among analysts on shift so one person is not overloaded while others have capacity.

### 5.4 MTTR above 4 hours — slow containment/response

Recommended actions:
1. L1 should promptly escalate serious threats to L2 rather than delaying when advanced response is needed.
2. Ensure the SOC has documented procedures/workbooks for common attack scenarios so responders know the required steps.

### Improvement reference table

| Problem | What it indicates | Recommended improvement |
|---|---|---|
| FPR > 80% | Too much alert noise | Tune detection rules; automate common triage carefully |
| MTTD > 30 min | Threat detection is delayed | Improve rule scheduling/performance and real-time log collection |
| MTTA > 30 min | L1 starts triage too late | Real-time notifications and balanced alert distribution |
| MTTR > 4 hours | Breach takes too long to contain | Escalate quickly and use documented response workbooks |

L1 analysts can identify and report problems, but some fixes belong to other roles. For example, SOC engineers usually maintain SIEM ingestion and detection-rule scheduling.

## 6. Scenario Exercises

### Scenario 1 — OpenDoor Inc. CFO account breach

**Scenario:** A customer's CFO email and Entra ID account were compromised. It took almost six hours to remove the attacker from the mailbox. A critical alert was received, but the team spent about five hours trying to reset the victim's Entra ID password and MFA.

**Problematic metric:** Mean Time to Respond (MTTR) was too high because containment took too long.

**Improvement task:** Create a workbook explaining credential rotation steps and present it to the team.

**Assign task to:** The L2 analyst who handled the incident, because they have direct knowledge of the response difficulties and can document the correct procedure.

A useful workbook should cover the approved process for securing the identity, revoking sessions/tokens where appropriate, resetting credentials, re-establishing MFA securely, and verifying that unauthorised access has ended. Follow the organisation's identity-response procedures.

### Scenario 2 — Ransomware simulation

**Scenario:** The SOC stopped a ransomware simulation in 40 minutes, but the first 20 minutes passed while the team waited for alerts to appear.

**Problematic metric:** MTTD was too high (20 minutes), delaying alert triage.

**Improvement task:** Tune the SIEM and detection rules to run more often, for example every five minutes, where technically appropriate.

**Assign task to:** The dedicated SOC engineer responsible for reviewing detection-rule schedules.

The engineer should verify rule scheduling, data ingestion, and detection coverage. Running rules more often may reduce delay, but must be balanced against performance, data availability, and alert quality.

## 7. Quick Revision

- **AC:** How many alerts did the SOC receive?
- **FPR:** What percentage of alerts were false positives?
- **AER:** What percentage of alerts did L1 escalate?
- **TDR:** What percentage of actual threats did the SOC detect?
- **MTTD:** How long did tools take to detect the attack?
- **MTTA:** How long did L1 take to acknowledge/start triage?
- **MTTR:** How long did the SOC take to stop the breach (room-specific definition)?
- **SLA:** The agreed service and response-time expectations.
- **8/5:** Eight hours a day, five days a week.
- **24/7:** Continuous coverage, all days and hours.

## 8. Key L1 Analyst Lessons

1. Work alerts promptly, but do not sacrifice investigation quality.
2. Follow documented workbooks and escalation procedures.
3. Do not mark an alert False Positive without sufficient evidence.
4. Escalate serious or unclear incidents promptly.
5. Document delays, missing logs, and detection problems.
6. Share recurring issues with the appropriate SOC engineer or senior analyst.
7. Metrics are signals for improvement, not a replacement for sound judgement.
