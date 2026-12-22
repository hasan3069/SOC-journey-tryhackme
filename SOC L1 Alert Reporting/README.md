# SOC L1 Alert Reporting

## Overview

This room introduces three important responsibilities that follow or support alert triage:

1. **Alert Reporting** – documenting the investigation and its evidence.
2. **Alert Escalation** – passing an alert to a senior analyst or responsible team when further investigation or action is needed.
3. **Communication** – contacting other departments or relevant people to verify activity and coordinate investigation work.

In the previous room, **SOC L1 Alert Triage**, you learned how to review alerts, investigate activity, and decide whether an alert is a True Positive or False Positive. This room explains how an L1 analyst shares the results and gets help when necessary.

The general path is:

**Alert received → L1 triage → Findings documented → Close or escalate → Communicate as required**

Most alerts may be closed as False Positives or handled by L1 according to the SOC's procedures. Alerts involving real threats, uncertainty, complex activity, or actions outside L1 authority may need further review by L2 or another responsible team.

---

## 1. Alert Reporting

### 1.1 What is alert reporting?

**Alert Reporting** means recording the details of an alert investigation in a clear, organised, and useful format.

Before closing an alert or passing it to L2, an L1 analyst may need to write a report. The amount of detail depends on the SOC team's standards, the alert severity, and the nature of the activity.

A simple alert may only require a short comment. A serious True Positive usually needs a more detailed report containing the relevant evidence and investigation steps.

### 1.2 Why is alert reporting important?

A report helps other analysts understand what has already happened and what has already been checked.

Good reporting:

- Preserves the investigation findings.
- Gives L2 the initial context for further analysis.
- Reduces the need to repeat work from the beginning.
- Helps the team understand why a verdict was selected.
- Records relevant evidence, timestamps, and indicators.
- Supports handover, incident response, and later review.

### 1.3 What should an alert report contain?

A useful report can include the following sections:

| Section | What to include |
|---|---|
| Alert information | Alert name, ID or ticket reference, severity, and relevant timestamps. |
| Affected entity | Username, hostname, device, cloud resource, or other affected asset. |
| Alert summary | A short explanation of what triggered the alert. |
| Investigation performed | Searches, logs, systems, and checks performed by the analyst. |
| Evidence and findings | Relevant event details, IP addresses, file hashes, processes, URLs, and observations. |
| Verdict | True Positive, False Positive, or another approved classification used by the organisation. |
| Actions taken | Any approved actions already performed. |
| Recommended next steps | What L2, the system owner, or another team should investigate or do next. |

Only include information that is relevant and supported by evidence. Clearly distinguish confirmed facts from assumptions or items that still need verification.

### 1.4 Example alert report

**Scenario:** An L1 analyst investigates a suspicious login alert and finds evidence that the account may have been accessed by an unauthorised person.

Example structure:

> **Alert:** Unusual Login Location  
> **Severity:** High  
> **Affected account:** user01  
> **Summary:** A login was detected from an unusual source location.
>
> **Investigation:** Reviewed the authentication events, source IP address, login timestamp, and other available account activity.
>
> **Findings:** The login location was unexpected. Additional account activity requires further investigation. The user has not yet confirmed whether the login was legitimate.
>
> **Verdict:** Suspected True Positive / pending further confirmation, according to the organisation's available classification options.
>
> **Recommended action:** Escalate to L2 for further investigation and follow the approved account-security response procedure.

This is an illustrative example, not a real incident finding. In an actual report, replace the example details with the evidence collected during the investigation.

---

## 2. Alert Escalation

### 2.1 What is alert escalation?

**Alert Escalation** means sending an alert to a more experienced analyst or another responsible team because it needs deeper investigation, additional permissions, or actions beyond the current analyst's responsibility.

In many SOC environments, L1 performs the initial review and L2 handles more complex investigations and supports remediation.

### 2.2 When should an L1 analyst escalate an alert?

Escalation may be required when:

- The alert is confirmed as a True Positive and needs further action.
- The activity is complex and requires deeper technical investigation.
- The possible impact is serious.
- L1 cannot confidently determine whether the activity is legitimate.
- The required response is outside L1's authority.
- The alert involves a critical system, sensitive data, or a potentially active breach.
- The SOC's escalation policy specifically requires it.

