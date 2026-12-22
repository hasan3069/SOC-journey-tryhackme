# System as an Attack Vector

> TryHackMe SOC learning notes — detailed explanations in simple English with practical cybersecurity examples.

## Learning objectives

After studying this room, you should be able to:

- Explain why computers, servers, cloud platforms, and other systems are valuable targets.
- Describe how supply chain attacks compromise trusted software and its users.
- Explain software vulnerabilities, zero-day vulnerabilities, CVEs, exploits, and patches.
- Distinguish software vulnerabilities from misconfigurations.
- Describe how organizations and SOC analysts reduce the risks associated with these threats.

---

## 1. Systems as Attack Targets

### What is a system?

A **system** is a computer, server, application environment, or group of connected components that stores, processes, or manages information.

Examples include:

- A personal laptop.
- A Windows or Linux server.
- A company's email server.
- A bank's database server.
- A cloud platform such as Microsoft 365 or an AWS environment.
- A website's management panel.

Systems are important because they hold data and provide services. If an attacker compromises a system, the attacker may be able to steal information, interrupt services, change data, or use that system to reach other systems.

### Why do attackers target systems?

The value of a target depends on what it contains and what access it provides.

| Target system | What an attacker may try to achieve |
|---|---|
| A student's personal laptop | Steal gaming accounts or use the infected computer as part of a botnet. |
| A bank administrator's laptop | Attempt to reach internal banking systems using the administrator's access. |
| A law firm's mail server | Steal confidential emails and possibly use the information for blackmail. |
| An industrial network server | Disrupt industrial operations or deploy ransomware across connected systems. |
| A government website management panel | Change website content without permission, which is called website defacement. |

### Why is a central server especially important?

Imagine a company has 1,000 employees.

- If an attacker compromises one employee's mailbox, one mailbox is directly affected.
- If an attacker compromises the central mail server, many or potentially all mailboxes managed by that server may be at risk.

A central system can therefore have a much larger impact than an individual account. The actual impact depends on the attacker's permissions, the server's design, and the security controls in place.

### Important terms

- **Threat actor:** A person or group that carries out malicious cyber activity.
- **Botnet:** A group of compromised devices controlled by an attacker, often used to carry out coordinated activity.
- **Ransomware:** Malicious software that encrypts or otherwise blocks access to data and demands payment.
- **Defacement:** Unauthorized changes to a website's appearance or content.
- **Mailbox:** An email account and the messages stored in it.
- **Industrial network:** Connected computers and devices used to monitor or control industrial processes.

### SOC analyst perspective

When a system generates an alert, an analyst should consider:

1. Which system is affected?
2. What is the system used for?
3. What data or services does it contain?
4. Which user or process accessed it?
5. Was the activity expected and authorized?
6. Could the attacker use this system to reach other systems?

The importance and business role of a system help the security team decide how urgently to investigate an alert.

---

## 2. Supply Chain Attacks

### What is a software supply chain?

A software supply chain includes the software, libraries, packages, development tools, external services, and update processes used to build and distribute an application.

An application may depend on many components created by other developers or companies. These components help the application perform tasks without the main developer having to write everything from the beginning.

For example, a web application may use:

- A user-interface framework.
- A library to process data.
- A package to connect to a database.
- External services.
- A software update mechanism.

### What is a supply chain attack?

A **supply chain attack** happens when an attacker compromises a trusted supplier, software component, development process, or distribution mechanism in order to affect the supplier's customers or users.

In simple words, instead of attacking every customer separately, the attacker targets something that many customers trust and use.

### How can it happen?

A simplified example:

1. A company develops an application used by many organizations.
2. An attacker compromises part of the company's development or software distribution process.
3. The attacker manages to insert malicious code into a software release or update.
4. The compromised release is distributed to customers.
5. Customers install the update because it appears to come from a trusted provider.
6. Affected systems may then be exposed to the attack.

Not every supply chain attack uses a poisoned update. Attackers may also compromise a dependency, build tool, vendor account, or service provider.

### Why are supply chain attacks dangerous?

- **Trust:** Customers may trust software received from a known vendor.
- **Scale:** One compromised component can affect many customers.
- **Indirect access:** The attacker may reach organizations through a supplier rather than attacking each organization directly.
- **Detection difficulty:** Malicious activity may be hidden inside an otherwise legitimate software process.
- **Business impact:** Affected organizations may face data theft, service disruption, or further compromise.

