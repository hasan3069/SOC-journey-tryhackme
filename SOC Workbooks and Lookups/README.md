# SOC Workbooks and Lookups

## Overview

SOC analysts often receive alerts that do not contain enough information to decide whether an activity is normal or suspicious. They use internal company records, called **workbooks and lookups**, to add context to their investigations.

For example, an alert may show that G.Baker logged into the `HQ-FINFS-02` server, downloaded a financial report, and shared it with R.Lund. To investigate properly, the analyst needs to know who these users are, what the server is used for, and whether the users are authorised to access the information.

This room introduces two important sources of context:

- **Identity Inventory:** Information about employees and service accounts.
- **Asset Inventory:** Information about servers and workstations.

---

## 1. Why SOC Analysts Need Workbooks and Lookups

Imagine you are working the night shift and receive this alert:

- User: G.Baker
- Server: `HQ-FINFS-02`
- Activity: Downloaded `Financial Report US 2024.xlsx`
- Shared with: R.Lund

You should not immediately classify this activity as malicious or legitimate. First, gather context:

| Question | Information to look up |
|---|---|
| Who is G.Baker? | Employee identity and job role |
| What are their working hours? | Normal working schedule |
| What is HQ-FINFS-02? | Server purpose and physical or network location |
| Who can access it? | Authorised users and permissions |
| Who is R.Lund? | Employee role and business reason for accessing financial records |

**Key idea:** An alert tells you what happened. Workbooks and lookups help explain whether the activity makes sense in the organisation's environment.

## 2. Identity Inventory

### 2.1 What is Identity Inventory?

**Identity Inventory** is a catalogue of an organisation's identities, including employee user accounts and service or machine accounts. It stores useful details such as:

- Full name or account name
- Username and email address
- Job role or account purpose
- Department and location
- Privileges and access permissions
- Contact information

In simple words, identity inventory helps answer:

- Who is this user?
- What is their job?
- Which systems can they access?
- Is this a human employee or a service account?

### 2.2 Example of Identities

| Full Name | Username | Role | Location | Access |
|---|---|---|---|---|
| Gregory Baker | G.Baker | Chief Financial Officer | Europe, UK | VPN, HQ, FINANCE |
| Raymond Lund | R.Lund | US Financial Adviser | US, Texas | VPN, FINANCE |
| Kate Danner | K.Danner | Chief Technology Officer | Europe, UK | VPN, DA, HQ, AWS |
| svc-veeam-06 | svc-veeam-06 | Backup Service Account | N/A | VEEAM, DMZ, HQ |
| svc-nginx-pp | svc-nginx-pp | Web App Service Account | N/A | DMZ |

### 2.3 Understanding the Example

- **G.Baker:** The Chief Financial Officer. Accessing financial records may be part of his responsibilities.
- **R.Lund:** A US Financial Adviser. Receiving financial documents may be related to his job.
- **K.Danner:** The Chief Technology Officer. The DA access label indicates Domain Administrator access.
- **svc-veeam-06:** A backup service account, not a normal human employee.
- **svc-nginx-pp:** A service account used by a web application.

**Important:** A user's job title or access permission does not automatically prove that an action is legitimate. Check the time, device, activity, business reason, and other evidence too.

### 2.4 Sources of Identity Information

| Solution | Examples | Description |
|---|---|---|
| Active Directory | On-premises AD, Entra ID | Stores and manages user accounts, groups, and permissions. |
| SSO Providers | Okta, Google Workspace | Manage identities and provide centralised authentication. |
| HR Systems | BambooHR, SAP, HiBob | Provide employee details such as role, department, and employment information. |
| Custom Solution | CSV or Excel sheets | IT or security teams may maintain their own identity records. |

### 2.5 SOC Practical Example

An alert shows that an employee logged in outside normal business hours.

As an L1 analyst:

1. Search for the username in the identity inventory.
2. Check the employee's role, department, location, and working hours.
3. Review the account's permitted access.
4. Compare this information with the login details and other available logs.
5. Decide whether the activity is expected or requires further investigation.

Identity inventory provides context; it does not replace investigation.

---

## 3. Asset Inventory

### 3.1 What is Asset Inventory?

**Asset Inventory**, also called asset lookup, is a catalogue of an organisation's computing resources.

In this room, the focus is mainly on:

- Servers
- Workstations
- Corporate computers

An asset record can contain the hostname, location, IP address, operating system, owner, and purpose of a machine.

In simple words, asset inventory helps answer:

- What is this computer or server?
- Where is it located?
- What is it used for?
- Who owns or manages it?
- Which users or teams should have access?

### 3.2 Example of Assets

| Hostname | Location | IP Address | OS | Owner | Purpose |
|---|---|---|---|---|---|
| HQ-FINFS-02 | UK Datacenter | 172.16.15.89 | Windows Server 2022 | Central IT | File server for financial records |
| HQ-ADDC-01 | UK Datacenter | 172.16.15.10 | Windows Server 2019 | Central IT | Primary AD domain controller |
| PC-891D | London Office | 192.168.5.13 | Windows 11 Pro | Tech Support | Stationary PC for accountants |
| L007694 | Remote | N/A | macOS 13 | A.Kelly, DevOps | Corporate laptop |
| L005325 | Remote | N/A | macOS 13 | J.Eldridge, HR | Corporate laptop |