A True Positive does not always have to be escalated automatically. Follow the team's procedures and escalation criteria. Some confirmed threats may be handled by L1 under an approved process, while others need immediate escalation.

### 2.3 Why is the alert report useful during escalation?

When L1 escalates an alert, L2 needs to understand the investigation so far.

A clear report gives L2:

- The original alert context.
- The affected user or system.
- Relevant timestamps and indicators.
- The logs and evidence already reviewed.
- The findings and current verdict.
- Actions already taken.
- Questions or tasks that still need attention.

This prevents L2 from having to repeat the entire initial investigation and helps the team respond more efficiently.

### 2.4 Example escalation workflow

**Scenario:** An L1 analyst receives a Potential Data Exfiltration alert.

1. L1 reviews the alert description and identifies the affected host and user.
2. L1 checks relevant network and endpoint logs.
3. L1 finds evidence of a potentially unauthorised data transfer.
4. L1 records the findings, timestamps, and relevant indicators in an alert report.
5. L1 escalates the alert to L2 according to the SOC procedure.
6. L2 performs deeper investigation and coordinates the required response or remediation.

**Important:** L1 should not perform actions outside their permissions. Follow the incident-response and escalation procedures, especially when an active breach may be taking place.

---

## 3. Communication

### 3.1 What is communication in a SOC?

**Communication** means exchanging relevant information with other departments, system owners, users, or security team members during or after an investigation.

Technical logs do not always provide the full business context. An activity may look suspicious but could have been authorised. The SOC analyst may need confirmation from the people responsible for the account, system, or business process.

### 3.2 Why is communication important?

Communication helps analysts:

- Verify whether an activity was authorised.
- Understand changes made to systems or accounts.
- Obtain information that is not available in security logs.
- Coordinate investigation and response activities.
- Keep the appropriate teams informed.

### 3.3 Examples of communication

| Situation | Who to contact | What to confirm |
|---|---|---|
| A user account receives administrative privileges | IT team or system owner | Was the privilege change approved? |
| A new employee's account is involved in unusual activity | HR, account owner, or authorised IT contact | Is the account and employment information consistent with the activity? |
| A server is accessed by an unfamiliar administrator | IT team or server owner | Was the access expected and authorised? |
| A user reports a suspicious email | Affected user or email administrator | Did the user open the email, click a link, or open an attachment? |
| A planned system change triggers an alert | System owner or change-management team | Was the change scheduled and approved? |

### 3.4 Example – Confirming administrative privileges

**Scenario:** An alert reports that an employee account was granted administrator privileges.

The L1 analyst should not immediately assume that this is malicious.

The analyst can:

1. Review the account and privilege-change logs.
2. Record the account name, affected system, and timestamp.
3. Contact the authorised IT team or system owner through the approved channel.
4. Ask whether the privilege change was approved.
5. Record the response and supporting information.
6. Use the collected evidence to continue the investigation and determine the appropriate verdict or escalation.

If the change was approved, that information may support a legitimate explanation. If it was not approved, the activity may require escalation and response.

### 3.5 Communication best practices

- Contact only people who need to know.
- Use approved company communication channels.
- Share only information relevant to the investigation.
- Include useful details such as timestamps, usernames, hostnames, and ticket references when appropriate.
- Keep a record of important responses in the alert or incident ticket.
- Do not disclose sensitive security information to unauthorised people.
- Do not treat an unverified verbal explanation as conclusive proof; correlate it with available evidence and approved records.

---

## 4. How Reporting, Escalation, and Communication Work Together

These three concepts support one another.

| Concept | Main question | Purpose |
|---|---|---|
| Alert Reporting | What did we investigate and find? | Records the evidence and findings. |
| Alert Escalation | Who needs to investigate or act next? | Transfers the case to the appropriate level or team. |
| Communication | Who can verify or provide more information? | Gets context and coordinates work. |

### Combined example

Imagine that an L1 analyst receives a Critical alert for Potential Data Exfiltration.