### Real-world example 1: SolarWinds

The SolarWinds incident is a well-known software supply chain compromise involving the Orion platform.

- SolarWinds Orion was used by organizations to monitor and manage IT infrastructure.
- Attackers compromised the software build and release process.
- Malicious code was included in certain legitimate Orion software updates.
- Organizations that installed affected updates could be exposed to further attacker activity.

**Simple example:** Imagine a university uses a trusted IT monitoring application. The university installs an official update, but the update has been compromised before distribution. The university may unknowingly introduce malicious code into its environment.

### Real-world example 2: 3CX

The 3CX incident was another major software supply chain compromise.

- 3CX provides business communications software.
- Attackers compromised the software supply chain.
- Malicious code was distributed through affected versions of the 3CX desktop application.
- Organizations using affected versions could be exposed to further malicious activity.

**Simple example:** A company uses a desktop communications application for calls and meetings. Employees install an affected application update, believing it is a normal update. The compromised software may give attackers an opportunity to continue an intrusion.

### How can organizations reduce supply chain risk?

1. **Use trusted sources:** Obtain software from official and verified suppliers.
2. **Verify integrity and signatures:** Check digital signatures and hashes where appropriate to confirm that software has not been unexpectedly changed.
3. **Manage dependencies:** Keep an inventory of third-party libraries and packages, and update them responsibly.
4. **Review suppliers:** Assess the security practices of important vendors.
5. **Monitor systems:** Look for unusual processes, connections, authentication events, and other signs of compromise after software changes.
6. **Control updates:** Test and monitor important updates before broad deployment where the risk justifies it.
7. **Prepare response plans:** Know how to identify affected systems, isolate them, and remove compromised software.

### SOC analyst perspective

If a trusted application is reported as compromised, a SOC analyst may need to:

- Identify endpoints and servers where the affected version is installed.
- Check whether the software ran on those systems.
- Review endpoint, authentication, DNS, proxy, and firewall logs for suspicious activity.
- Search for indicators of compromise supplied by trusted security teams.
- Escalate findings and coordinate containment with incident responders and system administrators.

**Key point:** A trusted vendor or application is not automatically risk-free. The software supply chain also needs security monitoring.

---

## 3. Software Vulnerabilities

### What is a software vulnerability?

A **software vulnerability** is a weakness or flaw in software that an attacker may be able to exploit to affect the confidentiality, integrity, or availability of a system.

In simple words, a vulnerability is a security weakness in a program, operating system, application, or service.

**Example:** A server runs an old version of software with a known security flaw. An attacker may use that flaw to execute unauthorized actions or access information.

A vulnerability is different from an attack. The vulnerability is the weakness; an exploit is a method or code that takes advantage of the weakness.

### Example: Shellshock

Shellshock is the name associated with a serious Bash shell vulnerability, including CVE-2014-6271.

- Bash is a command-line shell commonly used on Linux and Unix-like systems.
- The vulnerability was publicly disclosed in 2014.
- It could allow specially crafted input to cause unintended command execution in vulnerable circumstances.
- It showed that a weakness can remain undiscovered for a long time.

**Simple example:** Imagine a vulnerable server uses Bash to process certain requests. An attacker sends specially crafted input, and the vulnerable Bash environment may execute commands that the server administrator did not intend.

**Lesson:** Software can contain hidden weaknesses for years. Security teams must monitor vendor advisories and keep systems maintained.

### What is a zero-day vulnerability?

A **zero-day vulnerability** is a security flaw that is exploited or becomes known before the vendor has had an opportunity to provide a fix. The exact use of the term can depend on the context.

A zero-day exploit is an exploit that takes advantage of such a vulnerability.

**Simple example:**

1. A previously unknown weakness exists in an application.
2. An attacker discovers it and develops a way to exploit it.
3. The vendor has not yet released a security patch.
4. Defenders may have to detect and block the attack without an official fix.

Zero-day situations are dangerous because defenders may not have a patch available when exploitation begins. However, security controls and monitoring can still reduce risk.

### What is CVE?

**CVE** stands for **Common Vulnerabilities and Exposures**.

CVE provides identifiers for publicly known cybersecurity vulnerabilities. A CVE identifier helps security teams, researchers, and vendors refer to the same vulnerability.