### 3.3 Understanding the Example

- **HQ-FINFS-02:** A financial file server in the UK datacenter. Activity involving financial documents on this server deserves context about the user's job and permissions.
- **HQ-ADDC-01:** A domain controller. It is a particularly important system because it supports Active Directory authentication and directory services.
- **PC-891D:** A workstation used by accountants in the London office.
- **L007694:** A remote corporate laptop assigned to a DevOps employee.
- **L005325:** A remote corporate laptop assigned to an HR employee.

### 3.4 Sources of Asset Information

| Solution | Examples | Description |
|---|---|---|
| Active Directory | On-premises AD, Entra ID | Can contain information about domain-joined computers and managed devices. |
| SIEM or EDR | Elastic, CrowdStrike | May collect host details from monitored systems and endpoint agents. |
| MDM Solution | Microsoft Intune, Jamf MDM | Manages devices and maintains information about enrolled assets. |
| Custom Solution | CSV or Excel sheets | IT or security teams may maintain their own asset records. |

### 3.5 SOC Practical Example

An alert shows suspicious PowerShell activity on `HQ-ADDC-01`.

As an L1 analyst:

1. Search for the hostname in the asset inventory.
2. Confirm that it is a domain controller.
3. Check its owner and location.
4. Understand the importance and purpose of the system.
5. Include this context in your investigation and escalate according to SOC procedures if necessary.

The same suspicious activity may have a much greater impact on a domain controller than on an ordinary workstation.

---

## 4. Using Identity and Asset Inventories Together

Identity inventory and asset inventory provide different but complementary information.

| Identity Inventory | Asset Inventory |
|---|---|
| Describes users and service accounts. | Describes computers and servers. |
| Helps identify who performed an action. | Helps identify where the action occurred. |
| Shows roles and access permissions. | Shows system purpose, owner, and location. |
| Example: G.Baker is the CFO. | Example: HQ-FINFS-02 stores financial records. |

### Combined Investigation Example

An alert reports that G.Baker downloaded a financial report from `HQ-FINFS-02` and shared it with R.Lund.

An L1 analyst can use both inventories:

1. **Look up G.Baker:** Confirm that Gregory Baker is the CFO and review his authorised access and working hours.
2. **Look up R.Lund:** Confirm that Raymond Lund is a financial adviser and check whether he has a business reason to receive the report.
3. **Look up HQ-FINFS-02:** Confirm that it is a financial file server and identify its owner and location.
4. **Review the evidence:** Check timestamps, login source, file access events, sharing activity, and relevant permissions.
5. **Make a verdict:** Decide based on evidence and organisational context, not job titles alone.
6. **Document and escalate:** Record findings and escalate if the activity is suspicious, high impact, or outside your authority.

---

## 5. Key Terms

| Term | Meaning |
|---|---|
| Identity Inventory | Catalogue of employee and service accounts and their details. |
| Asset Inventory | Catalogue of computers, servers, and other IT assets. |
| Service Account | Non-human account used by an application, service, or system. |
| Active Directory (AD) | Microsoft directory service used to manage users, computers, and access. |
| Entra ID | Microsoft's cloud identity and access management service. |
| SSO | Single Sign-On; allows users to access multiple services through a central authentication system. |
| MDM | Mobile Device Management; helps organisations manage and monitor enrolled devices. |
| EDR | Endpoint Detection and Response; monitors endpoint activity and helps detect and respond to threats. |
| SIEM | Security Information and Event Management; collects and analyses security logs and alerts. |

## 6. Quick Revision

- Identity inventory tells you **who** an account belongs to and what access or role it has.
- Asset inventory tells you **what** a computer or server is, where it is, and what it does.
- Active Directory can provide both identity and computer information.
- SIEM and EDR platforms may provide details about monitored assets.
- HR systems can provide employee information.
- MDM tools help maintain device information.
- Always combine inventory information with actual event evidence before deciding whether an alert is legitimate or malicious.

**Main takeaway:** Alerts show activity; identity and asset inventories provide the organisational context needed to investigate that activity correctly.


---

## 7. SOC Workbooks (Playbooks, Runbooks, and Workflows)

### 7.1 What Is a SOC Workbook?

A **SOC workbook** is a structured document that defines the steps an analyst should follow to investigate and respond to a particular security threat.

It may also be called a **playbook**, **runbook**, or **workflow**. Organisations sometimes use these terms differently, but they all describe documented procedures for handling tasks or incidents.

Senior analysts often prepare workbooks to guide L1 analysts, who may not yet have experience with every attack scenario.

Workbooks help analysts:

- Follow a consistent investigation process.
- Avoid missing important checks.
- Reduce mistakes during alert triage.
- Make decisions based on evidence.
- Know when and how to escalate an alert.

**Example:** When investigating an unusual login, an analyst might forget to check the user's normal working hours or review activity after the login. A workbook reminds the analyst to complete these checks before reaching a verdict.