**Step 1 – Triage:** L1 reviews the alert and investigates the affected host, user, and network activity.

**Step 2 – Reporting:** L1 documents the timeline, logs reviewed, indicators, findings, and outstanding questions.

**Step 3 – Escalation:** Because the activity may involve sensitive data and requires deeper investigation, L1 sends the alert to L2 using the approved process.

**Step 4 – Communication:** The analyst or incident handler contacts the relevant system owner or IT team to confirm whether the observed transfer was authorised.

**Step 5 – Further handling:** L2 uses the report and additional information to continue the investigation and coordinate response actions.

---

## 5. Practical Templates

### 5.1 Alert report template

Use this as a starting point and adapt it to your organisation's required format.

**Alert details**
- Alert name:
- Alert reference:
- Severity:
- Alert time / event time:
- Affected user or host:

**Summary**
- What activity triggered the alert?

**Investigation**
- Which logs and data sources were reviewed?
- What checks were performed?

**Evidence and findings**
- Relevant timestamps:
- IP addresses / domains / file hashes:
- Processes / commands / account activity:
- Other observations:

**Verdict**
- True Positive / False Positive / other approved classification:
- Reason for verdict:

**Actions and next steps**
- Actions already taken:
- Escalated to:
- Additional information required:
- Recommended next steps:

### 5.2 Escalation handover template

> **Subject:** Escalation – [Alert Name] – [Severity]
>
> **Affected entity:** [User / Host / Resource]
>
> **Summary:** [Brief description of the detected activity.]
>
> **Investigation completed:** [List the main checks and data sources reviewed.]
>
> **Evidence:** [Include relevant timestamps, indicators, and findings.]
>
> **Current assessment:** [Verdict or uncertainty, based on the available evidence.]
>
> **Reason for escalation:** [Explain why L2 or another team is required.]
>
> **Requested next step:** [Specify what needs further investigation or action.]

### 5.3 Communication request template

> Hello [Team / System Owner],
>
> The SOC team is reviewing an alert involving [account / host / activity] at [date and time].
>
> Could you please confirm whether [specific activity or change] was authorised or expected?
>
> **Relevant details:**
> - Account / host:
> - Date and time:
> - Activity:
> - Alert or ticket reference:
>
> Please provide any relevant change request or approval reference, if available.
>
> Thank you.

Do not send sensitive information through an unapproved channel. Use the organisation's communication and information-handling policies.

---

## 6. Key Terms

| Term | Simple meaning |
|---|---|
| Alert Reporting | Writing down the investigation, evidence, and findings. |
| Alert Escalation | Sending an alert to a senior analyst or responsible team for further work. |
| Communication | Contacting relevant people or departments to verify activity or coordinate work. |
| SOC L1 | The first level of security alert review and initial investigation. |
| SOC L2 | A more advanced level that handles deeper investigation and supports response. |
| True Positive | An alert confirmed to represent real malicious or unauthorised activity. |
| False Positive | An alert determined not to represent a genuine security threat. |
| Remediation | Actions taken to fix a security issue or reduce its impact. |
| Evidence | Information that supports or challenges an investigation conclusion. |
| System Owner | The person or team responsible for a system or resource. |
| Handover | Passing investigation context and responsibility to another analyst or team. |

---

## 7. Final Summary

Remember the three main concepts:

1. **Reporting:** Document what happened, what you checked, what evidence you found, and what you concluded.
2. **Escalation:** Pass the alert to L2 or another responsible team when further investigation or action is required.
3. **Communication:** Contact relevant departments or system owners to verify activity and obtain additional context.

A simple way to remember the relationship is:

**Investigate → Report → Escalate when needed → Communicate → Continue response**

As a SOC L1 analyst, your job is not only to identify suspicious activity. You must also communicate your findings clearly so that the right people can make informed decisions and respond appropriately.

**Most important lesson:** A good investigation is useful only when its findings are documented accurately and passed to the people who need them.


---

## 4. Why Alert Reports Matter

L1 analysts do more than mark alerts as True Positives or False Positives. Writing a useful report serves three important purposes.

### 4.1 Provide context for escalation