Example: **CVE-2014-6271** identifies the Shellshock Bash vulnerability.

A CVE identifier is not itself an exploit or a patch. It is a reference used to identify a vulnerability.

CVE information: https://www.cve.org/

### Examples of well-known Windows vulnerabilities

| Name | Year | Basic explanation |
|---|---:|---|
| EternalBlue | 2017 | An exploit associated with a critical Windows SMB vulnerability. |
| PrintNightmare | 2021 | A group of vulnerabilities involving the Windows Print Spooler service. |
| Follina | 2022 | A Microsoft Support Diagnostic Tool (MSDT) vulnerability that could be abused through specially crafted documents. |

These examples show that widely used operating systems and services can contain serious security weaknesses.

### What is an exploit?

An **exploit** is a technique, program, or piece of code that takes advantage of a vulnerability.

Example:

- Vulnerability: A weakness in a network service.
- Exploit: A specially crafted request that takes advantage of that weakness.
- Impact: The attacker may gain unauthorized access or cause the service to perform an unintended action.

### What is a patch?

A **patch** is an update provided by a software vendor to fix a bug or security vulnerability.

Example:

1. A vendor discovers or receives a report about a security flaw.
2. The vendor develops a fix.
3. The vendor releases a security update.
4. The organization tests and installs the update.
5. The security team verifies that the affected software is updated.

Patching is a major part of vulnerability management. Organizations should prioritize patches according to severity, exposure, evidence of exploitation, and business risk.

### What if a zero-day has no patch yet?

The organization may need temporary risk-reduction measures while waiting for a vendor fix.

Examples include:

**1. Restrict access to trusted IP addresses**

Allow only approved network addresses to reach the affected service, where practical. This reduces exposure but does not guarantee protection.

**2. Apply vendor-provided mitigations**

A vendor may publish temporary workarounds, such as disabling an affected feature or restricting access to a service. Follow the vendor's instructions and assess the business impact before applying them.

**3. Use IPS or WAF protections**

- **IPS (Intrusion Prevention System):** Monitors network traffic and can block activity matching suspicious or malicious patterns.
- **WAF (Web Application Firewall):** Filters HTTP/HTTPS requests to protect web applications from certain web-based attacks.

A security rule may block a known attack pattern, but it may not stop every variation of an attack. These controls are not a replacement for applying the official patch when it becomes available.

### SOC analyst perspective

When a critical vulnerability is announced, a SOC analyst may:

1. Identify which company systems use the affected product or version.
2. Determine whether the systems are exposed to the relevant attack path.
3. Review alerts and logs for signs of attempted or successful exploitation.
4. Search for suspicious processes, network connections, and account activity.
5. Coordinate temporary mitigations with the relevant teams.
6. Track patch deployment and verify remediation.
7. Document findings and escalate confirmed incidents.

**Key point:** A CVE identifies a vulnerability, an exploit takes advantage of it, and a patch is intended to fix it.

---

## 4. Misconfigurations

### What is a misconfiguration?

A **misconfiguration** is an insecure or incorrect setting in a system, application, network device, cloud service, or account.

In simple words, the software may be working as designed, but someone has set it up in an unsafe way.

**Example:** A database has a strong security system available, but an administrator gives it a weak password and exposes it to the public internet. The problem is the insecure configuration.

### Vulnerability vs misconfiguration

| Software vulnerability | Misconfiguration |
|---|---|
| A weakness or flaw in software or its design. | An insecure setting or setup mistake. |
| May require a vendor patch or software change. | Usually requires correcting the configuration. |
| Example: A flaw in a network service. | Example: A database exposed to the internet unnecessarily. |
| The vendor may need to develop a fix. | An administrator or cloud team can often correct the setting. |

A system can have both vulnerabilities and misconfigurations at the same time.

### Real-world example 1: Weak password and McDonald's job application data

The TryHackMe material links to reporting about a weak password, "123456", exposing chats associated with McDonald's job applications.

**What is the lesson?**

- Weak passwords are easy to guess.
- A password that is simple to remember may also be simple for an attacker to guess.
- Sensitive systems should use strong authentication and appropriate access controls.

**Simple example:** If an account uses 123456 as its password, an attacker may guess it more easily than a long, unique password.

### Real-world example 2: Capital One and cloud misconfiguration