### 7.2 Example: Unusual Login Location Workbook

Imagine an alert reports that an employee logged into the corporate VPN from an unexpected country. The analyst must determine whether the login is legitimate or suspicious.

A typical workbook divides the investigation into three logical stages:

#### Stage 1: Enrichment

**Enrichment** means collecting additional information about the user, IP address, and environment.

Possible checks:

- Look up the user's identity, job role, and location in an HR system such as BambooHR.
- Check the user's normal working hours and expected locations.
- Investigate the source IP using threat-intelligence resources.
- Check whether the IP is associated with suspicious or malicious activity.

An unusual country or a threat-intelligence match is a warning sign, not proof by itself.

#### Stage 2: Investigation

Use the collected context and SIEM logs to understand the login.

For example, in Splunk:

- When did the login occur?
- Was it successful or failed?
- What was the source IP?
- Was there suspicious activity before the login?
- What happened after the login?
- Does the activity match the user's normal behaviour?

Use the evidence to decide whether the login was expected.

#### Stage 3: Escalation

Choose the next action according to the evidence and your organisation's procedures:

- **Expected activity:** Document the findings and close the alert if permitted.
- **Suspicious activity:** Escalate it to L2 with the relevant evidence and investigation report.
- **Unclear activity:** Request L2 support or contact the user through an approved, secure communication method when required.

| Stage | Main purpose | Example resources |
|---|---|---|
| Enrichment | Collect context about the user and IP | BambooHR, threat intelligence |
| Investigation | Analyse login events and related activity | Splunk, SIEM |
| Escalation | Decide the next action or request support | L2 analyst, approved user communication |

**Important:** A workbook guides the analyst; it does not automatically make the verdict. The analyst must still assess the evidence.

---

## 8. Different Approaches to Building Workbooks

SOC teams do not all build workbooks in the same way. Their approach depends on their organisation, security tools, team size, and level of automation.

### 8.1 Complex and Detailed Workbooks

Some teams maintain hundreds of detailed workbooks, sometimes one for each detection rule or alert type.

These may include:

- Detailed investigation instructions.
- Specific SIEM queries.
- Decision points and conditions.
- Remediation instructions.
- Automated actions through SOAR platforms.

**Example: Malware detection**

A detailed workbook may guide the analyst to:

1. Identify the affected endpoint.
2. Identify the logged-in user.
3. Examine the detected file.
4. Analyse the process that executed it.
5. Search for related suspicious activity.
6. Determine whether endpoint isolation is required under the approved procedure.
7. Escalate to L2 when necessary.

These workbooks can resemble SOAR playbooks, although some steps may still require a human analyst.

### 8.2 Simple and High-Level Workbooks

Other teams create only a few general workbooks for common attack categories, such as:

- Phishing.
- Malware detection.
- Unusual login locations.
- Suspicious PowerShell activity.
- Data exfiltration.

These workbooks provide general guidance rather than explaining every action in detail. L1 analysts use their knowledge and judgement to choose the appropriate queries and investigation techniques.

**Example: Unusual login**

A high-level workbook may ask the analyst to:

1. Verify the user's identity.
2. Analyse the source IP.
3. Review login history.
4. Investigate related activity.
5. Make a verdict based on evidence.
6. Escalate when necessary.

### 8.3 Modular Investigation: What an L1 Analyst Should Know

Regardless of the workbook style used by the SOC, an L1 analyst should know how to divide an investigation into smaller, manageable blocks. This is called a **modular investigation**.

A general investigation can be organised into these blocks:

| Block | Purpose |
|---|---|
| 1. Alert Review | Understand what triggered the alert and what activity was detected. |
| 2. Enrichment | Collect user, host, IP, and other relevant context. |
| 3. Investigation | Analyse logs and related activity to understand what happened. |
| 4. Verdict | Decide whether the activity is malicious, legitimate, or still unclear. |
| 5. Action | Close the alert, escalate it, or follow an approved response procedure. |
| 6. Documentation | Record the evidence, checks performed, and findings. |

**Practical example: Malware alert**

- **Alert Review:** Identify which device triggered the alert.
- **Enrichment:** Find the device owner and learn what the device is used for.
- **Investigation:** Examine the detected file, the process that executed it, and any related activity.
- **Verdict:** Decide whether the detection is genuine or a false positive, based on evidence.
- **Action:** Follow the approved response procedure and escalate if required.
- **Documentation:** Record the investigation and its findings.

### 8.4 Key Takeaways

- Workbooks provide structured steps for investigating specific threats.
- Some SOC teams use detailed workbooks for many detection rules; others use a small number of high-level guides.
- Complex workbooks may include SIEM queries, decision points, remediation steps, and SOAR automation.
- High-level workbooks rely more on the analyst's experience and judgement.
- L1 analysts should break investigations into logical blocks and follow a consistent process.
- A workbook supports decision-making; it does not replace evidence or analyst judgement.

**Main takeaway:** A good L1 analyst does not investigate randomly. They follow a structured process, collect evidence, make a justified verdict, take the permitted action, and document the findings.