When an alert is escalated, the L2 analyst needs to understand what happened and what L1 has already investigated.

A well-written report:

- Saves time for L2 by reducing repeated investigation.
- Gives L2 a clear summary of the activity.
- Identifies the evidence already collected.
- Explains what still needs to be checked.

Without a report, L2 may have to start from the beginning to understand the alert.

### 4.2 Save findings for the records

Security logs may only be retained for a limited period. The room notes that raw SIEM logs may be stored for around **3–12 months**, while alerts may be retained indefinitely, depending on the organisation and its retention policy.

For this reason, important investigation context should be recorded in the alert or its associated report. This can preserve useful information after the original raw logs are no longer available.

Include relevant details such as:

- Important timestamps.
- Affected users and devices.
- IP addresses, domains, file hashes, or process names.
- Logs and evidence reviewed.
- Findings and the reason for the verdict.
- Actions taken and recommended next steps.

**Important:** Actual retention periods vary by organisation, system, storage limits, and legal or regulatory requirements. Follow the organisation's retention policy.

### 4.3 Improve investigation skills

Writing a report also improves an analyst's technical understanding.

If you cannot explain an alert and your conclusion in simple, clear language, you may not fully understand the activity or the evidence.

Report writing helps L1 analysts practise:

- Summarising technical activity.
- Separating facts from assumptions.
- Explaining why an alert is suspicious or benign.
- Connecting evidence to a verdict.
- Communicating findings to other teams.

---

## 5. Alert Report Format – The Five Ws

A useful way to structure an alert report is the **Five Ws** approach:

**Who, What, When, Where, and Why.**

Imagine that you are an L2 analyst, a DFIR team member, or an IT professional who receives the report. These five questions help you understand the alert and the L1 analyst's conclusion.

| W | Question | What to include |
|---|---|---|
| **Who** | Who performed or was involved in the activity? | Username, account, employee, or other relevant identity. |
| **What** | What happened? | The exact action or sequence of events, such as a login, command execution, or file download. |
| **When** | When did it happen? | Exact start and end times where available, including date and timezone. |
| **Where** | Where did it happen? | Device, hostname, source or destination IP, website, or other relevant location. |
| **Why** | Why did you reach this verdict? | The reasoning and evidence that support the final classification. |

### 5.1 Who

Identify the user or account involved in the activity.

Examples:

- Which user logged in?
- Which account executed the command?
- Who downloaded the file?

Do not assume that the account owner personally performed the activity. An account may have been used by someone else.

### 5.2 What

Describe the exact action or sequence of events.

Examples:

- A user logged in from an unusual location.
- A PowerShell command was executed.
- A file was downloaded.
- A process attempted to connect to an external IP address.

Use specific details from the logs instead of vague statements such as "something suspicious happened."

### 5.3 When

Record when the suspicious activity started and ended, if those times are available.

Include:

- Date.
- Time.
- Timezone.
- Relevant event timestamps.

Remember that **Event Time** and **Alert Time** may be different. Event Time refers to when the activity happened, while Alert Time refers to when the security solution generated the alert.

### 5.4 Where

Identify the systems and locations involved.

Examples:

- Affected hostname or endpoint.
- Source IP address.
- Destination IP address.
- Website or domain.
- Cloud resource or application.

Include enough information for another analyst to locate the relevant activity.

### 5.5 Why

Explain the reasoning behind your final verdict. This is especially important because it shows how you reached your conclusion.

For example:

- Which evidence supports a True Positive?
- Was the activity confirmed as authorised?
- Were related suspicious events identified?
- What evidence supports a False Positive?
- Is more information needed before a confident conclusion can be reached?

Do not write only "True Positive" or "False Positive." Explain the evidence that supports the decision.

### 5.6 Five Ws example

**Illustrative scenario:** A suspicious PowerShell execution alert is generated.

| Five W | Example report detail |
|---|---|
| Who | Account: `user01` |
| What | PowerShell executed a command that requires investigation. |
| When | 22 December 2026, 10:30 UTC (illustrative timestamp). |
| Where | Hostname: `WORKSTATION-01` |
| Why | The command and surrounding events were unusual. Further evidence is required before confirming whether the activity was malicious. |