The TryHackMe material refers to the Capital One data breach, which affected a large number of people and involved a cloud environment and a misconfigured web application firewall.

**What is the lesson?**

- Cloud resources must be configured carefully.
- Access permissions should follow the principle of least privilege.
- Firewalls and cloud roles should be reviewed and tested.
- Cloud activity should be logged and monitored.

**Simple example:** Imagine a cloud service gives an application more permissions than it needs. If the application is compromised, the attacker may be able to use those excessive permissions to access additional resources.

### Real-world example 3: Smart devices and botnets

Smart devices such as refrigerators, cameras, and routers connect to networks and may be targeted by attackers.

If a device has weak credentials, unnecessary exposed services, or insecure software, an attacker may compromise it and use it as part of a botnet.

**Simple example:** A smart device still uses its default password. An attacker gains access and installs malware. The device may then be controlled remotely and used in coordinated malicious activity.

**Lesson:** Internet-connected devices also need secure passwords, updates, and restricted access.

### Example: How an insecure database setup leads to a breach

Consider this simplified sequence:

1. An administrator sets a weak database password.
2. The database is exposed to the internet even though public access is not required.
3. An attacker discovers the exposed database.
4. The attacker attempts to access it and may succeed if authentication or other controls are weak.
5. Sensitive information may be stolen, changed, or deleted.

The database software may not contain a programming bug. The insecure setup creates the opportunity for compromise.

### How should organizations respond to misconfigurations?

Misconfigurations usually need a configuration change rather than a software patch. TryHackMe highlights three ways to find them.

#### A. Penetration testing

**Definition:** Penetration testing is an authorized security assessment in which ethical security testers simulate attacks to identify weaknesses.

Simple example:

A company gives a penetration-testing team written permission to assess its systems. The testers check for issues such as weak authentication, exposed services, and insecure access controls. They report the findings so the company can fix them.

Important points:

- Testing must be authorized and within an agreed scope.
- The purpose is to find weaknesses before malicious attackers do.
- Findings should include evidence, risk, and recommended remediation.

#### B. Vulnerability scanning

**Definition:** Vulnerability scanning uses automated tools to identify known vulnerabilities and certain insecure conditions in systems.

Simple example:

A company scans its servers and receives a report showing outdated software, known vulnerabilities, and some insecure settings.

Common tools include:

- **Nessus:** A vulnerability assessment scanner.
- **OpenVAS / Greenbone:** Vulnerability scanning and management tools.
- **Nmap:** A network discovery and security auditing tool; selected scripts can help identify particular weaknesses.

A vulnerability scan is not the same as a penetration test. A scan identifies possible issues; a penetration test may safely validate whether selected weaknesses can actually be exploited.

#### C. Configuration audits

**Definition:** A configuration audit checks system settings against a security policy or recognized best-practice standard.

An administrator or security professional may check:

- Whether passwords and authentication policies are strong.
- Whether unnecessary services are disabled.
- Whether firewall rules are appropriate.
- Whether user permissions are limited to what is needed.
- Whether security logging is enabled.
- Whether remote access is properly restricted.

### What are CIS Benchmarks?

CIS Benchmarks are secure configuration recommendations published by the Center for Internet Security (CIS).

They provide guidance for securely configuring operating systems, cloud platforms, applications, and other technologies.

Example:

A Windows Server configuration audit may use a relevant CIS Benchmark to review password policies, account lockout settings, auditing, and unnecessary services.

Official resource: https://www.cisecurity.org/cis-benchmarks

### SOC analyst perspective

A SOC analyst may discover a misconfiguration while investigating an alert.

For example:

- An alert shows unusual access to a database.
- The analyst reviews access logs and identifies an unknown external IP address.
- The analyst escalates the issue and helps determine what data was accessed.
- The system or cloud administrator restricts unnecessary public access and strengthens authentication.
- The SOC continues monitoring for suspicious activity.

A SOC analyst may not personally make every configuration change. Remediation is often coordinated with system, network, cloud, or security engineering teams.

---

## 5. Quick Comparison of the Four Attack Areas