This is only an example of report structure. Replace the details with actual evidence from the investigation. Do not select a final verdict unless the evidence supports it.

### 5.7 Five Ws reporting checklist

Before submitting or escalating an alert report, check:

- [ ] **Who:** Have I identified the relevant user or account?
- [ ] **What:** Have I explained the exact action or event sequence?
- [ ] **When:** Have I included the relevant date and timestamps?
- [ ] **Where:** Have I identified the affected device, IP address, website, or resource?
- [ ] **Why:** Have I explained the reasoning behind my verdict using evidence?

A report that answers all five questions gives the next analyst useful context and makes the investigation easier to continue.



## 6. When Should an L1 Analyst Escalate an Alert?

After investigating an alert, deciding its verdict, and writing the alert report, the L1 analyst must decide whether the alert needs to be escalated to Level 2 (L2).

**Escalation** means transferring an alert or investigation to a more experienced analyst who can perform deeper investigation or take further action.

An L1 analyst should generally escalate an alert in these situations:

1. **Major cyberattack:** The alert may indicate a serious attack that requires deeper investigation or Digital Forensics and Incident Response (DFIR).
2. **Remediation required:** Actions such as malware removal, host isolation, or password reset are needed.
3. **Communication required:** The incident requires communication with customers, business partners, management, or law enforcement.
4. **L1 needs help:** The analyst does not fully understand the alert or needs guidance from a senior analyst.

**Important:** It is better to ask L2 for help than to blindly close an alert that you do not understand. Follow your SOC's escalation procedures.

## 7. Escalation Steps

In many SOC teams, escalation involves these basic steps:

1. Reassign the alert to the L2 analyst who is currently on shift.
2. Notify the L2 analyst through the company's communication channel, such as Microsoft Teams or Slack, or speak to them directly.
3. Ensure the alert report contains the investigation findings and relevant evidence.

Some SOC teams require a formal written escalation request with additional fields. Always follow your organization's procedures.

### What happens after escalation?

- L2 receives the alert and reads the L1 report.
- L2 may contact L1 if anything needs clarification.
- L2 investigates the alert further.
- L2 validates whether the alert is a True Positive.
- L2 communicates with other departments when necessary.
- For major incidents, L2 may initiate a formal Incident Response process.

## 8. Requesting L2 Support

L1 analysts can request senior support whenever they are unsure how to interpret or investigate an alert. This is especially important for new analysts.

A typical support flow is:

1. L1 explains the alert and what has already been checked.
2. L1 asks L2 for guidance or assistance.
3. L2 accepts the request and helps with the investigation.
4. L2 may explain the relevant investigation technique or procedure so L1 can learn from the case.

Requesting support is not a failure. It helps prevent incorrect verdicts and improves the analyst's knowledge.

## 9. SOC Dashboard Escalation Workflow

A typical dashboard workflow is:

1. Move the alert to **In Progress** and investigate it.
2. Write the alert report and set the verdict, for example, **True Positive**, when supported by evidence.
3. If escalation is required, assign the alert to the L2 analyst on shift.
4. L2 receives a notification and begins the next stage of investigation using the L1 report.

### Practical Example

An L1 analyst investigates a phishing alert and finds evidence that a user entered their credentials on a suspicious website.

- **L1 actions:** Review the alert, collect evidence, document the affected user, time, URL, and relevant events, then record the verdict.
- **Escalation:** Assign the alert to the L2 analyst and notify them.
- **L2 actions:** Investigate further and coordinate the required response, such as credential reset, according to the organization's procedures.

### Key Difference

- **Requesting support:** L1 asks L2 for help because something is unclear.
- **Escalating an alert:** L1 formally hands over an alert that needs deeper investigation or action.

These can overlap: an L1 analyst may request L2 support while escalating the alert.


## 10. Crisis Communication in a SOC

Reporting and escalation may sound straightforward, but real SOC investigations do not always go according to plan. L2 may be unavailable, systems may stop working, or an analyst may discover that an earlier decision was incorrect.