| Area | What is the main problem? | Example | Typical response |
|---|---|---|---|
| Systems as targets | A valuable computer or service is compromised. | An attacker gains access to a central mail server. | Investigate, contain, recover, and protect the system. |
| Supply chain attack | A trusted supplier, component, or distribution process is compromised. | Malicious code is distributed through a trusted software update. | Identify affected software, investigate activity, contain, and coordinate with the vendor. |
| Software vulnerability | A flaw exists in software. | A vulnerable service can be exploited. | Apply patches or temporary mitigations and monitor for exploitation. |
| Misconfiguration | A system has been set up insecurely. | A database is exposed to the internet with weak authentication. | Correct settings, restrict access, audit, and monitor. |

---

## 6. Important Terms — Revision Sheet

| Term | Simple meaning |
|---|---|
| System | A computer or computing environment that stores, processes, or manages information. |
| Threat actor | A person or group carrying out malicious cyber activity. |
| Botnet | A group of compromised devices controlled by an attacker. |
| Ransomware | Malware that blocks access to data and demands payment. |
| Defacement | Unauthorized changes to a website's content or appearance. |
| Supply chain | Software, components, suppliers, and processes used to build and distribute software. |
| Supply chain attack | Compromising a trusted supplier or component to affect its users. |
| Library | Reusable code that an application can use. |
| Third-party software | Software supplied or developed by another organization. |
| Vulnerability | A security weakness in software or a system. |
| Exploit | A method or code that takes advantage of a vulnerability. |
| Zero-day vulnerability | A vulnerability exploited or known before the vendor has had an opportunity to provide a fix. |
| CVE | A system of identifiers for publicly known vulnerabilities. |
| Patch | A software update intended to fix a problem or vulnerability. |
| IPS | A system that monitors traffic and can block suspicious activity. |
| WAF | A firewall designed to filter traffic to web applications. |
| Mitigation | An action that reduces risk, sometimes temporarily. |
| Misconfiguration | An insecure or incorrect system setting. |
| Penetration testing | Authorized simulated attacks to find security weaknesses. |
| Vulnerability scanning | Automated checking for known vulnerabilities and certain security issues. |
| Configuration audit | Reviewing settings against security policies or best practices. |
| CIS Benchmarks | Secure configuration recommendations from CIS. |

---

## 7. Practical SOC Analyst Checklist

When investigating a possible system compromise, consider the following:

- [ ] Identify the affected system and its business purpose.
- [ ] Identify the affected user, process, service, or software.
- [ ] Review relevant endpoint, authentication, application, and network logs.
- [ ] Check whether the activity is expected or suspicious.
- [ ] Determine whether a known vulnerability or insecure configuration is involved.
- [ ] Check whether other systems may also be affected.
- [ ] Escalate and coordinate containment with the responsible team.
- [ ] Track patching or configuration remediation.
- [ ] Verify that the suspicious activity has stopped.
- [ ] Document the investigation and its outcome.

---

## 8. Knowledge Check

Try to answer these questions without looking at the notes.

1. Why could compromising a central mail server have a greater impact than compromising one employee's mailbox?
2. What is a supply chain attack?
3. Why can a compromised software update be dangerous?
4. What was the main software involved in the SolarWinds supply chain incident?
5. What is the difference between a vulnerability and an exploit?
6. What does CVE stand for, and why are CVE identifiers useful?
7. What is a zero-day vulnerability?
8. What is a patch?
9. What is the difference between an IPS and a WAF?
10. What is a misconfiguration?
11. How is a misconfiguration different from a software vulnerability?
12. What are the three approaches to identifying misconfigurations discussed in this room?
13. What are CIS Benchmarks used for?
14. If a database is publicly exposed and uses a weak password, is the main issue necessarily a software bug? Explain.
15. As a SOC analyst, what would you investigate after detecting suspicious access to a database?

---

## 9. Final Summary

The main lesson of **System as an Attack Vector** is that attackers can target the systems and software organizations depend on, not just individual users.

Remember these four areas:

1. **Systems:** Servers, computers, and cloud environments hold valuable data and provide important services, making them attractive targets.
2. **Supply chain attacks:** Attackers compromise trusted software providers, components, or update processes to reach their users.
3. **Software vulnerabilities:** Software weaknesses may be exploited. CVE identifiers help track known vulnerabilities, and patches are used to fix them.
4. **Misconfigurations:** Insecure settings can expose systems even when the software itself has no known bug. Organizations use penetration testing, vulnerability scans, and configuration audits to find these problems.

**SOC takeaway:** A SOC analyst helps identify suspicious activity, investigate affected systems, assess risk, coordinate containment, and verify that security issues are addressed.