**Crisis Communication** means having predefined instructions that tell SOC analysts whom to contact, how to communicate, and what actions to take during urgent or unexpected security incidents.

SOC teams should maintain crisis communication procedures and emergency contact details so analysts can respond quickly.

## 11. Important Communication Cases

### Case 1: L2 is unavailable during a critical alert

**Situation:** You receive a critical alert that requires immediate escalation. You contact L2, but they do not respond for 30 minutes.

**What should you do?**

1. Check the SOC emergency contact list.
2. Try calling L2 directly.
3. If L2 is unavailable, contact L3.
4. If L3 is unavailable, contact your SOC manager.

**Why?** A critical incident should not wait indefinitely because one analyst is unavailable. Follow the escalation chain defined by your organization.

### Case 2: A Slack or Teams account may be compromised

**Situation:** An alert indicates that an employee's Slack or Microsoft Teams account may have been compromised. You need to verify whether the login was legitimate.

**What should you do?**

Contact the affected employee using an alternative communication method, such as a phone call.

**Why?** If the account is compromised, the attacker may be reading messages or pretending to be the employee. Contacting them through the breached account could expose your investigation or allow the attacker to mislead you.

### Case 3: Too many alerts arrive at once

**Situation:** Your SIEM suddenly generates a large number of alerts, including some critical alerts.

**What should you do?**

1. Prioritise alerts according to your SOC's triage workflow.
2. Investigate critical alerts first, considering actual impact and urgency.
3. Inform the L2 analyst on shift about the alert volume.
4. Ask for additional support if required.

**Why?** This may indicate a major attack, a widespread security issue, or a detection-system problem. L2 needs to know that the team is experiencing an unusually high workload.

### Case 4: You discover that you misclassified an alert

**Situation:** You closed an alert as a False Positive. A few days later, you realise that the activity may actually have been malicious.

**What should you do?**

1. Immediately contact your L2 analyst.
2. Explain what you originally investigated.
3. Describe what new information made you question your verdict.
4. Share the relevant evidence and ask for further investigation.

**Why?** Threat actors sometimes remain inside a compromised environment for days or weeks before causing visible damage. A delayed discovery can still be important.

**Remember:** Never hide an investigation mistake. Reporting it quickly can help prevent a larger security incident.

### Case 5: SIEM logs are not searchable or parsed correctly

**Situation:** You receive an alert, but the SIEM cannot properly parse or search the related logs.

**What should you do?**

1. Investigate whatever information is available.
2. Do not simply skip or close the alert.
3. Inform your L2 analyst or SOC engineer about the problem.
4. Document the missing or incorrectly parsed log information.

**Why?** Incorrect log parsing can hide important evidence. The issue might be technical, but it can also prevent the SOC from detecting malicious activity.

## 12. Communication by L2

When L2 receives an alert involving a serious incident, their responsibilities can extend beyond technical investigation.

**Example: Suspected data leak**

1. L1 investigates the alert, documents the evidence, and escalates it to L2.
2. L2 performs deeper investigation and may initiate a **DFIR (Digital Forensics and Incident Response)** process.
3. L2 may involve the **Legal department** to understand legal obligations and potential regulatory requirements.
4. L2 may contact the **Public Relations (PR) department** to coordinate external communication.
5. Other departments may be involved depending on the incident.

**Important distinction:**

- **L1:** Initial investigation, documentation, and escalation.
- **L2:** Deeper investigation and coordination of additional response activities.
- **Legal:** Helps manage legal responsibilities and regulatory requirements.
- **PR:** Helps manage communication with customers, media, and the public.

L1 should not independently contact customers, media, or law enforcement unless the organization's procedures specifically authorize it.

## 13. Crisis Communication Quick Checklist

- Know where the SOC emergency contact list is stored.
- Know the escalation chain: L2, L3, then manager, according to SOC procedures.
- Never use a potentially compromised account to verify activity.
- Inform L2 when alert volume becomes overwhelming.
- Report an incorrect verdict immediately when discovered.
- Do not skip an alert because SIEM logs are unavailable or incorrectly parsed.
- Document communication, decisions, and evidence.
- Follow the organization's incident response and communication procedures.
